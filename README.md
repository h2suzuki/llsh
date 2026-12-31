# llsh

llsh is a shell for coding agents. It runs bash in a cage that confines the agent's commands, and it reports what the cage denies.

Claude Code, Codex and other agents run their commands in a built-in sandbox, which protects your machine from their mistakes. The sandbox also gets in their way: a command fails for a reason that the agent cannot see, the agent tries other forms of the command, and in the end it asks you. llsh replaces this sandbox. Its goal is that every command either behaves as it does in bash, or is denied with a message that says so.

> **Status:** llsh is not implemented yet, and its design is not finished. This repository contains the [requirements](docs/requirements.md), the [design](docs/design.md) and the [specification](docs/spec.md). The design lists [the requirements that it does not meet](docs/design.md#10-requirements-coverage). The commands and output below show how llsh will be used.

## What llsh changes

| With an agent's sandbox | With llsh |
|---|---|
| The text of a command determines whether it runs in the sandbox: `git worktree prune` works, but `git -C repo worktree prune` fails | Every command runs in the cage, however it is written. Only programs that a rule names get more access |
| Root-owned files appear to belong to `nobody`, `/tmp` is not writable, and a server on `localhost` is unreachable. The agent takes this for the real state of your machine | Files, processes and the network are those of the host. The cage only denies some operations |
| `gh` needs your GitHub token, so it has to run without any sandbox, like every other program that needs more access | `gh` runs outside the cage and can read the token. Other commands cannot |
| After `Permission denied`, the agent guesses at the cause: the sandbox, a wrong path, or a broken installation | One line names what was denied and what to do |
| Settings, hooks and instructions for the sandbox go out of date with the next version of the agent | llsh works without configuration, and the agent needs no instructions. All of your rules are in one file, for every agent |

In this example, the user has added the rule `deny write ~/.npm/`. Without the last line, the agent would believe npm and try to repair a directory that is not broken:

```console
$ npm install
npm error Your cache folder contains root-owned files, due to a bug in
npm error previous versions of npm which has since been addressed.
npm error To permanently fix this problem, please run:
npm error   sudo chown -R 1000:1000 "/home/ann/.npm"
llsh: denied: write ~/.npm/_logs, ~/.npm/_cacache (node). See ~/.config/llsh.conf:3.
```

## How it works

Your agent starts `llsh` instead of `bash`. llsh starts a *broker*, and the broker starts bash in the cage. The broker itself runs outside the cage. When a command starts `gh`, the broker checks the program and its arguments against your rules and, if a rule matches, starts `gh` outside the cage.

```
  your agent
      |
      |  llsh -c "gh pr list | head -3"
      v
  +-- cage -------------------------+        +-- broker -------------------+
  |                                 |        |                             |
  |  bash                           |        |  Do the rules allow         |
  |   |                             |        |  "gh" with "pr list"?       |
  |   +-- gh pr list ---------------|------->|                             |
  |   |                             |        |  Yes: start it outside.     |
  |   |                             |        +-------------|---------------+
  |   |                             |                      v
  |   |                             |        +-- cage of gh ---------------+
  |   |          +------------------|<-------|  gh                         |
  |   |          v                  | output |  can read your GitHub token |
  |   +-- head -3                   |        +-----------------------------+
  |                                 |
  |  cannot read your credentials   |
  |  can write to the repository    |
  +---------------------------------+
```

The cage uses [Landlock](https://docs.kernel.org/userspace-api/landlock.html), a feature of the Linux kernel. llsh needs no container and no daemon, and no part of it runs as root. The [design](docs/design.md) explains each step.

## What commands can do

Without any configuration, commands can:

- edit, build, test and commit in the repository or directory where the agent works
- install packages for a project, and start a server that you can open in your browser
- push through `ssh` and open pull requests through `gh`, although no other command can read your SSH keys or your GitHub token

Commands cannot read private keys, other credentials or browser profiles. They cannot write outside the repository, `/tmp` and the download caches of package managers, and they cannot use `sudo`. If something needs `sudo`, the agent asks you to run it. Rootless Docker, your tmux and your other services need a rule. In WSL, the same applies to files on drive `C:` [outside the repository where the agent works](docs/usage.md#29-access-windows-files-and-programs-from-wsl).

Your rules go into [`~/.config/llsh.conf`](llsh.conf). For example, `allow write ~/src/` lets the agent work in every repository below that directory. The [default rules](defaults.conf) use the same syntax.

## Install

llsh supports Ubuntu 24.04 and 26.04 on x86-64, including WSL 2. It needs Linux 6.2 or later and a C compiler (`sudo apt install build-essential`). The design lists [what has not been checked yet](docs/design.md#10-requirements-coverage).

```sh
git clone https://github.com/h2suzuki/llsh
cd llsh
make
make install
```

This installs llsh into `~/.local` and creates a file for your own rules, `~/.config/llsh.conf`. Root privileges are not needed. If your shell does not find `llsh`, log in again: Ubuntu adds `~/.local/bin` to `PATH` at login.

To install llsh for all users of a machine, run `sudo make install PREFIX=/usr/local`. llsh is then in `/usr/local/bin` and `/usr/local/lib/llsh`, and the rule file is `/etc/llsh.conf`. Use these paths in your agent's settings.

## Try it without an agent

Run `llsh` in your terminal. It starts bash with the restrictions that apply to your agent's commands:

```console
$ cd ~/src/app
$ llsh
llsh: commands can write to ~/src/app and /tmp. Run "llsh --rules" for details.
$ echo x > ~/llsh-test
bash: /home/ann/llsh-test: Permission denied
llsh: denied: write ~/llsh-test (bash). Commands can write to ~/src/app and /tmp. If this is needed, exit this shell and do it in bash.
$ gh pr list | head -3        # works as always
$ exit
```

The directory in which you start llsh determines where commands can write. `cd` does not change this. To work in another repository, start llsh there, or add the repository with `llsh --add-dir ~/src/lib`.

## Connect your agent

For Claude Code, add the following to `~/.claude/settings.json`, with your own home directory:

```json
{
  "env": {
    "CLAUDE_CODE_SHELL": "/home/ann/.local/lib/llsh/bin/bash",
    "BASH_ENV": "$(~/.local/bin/llsh --bash-env || kill -9 $$)",
    "SHLVL": "1"
  },
  "sandbox": { "enabled": false }
}
```

If llsh is missing, the `BASH_ENV` and `SHLVL` settings stop every command. Without them, Claude Code would run its commands without llsh and without a warning. The sandbox must be disabled, because no command runs when it is enabled together with llsh.

Remove the hooks and instructions that you created only because of the old sandbox. Then ask the agent to run `echo x > ~/llsh-test`. It must report a line that begins with `llsh: denied`.

[docs/usage.md](docs/usage.md) has the settings for Codex, Antigravity (`agy`) and other agents, and the setup for common tasks such as pull requests, Docker, or one agent that runs another.

## What llsh does not protect against

llsh protects against the mistakes of an agent. It makes attacks harder, but it does not claim to stop an attack that targets llsh. In particular:

- **Network.** Commands can connect to any host and send whatever they can read, including your source code. Claude Code's sandbox is stricter: by default, it asks you before a command connects to a host that you have not allowed. You can [use both together](docs/usage.md#27-use-claude-codes-sandbox-as-well).
- **Credentials that llsh does not recognize.** Without your own rules, llsh protects the credential files that the default rules name, and hidden files in your home directory that other users cannot read. If your umask is 027 or 077, it protects only the former. Commands can read credentials anywhere else: in a file that is not hidden, in a file that every user can read, or in an environment variable of your agent. Files in the repository, such as `.env`, are always readable.
- **The agent's own tools.** llsh confines what the agent starts through its shell. The tools with which the agent reads and edits files are not commands, and only [the agent's settings](docs/usage.md#restrict-the-agents-own-tools) restrict them.
- **Files that take effect later.** A command can change a Makefile that you run later, or settings in the repository that the agent reads. Both then act outside the cage.
- **Access that a rule grants.** A command that can use Docker can reach all of your files. A command that deliberately tries to get your GitHub token or an SSH key can do so through `gh` or `ssh`. The cage prevents only accidental access.

The design has the [full list, with reasons](docs/design.md#8-known-limitations).

## Documents

- [docs/usage.md](docs/usage.md): how to connect your agent and set up common tasks
- [docs/requirements.md](docs/requirements.md): the problem, and what llsh has to achieve
- [docs/design.md](docs/design.md): how llsh works, and why
- [docs/spec.md](docs/spec.md): exact behavior, including options, rules and messages

If you find a way out of the cage that the design does not list, please report it privately: open the *Security* tab and select *Report a vulnerability*. For everything else, open an issue.

[MIT license](LICENSE)
