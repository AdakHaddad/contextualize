# Architecture analysis

Build an evidence-based model of the subsystem relevant to the task.

## Investigation

1. Find the entry point and public interfaces.
2. Trace the main data path and control path.
3. Identify module responsibilities and dependency direction.
4. Inspect configuration, parameters, state, and error handling.
5. Find tests, build scripts, constraints, and integration points.
6. Compare documentation with implementation; report discrepancies.

## Explanation

Prefer a small number of useful views:

- **Context:** what larger system this subsystem belongs to.
- **Boundary:** what it owns and what it expects from neighbors.
- **Flow:** how data and control move through it.
- **State:** what is stored, when it changes, and who owns it.
- **Contracts:** interfaces, invariants, timing, and failure behavior.

Use Mermaid diagrams in Markdown only when they clarify real relationships. Keep them synchronized with the inspected implementation.

## Evidence and freshness

- Attach paths and symbol names to important claims.
- Label inferred behavior as inference. If evidence is missing, say what must be inspected or tested next.
- End architecture docs with `Verified against: <commit SHA or working-tree state>, <date>`.
- When updating an existing architecture doc, check each claim you keep against the current code; do not assume old text is still true.
