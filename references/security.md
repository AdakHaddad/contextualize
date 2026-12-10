# Security-focused contextualization

For authentication, authorization, cryptography, secrets, compliance, and threat modeling.

## Consider

- threat model: assets, trust boundaries, attack surface, STRIDE;
- authentication: MFA, passkeys, SSO, session management, token rotation;
- authorization: least privilege, zero trust, policy as code (OPA, Cedar);
- cryptography: algorithms, key management, rotation, HSM, KMS;
- secrets: vault, rotation, injection, scanning, least exposure;
- input validation: sanitization, encoding, parameterized queries, CSP;
- supply chain: SBOM, signing, provenance, dependency scanning (SCA);
- compliance: SOC2, GDPR, HIPAA, PCI-DSS, FedRAMP evidence.

## Evidence classes (never conflate)

| Evidence | Establishes | Does not establish |
|---|---|---|
| Source inspection | intended security controls | bypasses, implementation flaws |
| SAST (Semgrep, CodeQL) | code patterns, known vuln classes | runtime exploitability |
| DAST / fuzzing | runtime input handling | logic flaws, authz bypasses |
| Penetration testing | exploitable findings in scope | full coverage, unknown unknowns |
| Dependency scanning (OSV, Snyk) | known CVEs in deps | malicious code, zero-days |
| Secret scanning | committed secrets | runtime secret leakage |
| Cryptographic review | algorithm choice, key handling | side channels, implementation |
| Compliance audit | control implementation | continuous compliance |

State which class each claim rests on. Never claim "secure" from SAST alone. Never infer runtime security from source inspection. Always label crypto claims with algorithm, key size, and mode.

## Security-specific documentation

- **Threat model**: diagram + STRIDE table, reviewed per release.
- **Security decision record**: for each control, why chosen, residual risk.
- **Incident lesson**: timeline, root cause, detection gap, fix verification.
- **Rotation runbook**: for each secret/key, procedure, verification, rollback.
