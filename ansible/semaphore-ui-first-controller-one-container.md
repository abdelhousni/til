# A first Ansible controller in one evening: Semaphore UI in one container, one playbook, one button

First entry on building a controller, in the Running IaC and CaC from a controller series. [The second entry](ansible-controllers-2026-awx-aap-semaphore-ci.md) compared the controllers a team can choose from. This one starts the smallest controller that does something visible: a button in a web page that runs a playbook and keeps its log. There is no Git server, no SSH and no remote host. It is a toy, and what it lacks is listed at the end.

A *controller* is a service that stores playbooks' locations, inventories and credentials, launches runs and keeps their history ([the first entry](control-node-runner-controller-tower-awx-aap.md) sets it apart from a control node and a runner). [Semaphore UI](https://github.com/semaphoreui/semaphore) is an open-source one that fits in a single container.

## The playbook

One directory, one file. The playbook changes nothing: it prints which host it ran on and which ansible-core version ran it.

```bash
mkdir -p ~/toy && cd ~/toy
cat > site.yml <<'EOF'
---
- name: The toy
  hosts: all
  gather_facts: false
  tasks:
    - name: Say who ran this
      ansible.builtin.debug:
        msg: "Hello from {{ inventory_hostname }}, ansible-core {{ ansible_version.full }}"
EOF
```

## The container, and Podman's short names

The Semaphore UI documentation names its image `semaphoreui/semaphore`. With Podman, pulling it under that name can stop right there:

```text
$ podman pull semaphoreui/semaphore:v2.20.26
Error: short-name "semaphoreui/semaphore:v2.20.26" did not resolve to an alias and no unqualified-search registries are defined in "/etc/containers/registries.conf"
```

A full image name starts with the *registry*, the server that hosts the image: `registry/account/image:tag`. A name without it is a *short name*. Docker completes a short name with `docker.io`, Docker Hub. Podman looks for an alias, then for the list `unqualified-search-registries` in `registries.conf`, and stops when it finds neither. Guessing is a risk: with several registries in that list, someone else can own the same name on one of them. The [`podman pull` documentation](https://docs.podman.io/en/latest/markdown/podman-pull.1.html) says that *"it is highly recommended to always use fully-qualified image references"*. The full name needs no configuration and works with Docker too:

```bash
podman run -d --name sem-toy -p 127.0.0.1:3000:3000 \
  -e SEMAPHORE_DB_DIALECT=sqlite \
  -e SEMAPHORE_ADMIN=admin -e SEMAPHORE_ADMIN_PASSWORD=changeme \
  -e SEMAPHORE_ADMIN_NAME=Admin -e SEMAPHORE_ADMIN_EMAIL=admin@localhost \
  -v "$PWD:/toy:ro" docker.io/semaphoreui/semaphore:v2.20.26
```

- `-p 127.0.0.1:3000:3000` publishes the web interface on this machine only, which matters with a password like `changeme`.
- `SEMAPHORE_DB_DIALECT=sqlite` keeps Semaphore's data in SQLite, a database that is a single file, so no database server is needed.
- The `SEMAPHORE_ADMIN…` variables create the first account.
- `-v "$PWD:/toy:ro"` shows the current directory inside the container as `/toy`, read-only.

With Docker, replace `podman` with `docker`; the rest is the same. If the pull stops with `error getting credentials`, [this entry](../containers/docker-pull-error-getting-credentials-keyring-helper.md) has the cause and the fix.

*SELinux* is the Linux security module that Fedora and RHEL use to restrict what each process may access. Where it is active (`getenforce` prints `Enforcing`), it may refuse the container access to the directory. The `Z` option, `:ro,Z`, relabels the directory for this container ([`podman run`](https://docs.podman.io/en/latest/markdown/podman-run.1.html), `--volume`). On RHEL 9.9 in WSL2 (Linux on Windows), the toy ran with and without it, but `getenforce` printed `Disabled` there: a host where SELinux is enforcing is still untested.

## Four things to fill in

Open <http://localhost:3000>, sign in with `admin` and `changeme`, and create a project named `Toy`. In Semaphore, a *project* groups everything below. Then, from the menu on the left:

| Menu | What it is | What to enter |
|---|---|---|
| **Repositories** → New Repository | where the playbooks are | name `toy`, path `/toy`, access key `None` |
| **Inventory** → New Inventory → Ansible Inventory | the hosts to run on ([hosts and groups](inventory-hosts-groups-all-ungrouped.md)) | name `local`, user credentials `None`, type `Static`, and the line below |
| **Task Templates** → New Template → Ansible Playbook | a playbook tied to its repository and inventory | name `Say hello`, repository `toy`, playbook `site.yml`, inventory `local` |
| **Task Templates** → `Say hello` | the button | Run, then Run again to confirm |

The inventory is one line. `ansible_connection=local` tells Ansible to run on the machine it is on, here the container, instead of connecting over SSH:

```ini
localhost ansible_connection=local
```

Two of these fields are worth a second look:

- **The repository is a plain directory.** Semaphore's documentation accepts *"a local file system (`/path/to/the/repo`)"* beside Git URLs ([Repositories](https://semaphoreui.com/docs/user-guide/repositories)). The path is the one inside the container, `/toy`, not `~/toy`.
- **`None` is a real key.** Every project starts with a key of that name in its Key Store, the place for credentials. It is there for what needs no authentication.

## The run

Each launch of a template is a *task*, with a number, a status and a log:

<figure>
<a href="semaphore-ui-toy-task-success.png"><img src="semaphore-ui-toy-task-success.png" alt="Semaphore UI, Say hello, Task #1: a green Success badge, started by Admin, with the tabs Log, Details and Summary. The log ends with PLAY [The toy], TASK [Say who ran this], ok: [localhost], msg: Hello from localhost, ansible-core 2.20.12, and PLAY RECAP: localhost, ok=1, changed=0, unreachable=0, failed=0, skipped=0, rescued=0, ignored=0." title="© 2026 Abdellatif Housni · til.housni.eu" width="1100" height="760" loading="lazy"></a>
<figcaption>The first task of the <code>Say hello</code> template, in Semaphore UI 2.20.26.</figcaption>
</figure>

```text
TASK [Say who ran this] ********************************************************
ok: [localhost] =>
    msg: Hello from localhost, ansible-core 2.20.12

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

The rest of the log is harmless:

- **`No /toy/…/requirements.yml file found. Skip galaxy install process.`** Before each run, Semaphore looks for a list of collections and roles to install. The toy has none.
- **`CryptographyDeprecationWarning: DSA is deprecated`** comes from a Python library that ansible-core loads, not from the playbook.

`ansible-core 2.20.12` is the version inside the Semaphore image: the container is the control node, and nothing was installed on the machine that hosts it.

## What the toy shows, and what it lacks

Four more tries on the same container:

| Try | Result |
|---|---|
| Edit `~/toy/site.yml`, then Run | the new text is used at once, without a commit |
| Replace the task by one that fails | the task's status is Error |
| `podman stop sem-toy`, then `podman start sem-toy` | the project and its history are still there |
| `podman rm -f sem-toy`, then the same `podman run` | the project is gone |

The first and the last ones are the limits of the toy:

- **Nothing says which version of the playbook ran.** With a Git repository, each task records its commit, as in [the second entry](ansible-controllers-2026-awx-aap-semaphore-ci.md). With a directory, the history says that something ran, not what.
- **What was clicked exists only in the container.** The database file is inside it, in `/var/lib/semaphore`. Semaphore's [Docker instructions](https://semaphoreui.com/docs/admin-guide/installation/docker) put a volume there, storage that outlives the container.

It also has one user, one host that is the controller itself, and no credentials. A useful controller needs the opposite of each: a Git repository, remote hosts over SSH, keys, a schedule and more than one person.

*Run on 29 December 2026 with Semaphore UI 2.20.26, on two kinds of machines:*

- *The owner's, in WSL2: Ubuntu 26.04.1 LTS with Podman 5.7.0 and with Docker 29.10.2, RHEL 9.9 with Podman 5.8.5, and NixOS 26.05 with Podman 5.8.11. The short-name error first appeared there, with Podman.*
- *A Linux cloud container, as root: Podman 4.9.3 and Docker 29.10.2. The table of tries and the screenshot come from there, with Podman.*
