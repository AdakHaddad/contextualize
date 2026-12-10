# Security review: <component, feature, or change>

- **Date:** YYYY-MM-DD
- **Verified against:** <commit SHA or PR>
- **Reviewer:** <name/role>
- **Classification:** <public / internal / confidential / restricted>

## Scope
What is being reviewed: new feature, dependency upgrade, architecture change, incident follow-up.

## Threat model summary
- **Assets:** <data, keys, tokens, compute, reputation>
- **Trust boundaries:** <network, process, user, admin, third-party>
- **Attack surface:** <endpoints, inputs, integrations, supply chain>
- **STRIDE highlights:** <Spoofing, Tampering, Repudiation, Info Disclosure, DoS, Elevation>

## Security controls in scope
| Control | Implementation | Evidence class | Status |
|---|---|---|---|
| Authentication | | | ✅ / ⚠️ / ❌ |
| Authorization | | | |
| Input validation | | | |
| Output encoding | | | |
| Encryption at rest | | | |
| Encryption in transit | | | |
| Secrets management | | | |
| Audit logging | | | |
| Rate limiting | | | |
| Dependency scanning | | | |

## Findings

### 🔴 Critical
- **Finding:** <description>
  - **Location:** <file:symbol or endpoint>
  - **Impact:** <what an attacker achieves>
  - **Evidence:** <how found: SAST, manual, pen test, etc.>
  - **Remediation:** <specific fix>
  - **Verification:** <how to confirm fixed>

### 🟠 High
...

### 🟡 Medium
...

### 🟢 Low / Informational
...

## Dependency vulnerabilities
| Package | CVE | Severity | Fixed version | Upgrade path |
|---|---|---|---|---|

## Compliance gaps
| Requirement | Standard | Gap | Remediation |
|---|---|---|---|

## Residual risk accepted
| Risk | Rationale | Approved by | Revisit date |
|---|---|---|---|

## Verification performed
- [ ] SAST scan (tool, version, date)
- [ ] Dependency scan (tool, version, date)
- [ ] Secret scan (tool, version, date)
- [ ] Manual code review (scope)
- [ ] Penetration test (scope, date, firm)
- [ ] Threat model review (date, participants)

## Sign-off
- **Reviewer:** <name, date>
- **Engineering lead:** <name, date>
- **Security team:** <name, date> (if required)
