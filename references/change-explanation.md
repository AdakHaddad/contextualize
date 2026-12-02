# Change explanation: diff discipline

Structure lives in `templates/change-digest.md`. This file covers how to inspect a change honestly.

## Inspect

- Read the complete relevant diff and the surrounding implementation, not just the commit message or your own memory of what you did.
- Classify each hunk: added behavior, removed behavior, refactor, config, generated file, formatting churn, dependency change.
- Compare the diff to the original request. Anything not asked for goes in the Scope ledger, however small.
- Do not infer intent from code alone; use the issue, requirement, or conversation, or ask.

## Questions the digest must answer

1. What problem motivated the change?
2. What behavior changed, and what intentionally did not?
3. Where does the behavior live (files, symbols, interfaces, dependencies)?
4. How does it execute?
5. Why this approach; which alternatives and trade-offs matter?
6. What could regress, and where is the agent least sure?
7. What checks ran, what did they establish, and what was not run?

## Size

One-file change: a few bullets in chat, usually no file. Cross-cutting change: structured digest, possibly a decision record. Match detail to complexity and future maintenance value, not to how much work the agent did.
