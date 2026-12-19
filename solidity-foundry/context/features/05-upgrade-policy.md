# Feature 05 — Upgrade Policy

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-02 (access control), FEAT-03, FEAT-04 (the contracts the policy applies to)
- App: `solidity-foundry`
- Contract: pending

> Build it with "build FEAT-05"; `/review 05` records what works. The decision lives in `context/storage.md`; code in `src/`, `script/Upgrade<Name>.s.sol`, tests at the mirrored path in `test/`.

## Goal

The immutable-vs-UUPS decision is recorded once and enforced: either the contracts provably
have no upgrade path, or upgrades are role-gated, storage-safe, scripted and tested.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The decision (immutable or UUPS, per contract) and its reason are recorded in `context/storage.md` → Chains and upgradeability and in `context/architecture.md`; the storage layout of every deployable contract is recorded from `forge inspect <Contract> storageLayout`.
- [ ] Immutable contracts: no proxy, no initializer, no `delegatecall` and no `selfdestruct` in `src/` (proven by Slither and a grep in the review); configuration is constructor-only.
- [ ] UUPS contracts: built on OpenZeppelin `Initializable` + `UUPSUpgradeable` behind `ERC1967Proxy`; the constructor calls `_disableInitializers()`; tests prove `initialize` cannot be called on the implementation or twice on the proxy (`InvalidInitialization()`).
- [ ] UUPS contracts: `_authorizeUpgrade` is gated by the locked role; tests prove an unauthorised `upgradeToAndCall` reverts and an authorised one keeps every stored value.
- [ ] Storage-layout gate: the current `forge inspect <Contract> storageLayout` is diffed against `context/storage.md` — only appended slots pass; a reorder, retype or removal fails the review and is recorded as a bug.
- [ ] `script/Upgrade<Name>.s.sol` deploys the new implementation and calls `upgradeToAndCall`; it runs against local `anvil` and as a fork simulation, and the Upgrade history in `context/storage.md` has its entry template.

## Contract

Draft material for `/contract 05` — not locked.

### Functions

- UUPS only: `initialize(...)` — once, sets every role; `upgradeToAndCall(address newImplementation, bytes data)` — upgrader role; emits `Upgraded(implementation)`.

### Roles

- `UPGRADER_ROLE` (UUPS only) — holder: TBD (multisig, with a timelock: open question).

### Invariants

- INV: the implementation contract cannot be initialized.
- INV: an upgrade never changes the slot, offset or type of an existing variable.

### Storage

- Append-only. OpenZeppelin upgradeable bases use ERC-7201 namespaces — listed by name in `context/storage.md`.

### Open questions for the developer

- Immutable or UUPS — per contract? (Recommended: immutable unless there is a named reason to upgrade.)
- Who holds the upgrader role; is there a timelock?

## Notes

### Rules

- Changing the decision after a deploy breaks storage — it is locked once at `/setup`.
- An upgrade on a public network is run by the developer; the agent prepares the simulation, the storage diff and the command.
- Capabilities for the path not chosen are closed by the developer as not applicable (reworded at `/setup`), never ticked.

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
