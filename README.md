# git-tidy

A `git` subcommand that cleans up a repository: prunes stale worktrees, deletes branches whose upstream is gone, fast-forwards the default branch, and runs `git gc`.

```
$ git tidy
==> git fetch --all --prune
==> git worktree prune
==> cleaning 3 stale branch(es)
  removed worktree .worktrees/old-feature
  deleted branch old-feature
  ...
==> git pull --ff-only
==> git gc
==> done
```

Run with `-i` for an interactive prompt before each destructive action, or pass a directory to tidy every repo found beneath it.

> This is a zsh port of [dbaggott/git-tidy](https://github.com/dbaggott/git-tidy). The upstream script requires bash 4+, which forces `brew install bash` on macOS (system bash is 3.2). zsh ships with macOS by default and has everything the script needs, so this fork drops that install step.

## Install

Pick one. Both install the same script.

### One-liner installer

```sh
curl -fsSL https://raw.githubusercontent.com/dpeckham/git-tidy/main/install.sh | bash
```

Installs to `~/.local/bin/git-tidy`. Override the install prefix with `PREFIX=/usr/local`. Upgrade with `git tidy --self-upgrade`.

### From source

```sh
git clone https://github.com/dpeckham/git-tidy.git
cd git-tidy
make install                        # installs to ~/.local/bin
# or: make install PREFIX=/usr/local
```

Upgrade with `git pull && make install`.

## Usage

```
git tidy [-i|--interactive] [DIR]
```

| Flag | Effect |
|------|--------|
| `-i`, `--interactive` | Prompt `y/N` before each destructive action |
| `-V`, `--version` | Print version |
| `--self-upgrade` | Re-run the installer to fetch the latest version |
| `-h`, `--help` | Show full help |

Run `git tidy --help` for details on what each cleanup step does and what it skips.

## Requirements

`zsh` (5.x or newer) and `git`. macOS 10.15 (Catalina) and later ship a compatible zsh by default; on Linux distros, install `zsh` via your package manager. The `install.sh` bootstrapper itself is bash-compatible (works with bash 3.2+), but the `git-tidy` script it installs runs under zsh.

## License

MIT — see [LICENSE](LICENSE).
