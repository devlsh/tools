# Verification

Select evidence for each affected consumer and report what local checks cannot prove.

## Select checks

Use [package.json](../package.json) for available checks and [CONTRIBUTING](../CONTRIBUTING.md) for setup, standard-check, snapshot, Oxlint consumer-validation, and imported-test procedures. Identify affected consumers using the [development reference](reference/development.md) before selecting focused checks.

| Affected surface                  | Required evidence                                                                                                                                                                   |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Oxlint rule or preset behavior    | Follow the Oxlint consumer-validation and imported-test policy in CONTRIBUTING.                                                                                                     |
| Ast-grep rule behavior            | Follow CONTRIBUTING's fixture and snapshot procedure. Also check relevant TypeScript/TSX companion rules and included/excluded file paths.                                          |
| Ast-grep directories or packaging | Pack and install into an isolated consumer with real files. Verify selected `ruleDirs`, file scope, diagnostics, and fixes. Native fixtures do not prove installed path resolution. |
| Module exports or build output    | Verify affected imports, plugin resolution, and declarations from a packed, installed consumer. Source-local checks do not prove the published module layout.                       |
| Shared action or workflow         | Check inputs, outputs, and caller compatibility. Package checks do not execute GitHub Actions.                                                                                      |
| Agent documentation               | Check complete affected content, paths, anchors, incoming references, canonical ownership, and factual claims against maintained sources.                                           |

For release and protection operations, also follow the evidence gates in the [release procedure](how-to/release-package.md).

## Run checks

Select focused checks from the package scripts during development and complete CONTRIBUTING's standard checks before closeout. Scope automatic fixes and formatting to authorized files.

The repository loads its source Oxlint preset, but that preset resolves its plugin through the package export in `dist`. Use the build-backed lint scripts after plugin edits; a direct Oxlint run can load stale output.

The standard checks exclude `src/oxlint/anti-slop/**` from linting, formatting, and repository ast-grep scanning. Those files remain typechecked. A passing check does not cover these excluded surfaces. Use the formatter configuration and ignore rules to determine formatting scope; do not assume that all hidden directories are excluded.

## Report results

Use the completion contract in root [AGENTS.md](../AGENTS.md#completion). Identify the consumer and revision covered by each check. Report hosted execution as unverified unless an authorized run covers the change; distinguish local, packed-consumer, and published-artifact evidence.
