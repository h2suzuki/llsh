# llsh

llsh is a shell for coding agents. It runs bash in a *cage*, a set of restrictions that the Linux kernel enforces. When the cage denies an operation, llsh prints a message that says so.

Coding agents such as Claude Code and Codex run commands in a built-in sandbox, which protects your machine from their mistakes. The sandbox also gets in the agent's way: a command fails for a reason that the agent cannot see, the agent tries variants of the command, and in the end it asks you for help. llsh is meant to replace this sandbox. Its goal is that every command either behaves as it does in bash or is denied with a message that names the reason.

> **Status:** llsh is not implemented yet, and its design is not finished. You cannot install it. This repository contains the [requirements](docs/requirements.md), the [design](docs/design.md) and the [specification](docs/spec.md). The design lists [the requirements that it does not meet](docs/design.md#10-requirements-coverage). The rest of this page describes how llsh will work.

## What llsh changes

| With an agent's sandbox | With llsh |
|---|---|
| The wording of a command line decides whether it runs in the sandbox. `git worktree prune` runs outside and works, but `git -C repo worktree prune` runs inside and fails | llsh decides separately for each program that is started, by its name and arguments, and ignores the text of the command line. Git needs no additional access, so it runs in the cage in both examples, and both work |
| Root-owned files appear to belong to `nobody`, `/tmp` is not writable, and a server on `localhost` cannot be reached. The agent believes that your machine is really like this | Commands see the files, processes and network of your machine as they are. The cage only denies operations |
| `gh` needs your GitHub token. It therefore has to run without any sandbox | `gh` runs in a separate cage, in which it can read the token. The shell and the other programs cannot read it |
| After `Permission denied`, the agent guesses whether the sandbox, a wrong path or a broken installation is the cause | llsh prints one line that says what was denied and why |
| Settings, hooks and instructions for the sandbox go out of date with the next version of the agent | Ordinary work needs no rules from you, and the agent needs no instructions about llsh. The rules that you do write are in one file, which applies to every agent that uses llsh |

In the following example, you have forbidden commands to write to `~/.npm` with the rule `deny write ~/.npm/`. llsh prints the last line. Without it, the agent would believe npm's explanation and try to repair a directory that is not broken:

```console
$ npm install
npm error Your cache folder contains root-owned files, due to a bug in
npm error previous versions of npm which has since been addressed.
npm error To permanently fix this problem, please run:
npm error   sudo chown -R 1000:1000 "/home/ann/.npm"
llsh: denied: write ~/.npm/_logs, ~/.npm/_cacache (node). See ~/.config/llsh.conf:6.
```

## How it works

Your agent starts `llsh` instead of `bash`, and llsh runs bash in the cage. The programs that bash starts are in the cage too, except those that a rule lets run outside. This documentation calls a program in the cage a *command*.

What commands can do is defined by *rules*, such as `allow write ~/src/`. llsh is installed with [default rules](defaults.conf), and you can add rules of your own.

Some programs need access that commands do not have. `gh`, for example, has to read your GitHub token. A rule can let such a program run *outside the cage*, for all arguments or only for some. The *broker*, a process of llsh that runs outside the cage, checks the rules. If one of them matches, the broker starts the program in a separate cage. There, the program can do what a command can do and what the rule adds. A few programs, such as `lsof`, run without a cage because their rules say so. If no rule matches, the program runs in the cage like any other command.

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

The cage uses [Landlock](https://docs.kernel.org/userspace-api/landlock.html), a feature of the Linux kernel. llsh needs no container and no system service, and no part of it runs as root. The [design](docs/design.md) describes how it works in detail.

## What commands can do

With no rules of your own, commands can:

- edit, build, test and commit in the Git repository in which the agent starts llsh. Outside a repository, they can write to the directory in which the agent starts llsh, and to everything below it. Your home directory itself never becomes writable, so start the agent in a directory below it
- install a project's dependencies with pip, uv, npm, cargo or Go
- start a server that you can reach from your browser
- push over SSH and open pull requests with `gh`. `ssh` and `gh` then run outside the cage: `ssh` can read your SSH keys, and `gh` can read your GitHub token. Commands can read neither. `gh` must keep its token in a file, not in the keyring; [Usage](docs/usage.md#22-push-open-pull-requests-and-sign-commits) explains how to set this up

Commands cannot:

- **Read files that are likely to contain your credentials.** The default rules name the most common ones, such as `~/.ssh`, `~/.config/gh`, `~/.aws` and `~/.mozilla`. llsh recognizes others by their mode: it checks the files and directories directly in your home directory whose names begin with a dot, and everything up to three levels below those directories. If the mode gives other users no read permission, commands cannot read the file. For example, commands can read `~/.bashrc` if its mode is 644, but not `~/.vault-token` if its mode is 600. With a umask such as 027 or 077, llsh ignores the mode ([see below](#what-llsh-does-not-protect-against)). The specification gives the [exact conditions](docs/spec.md#34-default-behavior).
- **Write to other directories.** Besides the repository or directory in which llsh starts, commands can write only to `/tmp`, `/var/tmp`, `/dev/shm`, and the download caches of pip, uv, npm, cargo and Go, such as `~/.npm`.
- **Use `sudo`.** It fails, and llsh prints a message that tells the agent to ask you.
- **Connect to the Unix sockets of services that you started**, such as rootless Docker, your tmux server or `systemd --user`. A rule can allow this. Network connections, including those to `localhost`, are not restricted.
- **Read files on the Windows drive `C:`** in WSL. If llsh starts in a Git repository on this drive, commands can read and write this repository. [A rule can allow access](docs/usage.md#29-access-windows-files-and-programs-from-wsl) to other directories.

Your own rules go into `~/.config/llsh.conf`. For example, `allow write ~/src/` lets commands write to everything below `~/src`, so that the agent can work in all your repositories there.

## Install

llsh is designed for Ubuntu 24.04 and 26.04 on x86-64, including WSL 2. It needs Linux 6.2 or later. To build it, you need Git, make and a C compiler (`sudo apt install git build-essential`).

```sh
git clone https://github.com/h2suzuki/llsh
cd llsh
make
make install
```

`make install` installs llsh into `~/.local`, for you alone, and needs no root privileges. It also creates `~/.config/llsh.conf`, which contains no rules yet, unless the file already exists. If your shell does not find `llsh`, log in again: Ubuntu adds `~/.local/bin` to `PATH` at login.

To install llsh for all users of a machine, run `sudo make install PREFIX=/usr/local`. The rule file is then `/etc/llsh.conf`, which applies to all users; `~/.config/llsh.conf` is not read. In your agent's settings, write `/usr/local` wherever the examples below have `~/.local` or `/home/ann/.local`.

## Try it without an agent

Run `llsh` in your terminal to work under the same restrictions as your agent's commands:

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

The directory in which you start llsh decides where commands can write. `cd` in the shell does not change this. To work in another repository, start llsh there. To work in two at once, add the other one when you start llsh, as in `llsh --add-dir ~/src/lib`.

## Connect your agent

For Claude Code, add the following to `~/.claude/settings.json`. Replace `/home/ann` with your home directory:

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

`CLAUDE_CODE_SHELL` makes Claude Code use llsh as its shell. `/home/ann/.local/lib/llsh/bin/bash` is llsh itself. It is installed under the name `bash` as well, because Claude Code accepts only a shell whose name it knows.

`BASH_ENV` and `SHLVL` are a safeguard. If the path in `CLAUDE_CODE_SHELL` is wrong, Claude Code uses `/bin/bash` without a warning. With these two settings, this bash hands every command line over to llsh. If llsh is not installed, bash stops before it executes anything.

Claude Code's sandbox must be off. If it is on, every command fails, unless you [set up both to work together](docs/usage.md#27-use-claude-codes-sandbox-as-well).

Remove any hooks and instructions that you added only because of the sandbox. Then ask the agent to run `echo x > ~/llsh-test`. If llsh is set up correctly, the agent reports a line that begins with `llsh: denied`.

[docs/usage.md](docs/usage.md) has the settings for Codex, Antigravity (`agy`) and other agents. It also explains the setup for common tasks, such as pull requests, Docker, or letting one agent run another.

## What llsh does not protect against

llsh protects against an agent's mistakes. It makes an attack harder, but it is not designed to stop a command that was written to get around llsh. In particular:

- **Network.** Commands can connect to any host and send whatever they can read, including your source code. Claude Code's sandbox is stricter: by default, it asks you before a command connects to a host that you have not allowed. You can [use both together](docs/usage.md#27-use-claude-codes-sandbox-as-well).
- **Credentials in other places.** Commands can read a password in a file that other users can read, such as `~/.bashrc` with mode 644, and a key in `~/Documents` whatever its mode is. They can also read everything below `~/.cache`, every file in the repository, including `.env`, and the environment variables of your agent. With a umask such as 027 or 077, other users cannot read any new file, so the mode does not show which files contain credentials. llsh then ignores the mode: commands cannot read the paths that a `deny read` rule names, but they can read all your other files.
- **The agent's own tools.** llsh confines what the agent starts through its shell. The agent's built-in tools for reading and editing files are not commands. Only [the agent's settings](docs/usage.md#restrict-the-agents-own-tools) restrict them.
- **Files that are used later.** A command can change a file in the repository that is later used outside the cage, such as a Makefile that you run in your own terminal, or a settings file of the agent.
- **Access that a rule grants.** If you let commands use Docker, they can reach all your files through a container. The default rules let `ssh` and `gh` use your SSH keys and your GitHub token. A command that is written to steal them can do so through these two programs.

The design has the [full list, with reasons](docs/design.md#8-known-limitations).

## Documents

- [docs/usage.md](docs/usage.md): how to connect your agent and set up common tasks
- [docs/requirements.md](docs/requirements.md): the problem, and what llsh has to achieve
- [docs/design.md](docs/design.md): how llsh works, and why
- [docs/spec.md](docs/spec.md): the exact behavior, including options, rules and messages

If you find a way out of the cage that the design does not list, please report it privately: open the *Security* tab of this repository on GitHub and select *Report a vulnerability*. For everything else, open an issue.

[MIT license](LICENSE)
