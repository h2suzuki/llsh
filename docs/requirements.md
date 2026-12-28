# Requirements

This document says what llsh has to achieve. The requirements come from the maintainer. How they are met is the task of the design.

Two documents keep the background: the [sources](background/requirement-sources.md) quote the words of the maintainer behind each requirement, and the [problem analysis](background/problem-analysis.md) says why agents fail in a sandbox.

## How to use it

These rules are for whoever works on the design:

- Check a design against every requirement below. A proposal that misses one of them is not finished.
- Requirements are not traded against each other. *Simple*, for example, means the simplest design that meets all of them.
- A condition that is not in the words of the maintainer is a choice of the design. It can be changed, and it is not presented as a requirement.
- This list is a summary in another language. If it says something else than the words of the maintainer, or leaves something out, the words count.

## Purpose

1. **The sandbox causes no failures and no retries.** An agent does not spend tokens on it. The measure is that these failures are gone, not that there are fewer.
2. **The host stays within reach.** The agent can examine it and change it. What needs `sudo`, it asks the user to do. This is so today as well, and therefore not a problem of llsh.
3. **Nothing invites mistakes.** Where a command runs does not depend on how it is written, and the agent never has to find out by trying.
4. **What a command has made can be used afterwards.** No file comes into being that cannot be deleted from inside the sandbox.
5. **Error messages are helpful.**

## What runs outside

6. **llsh has its own mechanism for commands that run on the host.** It does not match text patterns. Only safe commands run there. Environment variables can come in from outside. Those that a command wants to take outside pass a check, and none goes back to a parent process.
7. **The decision is made from the program and its arguments.** A command is what bash parses, not a text: otherwise pipes, subshells and `$(...)` lead to wrong decisions. Rules use arguments and regular expressions, with a certain degree of precision and generality.
8. **A service is a way out, too.** If a command asks a service outside to do something, such as tmux or Docker, this happens outside. It is accepted only as far as the configuration names it. To a service, a command may look like the same user on the same machine, but it should be recognizable as a restricted one. If there is no way to do this, the network namespace has to be isolated.
9. **`gh` runs outside.** Its login stays outside as well.
10. **An agent cannot use `sudo`.**

## Agents

11. **The agent itself runs on the host.** Its own rules that keep it from reading credentials stay in force. For commands, the maintainer has asked to consider putting credentials outside the part of the file system that they can reach, instead of making holes in what is allowed.
12. **llsh takes the place of the sandbox that the agent brings for its commands.** That one is switched off.
13. **Every agent that has a sandbox shell can use llsh.** Claude Code is the first user, but nothing is written for it alone. The documents show fully how an agent uses llsh.
14. **llsh does not require MCP,** which looks like a new attack surface.

## The program

15. **No containers and no virtual machines.** They cut the agent off from the host.
16. **The first targets are Ubuntu 24.04 and 26.04.** That this includes WSL 2 is concluded from the fact that the maintainer works on it.
17. **llsh is a command of its own.** It does not depend on the configuration repository of any user.
18. **It is simple,** and so is its installation.
19. **It has few settings, in a configuration file.** A new version of a tool does not need a new setting. git and ssh are not special. A list that corresponds to the excluded commands hints at a serious mistake in the design, and so do settings for something as ordinary as ssh. What runs outside still has to be named (8, 9).
20. **It is fast and small.** The language is chosen for this.

## Quality

21. **Every defect is a candidate for repair,** however small. One severe defect means that the design has failed.
22. **A problem that was found becomes impossible by design.** Patches are not piled up, and a problem is not merely given another form.

## Release

23. **llsh is written from scratch,** on the basis of what has been worked out, and it is complete as an open source project: README, design, specification, and the problems that it solves. The documents are basically in English.
24. **The first release is the complete one.** There are no stages.
25. **Documents contain no history that is of no value to the reader,** and nothing about things that are not in this repository. A choice is called a choice; nothing is called accepted that the maintainer has not accepted. `docs/background/` is there because the maintainer has asked to keep it.

## Not the task of llsh

- **Services that leave their entrance open and execute anything.** llsh takes for granted that a service limits who can talk to it, for example to the same user on the same machine.
- **Keeping two agents out of one working tree.**

## About the means

What the maintainer has said about how llsh can be built:

- The installation can need root rights. `uv` is possible, too, if it stays simple.
- Namespaces and useful parts of bubblewrap or socat can be combined with Landlock, built in as a `.so` as well.
- A part of llsh can have privileges. The maintainer has not excluded it.
- The expected form of the broker is a process beside bash, outside the sandbox, with no bash below it. The maintainer has asked why the design departs from this, and has not agreed to it.
- **The network.** The maintainer has suggested socat for a control over the domains that a command can reach, and has accepted a first stage without it. As there are no stages (24), nothing that the maintainer has said allows the complete release to be without it, and nothing demands it in so many words.
- **Comparison.** When llsh is complete, comparing the tokens on WSL 2 is a good idea in the eyes of the maintainer.

About the programs that an agent starts:

- **Docker.** Rootless Docker is enough. Rootful Docker and privileged containers can be closed.
- **Programs with a sandbox of their own,** such as Codex, when a command starts them. They can be left to that sandbox.
