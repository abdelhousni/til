# `docker pull` of a public image fails with "error getting credentials": the CLI picked a keyring helper by itself

Pulling a public image needs no login. Yet with no `~/.docker/config.json` at all, `docker pull` can stop here:

```text
error getting credentials - err: exit status 1, out: `GDBus.Error:org.freedesktop.DBus.Error.ServiceUnknown: The name org.freedesktop.secrets was not provided by any .service files`
```

For a machine that only pulls public images, one placeholder entry in the config file fixes it (step 2 below).

## Why it happens

Before a pull, the `docker` command looks up credentials for the *registry*, the server that stores the images, even if there turn out to be none. They can live in two places:

- **`~/.docker/config.json`**, under `auths`, encoded in base64. That is an encoding, not encryption: anyone who can read the file can decode it.
- **A credential store**, such as a desktop *keyring*, a service that keeps passwords encrypted and unlocks them when you log in. Docker reaches it through a *credential helper*, a small program named `docker-credential-<name>`. The `credsStore` key in `config.json` names the one to use, and `credHelpers` can name one per registry.

When `config.json` has none of `auths`, `credsStore` and `credHelpers`, the command chooses a store itself. On Linux:

1. If `pass`, a command-line password manager, is in the `PATH`, the choice is `pass`. Otherwise it is `secretservice`.
2. If the matching `docker-credential-…` program is in the `PATH`, Docker uses it. If not, it uses no helper.

`docker-credential-secretservice` asks for `org.freedesktop.secrets`, the name under which a keyring such as GNOME Keyring answers on *D-Bus*, the message bus that Linux desktop programs use to talk to each other. On a server, in a container or in a WSL distribution (Linux on Windows), often nothing answers to that name. The helper fails, and the pull fails with it.

So a missing or empty (`{}`) `config.json` doesn't mean "no helper". It means "detect one".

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

## Step 2: turn the detection off

The detection stops as soon as `auths` isn't empty. The `.invalid` domain is reserved for names that never exist, so the entry below matches no real registry.

If `config.json` doesn't exist:

```bash
mkdir -p ~/.docker
echo '{"auths": {"dummy.invalid": {}}}' > ~/.docker/config.json
```

If it exists, keep the rest of it. This also removes a `credsStore` that points to the broken helper ([`jq`](https://jqlang.org/) edits JSON from the command line):

```bash
cp ~/.docker/config.json ~/.docker/config.json.bak
jq 'del(.credsStore) | .auths["dummy.invalid"] = {}' ~/.docker/config.json.bak > ~/.docker/config.json
```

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

Then name it in `~/.docker/config.json`, in place of the placeholder:

```json
{
  "credsStore": "pass"
}
```

After `docker login`, `config.json` lists the registry with an empty entry, and the encrypted password is under `~/.password-store/docker-credential-helpers/`. In a terminal without a desktop, run `export GPG_TTY=$(tty)` first, so that GPG can ask for the key's passphrase there ([GnuPG manual](https://www.gnupg.org/documentation/manuals/gnupg/Invoking-GPG_002dAGENT.html)).

## What doesn't work

- **An empty configuration directory.** `DOCKER_CONFIG=/tmp/empty docker pull …` looks like a clean way around the helper, but an empty directory triggers the same detection and the same error.
- **Looking for the setting that enabled the helper.** There may be none: having the program in the `PATH` is enough. On Ubuntu, `dpkg -S "$(command -v docker-credential-secretservice)"` names the package it came from. Ubuntu's own is `golang-docker-credential-helpers`, which also installs GNOME Keyring.

## Sources

- [`docker login`](https://docs.docker.com/reference/cli/docker/login/): "Default behavior" (`pass`, then `secretservice`, then the config file) and "Credential helpers".
- Docker CLI 29.10.2 source: [`default_store.go`](https://github.com/docker/cli/blob/v29.10.2/cli/config/credentials/default_store.go) and [`default_store_linux.go`](https://github.com/docker/cli/blob/v29.10.2/cli/config/credentials/default_store_linux.go) for the choice, [`config.go`](https://github.com/docker/cli/blob/v29.10.2/cli/config/config.go) (`LoadDefaultConfigFile`) for when it runs.
- [RFC 2606](https://www.rfc-editor.org/rfc/rfc2606): `.invalid` is reserved.

*Run on 29 December 2026 with Docker 29.10.2 on Ubuntu 24.04, in a cloud container: both errors, step 2 with Docker Hub, and step 3 with a local registry and a GPG key without a passphrase. The error was first met on Ubuntu 26.04.1 LTS in WSL2, on the owner's machine.*
