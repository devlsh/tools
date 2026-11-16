# Tools agent instructions

This repository maintains the `@devlsh/tools` package and a reusable GitHub setup action.

## Scope and authority

- Work within the user's authorized outcome and scope. Read-only requests permit inspection only.
- Obtain explicit authorization for staging, commits, pushes, pull requests, other hosted mutations, release dispatch, and publication. Local deliverables authorize none of these operations. Skills and workflows cannot expand authorization.
- Preserve unrelated work.
- Use credentials and run opt-in live checks only within approved scope.
- Use `pnpm` for repository work.
- Edit maintained source, not generated output. Executable files own commands, versions, exports, and configuration.
- Keep `AGENTS.md` and `docs/**` agent-only. Human documentation must remain self-contained and must not direct readers to these files.

## Read before acting

Read the applicable owner before editing, reviewing, or investigating its subject. Combine routes when a task crosses boundaries. Use the [documentation index](docs/index.md) when the owner is unclear.

| Task                                                                  | Read                                                                                            |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Setup, dependencies, standard checks, or PR procedure                 | [CONTRIBUTING.md](CONTRIBUTING.md)                                                              |
| Package, rule, build, or shared action changes or validation          | [Development reference](docs/reference/development.md) and [Verification](docs/verification.md) |
| Agent instructions or documentation structure                         | [Documentation instructions](docs/AGENTS.md)                                                    |
| Vocabulary or architectural decisions                                 | [Domain guidance](docs/domain.md)                                                               |
| Issues, labels, or other tracker work                                 | [Issue tracker](docs/issue-tracker.md)                                                          |
| Release preparation, publication, recovery, or repository protections | [Release procedure](docs/how-to/release-package.md)                                             |

For Matt Pocock skills, use `docs/domain.md`, `docs/issue-tracker.md`, and `docs/triage-labels.md` instead of their corresponding `docs/agents/` paths.

## Verification

Before selecting or reporting checks, read [Verification](docs/verification.md). It owns consumer-specific evidence and the limits of local checks; executable files own the commands.

## Completion

Report changed behavior, checks actually run and their results, and omitted or blocked checks with reasons. Distinguish local evidence from hosted or installed-consumer evidence.
