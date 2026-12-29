# Keep the SOPS age key in Bitwarden: `SOPS_AGE_KEY_CMD` runs `bw`, and no file holds the key in clear

SOPS encrypts secrets inside files that are then safe to commit, and by default it reads its private key from a plain file in your home directory. That file is the one thing worth stealing. Since SOPS 3.10.0 it can run a command instead and read the key from its output, so the key can live in a Bitwarden vault and come out only while the vault is unlocked.

The terms first:

- **[SOPS](https://getsops.io/)** (Secrets OPerationS) encrypts the *values* of a YAML, JSON, ENV or INI file and leaves the keys readable, so a diff still shows which secret changed. Each file is encrypted with a random data key, and that data key is encrypted to one or more *recipients*.
- **[age](https://github.com/FiloSottile/age)** is a small file-encryption tool. Its key pair is a private *identity* (`AGE-SECRET-KEY-1…`) and a public *recipient* (`age1…`). SOPS can use age recipients, and only needs the public one to encrypt.
- **Bitwarden** is a password manager. **`bw`** is its official command-line client, and **Vaultwarden** a compatible server that the same client talks to.
- A **secure note** is a Bitwarden vault item made of free text, with no username or password field. It fits an age identity, which is a few lines of text.

```mermaid
sequenceDiagram
    participant You
    participant bw as bw (Bitwarden CLI)
    participant Vault as Bitwarden server
    participant sops
    You->>bw: bw login, once
    bw->>Vault: download the encrypted vault
    You->>bw: bw unlock --raw
    bw-->>You: session key, kept in BW_SESSION
    You->>sops: sops decrypt secrets.yaml (SOPS_AGE_KEY_CMD set)
    sops->>bw: bw get notes sops-age-key --nointeraction
    bw->>bw: decrypt its local copy of the vault
    bw-->>sops: AGE-SECRET-KEY-1… on stdout
    sops->>sops: decrypt the data key, then the values
    sops-->>You: plaintext on stdout
```

## Where SOPS looks for an age key

From [the SOPS age documentation](https://getsops.io/docs/usage/identities/age/), on Linux SOPS reads `$XDG_CONFIG_HOME/sops/age/keys.txt`, or `$HOME/.config/sops/age/keys.txt` when `XDG_CONFIG_HOME` isn't set. Three environment variables add other sources:

| Variable | Holds |
|---|---|
| `SOPS_AGE_KEY_FILE` | the path of a key file |
| `SOPS_AGE_KEY` | the key itself |
| `SOPS_AGE_KEY_CMD` | a command whose standard output is the key |

`SOPS_AGE_KEY_CMD` was added in [SOPS 3.10.0](https://github.com/getsops/sops/blob/main/CHANGELOG.md). Since 3.12.0 SOPS also sets `SOPS_AGE_RECIPIENT` for the command, so one command can pick the key that matches the file's recipient.

The command isn't run through a shell. In [`age/keysource.go`](https://github.com/getsops/sops/blob/v3.13.3/age/keysource.go) SOPS splits the string into words the way a shell would quote them (`shlex.Split`) and runs the first word directly. A pipe, a redirection or `$VAR` in the string is passed to the program as a literal argument. For any of those, wrap it: `SOPS_AGE_KEY_CMD="sh -c '…'"`. The command inherits SOPS's environment, which is how `bw` gets `BW_SESSION`.

### When `keys.txt` already exists

The documentation says the variables "override the default lookup", but in 3.13.3 nothing is overridden: `loadIdentities` in `age/keysource.go` reads **every** source it finds (`SOPS_AGE_KEY`, `SOPS_AGE_KEY_FILE`, `SOPS_AGE_KEY_CMD`, the default `keys.txt` and SSH keys) and merges the keys. Errors from one source are reported only if no key works. Tested with a temporary `XDG_CONFIG_HOME`:

| `keys.txt` holds | `SOPS_AGE_KEY_CMD` | Result |
|---|---|---|
| the right key | fails (`exit 1`) | decrypts; the command still ran |
| another key | prints the right key | decrypts |
| another key | fails | fails, and the error names the failed command |

`SOPS_AGE_KEY_FILE` behaves the same way: pointed at a wrong key, decryption still succeeded with the right key from `keys.txt`.

So moving the key into Bitwarden only removes it from the disk if you delete the old file afterwards. Once the vault copy decrypts your files, delete `~/.config/sops/age/keys.txt` (if it holds other keys, move those to the vault first). Before that, check that the vault copy does the work, because with `keys.txt` in place a decryption succeeds even when the command fails. Point SOPS at an empty configuration directory for one run:

```bash
XDG_CONFIG_HOME="$(mktemp -d)" sops decrypt secrets.yaml
```

If that prints your values, the key came from `SOPS_AGE_KEY_CMD` (or from another key variable or an SSH key, if you use those). Then remove the file with `shred -u ~/.config/sops/age/keys.txt`, which overwrites it before deleting it.

## Put the key in the vault

Log in once, then unlock. `bw unlock --raw` prints only the session key, which every later `bw` command reads from `BW_SESSION` ([Bitwarden CLI docs, "Using a session key"](https://bitwarden.com/help/cli/#using-a-session-key)):

```bash
bw config server https://vault.example.com   # skip for bitwarden.com
bw login you@example.com
export BW_SESSION="$(bw unlock --raw)"
```

`bw` works on a local, encrypted copy of the vault, downloaded at login. After you change something from another client, such as the web vault, run `bw sync` to fetch it.

Generate the key pair and store the identity as a secure note named `sops-age-key`. A secure note is `type` 2 and needs a `secureNote` sub-object; `bw create item` takes the item as base64-encoded JSON, which `bw encode` produces ([Bitwarden CLI docs, "create"](https://bitwarden.com/help/cli/#create)):

```bash
age-keygen \
  | jq -Rs --argjson item "$(bw get template item)" \
      '. as $key | $item | .type=2 | .secureNote={type:0} | .name="sops-age-key" | .notes=$key | .login=null' \
  | bw encode | bw create item | jq -r '.name, .type'
```

```text
Public key: age1jux53v2f…
sops-age-key
2
```

The identity goes from `age-keygen` to the vault through pipes, so no file ever holds it. If `bw create item` fails, that key is lost, which costs nothing yet: run the command again for a new one. Once it works, `bw get notes sops-age-key | age-keygen -y` reads the note back and prints its public key, which should be the one above. The public key goes into the repository's `.sops.yaml`, which tells SOPS which recipients to encrypt new files to:

```yaml
creation_rules:
  - age: age1jux53v2f…   # the whole public key
```

Encrypting needs only that public key, so `sops encrypt -i secrets.yaml` works with no vault at all:

```text
db_password: ENC[AES256_GCM,data:jcQOon6Jfg==,iv:LXWK…,tag:q4/N…,type:str]
```

## Decrypt through `bw`

```bash
export SOPS_AGE_KEY_CMD='bw get notes sops-age-key --nointeraction'
sops decrypt secrets.yaml
```

```text
db_password: hunter2
```

`sops edit` and `sops exec-env` work the same way, since they load the key through the same code. `sops exec-env secrets.yaml 'printenv db_password'` prints `hunter2`: the secret goes into a child process's environment and never into a file.

`bw get notes` takes an item ID or a search term, and the search matches parts of names. Add a second note called `sops-age-key-old` and the command fails with status 1, listing both IDs:

```text
More than one result was found. Try getting a specific object by `id` instead. The following objects were found:
16344668-c695-40c7-bad8-55852430f76f
70efe78a-5a0d-4dc1-9113-7974755a2452
```

Put the ID in `SOPS_AGE_KEY_CMD` (`bw get item sops-age-key | jq -r .id`, while the name is still unique) and renaming or adding notes can't break it.

## Keep `--nointeraction`

With the vault locked, `bw` normally asks for the master password. SOPS runs the command with no terminal on its standard input, so the prompt reads nothing, and `bw` exits with status **0** and prints nothing on standard output:

```text
$ bw lock
$ bw get notes sops-age-key </dev/null; echo "rc=$?"
? Master password: [input is hidden]
rc=0
```

SOPS then gets an empty key list from a command that succeeded, and its error doesn't mention the command at all:

```text
failed to load age identities. Did not find keys in
locations 'SOPS_AGE_SSH_PRIVATE_KEY_FILE',
'SOPS_AGE_SSH_PRIVATE_KEY_CMD', '/root/.ssh/id_ed25519',
'/root/.ssh/id_rsa', 'SOPS_AGE_KEY', 'SOPS_AGE_KEY_FILE',
and 'SOPS_AGE_KEY_CMD'.
```

`--nointeraction` is the global option "Do not prompt for interactive user input" ([Bitwarden CLI docs, global options](https://bitwarden.com/help/cli/)). With it, a locked vault makes `bw` print `Vault is locked.` on standard error and exit with status 1, and SOPS names the culprit:

```text
failed to load age identities. Errors while loading age
identities: failed to execute command bw get notes
sops-age-key --nointeraction: exit status 1.
```

A stale `BW_SESSION`, for example after `bw lock` or another `bw unlock` (each unlock invalidates the previous session key), fails the same way.

## What it protects, and what it doesn't

- **On disk**: nothing readable. The identity is encrypted in the vault, including the local copy `bw` keeps in its `data.json`, and in clear only in the memory of `bw` and `sops` while they run.
- **While unlocked**: anything that can read `BW_SESSION` from your shell can read the whole vault, not only this note. `bw lock` ends that; keep the variable in the one shell that needs it.
- **Automation**: a CI job can do the same with `bw login --apikey` (from `BW_CLIENTID` and `BW_CLIENTSECRET`) and `bw unlock --passwordenv BW_PASSWORD`, which reads the master password from that variable. That puts the master password in CI's secret store, for a vault that holds more than this key.

## Sources

- SOPS: [age identities](https://getsops.io/docs/usage/identities/age/), [CHANGELOG](https://github.com/getsops/sops/blob/main/CHANGELOG.md) (3.10.0 and 3.12.0 entries), and [`age/keysource.go` in v3.13.3](https://github.com/getsops/sops/blob/v3.13.3/age/keysource.go).
- Bitwarden: [Password Manager CLI](https://bitwarden.com/help/cli/).
- [How to use Bitwarden CLI](https://computingforgeeks.com/how-to-use-bitwarden-cli/) on ComputingForGeeks, a tour of `bw` that has nothing on SOPS.

*Run on 16 November 2026 with Bitwarden CLI 2026.10.1 (npm `@bitwarden/cli`), SOPS 3.13.3 and age 1.1.1 on Linux, in a cloud container, against a throwaway Vaultwarden 1.37.5 on localhost with a self-signed certificate (`NODE_EXTRA_CA_CERTS` pointed `bw` at it). On 29 December 2026, with age 1.3.2 and SOPS 3.13.3: the check with an empty configuration directory, and the `age-keygen` and `jq` part of the key creation, on a sample item. Not run: that new pipeline into a real vault, reading the note back with `age-keygen -y`, bitwarden.com, and the CI commands.*
