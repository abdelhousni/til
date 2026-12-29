# `docker pull` of a public image fails with "error getting credentials": the CLI picked a keyring helper by itself

Pulling a public image needs no login. Yet with no `~/.docker/config.json` at all, `docker pull` can stop here:

```text
error getting credentials - err: exit status 1, out: `GDBus.Error:org.freedesktop.DBus.Error.ServiceUnknown: The name org.freedesktop.secrets was not provided by any .service files`
```

For a machine that only pulls public images, one placeholder entry in the config file fixes it (step 2 below).

## Why it happens

Before a pull, the `docker` command looks up credentials for the *registry*, the server that stores the images, even if there turn out to be none. They can live in two places:

- **`~/.docker/config.json`**, under `auths`, encoded in base64. That is an encoding, not encryption: anyone who can read the file can decode it.
- **A credential store**, such as a desktop *keyring*, a service that keeps passwords encrypted and unlocks them when you log in. Docker reaches it through a *credential helper*, a small program named `docker-credential-<name>`. The `credsStore` key in `config.json` names the one to use, and `credHelpers` can name one per registry. (`keychain`, the script that [reuses one `ssh-agent` across shells](../ssh/reuse-one-ssh-agent-across-shells-with-keychain.md), is something else: it stores no passwords.)

When `config.json` has none of `auths`, `credsStore` and `credHelpers`, the command chooses a store itself. On Linux:

1. If `pass`, a command-line password manager, is in the `PATH`, the choice is `pass`. Otherwise it is `secretservice`.
2. If the matching `docker-credential-…` program is in the `PATH`, Docker uses it. If not, it uses no helper.

`docker-credential-secretservice` asks for `org.freedesktop.secrets`, the name under which a keyring such as GNOME Keyring answers on *D-Bus*, the message bus that Linux desktop programs use to talk to each other. On a server, in a container or in a WSL distribution (Linux on Windows), often nothing answers to that name. The helper fails, and the pull fails with it.

So a missing or empty (`{}`) `config.json` doesn't mean "no helper". It means "detect one".

```mermaid
flowchart TD
    PULL["docker pull"] --> CONF{"auths, credsStore or<br/>credHelpers in config.json?"}
    CONF -->|yes| USE["Do what the file says"]
    CONF -->|"no, or no file"| PASS{"pass in the PATH?"}
    PASS -->|yes| HP{"docker-credential-pass<br/>in the PATH?"}
    PASS -->|no| HS{"docker-credential-secretservice<br/>in the PATH?"}
    HP -->|yes| ASKP["Ask pass"]
    HP -->|no| ANON["No helper:<br/>pull without logging in"]
    HS -->|no| ANON
    HS -->|yes| ASKS{"Does a keyring answer<br/>on D-Bus?"}
    ASKS -->|yes| OK["Use the login it holds, if any"]
    ASKS -->|no| FAIL["error getting credentials"]
```

The end of the message says what is missing:

| After `error getting credentials` | What is missing |
|---|---|
| `The name org.freedesktop.secrets was not provided by any .service files` | D-Bus runs, but no keyring is installed |
| `Cannot autolaunch D-Bus without X11 $DISPLAY` | there is no D-Bus session at all |

## Step 1: confirm the cause

```bash
cat ~/.docker/config.json
command -v pass docker-credential-pass docker-credential-secretservice
echo https://index.docker.io/v1/ | docker-credential-secretservice get
```

The last command calls the helper the way Docker does, without Docker. If it prints the same D-Bus error, the helper is the problem. With a working keyring and no Docker Hub login, it prints `credentials not found in native keychain`, and Docker then pulls without logging in.

If you run `sudo docker`, the file that counts is root's, normally `/root/.docker/config.json`. Run the commands of this entry as root (`sudo -i`): changing the file in your own home directory has no effect on `sudo docker`.

## Step 2: turn the detection off

The detection stops as soon as `auths` isn't empty. The `.invalid` domain is reserved for names that never exist, so the entry below matches no real registry.

If `config.json` doesn't exist:

```bash
mkdir -p ~/.docker
echo '{"auths": {"dummy.invalid": {}}}' > ~/.docker/config.json
chmod 600 ~/.docker/config.json
```

The `chmod` matters as soon as you log in to a registry. A file created with `echo` is usually readable by every user (mode 0644), and `docker login` keeps the mode it finds, so the password would be readable too. When Docker creates the file itself, it uses 0600.

If it exists, keep the rest of it. This removes `secretservice`, the helper that step 1 showed to be broken, from both `credsStore` and `credHelpers`, and leaves any other helper alone ([`jq`](https://jqlang.org/) edits JSON from the command line):

```bash
chmod 600 ~/.docker/config.json
cp ~/.docker/config.json ~/.docker/config.json.bak
jq 'del(.. | select(. == "secretservice")) | .auths["dummy.invalid"] = {}' ~/.docker/config.json.bak > ~/.docker/config.json
```

Don't remove a helper that works: Docker would no longer find the logins it holds, and pulls from those registries would fail with `no basic auth credentials`. Once the pull works, delete `config.json.bak`, which can contain passwords too.

Then pull again:

```bash
docker pull hello-world
```

## Step 3: before any `docker login`, set up a real store

With the step 2 file, `docker login` works but writes the password in base64, and says so:

```text
WARNING! Your credentials are stored unencrypted in '/home/you/.docker/config.json'.
```

For a private registry, `pass` is a store that needs no desktop. It encrypts each secret with a GPG key (GPG is the usual Linux encryption tool). On Ubuntu:

```bash
sudo apt install pass golang-docker-credential-helpers
gpg --quick-generate-key "you@example.com"
pass init "you@example.com"
```

The key expires after three years by default. From then on, `pass` still reads the saved passwords but can't save new ones. For a key that doesn't expire, add `default default never` at the end of the `gpg` command.

If you are already logged in to a registry, log out first, with the registry's name. Setting a store doesn't move the passwords already in the file, and `docker logout` removes them:

```bash
docker logout registry.example.com
```

Then name the store in `~/.docker/config.json`. The placeholder can stay:

```bash
cp ~/.docker/config.json ~/.docker/config.json.bak
jq '.credsStore = "pass"' ~/.docker/config.json.bak > ~/.docker/config.json
rm ~/.docker/config.json.bak
```

Log in again. After `docker login`, `config.json` lists the registry with an empty entry, and the encrypted password is under `~/.password-store/docker-credential-helpers/`. In a terminal without a desktop, run `export GPG_TTY=$(tty)` first, so that GPG can ask for the key's passphrase there ([GnuPG manual](https://www.gnupg.org/documentation/manuals/gnupg/Invoking-GPG_002dAGENT.html)).

A key with a passphrase needs someone to type it, so this setup doesn't suit a job that runs unattended.

## Podman and other tools

[Podman](../podman/docker-and-podman-hello-world.md) never picks a helper by itself: with no configuration file, it pulls without logging in. The same goes for Skopeo, a tool that inspects and copies images, and for Buildah, which builds them: all three share one library.

Docker Compose does have the problem, even when it works for Podman. [`podman compose` can hand the job to `docker-compose`](../podman/podman-compose-docker-compose-plugin-needs-the-socket.md), which reads Docker's configuration and detects a helper the same way. Step 2 fixes it there too.

Podman reads its own `auth.json` first, then `~/.docker/config.json`, but it doesn't use every key of Docker's file:

| Key in `~/.docker/config.json` | Docker | Podman and Skopeo |
|---|---|---|
| `auths` | used | used |
| `credHelpers` | used | used, with the same `docker-credential-…` programs |
| `credsStore` | used | ignored |

Two consequences:

- A broken helper named in `credHelpers` stops Podman with the same `error getting credentials`.
- After step 3, Podman doesn't see the logins that Docker keeps in `pass`.

To share a login, name the helper for that registry, then run `docker login registry.example.com`:

```json
{
  "credHelpers": {
    "registry.example.com": "pass"
  }
}
```

This doesn't work for Docker Hub: Docker saves that login under `https://index.docker.io/v1/`, and Podman asks the helper for `docker.io`. Use `podman login docker.io` as well.

### Helm needs the placeholder in two files

[Helm](https://helm.sh/), the package manager for Kubernetes, can download its packages (*charts*) from a registry, at an `oci://` address. It then detects a helper the way Docker does, and stops with a shorter message:

```text
Error: GET "https://ghcr.io/v2/…/tags/list": Cannot autolaunch D-Bus without X11 $DISPLAY
```

Step 2 alone doesn't fix it. Helm looks in its own file, `~/.config/helm/registry/config.json`, then in Docker's, and runs the detection for each. Both need the placeholder. After step 2, if Helm's file doesn't exist (`helm env HELM_REGISTRY_CONFIG` prints its path):

```bash
mkdir -p ~/.config/helm/registry
echo '{"auths": {"dummy.invalid": {}}}' > ~/.config/helm/registry/config.json
chmod 600 ~/.config/helm/registry/config.json
```

If it exists, run the `jq` commands of step 2 on it.

## What doesn't work

- **An empty configuration directory.** `DOCKER_CONFIG=/tmp/empty docker pull …` looks like a clean way around the helper, but an empty directory triggers the same detection and the same error.
- **Looking for the setting that enabled the helper.** There may be none: having the program in the `PATH` is enough. On Ubuntu, `dpkg -S "$(command -v docker-credential-secretservice)"` names the package it came from. Ubuntu's own is `golang-docker-credential-helpers`, which also installs GNOME Keyring.

## Sources

- [`docker login`](https://docs.docker.com/reference/cli/docker/login/): "Default behavior" (`pass`, then `secretservice`, then the config file) and "Credential helpers".
- Docker CLI 29.10.2 source: [`default_store.go`](https://github.com/docker/cli/blob/v29.10.2/cli/config/credentials/default_store.go) and [`default_store_linux.go`](https://github.com/docker/cli/blob/v29.10.2/cli/config/credentials/default_store_linux.go) for the choice, [`config.go`](https://github.com/docker/cli/blob/v29.10.2/cli/config/config.go) (`LoadDefaultConfigFile`) for when it runs.
- [`file.go`](https://github.com/docker/cli/blob/v29.10.2/cli/config/configfile/file.go) (`Save`) and [`file_unix.go`](https://github.com/docker/cli/blob/v29.10.2/cli/config/configfile/file_unix.go): `docker login` keeps the mode of an existing file.
- [`containers-auth.json(5)`](https://github.com/containers/container-libs/blob/main/image/docs/containers-auth.json.5.md): the files Podman, Buildah and Skopeo read, and `credHelpers`. Their [`config.go`](https://github.com/containers/container-libs/blob/main/image/pkg/docker/config/config.go) never reads `credsStore`.
- Helm 4.3.3 source: [`client.go`](https://github.com/helm/helm/blob/v4.3.3/pkg/registry/client.go) (`DetectDefaultNativeStore`) for the detection and the two files.
- [RFC 2606](https://www.rfc-editor.org/rfc/rfc2606): `.invalid` is reserved.

*Run on 29 December 2026 with Docker 29.10.2 on Ubuntu 24.04, in a cloud container: both errors, step 2 with Docker Hub, and step 3 with a local registry and a GPG key without a passphrase. The Podman section ran there with Podman 4.9.3, Skopeo 1.13.3 and Docker Compose 5.8.1, against a local test registry that only checks the login; Buildah wasn't run. Helm 4.3.3 pulled a public chart from ghcr.io. The error was first met on Ubuntu 26.04.1 LTS in WSL2, on the owner's machine.*
