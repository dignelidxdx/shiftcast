# Repository guidance

Before planning or changing a capability, read [`docs/capability-map.md`](docs/capability-map.md). It is the source of truth for stable module IDs, ownership, dependencies, and build order. Keep feature specifications under `docs/spec/<task-name>/` with `functional.md` and `technical.md`, and link them from the map.

Keep changes within an approved feature scope. Preserve the Clean/Hexagonal boundaries and pattern rationales in the relevant technical spec. Update the capability map when ownership or dependencies change. Add patterns and infrastructure only when their concrete purpose and trade-off are documented.

Do not commit credentials, personal environment paths, or local configuration. Run relevant project checks before reporting implementation complete and state exactly which checks ran.
