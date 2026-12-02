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
- Add decision records (`templates/decision-record.md`) for consequential choices future maintainers may revisit.
- Add lesson/learning notes only when they preserve reusable understanding.
- Avoid duplicate docs, stale snapshots, and commit-by-commit diaries.
- Keep history in Git; use Markdown for meaning and current understanding.
- Preserve human-authored wording and unrelated changes.

## Freshness

- Every architecture doc, milestone review, and change digest carries a commit anchor (`Verified against`).
- When touching a subsystem, re-check the nearby doc against the code. If it is stale, fix it or flag it in the completion response; never leave known-stale docs unmentioned.
- Mark superseded decisions as superseded and link the replacement; do not delete them.
