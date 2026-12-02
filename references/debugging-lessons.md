# Debugging lessons

Structure lives in `templates/debug-lesson.md`. This file covers when and how to capture one.

## When to write a lesson file

Write one only if at least one holds:
- the root cause was non-obvious or took a real investigation;
- the failure pattern is likely to recur in this codebase;
- the fix relies on an invariant a future maintainer could easily break.

Otherwise explain it in chat and stop. Do not turn every transient error into permanent documentation.

## Honesty rules

- Mark root cause as **confirmed** (reproduced, fix removed it, regression check added) or **hypothesis**. Never present a hypothesis as settled.
- Record only commands, traces, logs, or experiments actually performed.
- State plainly if the fix was not independently verified.
- Redact secrets and machine-specific sensitive values.
