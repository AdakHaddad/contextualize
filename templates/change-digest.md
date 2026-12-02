# Change digest: <short title>

- **Date:** YYYY-MM-DD
- **Commit / PR / issue:** <required; use "uncommitted working tree" if none>
- **Status:** <implemented / partial / blocked>

## Problem and intent
What problem does this address, and what was requested?

## What changed
- <behavioral or structural change>

## Scope ledger (not requested, but changed)
List every change beyond the request: new dependencies, generated/deleted files, renames, formatting churn, config edits. Write "none" only after checking the diff.
- <item> — <why it happened>

## How it works
Relevant execution, data flow, or control flow, with links to exact files and symbols.

## Engineering decisions
- **Decision:** <choice>
  - **Reason:** <why>
  - **Alternative / trade-off:** <what was not chosen, and the cost of this choice>

## Assumptions and unverified claims
What the agent assumed, could not confirm, or did not run. Where is it least confident?
- <assumption or unverified claim>

## Verification
- [ ] <check> — <ran: passed / ran: failed / not run>

## Review path
Read in this order, and focus on the riskiest spots:
1. `<file>` — <why first>
2. `<file:symbol>` — <what to scrutinize and why>

## Needs your call
Decisions the developer should confirm or overturn.
- <decision> — alternative: <option>

## Risks and follow-up
- <regression risk, limitation, or next step>

## What to retain
One or two durable concepts that help a future maintainer.
