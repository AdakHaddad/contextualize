# Migration guide: <from> → <to>

- **Date:** YYYY-MM-DD
- **Verified against:** <commit SHA of target state>
- **Status:** <planned / in-progress / complete / rolled-back>
- **Rollback plan:** <link or summary>

## Motivation
Why migrate: technical debt, vendor deprecation, scaling, security, cost, feature enablement.

## Scope
What is migrating: services, databases, schemas, APIs, infrastructure, client libraries.

## Out of scope
What explicitly will NOT change in this migration.

## Strategy
- **Pattern:** <big-bang / strangler-fig / parallel-run / blue-green / canary / feature-flag>
- **Phases:** numbered, with entry/exit criteria for each.
- **Data migration:** approach (dual-write, backfill, CDC, snapshot), validation, rollback.

## Compatibility matrix
| Component | Before | During | After |
|---|---|---|---|
| API v1 | ✅ | ⚠️ deprecated | ❌ |
| API v2 | ❌ | ✅ | ✅ |
| Client SDK 1.x | ✅ | ⚠️ | ❌ |
| Client SDK 2.x | ❌ | ✅ | ✅ |

## Phase details

### Phase 1: <name>
- **Goal:** <what completes this phase>
- **Changes:** <files, infra, config>
- **Verification:** <tests, checks, metrics>
- **Rollback:** <specific steps>
- **Go/no-go criteria:** <measurable>

### Phase 2: <name>
...

## Risk assessment
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Data loss | Low | Critical | Dual-write verification, point-in-time recovery |
| Downtime | Medium | High | Blue-green, canary, feature flags |
| Performance regression | Medium | Medium | Load test each phase, compare baselines |

## Communication plan
- Internal: teams, dates, slack channels, on-call.
- External: customers, partners, deprecation notices, documentation updates.

## Verification checklist
- [ ] All automated tests pass in staging
- [ ] Load test meets SLOs
- [ ] Data integrity verified (counts, checksums, sampling)
- [ ] Rollback tested and timed
- [ ] Monitoring/alerting updated for new stack
- [ ] Runbooks updated
- [ ] Deprecation notices sent (if external)

## Post-migration
- Cleanup tasks (old code, infra, secrets).
- Retrospective: what went well, what to improve.
- Update architecture docs and decision records.
