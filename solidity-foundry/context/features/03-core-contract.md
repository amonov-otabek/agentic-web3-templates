# Feature 03 — Core Contract

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-02 (access control)
- App: `solidity-foundry`
- Contract: pending

> Build it with "build FEAT-03"; `/review 03` records what works. Code in `src/Token.sol` + `src/interfaces/IToken.sol`, tests in `test/Token.t.sol` and `test/invariant/`.
> Neutral example: an ERC-20 with a capped supply and a role-gated mint. `/setup` replaces this file with the real product contract(s); the shape of the capabilities stays.

## Goal

The product's main contract exists, does exactly what its locked interface says, and every
locked invariant is proven by an invariant test.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `src/interfaces/IToken.sol` declares the contract's own functions, events and custom errors with NatSpec; `src/Token.sol` inherits it and OpenZeppelin `ERC20` + `ERC20Capped` — no hand-written token logic; `forge inspect Token methodIdentifiers` matches the locked `### Functions`.
- [ ] `mint(address to, uint256 amount)` is callable only by `MINTER_ROLE`, mints `amount` to `to` and emits the locked event; tests cover the happy path and the unauthorised caller.
- [ ] Minting above the cap reverts with `ERC20ExceededCap(increasedSupply, cap)`; `testFuzz_mint_…` proves `totalSupply() <= cap()` for any amount and any sequence of minters.
- [ ] Invalid input: minting to the zero address reverts with OpenZeppelin's own `ERC20InvalidReceiver(address(0))` (never a redeclared error); a zero amount reverts with the locked custom error if the lock forbids it; one revert test per error.
- [ ] Transfers, approvals and allowances behave exactly as ERC-20 (OpenZeppelin behaviour, events and errors unchanged); `name`, `symbol`, `decimals` and `cap` return the locked values.
- [ ] Access control as locked in FEAT-02, from OpenZeppelin only — (`AccessControlDefaultAdminRules`) granting and revoking a role is restricted to that role's admin and emits `RoleGranted` / `RoleRevoked`, an unauthorised caller reverts with `AccessControlUnauthorizedAccount(account, role)`, and tests cover the admin transfer: begin → accept after the delay, cancel, accept-too-early, accept-by-the-wrong-account · (`Ownable2Step`) `transferOwnership` → `acceptOwnership`, accept-by-the-wrong-account and an unauthorised caller revert with `OwnableUnauthorizedAccount(account)`. `/setup` deletes the branch that was not chosen.
- [ ] Every state-changing external function carries its role modifier or is registered as `anyone` in `context/api-context.md`; if the lock makes this contract pausable, paused functions revert with `EnforcedPause()` and the functions that must stay open still work; the renounce policy of FEAT-02 is implemented and tested; `test/Main.t.sol` asserts the deployer holds no role the lock does not give it.
- [ ] Every statement in the locked `### Invariants` has an `invariant_…` test in `test/invariant/Token.invariant.t.sol` driven through `test/invariant/handlers/TokenHandler.sol`, registered in `context/storage.md` → Invariants registry.
- [ ] The contract is added to `script/Deploy.s.sol` `deploy()` (so `Setup.sol` and the deploy stay one path); its registry rows in `context/api-context.md` and `context/storage.md` are switched to `built`; `forge fmt --check`, `forge build`, `forge test` and `slither . --fail-medium` pass.

## Contract

Draft material for `/contract 03` — not locked.

### Functions

- `mint(address to, uint256 amount)` — `MINTER_ROLE`; increases `totalSupply` and `balanceOf(to)`; emits `Transfer(address(0), to, amount)`; reverts `ERC20ExceededCap`, `AccessControlUnauthorizedAccount`.
- Inherited ERC-20: `transfer`, `approve`, `transferFrom`, views.

### Roles

- `MINTER_ROLE` — may call `mint`; holder: TBD.

### Invariants

- INV: `totalSupply() <= cap()`.
- INV: the sum of all balances equals `totalSupply()`.

### Storage

- No storage of its own beyond OpenZeppelin `ERC20` and access control; `cap` is immutable.

### Value flows

- Only `MINTER_ROLE` creates tokens; nobody can move another account's tokens without an allowance.

### Open questions for the developer

- Name, symbol, decimals, cap. Burnable? ERC-2612 `permit`? Pausable transfers?

## Notes

### Rules

- A contract that claims a standard keeps the standard's signatures, events and return values exactly (`api-rules.md` → ERC conformance).
- Built in the form chosen at `/setup`. If this contract is UUPS: it inherits the `contracts-upgradeable` bases, and `initialize(...)`, `upgradeToAndCall`, the upgrader role and `_authorizeUpgrade` are listed in this feature's own `### Functions` / `### Roles` before lock (`security-rules.md` rules 16, 27) — FEAT-05 does not add them later.

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
