# Domain guidance

Route vocabulary and architectural decisions without duplicating definitions or decision bodies.

## Vocabulary

No repository glossary is established. Use the public contracts and maintained source for current terminology. Resolve domain terms with the user before creating a glossary; package directories alone do not establish separate domain contexts.

After the first term is resolved in a single context, place its definition in root `GLOSSARY.md` and link it here. If multiple domain contexts are confirmed, use root `GLOSSARY-MAP.md` to route their context-local glossaries instead of a root glossary.

## Architectural decisions

No ADR collection is established. Read the relevant maintained implementation and configuration before proposing an architectural change.

Record a decision under `docs/adr/` only when it has meaningful reversal cost, is surprising without context, and involves a real trade-off among alternatives. Obtain the required approval before recording or changing the decision. Link accepted records here; do not infer historical decisions, dates, or acceptance from the current implementation.
