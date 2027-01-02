# A first custom ansible-lint rule in one evening, and why to watch it fail

Thirteenth entry in the Ansible development environment series. *ansible-lint* checks playbooks and roles against a set of rules; [part 10](ansible-lint-fix-in-the-editor-and-in-ci.md) runs it in the editor and in CI. This entry adds two rules of our own. Each is a short Python class, and the part that takes care is making sure it really runs.

## Two tasks the built-in rules accept

```yaml
---
- name: Toy playbook
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Call an internal API
      ansible.builtin.uri:
        url: https://example.com
        validate_certs: false

    - name: Check uptime on a server
      ansible.builtin.command: ssh -o StrictHostKeyChecking=no server1 uptime
      changed_when: false
```

Both tasks skip an identity check:
- **`validate_certs: false`** accepts any TLS certificate, so the `uri` module no longer knows which server answered. The certificate is what proves the server's name to an HTTPS client.
- **`StrictHostKeyChecking=no`** makes `ssh` connect even when the server's key has changed. [SSH config patterns for IaC](../ssh/ssh-config-patterns-for-iac.md) explains host keys and the safer `accept-new`.

ansible-lint 26.11.1 reports nothing here, even with `--profile production`, its strictest set of built-in rules.

The linter only reads the playbook. It runs no task and opens no connection, so `server1` doesn't have to exist.

## The first rule

In a `rules/` directory next to the playbook, `rules/no_insecure_tls.py`:

```python
from ansiblelint.rules import AnsibleLintRule


class NoInsecureTlsRule(AnsibleLintRule):
    id = "no-insecure-tls"
    description = "Do not disable TLS certificate checks."
    severity = "HIGH"
    tags = ["security"]
    version_changed = "1.0.0"

    def matchtask(self, task, file=None):
        return task["action"].get("validate_certs") is False
```

- **`AnsibleLintRule`** is the class every rule inherits from. ansible-lint imports each Python file of the directory and keeps the classes built on it.
- **`id`** is the name shown in the output, and the one to use to skip the rule.
- **`description`** says what the rule checks for.
- **`tags`** group rules, so that a run can include or exclude them together.
- **`severity` and `version_changed`** are information about the rule. The documentation page on custom rules doesn't list them; the built-in rules set them.
- **`matchtask`** is called once for each task and handler. It returns `True` when the task **breaks** the rule, and `False` when it's fine.

`task["action"]` is a dictionary with the module's name and its arguments. For the first task, it holds:

```text
{'__ansible_module__': 'uri', '__ansible_module_original__': 'ansible.builtin.uri', 'url': 'https://example.com', 'validate_certs': False}
```

`.get("validate_certs")` returns nothing when the argument isn't there, so the rule stays silent on tasks that don't use it.

## A second rule, by text search

`ssh` is run through the `command` module, so its options aren't separate arguments: the whole command is one string. `rules/no_insecure_ssh.py` turns the dictionary into text and searches it:

```python
from ansiblelint.rules import AnsibleLintRule


class NoInsecureSshRule(AnsibleLintRule):
    id = "no-insecure-ssh"
    description = "Do not disable SSH host key checks."
    severity = "HIGH"
    tags = ["security"]
    version_changed = "1.0.0"

    def matchtask(self, task, file=None):
        return "StrictHostKeyChecking=no" in str(task["action"])
```

## Running them

```sh
ansible-lint --offline -r rules -R playbook.yml
```

- **`-r rules`** uses the rules in that directory. On its own, it replaces the built-in rules.
- **`-R`** keeps the built-in rules as well.
- **`--offline`** stops ansible-lint from installing what a `requirements.yml` lists and from refreshing its schemas, the files it validates YAML against.

```text
no-insecure-tls: 
playbook.yml:6 Task/Handler: Call an internal API

no-insecure-ssh: 
playbook.yml:11 Task/Handler: Check uptime on a server
```

The exit code is 2, which is what makes a CI job fail. These lines are from standard output; ansible-core's deprecation warnings go to standard error, and `2>/dev/null` hides them.

Nothing follows the rule's name because ansible-lint prints the class's *docstring* there, the text in triple quotes just below the `class` line, and these classes have none. `description` isn't used for it. With a docstring:

```python
class NoInsecureTlsRule(AnsibleLintRule):
    """TLS certificate checks are disabled."""
```

the line becomes `no-insecure-tls: TLS certificate checks are disabled.`

## The right count, the wrong failures

The first run of this playbook didn't give that output. It gave this:

```text
no-insecure-tls: 
playbook.yml:6 Task/Handler: Call an internal API

yaml[new-line-at-end-of-file]: No new line character at the end of file
playbook.yml:13
```

Two failures were expected, and there are two. The exit code is 2, as expected. But the SSH rule is missing, and something else took its place:
- **`rules/no_insecure_ssh.py` was empty.** The file had been created, but its content was never saved. An empty file is valid Python, so ansible-lint imported it, found no rule in it, and said nothing.
- **The playbook had no newline at its end**, which a built-in rule reports. That brought the count back to two.

An empty rule file gives the same output as a rule that finds nothing. Two habits tell them apart:
- **Compare rule names, not counts.** Each rule has to report a playbook written to break it. A rule that has never failed hasn't been tested.
- **List the loaded rules** with `-L`. With the empty file, `no-insecure-ssh` isn't in the list:

```sh
ansible-lint --offline -r rules -L
```

## Fixing the playbook

The other half of the test is a playbook that has to pass. With `validate_certs: true` and `StrictHostKeyChecking=yes`, the same command reports nothing and exits with 0.

## What the SSH rule misses

The rule looks for one exact piece of text, but `ssh` accepts the option in other forms. This one has a space in place of the `=`, and the linter passes it:

```yaml
      ansible.builtin.command: ssh -o "StrictHostKeyChecking no" server1 uptime
```

`ssh -G`, which prints the settings `ssh` would use without connecting, shows that the check is off in both forms:

```text
$ ssh -G -o "StrictHostKeyChecking no" server1 | grep -i stricthostkey
stricthostkeychecking false
```

So the rule catches the usual spelling, not every way to disable the check. A pass means that this text wasn't found, not that the playbook is safe.

## The example repository

The series' companion repository has both rules, the unsafe and corrected playbooks, and ansible-lint 26.11.1 locked with hashes, in [abdelhousni/ansible-development-environment-series](https://github.com/abdelhousni/ansible-development-environment-series/tree/main/13-ansible-lint-first-custom-rule). Its CI runs a script on every push that repeats this entry's cases, the empty file and the space included, and compares rule names and line numbers with the expected ones.

## Sources

- ansible-lint documentation: [Custom linting rules](https://docs.ansible.com/projects/lint/custom-rules/) for the class, its attributes and `matchtask`, and [Using](https://docs.ansible.com/projects/lint/usage/) for `-r` and `-R`.
- ansible-lint 26.11.1 as installed from PyPI: `rules/__init__.py` (`load_plugins`, which imports each file and keeps the rule classes) and `_internal/rules.py` (`shortdesc`, which returns the docstring).
- OpenSSH, [ssh_config(5)](https://man.openbsd.org/ssh_config) for how an option and its value may be separated, and for `StrictHostKeyChecking`.
- Zach LeBlanc, [post on writing custom rules](https://autodotes.com/posts/NZtynI0C7Pk0sdoRGnJa) (2023), which gave the idea. Its rules check the order of a task's keys.

*Run on 2 January 2027 with ansible-lint 26.11.1 and ansible-core 2.22.1. The two failing runs: with Python 3.15, on the owner's machine. Everything, the corrected playbook included: with Python 3.13.18 and OpenSSH 9.6p1 on Ubuntu 24.04, in a cloud container.*
