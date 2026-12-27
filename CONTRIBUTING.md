# Contributing

Reports are welcome: what you did, what happened, what bash does in the same case, and the output of `llsh --rules`. Leave out tokens and keys. For weaknesses see [SECURITY.md](SECURITY.md).

## Changes

llsh stays useful by staying small. Before you add something, read the [principles](docs/design.md#principles). The design leaves out on purpose:

- knowledge about a particular program, such as git, ssh or an agent, in the code
- a way to run a program without a sandbox
- a decision that depends on how a command is written
- a process that outlives the command and what it has started, or a program with privileges

A new setting, a new kind of explanation, or a new dependency changes the design. Open an issue first.

The specification, the tests and the code change together, in one pull request. `make check` passes. C code is C11 and compiles without warnings under `-Wall -Wextra`.

Documents are written for readers whose first language may not be English: short sentences, plain words, one name for one thing. They say what is, not how it came about.

Contributions are under the [MIT license](LICENSE).
