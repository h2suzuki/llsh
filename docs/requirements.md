# Requirements

This document says what llsh has to achieve. The requirements come from the maintainer, and only the maintainer changes them. How they are met is the task of the design.

Two documents keep the background: the [problem analysis](background/problem-analysis.md) says why agents fail in a sandbox, and the [sources](background/requirement-sources.md) quote the words from which each requirement was taken.

## How to use it

Check a design against every requirement below before you propose it.

- A proposal that misses one of them is not ready to be shown.
- Requirements are not traded against each other. *Simple*, for example, means the simplest design that meets all of them.
- A condition that is not listed here is a choice of the design. Whoever works on the design changes it, and gives the reason. Do not present it as a requirement, and do not ask the maintainer to give it up.
- An answer to one question is not a reason to replace the design. If a new design is needed, start again from this list.

## Purpose

1. **The sandbox causes no failures and no retries.** An agent does not spend tokens on it. The measure is that these failures are gone, not that there are fewer.
2. **The host stays within reach.** The agent can examine it and change it.
3. **Nothing invites mistakes.** Where a command runs does not depend on how it is written, and the agent never has to find out by trying.
4. **Ordinary work stays ordinary.** The sandbox brings no trouble of its own. For example, a file that is made inside belongs to the user, who can change and delete it.
5. **Error messages are helpful.**

## What runs outside

6. **llsh has its own mechanism for commands that run on the host.** It does not match text patterns. Only safe commands run there.
7. **The decision is made from the program and its arguments.** A command is what bash parses, not a text. Rules use arguments and regular expressions, precise enough to be trusted and general enough for any program. Pipes, subshells and `$(...)` do not lead to a wrong decision.
8. **A service is a way out, too.** If a command asks a service outside to do something, such as tmux, Docker or `systemd --user`, this happens outside. It is accepted only as far as the configuration names it. To a service, a command should look like a restricted user, not like the user.
9. **`gh` runs outside.** Its login stays outside as well.
10. **An agent cannot use `sudo`.**

## Agents

11. **The agent itself runs on the host.** Its own rules that keep it from reading credentials stay in force.
12. **llsh takes the place of the sandbox that the agent brings for its commands.** That one is switched off.
13. **Every agent that can use another shell can use llsh.** Claude Code is the first user, but nothing is written for it alone. The documents show fully how an agent uses llsh.
14. **MCP is not needed,** and llsh opens no new attack surface.

## The program

15. **No containers and no virtual machines.** They cut the agent off from the host.
16. **The first targets are Ubuntu 24.04 and 26.04,** also on WSL 2.
17. **llsh is a command of its own.** It does not depend on the configuration repository of any user.
18. **It is simple,** and so is its installation.
19. **It has few settings.** A new version of a tool does not need a new setting. git and ssh are not special.
20. **It is fast and small.**

## Quality

21. **Every defect is a candidate for repair,** however small. One severe defect means that the design has failed.
22. **A problem that was found becomes impossible by design.** Patches are not piled up.

## Release

23. **llsh is written from scratch,** and it is complete as an open source project: README, design, specification, and the problems that it solves. The documents are in English.
24. **The first release is the complete one.** There are no stages.
25. **Documents contain no history** and nothing about things that are not in this repository. A choice is called a choice; nothing is called accepted that the maintainer has not accepted.

## Not the task of llsh

- **Services that let anybody in.** llsh takes for granted that a service limits who can talk to it, for example to the same user on the same machine.
- **Keeping two agents out of one working tree.**

## Allowed

The design can use these, but does not have to:

- root rights for the installation, and a part of llsh that has privileges
- namespaces, and parts of bubblewrap or socat, together with Landlock
- rootless Docker only. Rootful Docker and privileged containers can be closed
- leaving programs with a sandbox of their own, such as Codex, to that sandbox
- environment variables that come in from outside. From inside to outside they pass a check
- a broker. It is expected beside bash, outside the sandbox. A design that puts it elsewhere derives this from a requirement

The requirements speak of the commands that an agent issues. They do not distinguish between accident and intent.

## Open

The requirements do not settle these points. The design does, and gives the reason:

- whether the first release controls which hosts a command can reach
- whether a line for `ssh` in the configuration is the special treatment that requirement 19 excludes
- how a change is installed that needs root rights
- what happens when something outside runs a file that was written inside
