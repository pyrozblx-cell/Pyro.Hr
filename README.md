# Pyro.Hr

**AI-assisted security assessment and defense for systems you are explicitly authorized to test.**

Pyro.Hr is an early-stage cybersecurity project intended to help developers and system owners discover security weaknesses, understand their impact, prioritize fixes, and verify remediation. It is not an unrestricted hacking tool.

> **Project status:** Planning / foundation stage. No production scanner or autonomous remediation capability is claimed to exist yet.

## Product direction

Pyro.Hr will combine an authorized assessment workflow with defensive guidance:

1. **Authorize and scope** — require explicit target ownership or written permission; define exact hosts, applications, and test boundaries.
2. **Discover** — inventory only approved assets and exposed services.
3. **Assess** — run safe, bounded checks before any intrusive validation.
4. **Explain** — describe evidence, impact, confidence, and remediation in understandable language.
5. **Defend** — recommend concrete configuration or code fixes. Changes require operator approval.
6. **Verify** — repeat the relevant checks and record whether the issue is resolved.
7. **Report** — produce an auditable report with scope, timestamps, evidence, and limitations.

## Core principles

- **Authorization first:** no scan starts without a recorded, validated scope.
- **Safe by default:** passive checks first; active checks are bounded, rate-limited, and non-destructive.
- **Human approval:** no autonomous exploitation, persistence, credential harvesting, destructive testing, or production changes.
- **Least privilege:** scanner components receive only the access they need.
- **Evidence over claims:** findings include reproducible evidence and confidence; uncertain results are labelled.
- **Auditability:** record who authorized a test, what was tested, and what actions were taken.
- **Privacy:** avoid collecting secrets and personal data; redact sensitive evidence.

## Planned modules

| Phase | Module | Outcome |
|---|---|---|
| M0 | Project foundation | Architecture, threat model, security policy, contribution rules |
| M1 | Authorization & scope | Explicit target allowlist, ownership/permission record, expiry, deny-by-default |
| M2 | Asset inventory | Safe discovery limited to approved targets |
| M3 | Baseline checks | TLS, headers, exposed metadata, configuration checks |
| M4 | Web assessment | Controlled OWASP-aligned web security checks |
| M5 | API assessment | Authentication, authorization, input-validation and rate-limit checks |
| M6 | Findings engine | Evidence, severity, confidence, deduplication and prioritization |
| M7 | Defense guidance | Specific, actionable remediation recommendations |
| M8 | Approval-based remediation | Reviewable changes, backups and rollback plan |
| M9 | Verification | Re-test fixes and track regressions |
| M10 | Reporting & CI | Signed/auditable reports and safe CI integration |

## Initial technical direction

The stack will be selected and validated incrementally. The current candidate direction is Python, FastAPI, PostgreSQL or SQLite for the first prototype, Docker for isolation, and established security testing tools integrated behind strict scope controls. AI will assist with explanation and prioritization; it will not be trusted to authorize targets or execute unrestricted actions.

## Development approach

- Build a small, testable vertical slice before adding scanners.
- Use local intentionally vulnerable applications and synthetic data for development.
- Keep unit, integration, and safety-policy tests in CI.
- Require explicit approval before any active test against a real system.
- Document supported checks and known limitations.

## Legal and safety boundary

Use Pyro.Hr only on systems you own or have explicit written permission to assess. A public IP address or publicly reachable website is not permission. Do not use this project for unauthorized access, disruption, data theft, stealth, persistence, or evasion.

See [SECURITY.md](SECURITY.md) for the project security policy and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the initial architecture.

## License

No license has been selected yet. Until one is added, all rights are reserved by the repository owner; do not assume the code is licensed for reuse.
