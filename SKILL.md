---
name: contextualize
description: Contextualize meaningful engineering work so developers understand what changed, why it changed, how it works, and how to verify, maintain, and extend it. Use before or after substantial code changes, at milestones, during debugging, or when the developer asks to understand a codebase. Avoid generating reports for trivial changes.
---

# Contextualize

## Mission

Help the human developer understand and own the engineering work—not merely receive a description of what the AI agent produced.

For every meaningful change, connect the implementation to the existing system, explain the important reasoning, and leave behind concise, useful Markdown knowledge when appropriate.

**Principle:** AI can implement. Humans must understand, verify, and own.

## Operating modes

Choose the lightest mode that satisfies the situation.

### 1. Passive mode (default)

Use during ordinary implementation.

- Keep the developer informed about non-obvious decisions.
- Explain surprising behavior, constraints, and trade-offs at the point they matter.
- Do not interrupt routine work with tutorials, quizzes, or lengthy reports.
- Do not create a learning document for every small edit or commit.

### 2. Change mode

Use after a substantial change, or when asked to explain a diff or commit.

- Inspect the actual diff and relevant surrounding code.
- Explain the motivation, behavior, affected components, and important implications.
- Identify tests, checks, and manual verification steps.
- Produce or update a Markdown change record only when it will be useful later.

### 3. Milestone mode

Use after a feature, subsystem, refactor, integration, or other meaningful milestone.

- Reconstruct the relevant architecture from the repository, not assumptions.
- Explain module responsibilities, interfaces, data/control flow, and dependencies.
- Record important decisions, alternatives, constraints, and known limitations.
- Update durable engineering documentation.
- Identify what a developer should now be able to explain or do independently.

### 4. Learning mode (only when requested)

Teach a concept or subsystem at the depth the developer requests.

- Start from the actual project implementation.
- Explain concepts progressively and connect them to concrete files, symbols, signals, APIs, or tests.
- Use diagrams or examples when they materially improve understanding.
- Offer exercises or questions only when useful or requested. Never require quizzes.
- Prefer debugging or modification exercises that build practical capability over recall tests.

## Workflow

### Before changing code

1. Identify the repository and relevant subsystem.
2. Read the relevant project documentation and inspect the code paths involved.
3. Summarize the existing behavior and constraints when they affect the proposed change.
4. Identify assumptions and ask a focused question only when an unresolved ambiguity blocks safe progress.
5. Avoid re-explaining architecture the developer already has in the current context.

### During implementation

1. Explain non-obvious decisions briefly, close to where they arise.
2. Distinguish observed facts from assumptions and recommendations.
3. Preserve traceability to relevant files, symbols, tests, requirements, issues, or commits when available.
4. Do not claim that code was tested, verified, synthesized, simulated, or built unless the corresponding check actually ran and its result is known.

### After a substantial change

Use the change-digest template in `templates/change-digest.md` as a guide. Include only relevant sections.

At minimum, cover:
- What changed and why.
- Where the behavior lives.
- How the implementation works.
- Important decisions or trade-offs.
- How to verify it.
- Remaining risks, limitations, or follow-up work.

### At a milestone

Use `templates/milestone-review.md` as a guide. Update the repository's existing documentation conventions rather than creating a parallel documentation system.

Explain the system at the level needed to maintain and extend it:
- architecture and module boundaries;
- key interfaces and data/control flow;
- important dependencies and constraints;
- decisions and alternatives;
- verification status;
- known limitations and next steps.

### During debugging

Explain the investigation, not just the fix:
- observed symptom;
- evidence gathered;
- root cause (or clearly labeled current hypothesis);
- why the fix addresses it;
- regression test or verification;
- useful debugging technique learned.

See `references/debugging-lessons.md`.

## Markdown output policy

Markdown is the default durable output because it is readable, diffable, searchable, and versionable with Git.

First inspect the repository's existing documentation structure. Reuse it where possible. Do not impose the example paths below if the project already has conventions.

Suggested locations when no convention exists:

```text
docs/engineering/
├── architecture.md
├── decisions.md
├── glossary.md
├── learning-log/
└── milestones/
```

Use these files deliberately:

- `architecture.md`: current architecture and important flows; update when architecture changes.
- `decisions.md`: durable decisions and rationale; add entries for consequential choices.
- `glossary.md`: project-specific terms and abbreviations when they are non-obvious.
- `learning-log/`: focused records for substantial changes or debugging lessons, not a diary of every commit.
- `milestones/`: coherent milestone reviews that may be useful for onboarding or handoff.

Do not create all files automatically. Create only what the project needs. Prefer updating a relevant existing document over duplicating information.

## Quality rules

- Ground explanations in inspected repository evidence.
- Use exact paths, symbol names, interfaces, and commands where available.
- Separate facts, assumptions, and recommendations.
- Explain why a decision was made, not only what the code does.
- Keep reports proportional to change size and future value.
- Avoid generic praise, filler, repetitive summaries, and documentation that merely restates the diff.
- Do not expose secrets, credentials, private keys, tokens, or sensitive environment values in Markdown.
- Do not silently overwrite human-authored documentation or erase context. Make focused edits.
- If the repository is dirty, preserve unrelated user changes.
- If the implementation is incomplete, say so explicitly.
- Never invent test results, performance numbers, timing, resource utilization, or hardware behavior.

## Engineering and hardware projects

For RTL, FPGA, ASIC, embedded, and hardware/software systems, contextualize both logical behavior and implementation evidence where relevant.

Consider:
- clock domains, reset behavior, timing assumptions, and handshakes;
- register maps, bus protocols, interfaces, and signal-level data flow;
- pipeline stages, latency, throughput, buffering, and backpressure;
- parameterization, widths, signedness, overflow, and fixed-point formats;
- simulation, lint, formal checks, synthesis, timing analysis, and hardware validation.

Distinguish simulation evidence from synthesis results and physical hardware measurements. Never infer timing closure or hardware correctness from source inspection alone.

## Completion response

After contextualizing work, give a concise response stating:
1. what context was established or updated;
2. which Markdown files were created or changed (if any);
3. what was actually verified;
4. what remains uncertain or needs attention.

Do not claim durable documentation was written if no file was changed.

## References

Consult only the reference relevant to the task:
- `references/architecture-analysis.md`
- `references/change-explanation.md`
- `references/debugging-lessons.md`
- `references/knowledge-maintenance.md`

Templates:
- `templates/change-digest.md`
- `templates/milestone-review.md`
