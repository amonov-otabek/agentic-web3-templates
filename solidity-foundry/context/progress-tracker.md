# Progress Tracker

Single source of truth for build state. Every stage that changes state updates this file
before finishing. Sessions resume from this file, not from chat history.

---

## Next

> The single next action. Every stage updates this line as its last step.

- Run `/setup`, then `build FEAT-01`.

---

## Features

Statuses: `todo` · `in-progress` · `done` (derived from the capability checkboxes and open bugs).

| Feature | Title | Status | Capabilities ([x]/total) | Open bugs | Updated |
| ------- | ----- | ------ | ------------------------ | --------- | ------- |
| FEAT-01 | Contracts Setup & Scaffold | todo | 0/7 | 0 | 2026-12-19 |
| FEAT-02 | Access Control | todo | 0/5 | 0 | 2026-12-19 |
| FEAT-03 | Core Contract | todo | 0/9 | 0 | 2026-12-19 |
| FEAT-04 | Value Flows | todo | 0/9 | 0 | 2026-12-19 |
| FEAT-05 | Upgrade Policy | todo | 0/7 | 0 | 2026-12-19 |
| FEAT-06 | Deploy Scripts | todo | 0/7 | 0 | 2026-12-19 |
| FEAT-07 | Security Review | todo | 0/6 | 0 | 2026-12-19 |
| FEAT-08 | Contracts Testing | todo | 0/7 | 0 | 2026-12-19 |

---

## Audit (developer-owned — not a checkbox an agent can tick)

Passing every gate is not a security audit. Anything that will hold user funds needs an
independent audit before mainnet. Only the developer edits this line.

- Independent audit: not started — auditor: TBD · scope (commit): TBD · report: TBD · mainnet approved by developer: no

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-19: template created (Solidity + Foundry); every capability starts `[ ]`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
