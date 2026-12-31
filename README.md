# llsh

llsh is a shell for coding agents. It runs bash in a *cage*, a set of restrictions that the Linux kernel enforces. When the cage denies an operation, llsh prints a message that says so.

Coding agents such as Claude Code and Codex run commands in a built-in sandbox, which protects your machine from their mistakes. The sandbox also gets in the agent's way: a command fails for a reason that the agent cannot see, the agent tries variants of the command, and in the end it asks you for help. llsh is meant to replace this sandbox. Its goal is that every command either behaves as it does in bash or is denied with a message that names the reason.

> **Status:** llsh is not implemented yet, and its design is not finished. You cannot install it. This repository contains the [documents](#documents) from which llsh will be built. The design says [which requirements it meets](docs/design.md#11-which-requirements-are-met). The rest of this page describes how llsh will work.

## What llsh changes

| With an agent's sandbox | With llsh |
|---|---|
| The wording of a command line decides whether it runs in the sandbox. `git worktree prune` runs outside and works, but `git -C repo worktree prune` runs inside and fails | llsh decides separately for each program that is started, by its name and arguments, and ignores the text of the command line. Git needs no additional access, so it runs in the cage in both examples, and both work |
| Root-owned files appear to belong to `nobody`, `/tmp` is not writable, and a server on `localhost` cannot be reached. The agent believes that your machine is really like this | Commands see the files, processes and network of your machine as they are. The cage only denies operations |
| `gh` needs your GitHub token. It therefore has to run without any sandbox | `gh` runs in a separate cage, in which it can read the token. The shell and the other programs cannot read it |
| After `Permission denied`, the agent guesses whether the sandbox, a wrong path or a broken installation is the cause | llsh prints one line that says what was denied and why |
| Settings, hooks and instructions for the sandbox go out of date with the next version of the agent | Ordinary work needs no rules from you, and the agent needs no instructions about llsh. The rules that you do write are in one file, which applies to every agent that uses llsh. Only the settings that connect an agent to llsh are specific to that agent |

In the following example, the rule `deny write ~/.npm` in your `llsh.conf` keeps commands from writing to `~/.npm`. llsh prints the last line. Without it, the agent would believe npm's explanation and try to repair a directory that is not broken:

```console
$ npm install
npm error Your cache folder contains root-owned files, due to a bug in
npm error previous versions of npm which has since been addressed.
npm error To permanently fix this problem, please run:
npm error   sudo chown -R 1000:1000 "/home/ann/.npm"
llsh: denied: write ~/.npm/_logs, ~/.npm/_cacache (node). See ~/.config/llsh.conf:6.
```

## How it works

Your agent starts `llsh` instead of `bash`, and llsh runs bash in the cage. The programs that bash starts are in the cage too. A program in the cage is called a *command*. What commands can do is defined by *rules*: the [default rules](man/llsh.conf.5.pod#default-rules), which are part of llsh, and the rules that you add in `~/.config/llsh.conf`, such as `allow write ~/src/`.

Some programs need access that commands do not have. `gh`, for example, has to read your GitHub token. A rule can let such a program run *outside the cage*, for all arguments or only for some. The *broker*, a process of llsh that runs outside the cage, then starts the program in a cage of its own, in which the program can do what a command can do and what the rule adds. If no rule matches, the program runs in the cage like any other command. [llsh(1)](man/llsh.1.pod#terms) defines *cage*, *command* and *outside the cage* exactly.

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

The cage uses [Landlock](https://docs.kernel.org/userspace-api/landlock.html), a feature of the Linux kernel. llsh needs no container and no system service, and no part of it runs as root.

## What commands can do

With no rules of your own, commands can:

- edit, build, test and commit in the Git repository in which the agent starts llsh, or, outside a repository, in the directory in which it starts llsh
- install a project's dependencies with pip, uv, npm, cargo or Go
- start a server that you can reach from your browser
- push over SSH and open pull requests with `gh`. `ssh` and `gh` run outside the cage, where they can read your SSH keys and your GitHub token

Commands cannot:

- read files that are likely to contain your credentials, such as `~/.ssh`, `~/.aws` and private files in `~/.config`
- write anywhere else, except in temporary directories such as `/tmp` and in the download caches of these package managers. Your home directory is not writable even if the agent starts in it, so start the agent in a directory below it
- use `sudo`
- connect to the Unix sockets of services that you started, such as rootless Docker, your tmux server or `systemd --user`
- read files on the Windows drive `C:` in WSL, outside the repository in which llsh starts

[llsh.conf(5)](man/llsh.conf.5.pod#defaults) gives the exact conditions and the rules that change them. No rule allows `sudo` or makes your home directory itself writable. For example, `allow write ~/src/` in `~/.config/llsh.conf` lets commands write to everything below `~/src`, so that the agent can work in all your repositories in that directory.

## Install

llsh is designed for Ubuntu 24.04 and 26.04 on x86-64, including WSL 2. It needs Linux 6.2 or later. To build it, you need Git, make, a C compiler, and Perl for the manual pages. On Ubuntu, `sudo apt install git build-essential` installs all four.

```sh
git clone https://github.com/h2suzuki/llsh
cd llsh
make
make install
```

`make install` installs llsh into `~/.local`, for you alone, and needs no root privileges. It also creates `~/.config/llsh.conf`, which contains no rules yet, unless the file already exists, and installs the manual pages [llsh(1)](man/llsh.1.pod) and [llsh.conf(5)](man/llsh.conf.5.pod). If your shell does not find `llsh`, log in again: Ubuntu adds `~/.local/bin` to `PATH` at login.

To install llsh for all users of a machine, run `sudo make install PREFIX=/usr/local`. llsh then reads `/etc/llsh.conf`, which applies to all users, and not `~/.config/llsh.conf`.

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

Three changes to the settings of your agent connect it to llsh: make llsh its shell, turn off its own sandbox for commands, and remove the hooks and instructions that you added only because of that sandbox. [Usage](docs/usage.md#1-connect-your-agent) has the settings for Claude Code, Codex, Antigravity (`agy`) and other agents, and says how to check that the agent uses llsh. It also describes the setup for [common tasks](docs/usage.md#2-set-up-common-tasks), such as pull requests, Docker, or letting one agent run another.

## What llsh does not protect against

llsh protects against an agent's mistakes. It makes an attack harder, but it is not designed to stop a command that was written to get around llsh. In particular:

- **Network.** Commands can connect to any host and send whatever they can read, including your source code. Claude Code's sandbox can restrict the hosts, and you can [use it together with llsh](docs/usage.md#27-use-claude-codes-sandbox-as-well).
- **Credentials in other places.** Commands can read a credential that is in the repository, in a file that other users can read, in a directory such as `~/Documents`, or in the environment of your agent.
- **The agent's own tools.** The agent's built-in tools for reading and editing files are not commands. Only [the agent's settings](docs/usage.md#restrict-the-agents-own-tools) restrict them.
- **Files that are used later.** A command can change a file in the repository that is later used outside the cage, such as a Makefile that you run in your own terminal.
- **Access that a rule grants.** The default rules let `ssh` and `gh` use your SSH keys and your GitHub token. A command that is written to steal them can do so through these two programs.

The design has the [full list, with reasons](docs/design.md#9-what-llsh-does-not-prevent).

## Documents

Each document answers one question:

| Document | Question |
|---|---|
| [docs/requirements.md](docs/requirements.md) | What must llsh achieve, and why? |
| [docs/design.md](docs/design.md) | How does llsh meet the requirements, and why is it built this way? |
| [llsh(1)](man/llsh.1.pod) | How do I start llsh, and what do its terms mean? |
| [llsh.conf(5)](man/llsh.conf.5.pod) | Which rules can I write, and what applies without them? |
| [docs/spec.md](docs/spec.md) | What exactly happens to a command and to a program outside the cage, and what does llsh print? |
| [docs/usage.md](docs/usage.md) | How do I set up my agent and my tasks? |

If you find a way out of the cage that the design does not list, please report it privately: open the *Security* tab of this repository on GitHub and select *Report a vulnerability*. For everything else, open an issue.

[MIT license](LICENSE)
