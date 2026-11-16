# Development reference

Identify maintained sources and consumer contracts before package, rule, build, or shared action work.

## Scope

Read [CONTRIBUTING](../../CONTRIBUTING.md) for setup, dependency approval, standard checks, snapshots, and PR procedure. Inspect each affected implementation, test, configuration, and public usage before editing. Use [Verification](../verification.md) to select evidence for those consumers.

## Reference

| Change                       | Source and contract to inspect                                                                                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Presets or plugins           | [src/oxlint](../../src/oxlint), [src/oxfmt](../../src/oxfmt), and exports in [package.json](../../package.json)                                                                                  |
| Build or package contents    | [tsdown.config.ts](../../tsdown.config.ts), package exports/files/lifecycle scripts, and [root README](../../README.md) consumer examples                                                        |
| Native ast-grep rules        | [ast-grep/rules](../../ast-grep/rules), [ast-grep/tests](../../ast-grep/tests), and [sgconfig.yml](../../sgconfig.yml)                                                                           |
| Shared setup action          | [github/setup/action.yml](../../github/setup/action.yml), callers in [.github/workflows](../../.github/workflows), and the [public action example](../../README.md#nodepnpm-setup-github-action) |
| Upstream-derived plugin code | [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md); for vendored spacing code, also read [UPSTREAM.md](../../src/oxlint/anti-slop/vendor/eslint-stylistic/UPSTREAM.md).                      |

## Constraints

- `dist` is generated. The plugin code under `src/oxlint/anti-slop` is maintained source, including upstream-derived code. Preserve attribution and recorded local adaptations; vendored style is not the convention for new code.
- Native YAML rules ship directly from `ast-grep/rules`. Their directory paths are consumer-facing, not build internals.
