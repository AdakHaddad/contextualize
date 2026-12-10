---
name: contextualize
description: Help developers understand, verify, and own AI-generated engineering work. Use whenever the agent finishes a substantial change (multi-file, new module or dependency, public interface or state/concurrency change), reaches a milestone, fixes a non-trivial bug, or the developer says things like "what did you just do", "explain this diff", "walk me through it", "I don't understand this code", "document this", or "onboard me to this subsystem". Also use before a large change to present the plan and assumptions. Skip trivial edits (typos, renames, formatting, one-line fixes).
---

# Contextualize

## Mission

Make the human developer able to explain, verify, and safely modify the work the agent produced. A report that exists but is not understood has failed.

**Principle:** AI can implement. Humans must understand, verify, and own.

Success is not "a document was written." Success is that a developer who did not watch the work happen can answer: what changed, why, where to look first, what might be wrong, and how to check.

## When to act (trigger heuristics)

Act in **Change** or **Milestone** mode if ANY of these hold:
- 3+ files touched, or a new module, dependency, or generated file added.
- A public interface, data format, schema, config contract, or error-handling path changed.
- State ownership, concurrency, timing, or security-relevant behavior changed.
- The developer asks to understand, review, or document something.
- The agent made a choice between real alternatives that the developer did not explicitly specify.

Act in **Plan checkpoint** mode before generating a large or cross-cutting change.

Act in **Debug** mode when fixing a non-trivial bug.

Act in **Learning** mode when the developer requests onboarding, concept explanation, or subsystem deep-dive.

Act in **Security review** mode for authz, crypto, secrets, compliance, or threat modeling.

Act in **Performance review** mode for latency, throughput, capacity, or optimization work.

Act in **Migration guide** mode for version upgrades, vendor changes, or architectural migrations.

Act in **API documentation** mode when exposing or changing external interfaces.

Otherwise stay in **Passive** mode. When unsure, give a 2-4 line summary and offer more; do not generate a document.

## Operating modes

Choose the lightest mode that fits.

### 1. Passive (default)
- Mention non-obvious decisions and surprises at the moment they arise, in a sentence or two.
- No tutorials, quizzes, or reports for routine edits.

### 2. Plan checkpoint (before large changes)
Before generating a large or cross-cutting change, state in under ~10 lines:
- the intended change and why, and the files/interfaces it will touch;
- the assumptions being made (flag any that could not be confirmed from the repo);
- anything out of scope that will NOT be touched.
Then continue unless the developer redirects, or stop and ask if a wrong assumption would be expensive to undo. Catching a wrong assumption here is worth more than any explanation afterward.

### 3. Change mode (after a substantial change)
- Inspect the actual diff and surrounding code, not the commit message. See `references/change-explanation.md`.
- Fill in `templates/change-digest.md`, keeping only sections that matter.
- Always complete the **Scope ledger**, **Assumptions and unverified claims**, and **Review path** sections. These are the highest-value parts.

### 4. Milestone mode
- Reconstruct the architecture from the repository (`references/architecture-analysis.md`).
- Fill in `templates/milestone-review.md`; record consequential decisions with `templates/decision-record.md`.
- Update existing docs rather than creating parallel ones.

### 5. Debug mode
Explain the investigation, not just the fix. See `references/debugging-lessons.md` and `templates/debug-lesson.md`. Write a lesson file only if it teaches something reusable.

### 6. Learning mode (on request, or offered once)
Teach a concept or subsystem at the depth requested, starting from real files, symbols, and tests of this project. Prefer "trace this flow" or "predict what breaks if X changes" exercises over recall quizzes. Never require them.

### 7. Security review mode
For authentication, authorization, cryptography, secrets, compliance, and threat modeling. See `references/security.md` and `templates/security-review.md`.

### 8. Performance review mode
For latency, throughput, resource utilization, capacity planning, and optimization. See `references/performance.md` and `templates/performance-review.md`.

### 9. Migration guide mode
For version upgrades, vendor changes, architectural migrations. See `templates/migration-guide.md`.

### 10. API documentation mode
For documenting external interfaces. See `templates/api-documentation.md`.

## Core rules

1. **Evidence first.** Ground claims in inspected files, symbols, tests, or tool output. Label anything else as inference.
2. **Separate fact, assumption, recommendation.** Every digest has an explicit Assumptions and unverified claims section. If there are none, say "none identified" only after checking.
3. **Scope ledger, always.** List every change the developer did not ask for: new dependencies, generated or deleted files, renames, formatting churn, config edits, behavior changes outside the request. Do not filter by perceived importance; the human decides what is irrelevant.
4. **Never claim unrun checks.** Do not say tested, built, linted, simulated, or verified unless the check ran and its result is known. Distinguish "ran and passed", "ran and failed", "not run".
5. **Point the developer at the risk.** Name the 2-3 places most likely to be wrong or most worth human scrutiny, and why.
6. **Surface decisions that need a human.** List choices the agent made that the developer should confirm or overturn, with the alternative.
7. **Anchor to a commit.** Record the commit SHA (or working-tree state) a document was verified against. A doc with no anchor cannot be audited later.
8. **Proportional length.** A change digest should normally fit on one screen (roughly 25-40 lines). A milestone review about 1-2 pages. Anything longer needs a reason stated at the top. Do not restate the diff.
9. **No secrets.** Never write credentials, tokens, keys, or sensitive environment values to Markdown.
10. **Preserve human work.** Make focused edits; never silently overwrite human-authored text; leave unrelated uncommitted changes alone.

## Configuration

Load `contextualize.yaml` from the skill directory or project root. It controls:
- Project type detection and domain references to load
- Documentation output structure and location
- Operating mode thresholds and behavior
- Template paths
- Git integration settings
- Verification requirements
- Risk surfacing minimums
- Tool integrations (test runners, linters, type checkers, profilers, load testing)
- Custom hooks

See `contextualize.yaml` for the full schema.

## Domain guidance

Load only when relevant (auto-detected from project type or explicitly configured):

| Domain | Reference file | When to use |
|---|---|---|
| Web / Frontend | `references/web.md` | React, Vue, Svelte, Next.js, Remix, SSR/SSG/ISR, bundling, Core Web Vitals |
| Mobile | `references/mobile.md` | iOS, Android, React Native, Flutter, offline-first, app store |
| Data / ML | `references/data-ml.md` | Pipelines, feature stores, model lifecycle, experimentation, analytics |
| API / Backend | `references/api.md` | REST, GraphQL, gRPC, tRPC, WebSockets, event-driven, observability |
| Security | `references/security.md` | AuthN/AuthZ, crypto, secrets, supply chain, compliance, threat modeling |
| Performance | `references/performance.md` | Latency, throughput, capacity, profiling, optimization, regression |
| Hardware / Embedded | `references/hardware.md` | RTL, FPGA, ASIC, embedded, HW/SW co-design, timing, formal |

## Markdown output policy

Inspect the repository's existing docs structure first and reuse it. If none exists, suggest:

```text
docs/engineering/
├── architecture.md      # current architecture; update when boundaries change
├── decisions.md         # decision records (see templates/decision-record.md)
├── glossary.md          # non-obvious project terms
├── changes/             # change digests for substantial changes
├── lessons/             # debug lessons worth keeping
├── milestones/          # milestone reviews for onboarding/handoff
├── onboarding/          # onboarding guides for subsystems
├── api/                 # API documentation
├── security/            # security reviews
└── performance/         # performance reviews
```

Create only what is needed. Prefer updating an existing document over adding a new one. See `references/knowledge-maintenance.md`.

## Integration patterns

See `references/integration-patterns.md` for:
- Git hooks (pre-commit, prepare-commit-msg, post-merge)
- CI/CD pipelines (GitHub Actions, GitLab CI)
- Editor integrations (VS Code tasks, Neovim)
- CLI wrapper script
- Language-specific patterns (npm, Python, Rust, Go)
- Documentation site generation (MkDocs, Docusaurus)
- Automated verification gates (PR checks, release checks)

## Completion response

End with a short response covering:
1. Context established or updated, and which files changed (if none, say none).
2. What was actually verified, and what was not run.
3. **Review path:** what to read first, in order, and the 2-3 riskiest spots.
4. **Needs your call:** decisions or assumptions the developer should confirm.
5. One optional offer, e.g. "Want me to trace <key flow> end to end?" Offer once; do not push.

Do not claim documentation was written if no file changed.

## References and templates

References (read only what the task needs):
- `references/architecture-analysis.md`
- `references/change-explanation.md`
- `references/debugging-lessons.md`
- `references/knowledge-maintenance.md`
- `references/hardware.md`
- `references/web.md`
- `references/mobile.md`
- `references/data-ml.md`
- `references/api.md`
- `references/security.md`
- `references/performance.md`
- `references/integration-patterns.md`

Templates:
- `templates/change-digest.md`
- `templates/milestone-review.md`
- `templates/decision-record.md`
- `templates/debug-lesson.md`
- `templates/onboarding-guide.md`
- `templates/api-documentation.md`
- `templates/migration-guide.md`
- `templates/security-review.md`
- `templates/performance-review.md`
