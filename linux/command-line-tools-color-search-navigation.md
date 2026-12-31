# Command-line tools for a more readable terminal: pygmentize, bat, delta, ripgrep, fd, fzf and others

A set of small programs adds color, faster search and shorter navigation to an ordinary shell. Each one works alone, and all of those below are Ubuntu packages. This page says what each does, how to turn it on, and which defaults to watch for.

| Tool | What it does | Close to | Ubuntu package | Command on Ubuntu |
|---|---|---|---|---|
| [Pygments](https://pygments.org/docs/cmdline/) | colors source code | `cat` | `python3-pygments` | `pygmentize` |
| [bat](https://github.com/sharkdp/bat) | colors a file, with line numbers and Git changes | `cat`, `less` | `bat` | **`batcat`** |
| [delta](https://github.com/dandavison/delta) | colors diffs, down to the changed characters | `git diff` | `git-delta` | `delta` |
| [grc](https://github.com/garabik/grc) | colors the output of existing commands | | `grc` | `grc` |
| [jq](https://jqlang.org/) | formats, colors and queries JSON | | `jq` | `jq` |
| [ripgrep](https://github.com/BurntSushi/ripgrep) | searches in files | `grep -r` | `ripgrep` | `rg` |
| [fd](https://github.com/sharkdp/fd) | finds files by name | `find` | `fd-find` | **`fdfind`** |
| [fzf](https://github.com/junegunn/fzf) | filters any list as you type | | `fzf` | `fzf` |
| [eza](https://github.com/eza-community/eza) | lists files, with a tree view and Git status | `ls`, `tree` | `eza` | `eza` |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | jumps to a directory you already visited | `cd` | `zoxide` | `z` |

```sh
sudo apt install python3-pygments bat git-delta grc jq ripgrep fd-find fzf eza zoxide
```

For the same versions on several distributions, see [Homebrew, Nix and pkgx](../package-managers/homebrew-nix-pkgx-cross-distribution-cli-tools.md).

## Two commands have another name on Ubuntu

After `apt install bat fd-find`, neither `bat` nor `fd` exists: other packages already use those names. Both projects document the same fix, a link in your own `bin` directory:

```sh
mkdir -p ~/.local/bin
ln -s /usr/bin/batcat ~/.local/bin/bat
ln -s /usr/bin/fdfind ~/.local/bin/fd
```

`~/.local/bin` has to be in your `PATH`. The rest of this page uses `bat` and `fd`.

## Color

### pygmentize

Pygments is a Python library that colors source code, and `pygmentize` is its command. It picks a *lexer*, the part that knows one language's syntax, from the file name:

```sh
pygmentize compose.yaml
pygmentize -O style=monokai compose.yaml      # another color style
echo '{"a":1}' | pygmentize -l json           # no file name: name the lexer
pygmentize -g deploy                          # no extension: guess from the content
pygmentize -f html -O full -o compose.html compose.yaml   # a web page
```

Without `-g`, a file it doesn't recognize is an error: `Error: no lexer for filename 'deploy' found`. The HTML output is what sets it apart from the other tools here.

### bat

```sh
bat compose.yaml       # line numbers, and a "~" beside lines changed since the last commit
bat -p compose.yaml    # plain: colors only
bat -A compose.yaml    # show tabs, spaces and line endings
```

`bat -A` makes a Windows line ending visible: a line holding `a`, a tab, `b`, a space and CRLF is shown as `a├─┤b·␍␊`. A file longer than the screen opens in a *pager*, a program such as `less` that shows one page at a time.

### delta

delta reads a diff and colors it. Its README gives the Git settings:

```sh
git config --global core.pager delta
git config --global interactive.diffFilter 'delta --color-only'   # for git add -p
```

When an image goes from `nginx:1.29` to `nginx:1.31`, `git diff` marks the whole line, and delta also highlights `29` and `31`. Git starts its pager only when writing to a terminal, so `git diff > fix.patch` still writes a normal patch.

### grc

`grc` runs another command and colors what it prints, from rules in `/usr/share/grc`: `grc df /`, `grc ping host`, `grc ps aux`.

### jq

```sh
jq . host.json                # indented and colored
jq -r '.ports[]' host.json    # one value per line, without quotes
```

## Search

### ripgrep and fd skip files on purpose

In a Git repository, both leave out hidden files and whatever `.gitignore` lists. Here `TODO` is in three files: `src/app.py`, `.env` (hidden) and `src/out.log` (ignored by `*.log`).

| Command | Files found |
|---|---|
| `grep -rn TODO .` | all three |
| `rg TODO` | `src/app.py` |
| `rg --hidden TODO` | `src/app.py`, `.env` |
| `rg -uu TODO` | all three |

An empty result from `rg` therefore doesn't prove that the text is absent. For `fd`, the options are `-H` (hidden) and `-I` (ignored). `fd` can also run a command on each result:

```sh
fd -e py -x wc -l    # count the lines of each .py file
```

### fzf

fzf is a *fuzzy finder*: it keeps the lines that contain the letters you type, in that order but not necessarily side by side. `appy` finds `src/app.py`. It accepts any list:

```sh
bat "$(fd -t f | fzf)"    # choose a file, then show it
```

One line in `~/.bashrc` adds its keyboard shortcuts:

```sh
eval "$(fzf --bash)"
```

Ctrl-R then searches the command history, Ctrl-T inserts a file path in the command being typed, and Alt-C changes directory.

## Navigation

### eza

```sh
eza -la --git    # adds each file's Git status
eza --tree       # directories as a tree
```

eza replaces `exa`, whose [README](https://github.com/ogham/exa#readme) says it is unmaintained. Ubuntu keeps `exa` as a link to `eza`.

### zoxide

```sh
eval "$(zoxide init bash)"    # in ~/.bashrc
```

zoxide remembers the directories you visit. After one `cd ~/work/til`, `z til` goes back there from anywhere.

## Colors in a pipe or a file

Colors are *escape codes*, invisible characters mixed into the text. They are useful on a screen and harmful in a file. Most of these tools print them only to a terminal. pygmentize is the exception:

| Command | Terminal | Pipe or file | Terminal, with `NO_COLOR=1` |
|---|---|---|---|
| `pygmentize` | colors | **colors** | **colors** |
| `bat`, `rg`, `fd`, `eza`, `jq` | colors | plain | plain |

[`NO_COLOR`](https://no-color.org/) is an environment variable that asks programs not to print colors.

So `pygmentize compose.yaml > copy.yaml` writes a file that starts with `^[[38;5;28;01mservices`, no longer valid YAML. `bat compose.yaml > copy.yaml` writes an identical copy.

The reverse happens when you want colors in a pager: `rg TODO | less` has none. Ask for them, and give `less` the option that displays them:

```sh
rg --color=always TODO | less -R
jq -C . host.json | less -R
pygmentize compose.yaml | less -R
```

## eza prints nothing in a script

With no path, and an input that isn't a terminal, eza reads the names to list from that input. If the input is empty, as it can be in a script started without a terminal, it prints nothing and still reports success:

```console
$ eza < /dev/null
$ eza . < /dev/null
compose.yaml
host.json
src
```

Giving the path, even `.`, avoids it.

## Sources

- Pygments: [Command Line Interface](https://pygments.org/docs/cmdline/).
- bat: [README](https://github.com/sharkdp/bat#readme), for the `batcat` name and the plain output in a pipe.
- fd: [README](https://github.com/sharkdp/fd#readme), for the `fdfind` name.
- delta: [README](https://github.com/dandavison/delta#readme), for the Git settings.
- ripgrep: [User guide, automatic filtering](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md#automatic-filtering).
- fzf: [README](https://github.com/junegunn/fzf#readme), for the shell integration and the shortcuts.
- [eza](https://github.com/eza-community/eza#readme), [zoxide](https://github.com/ajeetdsouza/zoxide#readme) and [grc](https://github.com/garabik/grc#readme): their READMEs.
- [NO_COLOR](https://no-color.org/).

*Run on 31 December 2026 with Pygments 2.19.2, bat 0.25.0, delta 0.18.2, grc 1.13.1, jq 1.8.1, ripgrep 15.1.0, fd 10.3.0, fzf 0.67.0, eza 0.23.4 and zoxide 0.9.8, from Ubuntu's packages, on Ubuntu 26.04.1 LTS, in a container in a cloud session. Not run: fzf's interactive screen and shortcuts (only its filter mode, and that the shortcuts are registered), `git add -p` with delta, and `grc` with commands other than `df`.*
