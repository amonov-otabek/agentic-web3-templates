# Feature 07 — Security Review

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-02 … FEAT-06 (everything being reviewed)
- App: `solidity-foundry`
- Contract: not needed (review and documentation — no on-chain interface of its own)

> Build it with "build FEAT-07"; `/review 07` records what works. Output in `security/` and `context/memory/decisions.md`.
> This is not an audit. It prepares the package an independent auditor starts from.

## Goal

Every Slither finding is fixed or explicitly accepted by the developer, every locked invariant
has a test, every contract has a written threat list, and the pre-audit package is ready — so
the developer can hand the exact commit to an auditor.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Slither triage: `slither . --fail-medium` exits 0; every high / medium finding is fixed, or accepted by the developer with an entry in `context/memory/decisions.md` and a named `slither-disable-next-line <detector>` comment; low / informational findings are listed with a one-line disposition each.
- [ ] Invariant completeness: every row of `context/storage.md` → Invariants registry names an existing `invariant_…` test that passes at the configured runs and depth, and every `### Invariants` statement of every locked feature is in the registry.
- [ ] `security/threats.md` has one section per contract: assets at risk, actors and roles, each external function with what a hostile caller, token, or block producer could try, and the rule or test that stops it.
- [ ] Every rule in `context/security-rules.md` is checked against `src/` and the result is a table (rule → holds / not applicable / finding); each finding is a bug in `context/bugs.md`.
- [ ] Privileged-function inventory: every role-gated function, its role, the holder kind and what a compromised holder could do — matching `context/api-context.md` and `forge inspect <Contract> methodIdentifiers` with nothing missing.
- [ ] Pre-audit package in `security/audit-package.md`: commit hash, scope (files + line counts), compiler settings, how to build and test, coverage and gas reports, the invariants registry, known issues and accepted findings, deployment and upgrade plan.

## Contract

Not an on-chain interface. See `context/security-rules.md`.

## Notes

### Rules

- A gate-green or reviewed contract is never called "audited" or "safe". The audit line in `context/progress-tracker.md` is edited only by the developer.
- Accepting a finding is a developer decision, asked with options and a recommendation.
- Low coverage or a missing invariant found here is a bug against the owning feature, fixed there.

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
