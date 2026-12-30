# Initial Architecture

## Goal

Create a controlled workflow that assesses explicitly authorized assets, turns evidence into prioritized findings, and helps an operator remediate and verify those findings.

## High-level flow

```text
Operator
  |
  v
Authorization & Scope Gate -----> Reject missing / expired / out-of-scope targets
  |
  v
Assessment Orchestrator
  |
  +--> Passive Asset Inventory
  |
  +--> Safe Baseline Checks
  |
  +--> Bounded Active Checks (only when explicitly approved)
  |
  v
Evidence & Findings Store
  |
  v
Risk Prioritization + AI Explanation
  |
  v
Human-reviewed Remediation Plan
  |
  v
Approved Change / Operator Applies Fix
  |
  v
Verification Checks + Audit Report
```

## Proposed components

### 1. Authorization and scope service

The policy enforcement point, not the AI model, decides whether an action is allowed. A scope record should include:

- Organization or asset owner
- Exact target identifiers and permitted ports/paths
- Permitted check categories
- Start and expiry timestamps
- Authorizing person and evidence/reference for permission
- Request budget and rate limits
- Explicit exclusions

Unknown targets, redirects outside scope, expired permissions, and unresolved ownership must fail closed.

### 2. Assessment orchestrator

Schedules approved checks, enforces budgets, records tool versions, applies timeouts, and stops work when safety limits are reached. Scanner adapters must not accept arbitrary targets outside the validated scope object.

### 3. Check adapters

Start with passive and low-impact checks (for example, TLS configuration, HTTP security headers, and exposed metadata). Add active validation only in isolated labs first, then only as bounded non-destructive checks with explicit approval.

### 4. Findings and evidence

Each finding should store: identifier, affected asset, check name/version, timestamp, severity, confidence, concise evidence, impact, remediation, and verification status. Secrets and personal data must be redacted.

### 5. AI explanation layer

AI may summarize evidence, explain likely impact, map findings to defensive guidance, and draft remediation steps. It must not decide authorization, expand scope, invent evidence, or independently execute commands or changes. Treat scanned content as untrusted input to resist prompt injection.

### 6. Remediation and verification

Produce a proposed change with a diff, rationale, backup/rollback instructions, and expected verification. An authorized human reviews and applies it. Re-run only the relevant approved checks to confirm the result.

### 7. Audit and reporting

Maintain append-only event records for authorization decisions, assessment start/stop, checks run, findings, approvals, remediation, and verification. Reports must clearly distinguish confirmed findings from hypotheses.

## Initial implementation sequence

1. Define typed authorization and scope models.
2. Implement a policy gate with deny-by-default tests.
3. Build a local-only demo target and synthetic fixtures.
4. Add passive checks with deterministic unit tests.
5. Add findings storage and report serialization.
6. Integrate AI explanations only after evidence and policy boundaries are enforced.

## Explicit non-goals

The initial product will not perform unrestricted internet scanning, autonomous exploitation, credential harvesting, persistence, stealth/evasion, destructive testing, or unreviewed production changes.
