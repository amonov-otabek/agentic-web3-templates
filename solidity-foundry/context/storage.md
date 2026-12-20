# Storage Context

HARD CONTRACT: the on-chain state this project owns. Feature files reference their storage,
roles and invariants from this file; `/review` checks `forge inspect <Contract> storageLayout`
and the invariant suites against it (gate 7). A change here is a developer decision, made
before the code changes.

> Fill the TBD parts before the first feature that owns storage is built. Each feature's
> `## Contract` → `### Storage` is a diff against this file; the layout lives here, once.

## Chains and upgradeability

- Target chains: TBD (set at /setup; chain name + chain id, locked once)
- Upgradeability: TBD (set at /setup): `immutable` | `UUPS`, one choice per deployable contract —
  locked once; changing it later breaks storage
- Compiler: `solc` TBD, `evm_version` TBD, `optimizer_runs` TBD (must match `foundry.toml`)
- Proxy (UUPS only): `ERC1967Proxy` + `UUPSUpgradeable`; who may upgrade: TBD (role + address kind)

## Conventions

- Amounts: unsigned integers in the token's smallest unit; decimals read from the token, never
  assumed
- Rates: basis points (`…Bps`, 10 000 = 100 %) or WAD (`…Wad`, 1e18 = 1.0): TBD
- Time: `uint256` / `uint48` seconds since epoch; `block.timestamp` tolerance: TBD seconds
- Rounding: always in the protocol's favour; each formula listed under its contract
- Naming: `mixedCase` state variables, `UPPER_SNAKE_CASE` constants and immutables, `_leading`
  underscore for private / internal state, `I<Name>` interfaces
- Upgradeable contracts: append-only storage; OpenZeppelin upgradeable bases keep their state
  in ERC-7201 namespaces, which `forge inspect` does not list — record them by name below,
  with the `openzeppelin-contracts-upgradeable` tag they come from. That tag is frozen for the
  life of the proxy unless the developer decides otherwise, and the project's own state is
  never put in a hand-written namespace (`security-rules.md` rule 28)

## Storage layout by contract

One `### <Contract>` per deployable contract, in feature order. At `/contract NN lock` there is
no code yet, so the table is written by hand as the **planned** layout (heading
`### <Contract> (FEAT-NN) — planned`). When the feature is built it is replaced by the output of
`forge inspect <Contract> storageLayout` (heading `— built`) and re-checked on every review. A
difference between the planned and the built layout is a question for the developer, never a
silent overwrite:

```
### <Contract> (FEAT-NN)

| Slot | Offset | Name | Type | Bytes | Notes |
| --- | --- | --- | --- | --- | --- |
```

## Roles

Every role in the system. A role not listed here does not exist.

| Role | Contract | Held by (address kind) | Admin of the role | May call | Transfer rule |
| --- | --- | --- | --- | --- | --- |
| _(empty — first rows added when FEAT-02 is locked: every role, or the single owner, plus the pause and renounce policy)_ |

## Invariants registry (HARD)

Statements that must hold after every call. Each has an id, an owner contract and the
invariant test that proves it — an invariant without a test fails gate 7.

| ID | Statement | Contract | Test (`test/invariant/…` :: `invariant_…`) | Feature |
| --- | --- | --- | --- | --- |
| _(empty — first row added when the first contract feature is locked)_ |

## Constants and immutables

Values fixed at compile time or at construction. Changing one after deploy means a new
deployment.

| Name | Contract | Kind (constant / immutable) | Value or source | Unit |
| --- | --- | --- | --- | --- |

## Upgrade history

Dated, newest first: what changed, the storage diff (appended slots only), who approved it,
and the feature that asked for it. Immutable projects record redeployments here instead.
