# Feature 02 — Access Control

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01 (setup)
- App: `solidity-foundry`
- Contract: pending

> Build it with "build FEAT-02"; `/review 02` records what works. This feature is decisions and their records — it has no contract of its own. The code and tests that carry them out belong to each contract feature (FEAT-03, FEAT-04).

## Goal

Decide and record who may do what — the access model, every role, the two-step admin
transfer, the pause policy and the renounce policy, all from OpenZeppelin — so every later
contract gates its functions the same way and tests it in its own feature.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The access model is locked in this feature's `## Contract`: `AccessControlDefaultAdminRules` (several roles, delayed admin transfer, with the delay) or `Ownable2Step` (one owner) — the same model for every contract unless the lock names an exception.
- [ ] Every role (or the single owner) is a row in `context/storage.md` → Roles: contract, holder kind (multisig / hardware wallet / contract), admin of the role, the functions it may call, and the transfer rule; a role that is not there does not exist.
- [ ] The pause policy is locked and recorded in `context/storage.md` → Roles: whether there is one, who may pause and unpause, which functions stop, and whether withdrawals stay open — "no pause" is recorded as a decision, not left blank.
- [ ] The renounce policy is locked (`security-rules.md` rule 31): whether `renounceOwnership` / renouncing the default admin is overridden to revert or kept, with the reason.
- [ ] `.env.example` names one address variable per role holder in the Roles table (`ADMIN_ADDRESS`, …) and nothing else carries an address: `grep` finds no address literal and no `tx.origin` in `src/` or `script/`.

## Contract

Draft material for `/contract 02` — not locked.

### Roles

- `DEFAULT_ADMIN_ROLE` — grants / revokes every role; two-step transfer; holder: TBD (multisig recommended).
- Operational roles (`MINTER_ROLE`, `PAUSER_ROLE`, `UPGRADER_ROLE`, …): TBD per product.

### Open questions for the developer

- `AccessControlDefaultAdminRules` (several roles, delayed admin transfer) or `Ownable2Step` (one owner)?
- Admin transfer delay.
- Pause: is there one, who holds it, what does it stop, do withdrawals stay open?
- Renouncing: disable `renounceOwnership` / renouncing the default admin (recommended when the contract needs an admin to keep working), or keep it?

## Notes

### Rules

- A pause / emergency path is a developer decision (`security-rules.md` rule 17): never added or omitted by an agent.
- Role holders on public networks are addresses the developer provides; agents use `makeAddr` actors in tests.
- The tests of these decisions (grant / revoke, the two-step admin transfer, an unauthorised caller per restricted function, paused functions, the deployer keeping no role) are capabilities of FEAT-03 and FEAT-04, written against their contracts.

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
