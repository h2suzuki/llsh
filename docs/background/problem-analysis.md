# Problem analysis

This is background: it records why coding agents keep failing in a command sandbox. What llsh has to achieve is in the [requirements](../requirements.md). If the two differ, the requirements hold.

## What was examined

The analysis was made in December 2026 for one user of Claude Code, with its built-in sandbox (bubblewrap) on Linux and WSL 2, in the strict mode that never runs a command again without the sandbox. The configuration is in [h2suzuki/terminal-configs](https://github.com/h2suzuki/terminal-configs). What is said here about hooks and instructions is about this configuration.

| Source | Limits |
|---|---|
| the commits of that repository that concern the sandbox, among about 2,460, and its settings and hooks | |
| [Issue 9](https://github.com/h2suzuki/terminal-configs/issues/9) of that repository, which measures for many ways of writing a command where it runs | Claude Code 2.1.280 |
| the [changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) of Claude Code up to 2.1.353 and its [documentation](https://code.claude.com/docs/en/sandboxing) | |
| test runs of nine versions from 2.1.200 to 2.1.357 | in a container, with the sandbox settings of the repository but without its hooks, and with a program in place of the model |
| records of 360 commands from the WSL 2 machine of the user | versions 2.1.308 and 2.1.353; only a few sessions, so they do not say how often a cause occurs |
| one long failure, described [below](#an-example) | reported by the session in which it happened |

## The core

An agent cannot see where a command runs, and the place depends on how the command is written. When a command fails, the error often does not name the sandbox. So the agent tries variants, explains the failure with a story that fits, or hands the work to the user. Hooks and instructions that were added against this went out of date with a later release and became a source of errors themselves.

The conclusion is a principle: **do not teach the rules to the agent. Build a place in which there is nothing to learn:** the rules are visible, the spelling does not matter, and a failure names its own cause.

## Causes

### Why commands fail

1. **The place is invisible.** Neither the result of a command nor the input of a hook says whether it ran inside or on the host. Agents and hooks infer it from symptoms. (Since 2.1.327, one case is reported: an excluded command that has stayed inside because its permission check relied on the sandbox.)
2. **The place depends on the text of the command.** Since 2.1.277, every part of a call has to match the list. With `git *` excluded, 2.1.280 runs `git ...`, `LANG=C git ...` and `git ... 2>&1` on the host, but `FOO=1 git ...`, `git -C dir ...`, `git ... | head`, `git ...; echo` and `$(git ...)` inside. Of 24 ways to write the same `git config` command, 13 worked in the tested versions up to 2.1.275, and 4 in those from 2.1.300 on.
3. **A failure often does not name its cause.** It appears as `Read-only file system`, `Permission denied`, `Device or resource busy`, or `could not lock config file: File exists`. Agents err in two directions. They take a wrong spelling for a prohibition and give up: `git -C repo worktree prune` failed and was handed to the user, while `git worktree prune` worked. Or they take a trace of the sandbox for a fact, and report a lock that nobody holds. Codex made the same mistake in its own sandbox. Newer versions name the sandbox in some cases: for a refused connection to the network since 2.1.224, and in 2.1.357 for the lock of the git configuration. In 2.1.357, the note on the lock is missing if the exit status is 0, and `Read-only file system` gets no note.
4. **Inside, the world is different, and the sandbox leaves traces.** Files of root belong to user 65534. `/tmp` and `~/.cache` cannot be written, and `$TMPDIR` had another value inside than on the host, where it was empty in the versions before 2.1.277. A server that a command has started cannot be reached from the browser of the user. Empty files appeared in the repository, and each session examined them again.
5. **Some commands cannot work inside.** The sandbox withholds login data and the processes of the host, limits the network, and makes most of the file system read-only. Commands that need one of these were therefore listed by name to run on the host: `git`, `gh`, `docker` and others for login data and the network, one for the processes, two for a directory that is read-only inside. The list grew from 5 entries in June 2026 to 15 in December. For three entries no reason is recorded, and one was added because the program has a sandbox of its own. Causes 1 and 2 apply to every command on the list.

### What makes it worse

6. **The rules change with the release.** At least nine releases between 2.1.72 and 2.1.328 changed how the list of excluded commands is matched, read or described. From 2.1.277 until 2.1.314 its own description was wrong.
7. **Several judges look at the text.** The sandbox decides where a command runs, the automatic mode whether it runs without a question, and of the 61 hook commands in the configuration 17 see a shell command before it runs. Their wishes contradict each other: a hook refused a leading `cd` and recommended `git -C`, which then stayed inside.
8. **Corrections pile up.** Four files of hooks with 2,482 lines, together with instructions, skills and notes, deal with the sandbox. One of the warnings guessed from the text and fired 78 times in one session. It was then limited to once per session, and was silent when it mattered.

### Why the agent does not stop

These three explain what was seen, but were not measured. Many failures in the records were short: after 17 of 24, those of the investigation included, a command of the same program succeeded within the next 15, in 9 cases the very next one. What costs is the case in which this does not happen.

9. **Lessons do not reach the moment of the mistake.** A session, a subagent or a compacted conversation starts without what was learned before. The user has notes that are shown again, but only at certain moments. In the example below, the agent read them and failed all the same.
10. **There is no rule to find.** The same program with the same arguments succeeds and fails, and the reason is invisible.
11. **Common ways of writing are among those that fail.** Of all 402 recorded commands, those of the investigation included, about 48% contain a pipe, and about 39% set a variable at the start of the command or of one of its parts (counted by a pattern, which also finds a few other cases).

### What an investigation of the problem showed

12. **An explanation that guesses is wrong.** A hook said that a command had failed outside the sandbox. It had failed inside, and the agent repeated it.
13. **The agent is told to hand over.** Claude Code 2.1.357 gives the model about 10,500 characters of instructions about the sandbox. Eleven passages tell it to leave something to the user, among them the creation of worktrees.
14. **Commands behave differently although the list treats them alike.** `git worktree prune` and `git worktree add` both match `git *`. In 2.1.357 the first works, and the second fails with a read-only file system. The instructions mention this, the list does not.

## An example

The agent that investigated this on WSL 2 ran into it. It failed twice to create a worktree, read the correct way in the settings and hooks of the user, failed again, and decided to hand the task to the user. This took about three minutes and 31 calls of the model. It went on with other parts of the work, sent its request 25 minutes later, and then waited for five and a half hours. When the user had pointed out the mistake, it needed 16 seconds.

## What it costs

Among the 360 recorded commands, 19 failures show a symptom of the sandbox or of a hook. 18 were refused by hooks: 13 because of the way in which the command was written, and 5 because of the place of a temporary file. One was a connection that the sandbox refused. At least four more failures of the sandbox were hidden behind exit status 0. The number is not the main cost: one long episode, such as the example, costs more than many short ones.

## Do the requirements answer the causes?

A requirement answers eleven causes. The other three, 7, 8 and 12, lie wholly or partly outside this repository.

| Cause | Requirement | |
|---|---|---|
| 1 invisible place | 3 | answered |
| 2 text decides | 3, 6, 7 | answered |
| 3 failure without a cause | 5 | answered. For the design this means: a message names what the sandbox has refused, and does not blame it for other errors |
| 4 different world | 3, 4 | answered: a world that looks different invites mistakes. Which of the traces have to go is left to the design |
| 5 commands that cannot work inside | 6, 7, 8, 9, 19 | answered: they still run outside, but the program and its arguments decide, and the spelling does not matter |
| 6 rules change | 6, 12, 19 | answered: the rules belong to llsh and not to the agent |
| 7 several judges | 6, 7, 12 | the sandbox: answered. The hooks belong to the configuration of the user, and the automatic mode to the agent. Both remain |
| 8 piled up corrections | 12, 22 | the instructions of the agent about its own sandbox: answered. The hooks, skills and notes belong to the configuration of the user |
| 9 lessons come too late | 3 | answered as far as the sandbox is concerned: there is nothing to remember |
| 10 no rule to find | 3, 7 | answered |
| 11 common ways of writing | 3, 7 | answered |
| 12 guessed explanation | 5 | for the messages of llsh: answered. The hook that guessed belongs to the configuration of the user |
| 13 told to hand over | 12 | answered for the instructions. Whether the habit goes away as well is not known |
| 14 alike in the list, different in effect | 6, 12 | answered |

Requirement 1, no failures and no retries, therefore needs two things: llsh, and the removal of the hooks and instructions that exist only because of the old sandbox.

Requirements 2 and 15 limit the answer: in a container or a virtual machine, the agent could no longer examine and change the host. The remaining ones, 10, 11, 13, 14, 16 to 18, 20, 21 and 23 to 25, are about safety, the program and the project, and do not follow from a cause.

## A danger of another shell

If Claude Code cannot use the shell that is set in `CLAUDE_CODE_SHELL`, it takes another one without a word. With its own sandbox switched off, commands then run without any limits. In 2.1.353 this happened if the file was missing, was not executable, or had a name that is not that of bash or zsh: a program with the name `llsh` was ignored. llsh has to make sure that this is noticed.
