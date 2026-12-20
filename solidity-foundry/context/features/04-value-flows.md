# Feature 04 — Value Flows

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-02 (access control), FEAT-03 (core contract)
- App: `solidity-foundry`
- Contract: pending

> Build it with "build FEAT-04"; `/review 04` records what works. Code in `src/Vault.sol` + `src/interfaces/IVault.sol` + `src/libraries/FeeMath.sol`, tests in `test/Vault.t.sol`, `test/libraries/FeeMath.t.sol` and `test/invariant/`.
> Neutral example: an escrow-style vault holding one ERC-20 with deposits, withdrawals and a fee. `/setup` replaces it with the product's real value flows.

## Goal

Users can deposit and withdraw an ERC-20 and the protocol can collect its fee, with every
path that moves value following pull payments, safe transfers and protocol-favouring rounding
— and the vault provably never owes more than it holds.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `deposit(uint256 amount)` pulls the asset with `SafeERC20.safeTransferFrom`, credits the caller, emits `Deposited(account, amount)`; zero amount reverts with the locked custom error; state is updated before the external call.
- [ ] `withdraw(uint256 amount)` debits the caller, charges the fee, sends the rest with `SafeERC20.safeTransfer` and emits `Withdrawn(account, amount, fee)`; more than the caller's balance reverts with `InsufficientBalance(requested, available)`.
- [ ] The fee is computed in `src/libraries/FeeMath.sol` with `Math.mulDiv` and an explicit rounding direction that favours the protocol, stated in NatSpec; `testFuzz_…` proves the fee is never below the exact value, never above the amount, and the user never receives more than `amount - fee`.
- [ ] Fee collection is a pull: fees accrue to a balance and only the locked role can withdraw them to the locked recipient, emitting an event; a test proves no other account can.
- [ ] Every function that moves value is `nonReentrant`; a test with a malicious token / receiver mock in `test/Helpers.sol` proves a re-entrant call reverts with `ReentrancyGuardReentrantCall()`.
- [ ] Tokens that return no value or `false` on transfer are handled (mock tokens in `test/Helpers.sol`); no code path assumes 18 decimals; fee-on-transfer and rebasing tokens are documented as out of scope in NatSpec.
- [ ] Invariant suite `test/invariant/Vault.invariant.t.sol` (handler: deposit / withdraw / collect by several actors, plus a direct token transfer to the vault — a donation) proves every locked invariant, starting with solvency: the vault's asset balance ≥ total user balances + accrued fees; what the vault owes is computed from `totalDeposits` and `accruedFees` only, never from `asset.balanceOf(vault)`.
- [ ] Access control and the pause policy locked in FEAT-02 hold for the vault: a test per restricted function calls it from an account without the role (or a non-owner) and expects the locked revert; paused functions revert with `EnforcedPause()` and withdrawals behave as the lock says; `test/Main.t.sol` asserts the role holders.
- [ ] The vault and `FeeMath` are added to `script/Deploy.s.sol` `deploy()`; their registry rows in `context/api-context.md` and `context/storage.md` are switched to `built`; `forge fmt --check`, `forge build`, `forge test` and `slither . --fail-medium` pass.

## Contract

Draft material for `/contract 04` — not locked.

### Functions

- `deposit(uint256 amount)` — anyone; increases `balanceOf[caller]`, `totalDeposits`; emits `Deposited`; reverts `ZeroAmount`.
- `withdraw(uint256 amount)` — anyone, own balance only; decreases `balanceOf[caller]`, `totalDeposits`, increases `accruedFees`; emits `Withdrawn`; reverts `ZeroAmount`, `InsufficientBalance`.
- `collectFees()` — fee role; zeroes `accruedFees`, sends to the fee recipient; emits `FeesCollected`.

### Roles

- Fee role and fee recipient: TBD.

### Invariants

- INV: `asset.balanceOf(vault) >= totalDeposits + accruedFees`.
- INV: `totalDeposits` equals the sum of all `balanceOf`.
- INV: no account can withdraw more than it deposited.

### Storage

- `balanceOf` (mapping), `totalDeposits`, `accruedFees`; `ASSET` and `FEE_BPS` immutable (or a bounded, role-gated setter — open question).

### Value flows

- In: `deposit` (caller's own tokens). Out: `withdraw` (caller's own balance, minus fee), `collectFees` (fee role, accrued fees only). Nobody else can move funds.

### Open questions for the developer

- Fee: fixed or changeable (bounds, role, event)? Charged on deposit or withdrawal? Recipient?
- Does a pause stop deposits only, or withdrawals too?
- Native currency support, or ERC-20 only?

## Notes

### Rules

- Rounding always favours the protocol, stated per formula; never bare `a * b / c`.
- Checks → effects → interactions; pull over push (`security-rules.md` rules 1–3, 8–10).
- Internal totals, never `balanceOf(address(this))`, decide what is owed (`security-rules.md` rule 29).
- Built in the form chosen at `/setup`. If this contract is UUPS: it inherits the `contracts-upgradeable` bases, and `initialize(...)`, `upgradeToAndCall`, the upgrader role and `_authorizeUpgrade` are listed in this feature's own `### Functions` / `### Roles` before lock (`security-rules.md` rules 16, 27) — FEAT-05 does not add them later.

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
