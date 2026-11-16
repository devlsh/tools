# Documentation instructions

Maintain the repository's agent documentation with one owner for each instruction and explicit reading routes.

## Placement

- Keep authority, repository defaults, task routes, and completion requirements in root [AGENTS.md](../AGENTS.md).
- Keep this directory agent-only. Keep human-facing procedures in CONTRIBUTING and public behavior and examples in the root and rule-group READMEs.
- Use [index.md](index.md) for canonical-document discovery, [domain.md](domain.md) for vocabulary and decision routes, [verification.md](verification.md) for verification policy, and [issue-tracker.md](issue-tracker.md) for tracker operations.
- Place task procedures under `how-to/`, lookup material under `reference/`, worked learning experiences under `tutorials/`, and reasoning under `explanation/`. Keep these directories flat. Use lowercase kebab-case filenames: verb phrases for procedures and tutorials, subjects for reference and explanation.
- Treat `research/` and `plans/` as unmanaged. Keep their root ignore entries effective; standardization must not inspect or reorganize their contents.
- Add subtree `AGENTS.md` files only for meaningful requirements local to an existing subtree, and route to them from the root.

## Canonical content

- Shared contributor procedures belong in CONTRIBUTING; release operations belong in [the release procedure](how-to/release-package.md). Link to the owner rather than copy its procedure.
- Executable files own commands, versions, exports, and configuration. Document nonobvious constraints and evidence requirements rather than duplicate inventories.
- Keep resolved vocabulary and qualifying architectural decisions at the locations described in [domain.md](domain.md). Do not create empty glossaries or decision records.
- Keep public examples self-contained. Include the shared action's public example when its contract changes.

## Writing rules

- Give each document one descriptive H1 and a short purpose statement. Preserve its canonical section structure and use H3 headings for detail.
- Make each reading route name its owner and the task that requires it.
- When moving or merging guidance, preserve every obligation and exception, repair incoming paths and anchors, and remove the obsolete file without a forwarding copy.
- Keep approval and privacy guards available before the action they protect. Surface conflicting authority or uncertain facts for a decision.
- Write usable repository-local guidance. Do not require private authoring tools or services that repository readers are not guaranteed to have.

## Verification

Check each changed document's complete content, local paths and anchors, incoming references, and commands or factual claims against their executable owners. Confirm that the reading routes still reach all required guidance before the affected action. Check incoming links from human documentation without moving agent-only policy into those documents. Follow [verification.md](verification.md) for reporting limits.
