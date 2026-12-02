# Knowledge maintenance

Treat repository documentation as a maintained model of the implementation, not an archive of AI conversations.

## Source-of-truth hierarchy

Prefer, in order:
1. Current implementation and executable configuration.
2. Tests, constraints, build scripts, and measured tool outputs.
3. Accepted requirements and recorded engineering decisions.
4. Existing documentation.
5. Agent recollection or conversational summaries.

When sources conflict, surface the conflict instead of silently choosing a convenient version.

## Update policy

- Update architecture docs when boundaries, interfaces, or important flows change.
- Add decision records for consequential choices that future maintainers may revisit.
- Add learning notes only when they preserve reusable understanding.
- Avoid duplicate docs, stale snapshots, and commit-by-commit diaries.
- Keep history in Git; use Markdown to explain meaning and current understanding.
- Preserve human-authored wording and unrelated changes.

## Suggested decision record

For a consequential decision, capture:
- Context and constraints.
- Decision.
- Alternatives considered.
- Consequences and trade-offs.
- Status (proposed, accepted, superseded).
