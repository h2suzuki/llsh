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

Among 360 recorded commands, 19 failures show a symptom of the sandbox or of a hook. The sandbox itself refused one of them. Hooks refused 18: 13 because of the way in which the command was written, and 5 because of the place of a temporary file. At least four more failures of the sandbox were hidden behind exit status 0.

The number is not the main cost. One long episode, such as the worktree above, costs more than many short ones, and it is the user who has to notice it.

The numbers also show that another shell alone is not enough. Hooks, skills and instructions that exist only because of the old sandbox have to go when llsh comes. Their failures then do not become rarer; they are gone. Hooks with another purpose stay, and so do their refusals.

### 1.4 What was examined

The analysis is from December 2026: the configuration of one user in [h2suzuki/terminal-configs](https://github.com/h2suzuki/terminal-configs) with its commits and hooks, the [measurements](https://github.com/h2suzuki/terminal-configs/issues/9) in the same repository, the [changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) and the [documentation](https://code.claude.com/docs/en/sandboxing) of Claude Code, test runs of nine versions from 2.1.200 to 2.1.357, and records of a few sessions on WSL 2. The records are too few to say how often each cause occurs. Other agents were not measured. Causes B and D follow from the way in which such sandboxes are built, and one case of D was also seen with Codex.

## 2. The goal

**An agent works on the machine of its user as if there were no sandbox, and its mistakes still cannot damage the machine or give away the logins of the user.**

For every command there are two cases, and no third:

- it does what it does in bash, or
- it is refused because of a rule of the user, and says so.

The failures of section 1 are the third case. They do not have to become rarer. They have to become impossible. The [design](design.md#10-how-the-requirements-are-met) says where llsh does not reach this.

When llsh is complete, this is measured: the same agent does the same tasks with its own sandbox and with llsh. What counts is the number of failures, repetitions and requests to the user, and the tokens.

## 3. Five principles

More instructions do not help, because instructions are cause E. The way out is a place in which there is nothing to learn. Each principle removes one cause.

| Cause | Principle | Why the failure cannot occur |
|---|---|---|
| A. The spelling decides where a command runs | **The program decides, not the spelling.** Commands run in the cage. A program leaves it only if a rule names it, and the rule looks at the program and its arguments when it is executed | two ways of writing the same command cannot end in two places |
| B. Inside, the machine looks different | **The host, minus some rights.** The cage takes rights away and changes nothing else | what the agent sees is true |
| C. A program that needs more can only leave as a whole | **What a program needs, and no more.** `gh` runs outside the cage of the commands and can use its login. It gets nothing else in addition, and no other command gets the login | leaving the cage no longer means to have all rights |
| D. A refusal looks like an ordinary error | **A refusal says so.** One line names what was refused | the agent does not have to guess |
| E. The rules are spread | **One file.** The rules belong to the user, are short, and are the same for every agent | nothing has to be explained to the agent, and nothing goes out of date |

## 4. Requirements

These are the requirements of the maintainer. Conditions that the design has set itself are not among them; they are [listed there](design.md#11-conditions-of-the-design), with their reasons.

### A. The program decides

- **A1.** Commands run in the cage. Only safe commands run outside it, and only if a rule names them.
- **A2.** The decision is made when a program is about to be executed, from the program and its arguments, and never from the text of the command. Pipes, subshells, `$(...)`, scripts, and programs that start other programs make no difference.

### B. The host stays the host

- **B1.** The agent can examine and change the host. A container or a virtual machine is no solution, because it would cut the agent off from the host.
- **B2.** The cage brings no new trouble into the daily work. For example, a file that a command creates can be deleted from inside and from outside.
- **B3.** `sudo` cannot be used, and no rule can allow it. What needs root, the agent asks the user to do.

### C. What a program needs, and no more

- **C1.** A rule names a program, with its arguments where this matters, and says what it gets. Arguments are compared one by one and with regular expressions, so that a rule is precise and still general.
- **C2.** `gh` runs outside the cage of the commands. Its login is there as well, out of their reach.
- **C3.** Environment variables may come into the cage. On the way out, to a program with more rights, only those pass that its rule names. Nothing goes back to a parent process.
- **C4.** To ask a service for something is a way out, too. It is open only as far as a rule says. A service of the user has to see a command as somebody with fewer rights, and not as the user.
- **C5.** Docker can be used in its rootless form. The ordinary one, whose service runs as root, is closed, and so are containers with the rights of root (`--privileged`).
- **C6.** The rules are few. Git and ssh are not treated specially, and a new version of a tool does not need a new rule. A list that grows is a sign that the design is wrong.

### D. A refusal says so

- **D1.** The error message is kind: it says what was refused, why, and what to do.

### E. One command for every agent

- **E1.** All rules are in one file.
- **E2.** Every agent can use llsh, and no part of it is made for a particular one. No MCP server is needed.
- **E3.** The sandbox that is built into Claude Code is switched off, and llsh takes its place.
- **E4.** The agent itself runs outside the cage. Its own rules against reading logins stay in force.
- **E5.** Another agent that is called by a command may rely on its own limits. It does not have to be confined twice.

### Protection

- **P1.** The logins of the user are out of the reach of commands.
- **P2.** llsh does not open a new way to attack the machine.
- **P3.** llsh does not limit the hosts to which a command can connect. A user who wants such a limit can have it from the sandbox of Claude Code, which can be used together with llsh. A limit in llsh itself is considered later, if users ask for it ([issue 5](https://github.com/h2suzuki/llsh/issues/5)).

### The program

- **L1.** It runs on Ubuntu 24.04 and 26.04, also in WSL 2.
- **L2.** By default, it installs into the home directory, `~/.local` and `~/.config`. Another place can be chosen.
- **L3.** It is small and fast.
- **L4.** It is a command of its own, and does not depend on the configuration of any user.
- **L5.** It is as simple as these requirements allow. If a defect shows that a whole class of defects is possible, the design changes so that the class disappears. No exception is added.
- **L6.** It is a complete open source project: a reader finds out what it is for, how to use it, how it is built and what it does.

### The release

- **R1.** The first release is the complete one. There are no stages.
- **R2.** Every defect that is found is to be repaired, no matter how light it is. A single severe one means that the design has failed.

## 5. Not the task of llsh

- **Services that let everybody in.** A service that executes anything for anybody is open without llsh as well. Closing its entrance is the task of the service.
- **Two agents in one working tree.** Keeping them apart is the task of the tool that starts them.
