# llsh

**A shell for coding agents that confines their commands without tripping them up.**

Claude Code, Codex and other agents run commands on your machine. Their built-in sandbox protects you from mistakes. But then the agent struggles with the sandbox: commands fail for reasons that it cannot see, it tries again and again, and in the end it asks you. llsh takes the place of this sandbox. It is a bash in a cage: a command shall either work as in bash, or say that your rules do not allow it.

> **Status:** llsh is not implemented yet, and its design is not finished. This repository contains the [requirements](docs/requirements.md), the [design](docs/design.md) and the [specification](docs/spec.md). The design [says which requirements it does not meet](docs/design.md#10-how-the-requirements-are-met). The commands below show how llsh will be used.

## The problem, and what llsh does about it

| Today | With llsh |
|---|---|
| `git worktree prune` works, but `git -C repo worktree prune` fails. Whether a command runs in the sandbox depends on how it is written | **The program decides, not the spelling.** Every command runs in the cage, however it is written. Only programs that you name get more |
| Files of root belong to `nobody`, `/tmp` cannot be written, the server on `localhost` cannot be reached. The agent takes this for the state of your machine | **The host, minus some rights.** Files, processes and the network are the real ones. Only certain rights are missing |
| `gh` needs your login, so it has to run without the sandbox. The list of such programs grows and grows | **What a program needs, and no more.** `gh` runs outside the cage of the commands and can use your login. Other commands cannot read the file with this login |
| `Permission denied`. Is it the sandbox, a wrong path, a broken installation? The agent guesses | **A refusal says so.** One line names what was refused, and what to do |
| Settings, hooks and instructions for the agent, which go out of date with its next version | **No settings to begin with, and one file for the rest.** It contains your rules, for every agent. The agent needs no instructions |

This is what a refusal looks like, here with the rule `deny write ~/.npm/`. Without the last line, an agent believes npm, and starts to repair a directory that is not broken:

```console
$ npm install
npm error Your cache folder contains root-owned files, due to a bug in
npm error previous versions of npm which has since been addressed.
npm error To permanently fix this problem, please run:
npm error   sudo chown -R 1000:1000 "/home/ann/.npm"
llsh: refused: write ~/.npm/_logs, ~/.npm/_cacache (node). ~/.config/llsh.conf:3 denies it.
```

## How it works

Your agent starts `llsh` instead of `bash`. llsh starts a *broker*, and the broker starts bash in the cage. The broker itself is not in the cage. When a command starts `gh`, the broker compares it with your rules, and starts it outside.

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
  |   |          v                  | output |  can read your GitHub login |
  |   +-- head -3                   |        +-----------------------------+
  |                                 |
  |  cannot read your logins        |
  |  can write in the repository    |
  +---------------------------------+
```

The cage is made with [Landlock](https://docs.kernel.org/userspace-api/landlock.html), a part of the Linux kernel. There is no container, no daemon, and nothing runs as root. The [design](docs/design.md) explains it step by step.

## What a command can and cannot do

| | |
|---|---|
| edit, build, test and commit in the repository or directory in which the agent works | yes |
| push, and open pull requests | yes, through `ssh` or `gh`. Other commands cannot read your keys |
| install packages for a project | yes |
| start a server that you can open in your browser | yes |
| use rootless Docker, tmux or other services of yours | only if you allow it |
| read private keys, logins and browser profiles | no |
| read files on the drive `C:` of Windows, in WSL | only in the repository in which the agent works, and [where you allow it](docs/usage.md#29-use-files-and-programs-of-windows-in-wsl) |
| write anywhere else | no |
| `sudo` | no. The agent asks you to run the command |

This is so without any setting. What you want differently, you write into one file, [`~/.config/llsh.conf`](llsh.conf). For example, `allow write ~/src/` lets the agent work in all repositories below this directory. The [default rules](defaults.conf) have the same form.

## Install

llsh is for Ubuntu 24.04 and 26.04 on x86-64, also in WSL 2. It needs Linux 6.2 or later, and a C compiler (`sudo apt install build-essential`). What has not been checked yet is in the [design](docs/design.md#10-how-the-requirements-are-met).

```sh
git clone https://github.com/h2suzuki/llsh
cd llsh
make
make install
```

This puts llsh into `~/.local`, and a file for your own rules into `~/.config/llsh.conf`. It does not need root. If your shell does not find `llsh`, log in again: Ubuntu adds `~/.local/bin` to `PATH` at the login.

To install it for all users of a machine, use `sudo make install PREFIX=/usr/local`. llsh is then in `/usr/local/bin` and `/usr/local/lib/llsh`, and the rules are in `/etc/llsh.conf`. Write these paths into the settings of your agent.

## Try it, without an agent

Start `llsh` in your terminal. You are now in a bash with the same rules as your agent:

```console
$ cd ~/src/app
$ llsh
llsh: commands can write in ~/src/app and /tmp. "llsh --rules" shows everything.
$ echo x > ~/llsh-test
bash: /home/ann/llsh-test: Permission denied
llsh: refused: write ~/llsh-test (bash). Commands can write in ~/src/app and /tmp. If this is needed, leave this shell and do it in bash.
$ gh pr list | head -3        # works as always
$ exit
```

What counts is the place where you start llsh. `cd` to another repository does not open it: start llsh there, or with `llsh --add-dir ~/src/lib`.

## Connect your agent

For Claude Code, write this into `~/.claude/settings.json`, with your own home directory:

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

If llsh is missing, the second and third line stop every command. Without them, Claude Code would run its commands without llsh and without a warning. The sandbox has to be off, because no command runs if it is on together with llsh.

Remove hooks and instructions that you have made only because of the old sandbox. Then ask the agent to run `echo x > ~/llsh-test`. It has to report such a refusal.

[docs/usage.md](docs/usage.md) has the settings for Codex, Antigravity (`agy`) and other agents. It also shows what to set up for typical work: pull requests, Docker, or an agent that calls another one.

## What llsh does not protect against

llsh is made for agents that make mistakes. It makes an attack harder, but does not promise to stop one that is written for llsh. In particular:

- **The network is open.** What a command can read, it can send. This includes the code that the agent works on. The sandbox of Claude Code is stricter here: by default, it asks you before a command connects to a host that you have not allowed. If you want this limit, you can [use both together](docs/usage.md#27-keep-the-sandbox-of-claude-code-as-well).
- **A login that is open to everybody.** Commands cannot read the usual logins, and no hidden file of your home directory that its permissions close to other users. They can read a login anywhere else until you add a line: in a file that is not hidden, in one that every user can read, or in a variable that your agent has. If your umask is 027 or 077, all files are closed to others. This then says nothing, and only the usual logins stay closed. One in the repository, such as `.env`, can always be read.
- **The tools of the agent itself.** llsh confines what the agent starts through its shell, not the tools with which it reads and edits files. They need [rules of their own](docs/usage.md#the-tools-of-the-agent-itself).
- **What a command writes, others may run.** You run a Makefile, and the agent itself reads the settings in the repository.
- **What you allow, you allow.** A command that can use Docker can reach all of your files. And a command can get your GitHub login from `gh`, or a key from `ssh`, on purpose; it only does not come across them by accident.

The [design](docs/design.md#8-what-llsh-does-not-stop) has the full list with the reasons.

## Documents

| Document | Read it if you want to know |
|---|---|
| [docs/usage.md](docs/usage.md) | how to connect your agent, and what to set up for your work |
| [docs/requirements.md](docs/requirements.md) | why llsh exists, and what it has to achieve |
| [docs/design.md](docs/design.md) | how it is built, and why in this way |
| [docs/spec.md](docs/spec.md) | what exactly it does: options, rules, messages |

If you find a way out of the cage that the design does not list, please report it privately: *Security*, then *Report a vulnerability*. Everything else can be an issue.

[MIT license](LICENSE)
