# Feature NN — <Title>

<!-- Copy this file to NN-<contract>.md (e.g. 03-staking.md), zero-padded NN matching FEAT-NN.
     Write the Goal and the capabilities (all [ ]), then build it or run /review NN. -->

- Feature ID: FEAT-NN
- Status: todo
- Depends on: FEAT-MM | none
- App: `solidity-foundry`
- Contract: pending
- Out of scope: anything ambiguous you explicitly do NOT want built (and which feature owns it)

## Goal

One or two sentences: who can do what when this feature is done.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Capability name (`functionName(type)`) — what proves it works
- [ ] Another capability — one line each, small enough to build and test on its own

## Contract

The on-chain interface: `### Functions` (signature, who may call it, state it changes, events
emitted, custom errors it reverts with), `### Roles`, `### Invariants` (statements that must
hold after every call — each one becomes an invariant test), `### Storage` (a diff against
`context/storage.md`; append-only when upgradeable), events, custom errors and value flows
(who can move funds, under which condition).

## Notes

Rules and edge cases that remove guesswork: validation, permissions (role), rounding
direction, units and decimals, supported tokens, what must never happen.

## Implementation home

Where the code lives, per `context/architecture.md` (contract, interface, library, script and
test files).

## Check log

<!-- Written by /review. Leave empty. -->
