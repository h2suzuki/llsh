# Problem analysis

This is background: it records why coding agents keep failing in a command sandbox. What llsh has to achieve is in the [requirements](../requirements.md). If the two differ, the requirements hold.

## What was examined

The analysis was made in December 2026 for Claude Code with its built-in sandbox (bubblewrap) on Linux and WSL 2, in the strict mode that never runs a command again without the sandbox. Thirteen commands were listed as excluded from the sandbox. The sources are

- the configuration repository [h2suzuki/terminal-configs](https://github.com/h2suzuki/terminal-configs) with 2,457 commits, and its [issue 9](https://github.com/h2suzuki/terminal-configs/issues/9), which measures for many ways of writing a command where it runs
- the [changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) of Claude Code up to 2.1.353 and its [documentation](https://code.claude.com/docs/en/sandboxing)
- runs of Claude Code 2.1.200 to 2.1.357 with the settings of that repository, and records of 360 commands of ordinary work

The records are too few to say how often each cause occurs.

## The core

An agent cannot see where a command runs, and the place depends on how the command is written. When a command fails, the error does not name the sandbox. So the agent tries variants, explains the failure with a story that fits, or hands the work to the user. Hooks and instructions that were added against this went out of date with the next release and became a source of errors themselves.

The conclusion is a principle: **do not teach the rules to the agent. Build a place in which there is nothing to learn:** the rules are visible, the spelling does not matter, and a failure names its own cause.

## Causes

### Why commands fail

1. **The place is invisible.** Whether a command runs inside or on the host appears neither in its result nor in what a hook gets to see. Agents and hooks infer it from symptoms.
2. **The place depends on the text of the command.** With `git *` excluded, `git status`, `LANG=C git status` and `git status 2>&1` run on the host. `FOO=1 git status`, `git -C dir status`, `git status | head`, `git status; echo` and `$(git status)` run inside. Of 24 ways to write the same `git config` command, 13 worked in the tested versions up to 2.1.275, and 4 in those from 2.1.300 on.
3. **A failure does not name its cause.** It appears as `Read-only file system`, `Permission denied`, `Device or resource busy`, `could not lock config file: File exists`, or a 403 of a proxy. Agents err in two directions. They take a wrong spelling for a prohibition and give up: `git -C repo worktree prune` failed and was handed to the user, while `git worktree prune` worked. Or they take a trace of the sandbox for a fact, and report a lock that nobody holds. Codex made the same mistake in its own sandbox.
4. **Inside, the world is different, and the sandbox leaves traces.** Files of root belong to user 65534. `~/.cache` cannot be written, and `$TMPDIR` is another directory. A server that a command has started cannot be reached from the browser of the user. Empty files appear in the repository, and each session examines them again.
5. **The work does not fit the sandbox.** Setting up a machine means writing to `/etc` and `/usr/local`, which is impossible inside. The list of excluded commands grows as a result.

### What makes it worse

6. **The rules change with the release.** Nine releases between 2.1.72 and 2.1.328 changed how the list of excluded commands is matched, read or described. Until 2.1.314 its own description was wrong.
7. **Several judges look at the text.** The sandbox, the check of the automatic mode and 61 hook commands each want another spelling. One hook refused a leading `cd` and recommended `git -C`, which then stayed inside.
8. **Corrections pile up.** Four hooks with 2,482 lines, instructions, skills and notes explained the sandbox. A warning that was shown once was silent when it mattered, and one that guessed from the text fired 78 times in one session.

### Why the agent does not stop

9. **It does not carry over what it has learned.** Every session, every subagent and every compaction starts without it.
10. **It cannot learn within a session either.** The same arguments succeed and fail, and the reason is invisible, so there is no rule to find.
11. **Its habits are the forms that fail:** `| head`, `cd dir && ...`, `git -C`, and a variable in front.

### What an investigation of the problem showed

An agent that was asked to investigate this ran into it. It failed three times to create a worktree, although it had read the correct way. After 31 requests it handed the task to the user, and the work stopped for five and a half hours. When it was told, it needed 16 seconds.

12. **An explanation that guesses is wrong.** A hook said that the command had failed outside the sandbox. It had failed inside, and the agent repeated it.
13. **The agent is told to hand over.** Of the 66 sentences about the sandbox that Claude Code gives to the model, 11 say to leave something to the user.
14. **There are rules that no list shows.** `git worktree prune` and `git worktree add` both match `git *`. The first ran on the host, the second inside.

## What it costs

Of the 360 recorded commands, 19 failed visibly. 18 of these were refused by hooks that enforce a spelling, and one by the sandbox. Four more failures of the sandbox were hidden behind exit status 0. The number is not the main cost: one long episode, such as the one above, costs more than many short ones.

## Do the requirements answer the causes?

Eleven causes are answered by a requirement, two lie outside this repository, and one is open.

| Cause | Requirement | |
|---|---|---|
| 1 invisible place | 3 | answered |
| 2 text decides | 6, 7 | answered |
| 3 failure without a cause | 5 | answered. This cause says what *helpful* means: a message names the refusal, and does not blame the sandbox for other errors |
| 4 different world | 4 | answered |
| 5 work that does not fit | 2, 10 | **open.** The agent has to be able to change the host, and cannot use `sudo`. How a change is installed that needs root rights is one of the [open points](../requirements.md#open) |
| 6 rules change | 6, 12 | answered: the rules belong to llsh and not to the agent |
| 7 several judges | – | outside: these hooks belong to the configuration of the user |
| 8 piled up corrections | 12 | outside, except for the instructions of the agent about its own sandbox |
| 9 no learning across sessions | 3 | answered: there is nothing to remember. The agent itself does not change |
| 10 no learning in a session | 3, 7 | answered |
| 11 habits | 7 | answered |
| 12 guessed explanation | 5 | answered. *Helpful* also means that a message says only what is known |
| 13 told to hand over | 12 | answered for the instructions. Whether the habit goes away as well is not known |
| 14 hidden rules | 6, 12 | answered |

Requirement 1, no failures and no retries, therefore needs two things: llsh, and the removal of the hooks and instructions that exist only because of the old sandbox (causes 7 and 8).

In the other direction, requirements 8 to 11 and 14 are about safety, and 13 and 15 to 25 about the program and the project. They do not follow from a cause.

### Answers of the analysis that the requirements rule out

- **`sudo install` as a command that is checked and then allowed** (for cause 5). Requirement 10 excludes `sudo`.
- **Checks that know git,** such as a list of its dangerous options. Requirement 19 excludes special treatment.

### Found by the analysis, and not named by a requirement

- **An agent can fall back to another shell without a word.** Claude Code ignores its shell setting if the file cannot be used. With its own sandbox switched off, commands then run without any limits.
