# Feature 02 — Access Control

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01 (setup)
- App: `solidity-foundry`
- Contract: pending

> Build it with "build FEAT-02"; `/review 02` records what works. Roles are declared in the contracts that use them; tests at the mirrored path in `test/`.

## Goal

Decide and implement who may do what: the roles, a two-step admin transfer and the pause
policy, all from OpenZeppelin — so every later contract gates its functions the same way.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Roles are `bytes32 public constant <NAME>_ROLE` constants on OpenZeppelin access control (`AccessControlDefaultAdminRules` or `Ownable2Step`, as locked); every role is a row in `context/storage.md` → Roles and nothing hand-written replaces the library.
- [ ] Granting and revoking a role is restricted to that role's admin and emits `RoleGranted` / `RoleRevoked`; a test proves an unauthorised caller reverts with `AccessControlUnauthorizedAccount(account, role)`.
- [ ] Admin transfer is two-step: the pending admin must accept (after the configured delay, when `AccessControlDefaultAdminRules` is used); tests cover begin → accept, cancel, accept-too-early and accept-by-the-wrong-account.
- [ ] The pause policy is implemented exactly as locked (`Pausable`: who may pause and unpause, which functions stop, whether withdrawals stay open); tests prove paused functions revert with `EnforcedPause()` and the functions that must stay open still work.
- [ ] Every state-changing external function in `src/` carries a role modifier or is registered as `anyone` in `context/api-context.md`; a test per restricted function calls it from an account without the role and expects the revert.
- [ ] No `tx.origin` anywhere in `src/`; the deployer holds no role after the deploy script finishes unless the lock says so (asserted in `test/Main.t.sol`).

## Contract

Draft material for `/contract 02` — not locked.

### Roles

- `DEFAULT_ADMIN_ROLE` — grants / revokes every role; two-step transfer; holder: TBD (multisig recommended).
- Operational roles (`MINTER_ROLE`, `PAUSER_ROLE`, `UPGRADER_ROLE`, …): TBD per product.

### Open questions for the developer

- `AccessControlDefaultAdminRules` (several roles, delayed admin transfer) or `Ownable2Step` (one owner)?
- Admin transfer delay.
- Pause: is there one, who holds it, what does it stop, do withdrawals stay open?

## Notes

### Rules

- A pause / emergency path is a developer decision (`security-rules.md` rule 17): never added or omitted by an agent.
- Role holders on public networks are addresses the developer provides; agents use `makeAddr` actors in tests.

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
