# Feature 05 — Upgrade Policy

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-02 (access control), FEAT-03, FEAT-04 (the contracts the policy applies to)
- App: `solidity-foundry`
- Contract: pending

> Build it with "build FEAT-05"; `/review 05` records what works. The decision lives in `context/storage.md`; code in `src/`, `script/Upgrade<Name>.s.sol`, tests at the mirrored path in `test/`.

## Goal

The immutable-or-UUPS choice made at `/setup` (and already built into FEAT-03 / FEAT-04) is
enforced: either the contracts provably have no upgrade path, or upgrades are role-gated,
storage-safe, scripted and tested. This feature adds the gate, the upgrade script and the
upgrade tests — it never converts a finished contract.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The storage layout of every deployable contract in `context/storage.md` is the current `forge inspect <Contract> storageLayout` output (heading `— built`), with the ERC-7201 namespaces of its OpenZeppelin bases listed by name and tag; the `/setup` choice (immutable or UUPS) is stated per contract in `context/api-context.md` → Contract registry.
- [ ] Immutable contracts: no proxy, no initializer, no `delegatecall` and no `selfdestruct` in `src/` (proven by Slither and a grep in the review); configuration is constructor-only.
- [ ] UUPS contracts: every base is the `contracts-upgradeable` variant, the constructor contains only `_disableInitializers()`, `initialize` calls each `__<Base>_init` once, and the deploy script creates the proxy as `new ERC1967Proxy(impl, abi.encodeCall(<Name>.initialize, (...)))`; tests prove `initialize` cannot be called on the implementation or twice on the proxy (`InvalidInitialization()`) and that the proxy — not the implementation — holds the name, roles and configuration.
- [ ] UUPS contracts: `_authorizeUpgrade` is gated by the locked role; tests prove an unauthorised `upgradeToAndCall` reverts and an authorised one keeps every stored value.
- [ ] Storage-layout gate: the current `forge inspect <Contract> storageLayout` is diffed against `context/storage.md` — only appended slots pass, and the `openzeppelin-contracts-upgradeable` tag in `foundry.lock` is the one recorded there; a reorder, retype, removal or tag change fails the review and is recorded as a bug.
- [ ] `script/Upgrade<Name>.s.sol` deploys the new implementation and, on local `anvil` and in a fork simulation, calls `upgradeToAndCall`; the hand-off for a public network is the implementation deploy command plus the proxy address and the `upgradeToAndCall` calldata for the upgrader multisig — never a `--broadcast` of the upgrade itself; the Upgrade history in `context/storage.md` has its entry template.
- [ ] Fork upgrade test `test/fork/Upgrade<Name>.fork.t.sol` (once a proxy is live on a target chain): it reads every public value and every role holder of the live proxy at a pinned block, upgrades, and asserts they are unchanged; before any public deploy the developer closes this line as not applicable yet — it is never ticked without a live proxy.

## Contract

Draft material for `/contract 05` — not locked.

### Functions

- None of its own. UUPS only: `initialize(...)` (once, sets every role) and `upgradeToAndCall(address newImplementation, bytes data)` (upgrader role; emits `Upgraded(implementation)`) are listed in the `### Functions` of the contract feature that owns them (FEAT-03, FEAT-04).

### Roles

- `UPGRADER_ROLE` (UUPS only) — holder: TBD (multisig, with a timelock: open question).

### Invariants

- INV: the implementation contract cannot be initialized.
- INV: an upgrade never changes the slot, offset or type of an existing variable.

### Storage

- Append-only. OpenZeppelin upgradeable bases use ERC-7201 namespaces — listed by name in `context/storage.md`.

### Open questions for the developer

- Who holds the upgrader role; is there a timelock?
- Add OpenZeppelin's upgrade validator (`openzeppelin-foundry-upgrades`, needs `ffi`)? (Recommended: yes for anything holding funds.)

Immutable or UUPS is not asked here: it is answered per contract at `/setup`, before FEAT-03 is drafted (recommended: immutable unless there is a named reason to upgrade).

## Notes

### Rules

- Changing the decision after a deploy breaks storage — it is locked once at `/setup`.
- An upgrade on a public network is run by the developer; the agent prepares the simulation, the storage diff and the hand-off (command for the implementation, calldata for the multisig).
- `forge inspect` does not show ERC-7201 namespaces: the layout diff alone never proves an upgrade safe (`security-rules.md` rule 28).
- Capabilities for the path not chosen are closed by the developer as not applicable (reworded at `/setup`), never ticked.

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
