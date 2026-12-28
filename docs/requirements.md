# Problem and requirements

This document says which problem llsh solves, why the problem exists, and what llsh has to achieve. It is the measure for everything else in this repository. How llsh is built, and what the design has added of its own, is in the [design](design.md).

Two words are kept apart in all documents. A *sandbox* is what an agent brings itself, such as the one that is built into Claude Code. The *cage* is what llsh puts commands into.

1. [The problem](#1-the-problem)
2. [The goal](#2-the-goal)
3. [Five principles](#3-five-principles)
4. [Requirements](#4-requirements)
5. [Not the task of llsh](#5-not-the-task-of-llsh)

## 1. The problem

Coding agents run their commands in a sandbox, so that a mistake cannot damage the machine or give away a login. The sandbox does protect. But the agent keeps failing at it, and each failure costs tokens and the time of the user.

### 1.1 What happens

These cases were seen with Claude Code and its built-in sandbox.

| The agent | and then |
|---|---|
| runs `git -C repo worktree prune`. It fails, although `git worktree prune` works | concludes that the sandbox forbids it, and hands the task to the user |
| gets `could not lock config file .git/config: File exists` | reports that another git process holds a lock. There is none; the sandbox covers the file |
| finds empty files in the repository that the sandbox has left there | examines them, in every session again |
| fails to create a worktree, reads the correct way in its instructions, and fails again in the same way | gives up after 31 calls of the model, and waits five and a half hours for the user. With one hint from the user it needs 16 seconds |
| is told by a hook that its command has failed *outside* the sandbox. It has failed inside | repeats the command, because the explanation is wrong |

The pattern is always the same: a command fails, the agent does not see why, and so it tries variants, invents a reason, or hands the work over.

### 1.2 Why it happens

There are five causes. They are called A to E in all documents of this repository.

**A. Where a command runs depends on how it is written.** The sandbox has a list of commands that run on the host, and compares it with the *text* of the command. With `git *` on the list, `git status` runs on the host, but `FOO=1 git status`, `git status | head` and `$(git status)` run in the sandbox. Of 24 ways to write one and the same `git config`, 13 worked in the versions of Claude Code up to 2.1.275, and 4 from 2.1.300 on. The agent cannot see where a command has run, so it finds no rule. About half of its commands contain a pipe.

**B. Inside, the machine looks different.** The sandbox is built from namespaces, so it is a small world of its own. Files of root belong to `nobody`, `/tmp` cannot be written, a server that the agent starts cannot be reached from the browser of the user, and empty files appear. The agent takes these traces for facts about the machine.

**C. A program that needs more can only leave the sandbox as a whole.** `gh` needs a login, `docker` a service, another tool the list of processes. The only remedy is to put the program on the list of commands that run on the host. In the examined configuration this list grew from 5 entries to 15 in half a year, and cause A applies to each of them.

**D. A refusal looks like an ordinary error.** `Permission denied` and `Read-only file system` do not say who has refused. The agent errs in both directions: it takes a wrong spelling for a prohibition, and a prohibition for a broken machine.

**E. The rules are spread over many places.** The agent decides how its list is compared, and at least nine releases changed it. The user adds hooks, instructions and notes against the failures: 2,482 lines in four files of hooks alone. They contradict each other (one refused `cd` and recommended `git -C`, which then failed because of A), and they become wrong with the next release. What a session has learned, the next one does not know. The built-in instructions about the sandbox have about 10,500 characters, and eleven passages tell the agent to leave something to the user.

### 1.3 What it costs

Of 360 recorded commands, 19 failed with a symptom of the sandbox or of a hook against it. The number is not the main cost. One long episode, such as the worktree above, costs more than many short ones, and it is the user who has to notice it.

### 1.4 What was examined

The analysis is from December 2026: the configuration of one user in [h2suzuki/terminal-configs](https://github.com/h2suzuki/terminal-configs) with its commits and hooks, the [measurements](https://github.com/h2suzuki/terminal-configs/issues/9) in the same repository, the [changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) and the [documentation](https://code.claude.com/docs/en/sandboxing) of Claude Code, test runs of nine versions from 2.1.200 to 2.1.357, and records of a few sessions on WSL 2. The records are too few to say how often each cause occurs. Other agents were not measured. Causes B and D follow from the way in which such sandboxes are built, and one case of D was also seen with Codex.

## 2. The goal

**An agent works on the machine of its user as if there were no sandbox, and its mistakes still cannot damage the machine or give away the logins of the user.**

For every command there are two cases, and no third:

- it does what it does in bash, or
- it is refused because of a rule of the user, and says so.

The failures of section 1 are the third case. They do not have to become rarer. They have to become impossible. Where the kernel leaves a rest, the [specification](spec.md#7-differences-from-bash) lists it.

This can be measured. The same tasks are given to the same agent with its own sandbox and with llsh. What counts is the number of failures, repetitions and requests to the user, and the tokens.

## 3. Five principles

More instructions do not help, because instructions are cause E. The way out is a place in which there is nothing to learn. Each principle removes one cause.

| Cause | Principle | Why the failure cannot occur |
|---|---|---|
| A. The spelling decides where a command runs | **One sandbox.** Every command runs in it, however it is written | there is no second place in which it could have run |
| B. Inside, the machine looks different | **The host, minus some rights.** The sandbox takes rights away and changes nothing else | what the agent sees is true |
| C. Programs that need more have to leave | **What a program needs, by name.** A rule gives one program what it needs, for example `gh` its login, and nobody else gets it | tools with a login work, and the list of commands on the host is gone |
| D. A refusal looks like an ordinary error | **A refusal says so.** One line names what was refused | the agent does not have to guess |
| E. The rules are spread | **One file.** The rules belong to the user, are short, and are the same for every agent | nothing has to be explained to the agent, and nothing goes out of date |

## 4. Requirements

### A. One sandbox

- **A1.** Every command of the agent runs in the same sandbox. No way of writing it changes this.
- **A2.** A rule for a program looks at the program and its arguments at the moment when it is executed, and never at the text of the command. Pipes, subshells, `$(...)`, variables, functions, scripts, and programs that start other programs make no difference.

### B. The host, minus some rights

- **B1.** Files, owners, processes and the network look as they do on the host.
- **B2.** A file that a command creates belongs to the user. It can be read and deleted from inside and from outside.
- **B3.** What one command starts, the next one can use, find and stop. The user can reach it, too. No traces of the sandbox appear in the user's directories.
- **B4.** No container and no virtual machine. They would cut the agent off from the host, and examining and changing the host is part of its work.
- **B5.** Commands can change what the user has named. What needs root, the agent asks the user to do. `sudo` does not work, and no rule can allow it.

### C. What a program needs, by name

- **C1.** A rule names a program, if necessary with its arguments, and what it gets in addition. No other command gets it.
- **C2.** `gh` works in this way. It can use its login, and no other command can read the login itself.
- **C3.** Environment variables come into the sandbox freely. A variable that a command sets reaches a program with more rights only if the rule for this program names it. Nothing goes back to a parent process.
- **C4.** Asking a service to do something is a way to get more, too. Commands cannot use services that work with the rights of the user, such as tmux, Docker or `systemd --user`, unless a rule names the service. Services that every user of the machine can use, and servers that commands have started themselves, are open.
- **C5.** Ordinary tools need no rule. This includes git, ssh and compilers. A new version of a tool does not need a new rule.

### D. A refusal says so

- **D1.** If a program fails after the sandbox has refused it something, one line says what was refused, why, and what to do.
- **D2.** The line appears only then, and states only what is known.

### E. One file

- **E1.** All rules for commands are in one short file that belongs to the user.
- **E2.** The agent needs no instructions, no plugin, no hook and no MCP server.
- **E3.** Every agent that runs its commands through a shell can use llsh, in place of its own sandbox for commands. Nothing in the program is made for a particular agent.
- **E4.** The agent itself runs on the host. Its own rules about what it may read and edit stay in force.

### Protection

The protection is made for an agent that makes mistakes, or that follows a bad instruction without knowing it. It also makes an attack harder. It does not promise to stop an attack that is written for llsh: an agent that shares files, a network and a user account with its user leaves ways open. The [design](design.md#8-what-llsh-does-not-stop) lists them all.

- **P1.** Commands write only below the directories that the rules name.
- **P2.** Commands cannot read the logins, keys and tokens that the rules name. The rules that come with llsh name the usual ones.
- **P3.** If the sandbox cannot be set up, llsh starts nothing.
- **P4.** A command cannot change what a rule means. This concerns the rule file, llsh itself, and the programs and paths that a rule names.

### The program

- **L1.** It runs on Ubuntu 24.04 and 26.04, also in WSL 2.
- **L2.** It installs into the home directory, `~/.local` and `~/.config`, without root rights.
- **L3.** It is small, and starting a command takes no longer than anyone notices.
- **L4.** It does not depend on the configuration of any user.
- **L5.** It is as simple as these requirements allow. If a defect shows that a whole class of defects is possible, the design changes so that the class disappears. No exception is added.

### The release

- **R1.** The first release is complete. There are no stages.
- **R2.** Every known defect is repaired before the release. One severe defect means that the design has failed.

## 5. Not the task of llsh

- **Services that let everybody in.** A service that executes anything for any user of the machine is open without llsh as well. Closing its entrance is the task of the service.
- **Two agents in one working tree.** Keeping them apart is the task of the tool that starts them.
