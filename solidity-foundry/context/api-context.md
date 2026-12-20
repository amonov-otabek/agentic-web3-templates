# API Context — On-chain Interface

Machine-readable on-chain surface: shared conventions and the living registry of contracts,
external functions, events, custom errors and roles. `context/api-rules.md` says how to design
an interface; this file IS the surface the contracts share. Keep it consistent with
`context/architecture.md` and `context/storage.md`.

**Reuse before adding.** Before a new function, event, error or role is drafted, check the
registries below: an existing one that fits is used, never duplicated under a new name.

## Interface conventions (every contract, no exceptions)

- The external surface of `src/<Name>.sol` is declared in `src/interfaces/I<Name>.sol`:
  functions, events and custom errors, each with NatSpec. The contract inherits its interface.
- Failure is a custom error with the values that explain it; success of a state change is an
  event. There is no other signalling: no revert strings, no boolean "ok" returns for failures.
- Amounts are in the token's smallest unit; the unit is in the name (`amount`, `shares`,
  `feeBps`, `rateWad`, `durationSeconds`, `deadline` as a timestamp).

## Access model

- Roles come from OpenZeppelin (`AccessControlDefaultAdminRules` or `Ownable2Step`) — which
  one is a developer decision in FEAT-02, together with the pause policy and whether renouncing
  is disabled. Every role is a row in `storage.md` → Roles; each contract feature implements
  and tests them for its own contract.
- Default: **restricted**. A state-changing external function without a role modifier must be
  listed as `anyone` in the function registry, with the reason in its feature's `### Roles`.
- Value flows: every function that can move funds out of a contract is marked in the registry
  (`Moves value` column) with the condition under which it can.

## Shared errors

Errors used by more than one contract are declared once (in the interface that owns them) and
reused. OpenZeppelin's own errors (`AccessControlUnauthorizedAccount`, `EnforcedPause`,
`ReentrancyGuardReentrantCall`, `SafeERC20FailedOperation`, `ERC20InsufficientBalance`, …) are
never redeclared.

## Contract registry (living document)

Rows are added as `planned` at `/contract NN lock` (developer-approved) and switched to `built`
by the build that adds the code; audited by `/review`. The same `Status` column is in every
registry below.

| Contract | Interface | Kind (immutable / UUPS / library) | Status (planned / built) | Feature | Purpose |
| --- | --- | --- | --- | --- | --- |
| _(empty — first row added by the first contract feature)_ |

## Function registry

One row per external or public state-changing function, and per view function other contracts
or clients rely on. Checked before adding new ones (reuse > duplicate); compared by `/review`
with `forge inspect <Contract> methodIdentifiers`.

| Contract | Function signature | Who may call | Moves value | Events | Errors | Status | Feature |
| --- | --- | --- | --- | --- | --- | --- | --- |
| _(empty)_ |

## Event registry

| Contract | Event signature (indexed fields marked) | Emitted by | Status | Feature |
| --- | --- | --- | --- | --- |
| _(empty)_ |

## Error registry

| Contract / interface | Custom error signature | Raised when | Status | Feature |
| --- | --- | --- | --- | --- |
| _(empty)_ |

## Role registry

The list of roles lives in `context/storage.md` → Roles (one place). This file's function
registry names the role per function.

## Deployments

Addresses are never written here: `deployments/<chain>.json` is the only source, written from
the developer's deploy output.

## Invariants

1. No external function, event or custom error outside these registries and the locked
   `## Contract` of its feature.
2. The compiled ABI (`forge inspect <Contract> methodIdentifiers` / `events` / `errors`) and
   the registry rows marked `built` agree — a difference is a bug, not a doc update. A `planned`
   row is a locked decision that has no code yet.
3. Interfaces are declared once in `src/interfaces/` — never re-declared inline in another
   contract or in a test.
