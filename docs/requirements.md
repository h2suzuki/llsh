# Problem and requirements

This document describes the problem that llsh solves, its causes, and what llsh has to achieve. It is the standard for everything else in this repository. The [design](design.md) describes how llsh is built and which constraints it adds.

All documents use these terms. A *sandbox* is the confinement that is built into an agent, such as the sandbox of Claude Code. The *cage* is the set of restrictions that llsh places on bash and on the programs that bash starts. The text that an agent passes to the shell is a *command line*. A *command* is a program that the agent runs through the shell. In the sections about llsh, only a program in the cage is called a command.

1. [The problem](#1-the-problem)
2. [Goal](#2-goal)
3. [Principles](#3-principles)
4. [Requirements](#4-requirements)
5. [Out of scope](#5-out-of-scope)

## 1. The problem

Coding agents run their commands in a sandbox so that a mistake cannot damage the machine or leak credentials. The sandbox does protect, but the agent keeps failing because of it, and each failure costs tokens and the user's time.

### 1.1 Symptoms

These cases were observed with Claude Code and its built-in sandbox.

| The agent | Result |
|---|---|
| runs `git -C repo worktree prune`, which fails although `git worktree prune` works | It concludes that the sandbox forbids the operation and hands the task to the user |
| gets `could not lock config file .git/config: File exists` | It reports that another Git process holds a lock. No such process exists. The sandbox causes the error |
| finds empty files that the sandbox left in the repository | It examines them again in every session |
| fails to create a worktree, reads the correct procedure in its instructions, and fails again in the same way | It gives up after 31 model calls and waits five and a half hours for the user. With one hint from the user, it needs 16 seconds |
| is told by a hook that its command failed *outside* the sandbox, although the command failed inside | It repeats the command, because the explanation is wrong |

In every case, the agent meets something that it cannot explain. It tries variants, invents a reason, or hands the work to the user.

### 1.2 Causes

There are five causes, labeled A to E. Sections 3 and 4 use the same letters.

**A. The text of a command determines where it runs.** The sandbox has a list of commands that run on the host, outside the sandbox, and compares it with the *text* of each command line. With `git *` on the list, `git status` runs on the host, but `FOO=1 git status`, `git status | head` and `$(git status)` run in the sandbox. About half of an agent's command lines contain a pipe. Of 24 ways to write the same `git config` command, 13 worked in Claude Code up to version 2.1.275, and 4 from version 2.1.300 on. The agent cannot see where a command ran, so it cannot learn which forms work.

**B. The machine looks different from inside the sandbox.** The sandbox is built from namespaces, which give commands an environment of their own. Root-owned files appear to belong to `nobody`, `/tmp` is not writable, the user's browser cannot reach a server that the agent starts, and empty files appear. The agent takes these artifacts for facts about the machine.

**C. A program that needs more access must leave the sandbox entirely.** `gh` needs credentials, `docker` needs a service, and another tool needs the process list. The only remedy is to add the program to the list of commands that run on the host. In the configuration that was examined ([section 1.4](#14-evidence)), this list grew from 5 entries to 15 in half a year, and cause A applies to every entry.

**D. A denial looks like an ordinary error.** `Permission denied` and `Read-only file system` do not say what denied the operation. The agent errs in both directions: it mistakes a failure caused by the way a command was written for a denial, and a denial for a broken machine.

**E. The rules are spread over many places.** The vendor of the agent decides how the list described under cause A is matched, and at least nine releases changed the matching. The user adds hooks, instructions and notes to work around the failures. In the configuration that was examined, the hooks alone are 2,482 lines in four files. The hooks contradict what the sandbox does (one hook denied `cd` and recommended `git -C`, which then failed because of cause A), and the next release of the agent makes them wrong. What the agent learns in one session is lost in the next. The built-in instructions about the sandbox are about 10,500 characters long, and eleven passages tell the agent to leave something to the user.

### 1.3 Cost

Among 360 recorded commands, 19 failures show a symptom of the sandbox or of a hook. The sandbox itself denied one of these commands. Hooks denied the other 18: 13 because of the way the command was written, and 5 because of the location of a temporary file. At least four more commands failed because of the sandbox but ended with exit status 0.

The count is not the main cost. One long episode, such as the worktree case above, costs more than many short ones, and it is the user who has to notice it.

The numbers also show that it is not enough to replace the sandbox with llsh, because most of these commands were denied by hooks. Hooks, skills and instructions that exist only because of the sandbox must be removed when llsh is introduced. The failures that they cause then disappear entirely. Hooks with another purpose stay, and so do their denials.

### 1.4 Evidence

The analysis dates from December 2026. It covers the configuration of one user in [h2suzuki/terminal-configs](https://github.com/h2suzuki/terminal-configs) with its commits and hooks, the [measurements](https://github.com/h2suzuki/terminal-configs/issues/9) in the same repository, the [changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) and the [documentation](https://code.claude.com/docs/en/sandboxing) of Claude Code, test runs of nine versions from 2.1.200 to 2.1.357, and records of a few sessions on WSL 2. The records are too few to say how often each cause occurs. Other agents were not measured. Causes B and D follow from the way a sandbox is built from namespaces, and one case of cause D was also observed with Codex.

## 2. Goal

**An agent works on its user's machine as if there were no sandbox, and its mistakes still cannot damage the machine or leak the user's credentials.**

Every command has one of exactly two outcomes:

- It does what it would do in bash without llsh.
- llsh denies it, and a message says what was denied and why.

The failures in section 1 are a third outcome. They must become impossible; making them rarer is not enough. The design states [where llsh does not achieve this](design.md#10-requirements-coverage).

When llsh is complete, a comparison shows whether the goal is reached: the same agent performs the same tasks once with its own sandbox and once with llsh. The comparison counts failures, retries, requests to the user, and tokens.

## 3. Principles

More instructions do not help, because instructions are part of cause E. llsh must leave the agent nothing to learn. Each of the five principles removes one cause.

| Cause | Principle | Why the failure cannot occur |
|---|---|---|
| A. The text of a command determines where it runs | Decide by program. Programs run in the cage. A program runs outside the cage only if a rule names it, and the rule is applied to the program and its arguments when the program is executed | Two ways of writing the same command cannot run in two different places |
| B. The machine looks different from inside the sandbox | Keep the host as it is. The cage removes permissions and changes nothing else | What the agent sees is the actual state of the machine |
| C. A program that needs more access must leave the sandbox entirely | Grant only what a program needs. `gh` runs outside the cage and can use its credentials. It gets no other access that commands lack, and no command gets the credentials | A program that runs outside the cage gets only the access that its rule grants |
| D. A denial looks like an ordinary error | Explain denials. One line says what was denied, and why | The agent cannot mistake a denial for an error of another kind |
| E. The rules are spread over many places | One tool for every agent. All rules that the user writes are in one file. They are short, and are the same for every agent | Nothing has to be explained to the agent, and nothing goes out of date |

## 4. Requirements

These are the requirements of the maintainer of llsh. They say what llsh has to achieve; the design states [which of them it meets](design.md#10-requirements-coverage). Constraints that the design sets for itself are not included; the design lists them [with their reasons](design.md#11-design-constraints).

### A. Decide by program

- **A1.** Programs run in the cage. A program runs outside it only if this is safe, and only if a rule names it.
- **A2.** The decision where a program runs is made when it is about to be executed. It depends on the program and its arguments, and never on the text of the command line. Pipes, subshells, `$(...)`, scripts, and programs that start other programs make no difference.

### B. Keep the host as it is

- **B1.** The agent can examine and change the host. A container or a virtual machine is not acceptable, because it would cut the agent off from the host.
- **B2.** The cage adds no new obstacles to daily work. For example, a file that a command creates can be deleted both from inside the cage and from outside it.
- **B3.** `sudo` cannot be used, and no rule can allow it. The agent asks the user to do whatever needs root privileges.

### C. Grant only what a program needs

- **C1.** A rule names a program, with its arguments where they matter, and states what the program gets. Arguments are matched one by one against regular expressions, so that one rule can cover many ways to use a program without covering any that it should not.
- **C2.** `gh` runs outside the cage. Its credentials are also outside the cage, where commands cannot reach them.
- **C3.** The environment variables of the agent are allowed to pass into the cage. In the other direction, from a command to a program outside the cage, only the variables that the rule of that program names are passed. No variable passes back to a parent process.
- **C4.** A request to a service is also a way out of the cage. Commands can use a service of the user only as far as a rule allows. A service that belongs to the user must see a command as a client with fewer privileges than the user, and never as the user.
- **C5.** Rootless Docker can be used if a rule allows it. Ordinary Docker, whose daemon runs as root, cannot be used. Neither can containers with root privileges (`--privileged`).
- **C6.** The rules are few. Git and ssh get no special treatment, and a new version of a tool does not need a new rule. A list that grows is a sign that the design is wrong.

### D. Explain denials

- **D1.** The error message is helpful: it says what was denied, why, and what to do.

### E. One tool for every agent

- **E1.** All rules that the user writes are in one file.
- **E2.** Every agent can use llsh, and no part of llsh is made for a particular agent. No MCP server is needed.
- **E3.** llsh replaces Claude Code's built-in sandbox, which the user switches off. P3 gives the exception.
- **E4.** The agent itself runs outside the cage. The agent's own rules against reading credentials remain in force.
- **E5.** For another agent that a command starts, that agent's own restrictions are sufficient. llsh does not have to confine it as well.

### Protection

- **P1.** Commands cannot reach the user's credentials.
- **P2.** llsh does not create a new way to attack the machine.
- **P3.** llsh does not restrict the hosts that a command can connect to. A user who wants such a restriction can get it from Claude Code's sandbox, which can be used together with llsh. A restriction in llsh itself will be considered later if users ask for it ([issue 5](https://github.com/h2suzuki/llsh/issues/5)).

### Implementation

- **L1.** llsh runs on Ubuntu 24.04 and 26.04, including WSL 2.
- **L2.** By default, llsh is installed into the home directory, in `~/.local` and `~/.config`. Another location can be chosen.
- **L3.** llsh is small and fast.
- **L4.** llsh is a standalone program. It does not depend on the configuration that was examined for section 1, or on that of any other user.
- **L5.** llsh is as simple as these requirements allow. If a defect shows that a whole class of defects is possible, the design is changed so that the class cannot occur. The defect is not handled as a special case.
- **L6.** llsh is a complete open source project: a reader can find out what it is for, how to use it, how it is built, and what it does.

### Release

- **R1.** The first release is the complete one. There are no intermediate stages.
- **R2.** Every defect that is found is fixed, however minor. A single severe defect means that the design has failed.

## 5. Out of scope

- **Services without access control.** A service that executes any request from any client is exposed without llsh as well. Restricting access to it is the service's task.
- **Two agents in one working tree.** Keeping them apart is the task of the tool that starts them.
