# From a push to a run over SSH: Semaphore UI, GitLab, a schedule and a second user, roughly

Second entry on building a controller, in the Running IaC and CaC from a controller series. [The previous one](semaphore-ui-first-controller-one-container.md) ended with a toy: a button in Semaphore UI that runs a playbook on the controller itself. This one builds the whole chain around it: a Git repository, a remote host over SSH, keys, a schedule and a second person. Every link is there and none is polished. The end of the entry lists what is ugly about it, and that list decides what comes next.

<figure>
<img src="semaphore-ui-skeleton-chain.svg" alt="Three containers share a Podman network named skeleton. You push to the project root/toy in gitlab. Every minute, sem-skel, which is Semaphore UI, looks for a new commit in gitlab over SSH with the key named gitlab. sem-skel runs the playbook on target1 over SSH with the key named target. Three things start a run: 1, a new commit; 2, the schedule in sem-skel; 3, the user Second pressing Run." width="860" height="430" loading="lazy">
<figcaption>The chain, and the three ways to start a run besides your own button.</figcaption>
</figure>

It is a lab: passwords are on the command line, and nothing here is ready for production.

## Three containers on one network

On Podman's default network, containers can't find each other by name. On a network you create, they can: `sem-skel` will reach `gitlab` and `target1` under those names.

```bash
podman network create skeleton

podman run -d --name gitlab --network skeleton -p 127.0.0.1:8929:8929 --shm-size 256m \
  -e GITLAB_OMNIBUS_CONFIG="external_url 'http://localhost:8929'; gitlab_rails['initial_root_password']='Toy-skeleton-1'; puma['worker_processes']=0; prometheus_monitoring['enable']=false" \
  -v skel-gitlab-config:/etc/gitlab -v skel-gitlab-data:/var/opt/gitlab \
  docker.io/gitlab/gitlab-ce:19.7.0-ce.0

podman run -d --name sem-skel --network skeleton -p 127.0.0.1:3001:3000 \
  -e SEMAPHORE_DB_DIALECT=sqlite \
  -e SEMAPHORE_ADMIN=admin -e SEMAPHORE_ADMIN_PASSWORD=changeme \
  -e SEMAPHORE_ADMIN_NAME=Admin -e SEMAPHORE_ADMIN_EMAIL=admin@localhost \
  -v sem-skel-data:/var/lib/semaphore -v sem-skel-config:/etc/semaphore \
  docker.io/semaphoreui/semaphore:v2.20.26
```

- **GitLab** needs about 2.5 GB of memory and two to three minutes before <http://localhost:8929> shows a login page. The last two settings switch off what a lab doesn't need, from GitLab's page on [memory-constrained environments](https://docs.gitlab.com/omnibus/settings/memory_constrained_envs/).
- **Semaphore UI** listens on port 3001, so the toy on port 3000 can stay.
- **Both `sem-skel` volumes matter.** The first holds the database. The second holds `config.json`, with the key that encrypts the credentials in that database. With only the first one, `podman rm` and a new `podman run` bring the project back, but every task that needs a key stops on `encryption key id "…" not found in keyset (the key encrypting this value is missing)`.

## Two keys, made by Semaphore UI

Open <http://localhost:3001>, sign in with `admin` and `changeme`, and create a project named `Skeleton`. In **Key Store**, create two keys of type **SSH Key**, with **Generate SSH Key** checked:

| Key | Username | Opens |
|---|---|---|
| `target` | `ansible` | the remote host |
| `gitlab` | empty | the Git repository |

After each one, Semaphore UI shows the public key: copy it. The private key stays in its database, encrypted, and nobody has to handle it.

## A remote host

A small image with an SSH server and Python, which Ansible needs on the hosts it manages:

```bash
mkdir -p ~/skeleton/target && cd ~/skeleton
cat > target/Containerfile <<'EOF'
FROM docker.io/library/debian:13
RUN apt-get update && apt-get install -y --no-install-recommends openssh-server python3 \
 && useradd -m -s /bin/bash ansible && mkdir -p /run/sshd /home/ansible/.ssh
CMD echo "$PUBKEY" > /home/ansible/.ssh/authorized_keys && exec /usr/sbin/sshd -D -e
EOF
podman build -t ssh-target target
podman run -d --name target1 --network skeleton \
  -e PUBKEY='<public key of target>' localhost/ssh-target
```

The toy's playbook can't prove that SSH works. Its only task, `debug`, prints a message from the control node and never connects to the host. This one runs a command there:

```bash
cat > remote.yml <<'EOF'
---
- name: The first remote host
  hosts: all
  gather_facts: false
  tasks:
    - name: Ask the host who it is
      ansible.builtin.command: id -un
      register: who
      changed_when: false

    - name: Show the answer
      ansible.builtin.debug:
        msg: "{{ who.stdout }} on {{ inventory_hostname }}"
EOF
```

## The repository

Pushing to a project that doesn't exist creates it, as a private project. Git asks for the GitLab account: `root` and `Toy-skeleton-1`.

```bash
git init -b main && git add . && git commit -m "The first remote host"
git remote add origin http://localhost:8929/root/toy.git
git push -u origin main
```

Semaphore UI reads it with a *deploy key*, an SSH key that opens one project instead of everything a user can see ([GitLab](https://docs.gitlab.com/user/project/deploy_keys/)). In the GitLab project, go to **Settings → Repository → Deploy keys → Add new key**, and paste the public key of `gitlab`. Leave the write permission unchecked.

## Tie them together

| Menu in Semaphore UI | What to enter |
|---|---|
| **Repositories** | name `toy`, URL `ssh://git@gitlab/root/toy.git`, branch `main`, access key `gitlab` |
| **Inventory** → Ansible Inventory | name `remote`, user credentials `target`, type `Static`, content `target1` |
| **Task Templates** → Ansible Playbook | name `Ask the target`, repository `toy`, playbook `remote.yml`, inventory `remote` |

In the same template form, check **Auto-run task if new git commit have been found**. It opens a second **Repository** field: choose `toy` there too, or saving stops on `Repository is required`. Semaphore UI then *polls* GitLab: it asks every minute whether the branch has moved.

Press **Run**. The log clones the repository, then ends with:

```text
ok: [target1] =>
    msg: ansible on target1
```

If the clone fails, the message says which side to look at:

| Message in the log | Cause |
|---|---|
| `git@gitlab: Permission denied (publickey).` | GitLab doesn't know the key: the deploy key is missing |
| `The project you were looking for could not be found or you don't have permission to view it.` | GitLab knows the key, but it doesn't open this path: check the group or user in the URL, `root` here |
| `the playbook: …/remote.yml could not be found` | the clone worked, but the file isn't at that path on the branch: from Git, only what was pushed exists |

## Three other ways to start a run

**A push.** Change the message, push, and leave Semaphore UI alone:

```bash
sed -i 's/ on {{ inventory_hostname }}/ on {{ inventory_hostname }}, from Git/' remote.yml
git commit -am "Say it comes from Git" && git push
```

Within a minute a task appears by itself, with the commit's message, and prints `ansible on target1, from Git`.

**A schedule.** **Schedule → New Schedule → Cron**: name `Every five minutes`, template `Ask the target`, cron `*/5 * * * *`. *Cron* is the usual Unix notation for repeated times, five fields from the minute to the day of the week ([Schedules](https://semaphoreui.com/docs/user-guide/schedules)). The times are in UTC unless `SEMAPHORE_SCHEDULE_TIMEZONE` says otherwise. Uncheck **Enabled** once it has run.

**A second user.** Click **Admin** at the bottom left, then **Users → New User**: username `second`, with **Admin user** unchecked. Back in the project, **Team → New Team Member**: `Second`, role **Task Runner**. In a private browser window, sign in as `second` and press **Run**. This role can launch any template of the project, and only read the rest ([Teams](https://semaphoreui.com/docs/user-guide/team)). Changing the template was refused. The names of the keys were visible, not their content.

<figure>
<a href="semaphore-ui-skeleton-task-list.png"><img src="semaphore-ui-skeleton-task-list.png" alt="Semaphore UI, the task list of Ask the target. Task 9, started by Second, succeeded. Task 8, without a user, succeeded. Tasks 7 and 6, started by Admin, succeeded. Tasks 5 and 4, started by Admin, failed. Task 3, without a user, succeeded. Each task except number 4 shows the message of its commit, Say it comes from Git." title="© 2026 Abdellatif Housni · til.housni.eu" width="1100" height="640" loading="lazy"></a>
<figcaption>Task 3 was started by the push, task 8 by the schedule, task 9 by the second user. Tasks 4 to 6 are the failures tried on purpose: a wrong URL, a wrong host name, and an inventory that can't be read, which shows Success.</figcaption>
</figure>

## What is ugly about it

**The same values are typed again and again.** The repository is chosen twice in one form. Names, paths and keys are copied from one screen to another, and none of it is in Git: a second project, or a second lab, means typing everything again.

**The inventory can't be checked.** The form accepts anything, and there is no button to list the hosts it understood. The first sign of a mistake is a run, and not always a clear one:

| Content of the inventory | Status of the task | In the log |
|---|---|---|
| `targte1` instead of `target1` | Failed | `Could not resolve hostname targte1` |
| `[web`, a group name without its closing bracket, above `target1` | **Success** | `Failed to parse inventory`, then `skipping: no hosts matched` |

The second one is the dangerous one: green, and no host was touched. The cause is Ansible's default, where an inventory that can't be read is only a warning ([`INVENTORY_UNPARSED_IS_FAILED`](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html), `False` by default).

And smaller things:

- The list shows no user for a task started by a push or by the schedule, and doesn't say which of the two it was.
- The image sets `host_key_checking = False`: a host that isn't the one expected is accepted without a question.
- Polling waits up to a minute, and asks GitLab even when nothing happens.
- The passwords are in the commands above.

*Run on 29 December 2026 with Semaphore UI 2.20.26 (ansible-core 2.20.12) and GitLab CE 19.7.0: with Podman 4.9.3 on Ubuntu 24.04, as root, in a cloud container, and with Podman 5.8.11 on NixOS 26.05, in the owner's WSL2, without the `sem-skel-config` volume. The failures tried on purpose, the recovery after `podman rm` and the screenshot come from the cloud container.*
