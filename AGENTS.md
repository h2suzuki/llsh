# For agents that work on this repository

[docs/requirements.md](docs/requirements.md) says what llsh has to achieve. Read it first. [docs/design.md](docs/design.md) is the present design with its reasons, and [docs/spec.md](docs/spec.md) its exact behaviour. The design is not finished: [what is missing](docs/design.md#what-is-missing) has to be solved before anything is implemented.

- **Check every proposal against all requirements,** not only against the latest question or finding. A proposal that misses one is not ready to be shown.
- **A condition that is not in the requirements is a choice of the design.** Change it yourself, with the reason. Do not present it as a requirement, and do not ask the maintainer to give it up.
- **Keep it small.** If a defect seems to need a new mechanism, a new setting or a special case for one program, stop. Say so in the pull request, and propose to change the design.
- **The maintainer decides.** What you have chosen is a proposal until it is merged. Do not write that something is decided, accepted or approved. Name the choices in the description of the pull request, with the reason and the alternative.
- **Documents describe the present.** No history: no earlier versions, no attempts, no test logs, nothing that a reader cannot find in this repository. The reason for a change belongs in the commit message. The exception is `docs/background/`, which keeps where the requirements come from.
- **No agent is special.** Write for every agent that uses a shell. What concerns a single one belongs in the table in [docs/agents.md](docs/agents.md#connecting-an-agent).
- **There is one first release, and it is complete.** Do not plan stages, and do not leave parts of the specification for later.
