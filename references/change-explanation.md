# Change explanation

Explain meaningful changes from the actual diff and surrounding implementation.

## Questions to answer

1. What user, system, or engineering problem motivated the change?
2. What behavior changed—and what intentionally did not change?
3. Which files, modules, interfaces, and dependencies are affected?
4. How does the new or modified behavior execute?
5. Why was this approach selected? What alternatives or trade-offs matter?
6. What could regress?
7. What checks were run, and what do their results establish?

## Diff discipline

- Inspect the complete relevant diff, not just the commit message.
- Distinguish added behavior, removed behavior, refactoring, and generated files.
- Do not infer intent solely from code; use issue, requirement, discussion, or ask if intent is unclear.
- Mention unrelated changes only when they affect risk or review.

## Report size

A one-file change may need a few bullets. A cross-cutting architectural change may need a structured walkthrough and durable record. Match detail to complexity and future maintenance value.
