# Feature 08 — Contracts Testing

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01 … FEAT-07 (every contract that gets tested)
- App: `solidity-foundry`
- Contract: not needed (test suite)

> Source of truth for the test suite. Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

A self-contained test suite in `test/` covering every contract with unit, fuzz and invariant
tests, plus fork tests against the target chains at a pinned block, with coverage and gas
tracked and wired into CI.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly: root `Main.t.sol`, `App.t.sol`, `Setup.sol`, `Helpers.sol`, one mirrored `<Name>.t.sol` per source file, `invariant/` with handlers, `fork/`; no `.t.sol` outside `test/`, no `test/fuzz/` folder, no test importing another test.
- [ ] `Setup.sol` makes the suite self-contained: `forge test --no-match-path "test/fork/**"` passes on a clean checkout with no `.env` and no RPC.
- [ ] Every contract in `src/` has unit tests for each external function: the happy path, every custom error it can raise (matched by selector and arguments), every event (`vm.expectEmit`) and an unauthorised caller for every role check.
- [ ] Every function with numeric input has a `testFuzz_…` property test using `bound`; the configured `[fuzz] runs` is in `foundry.toml` with no `seed` in the default profile (only the gas snapshot commands pass `FOUNDRY_FUZZ_SEED`) and no bound was narrowed to hide a failure.
- [ ] Invariant suites (`forge test --match-path "test/invariant/**"`) cover every row of the Invariants registry through handlers with several actors, at the configured `[invariant] runs` and `depth`; the handler call summary shows every handler function was exercised.
- [ ] Fork tests (`forge test --match-path "test/fork/**"`) run the main flows against each target chain with `vm.createSelectFork` at a pinned block, using the real token / oracle addresses the product depends on; `App.t.sol` covers the same flows locally.
- [ ] Coverage of `src/` from `forge coverage` meets the line and branch thresholds in `context/architecture.md` and the numbers are in the report; the Gas snapshot check command passes against the committed `.gas-snapshot`; CI runs both exactly as `context/architecture.md` → Commands writes them.

## Contract

See `context/architecture.md` → Test structure.

## Notes

### Rules

- A fuzz or invariant counterexample is a bug with its failing input recorded, never a reason to lower runs or narrow bounds.
- `.gas-snapshot` is updated only with developer approval; a regression above tolerance is surfaced, not auto-accepted.
- Fork tests need the developer's RPC URL in env; without it they are reported as not run, never as passed.

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
