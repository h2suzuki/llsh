# Contributing

Reports are welcome: what you did, what happened, what bash does in the same case, and the output of `llsh --rules`. Leave out tokens and keys. For weaknesses see [SECURITY.md](SECURITY.md).

## Changes

llsh stays useful by staying small. Before you add something, read the [requirements](docs/requirements.md) and the [principles](docs/design.md#principles). Because of the requirements, a change cannot bring in:

- knowledge about a particular program, such as git, ssh or an agent, in the code
- a decision that depends on how a command is written

A new setting, a new kind of explanation, or a new dependency changes the design. Open an issue first, and check the change against all requirements.

The specification, the tests and the code change together, in one pull request. `make check` passes. C code is C11 and compiles without warnings under `-Wall -Wextra`.

Documents are written for readers whose first language may not be English: short sentences, plain words, one name for one thing. They say what is, not how it came about.

Contributions are under the [MIT license](LICENSE).
