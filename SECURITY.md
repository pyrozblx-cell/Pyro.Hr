# Security Policy

## Intended use

Pyro.Hr is designed for defensive security assessment of systems that the operator owns or is explicitly authorized in writing to test.

## Non-negotiable safeguards

- Deny by default when target authorization or scope is missing, expired, ambiguous, or invalid.
- Restrict every assessment to an explicit allowlist of hosts, ports, paths, and test types.
- Resolve and validate target addresses before testing; prevent scope bypass through redirects, DNS changes, or alternate host representations.
- Apply conservative timeouts, concurrency limits, request budgets, and rate limits.
- Start with passive checks. Active checks must be documented, bounded, and non-destructive.
- Never include exploit chaining, persistence, stealth, credential theft, destructive payloads, or uncontrolled arbitrary command execution.
- Require human review for remediation and any change to a target system.
- Redact credentials, tokens, personal data, and other secrets from logs and reports.
- Keep an audit trail of authorization, scope, operator, test actions, and results.

## Reporting a vulnerability

Do not publish details of an exploitable vulnerability before the affected maintainers have had a reasonable opportunity to investigate and remediate it. For vulnerabilities in this repository, use GitHub's private vulnerability reporting feature if enabled; otherwise contact the repository owner privately.

Include the affected version or commit, impact, safe reproduction steps using a local test environment, and suggested remediation. Do not include real users' data or live credentials.

## Scope

This policy applies to the Pyro.Hr codebase, its development environment, and its documented integrations. It does not grant permission to test any third-party system.
