# Project Standards

Implementation rules for all code in `solidity-foundry`. Smart-contract project — there is no
UI and no HTTP server. Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file, its locked `## Contract` and
   `context/security-rules.md` before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less. Every
   extra line on chain is attack surface.
3. **Every change is verifiable** — if a test, a fuzz property or an invariant cannot show it,
   it isn't done.
4. **Clean over clever** — boring, readable Solidity wins; no assembly or bit tricks to save
   gas nobody measured.
5. **One thing at a time** — never mix refactoring with feature work.
6. **Failures are expected** — every revert is a named custom error with a test.
7. **Fix root causes** — never patch symptoms; after deploy there is no patch.

## Write the smallest complete change

Adapted from Ponytail by DietrichGebert (MIT) — https://github.com/DietrichGebert/ponytail.

Before writing, list every place the change must reach (callers, tests, fixtures, config,
exports). Then take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for — and name
   what you skipped in one line.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the
   surrounding code does.
3. The standard library or a platform feature? Use it — unless the project has its own.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Otherwise: the minimum code that works — no wrapper, abstraction, config or "for later"
   code nobody asked for. Deleting beats adding.

Be lazy about the solution, never about the change itself. **Never cut:** validation at trust
boundaries, error handling that prevents data loss, security, accessibility, tests for
non-trivial logic, anything the developer asked for.

A known limit taken on purpose gets one comment where it lives:
`shortcut: <the limit>, <when to upgrade>` (e.g. `// shortcut: no rate limit, add before public
launch`). `kit_check.py --debt` lists them all.

## Solidity

- One exact compiler version: `solc` in `foundry.toml` and `pragma solidity 0.8.x;` (the same
  version, no `^`) in every file under `src/` and `script/`. Tests use the same pragma.
- `// SPDX-License-Identifier: <licence>` on the first line of every file (licence set at
  `/setup`).
- `forge fmt --check` clean; `forge build` clean with `deny = "warnings"`. A compiler warning
  is fixed, never ignored with `ignored_error_codes`.
- Named imports only (`import {SafeERC20} from "@openzeppelin/contracts/token/ERC20/utils/SafeERC20.sol";`)
  through the remappings in `foundry.toml` — no relative path into `lib/`, no wildcard import.
- Layout inside a contract: type declarations → constants and immutables → storage → events
  and errors (when not in the interface) → constructor / initializer → external → public →
  internal → private; views after state-changing functions in each group.
- Visibility is always explicit. State variables are `private` or `internal` with a getter in
  the interface, unless the public getter is itself part of the locked interface.
- `immutable` / `constant` for everything that never changes; named constants instead of
  magic numbers (`uint256 internal constant BPS = 10_000;`).
- Named mapping parameters (`mapping(address account => uint256 balance)`).
- No floating point exists: multiply before dividing, use `Math.mulDiv` with an explicit
  `Math.Rounding`, and `SafeCast` for every narrowing cast.
- No `unchecked`, assembly or low-level `call` without a why-safe comment and a test
  (`security-rules.md` rule 7).

## Contract structure rules

- **Interfaces** (`src/interfaces/I<Name>.sol`): the whole external surface — functions,
  events, custom errors — with NatSpec. No logic.
- **Contracts** (`src/<Name>.sol`): `is I<Name>` plus OpenZeppelin bases; state, access
  control and the function bodies. Functions follow checks → effects → interactions.
- **Libraries** (`src/libraries/`): `internal` pure / view functions, no storage; rounding
  direction in NatSpec.
- **Scripts** (`script/<Name>.s.sol`): `is Script`; a `run()` entry that reads env and wraps a
  plain `deploy(...)` function in `vm.startBroadcast()` / `vm.stopBroadcast()`. `Setup.sol`
  calls the same `deploy(...)`, so tests and deploys cannot drift.

## Errors & events

- Custom errors only, declared in the interface, carrying the values that explain the failure.
  No revert strings, no `require(cond, "text")`, no bare `revert()`; `assert` only for
  conditions that are bugs if false.
- One event per state change, emitted before any external call; admin changes emit old and
  new values.
- Nothing is logged that should stay private — everything on chain is public, `private`
  storage included.

## Access control & value

- Every state-changing external function carries its role modifier (or is registered as
  `anyone`) exactly as the locked `### Roles` says.
- Admin transfer is two-step (`Ownable2Step` / `AccessControlDefaultAdminRules`).
- Token movement goes through `SafeERC20` (`safeTransfer`, `safeTransferFrom`,
  `forceApprove`); native-currency sends use OpenZeppelin `Address.sendValue` on a pull path.
- What a contract owes comes from its own totals, never from `balanceOf(address(this))` or
  `address(this).balance` (`security-rules.md` rule 29).
- Paths that move value are `nonReentrant` and credit before they pay.

## Storage

- Storage variables are declared in the order recorded in `context/storage.md`; a change to
  that file comes first and is the developer's decision.
- Upgradeable (when chosen at `/setup`): OpenZeppelin `Initializable` + `UUPSUpgradeable` and
  the `contracts-upgradeable` variant of every other base; the constructor contains only
  `_disableInitializers()`; `initialize` is `initializer`, calls each base's `__<Base>_init`
  once and sets every role; the proxy is created with the `initialize` calldata in the same
  transaction; `_authorizeUpgrade` is role-gated; storage append-only, no hand-written ERC-7201
  struct (`security-rules.md` rules 16, 27, 28). After changing storage, run
  `forge inspect <Contract> storageLayout` and diff it against `context/storage.md`.
- Immutable (when chosen): no proxy, no initializer; configuration through the constructor.

## Local dev & chains

- Local chain: `anvil` (chain id 31337) with its unlocked dev accounts — used by address with
  `--unlocked --sender`, never by copying a key.
- Fork work: `anvil --fork-url $<CHAIN>_RPC_URL --fork-block-number <block>` or
  `vm.createSelectFork` in `test/fork/` — always at a pinned block.
- RPC aliases live in `foundry.toml` `[rpc_endpoints]` and read their URL from env.

## Security

- `context/security-rules.md` is binding for every change; this section only points at it.
- Secrets only via env; `.env` is gitignored; `.env.example` lists names. Never hardcode a
  key, a seed phrase or a keyed RPC URL, and never print one.
- Agents never sign for a public network and never ask for a key
  (`security-rules.md` → Keys and deploys).
- Passing every gate is not a security audit.

## Testing

- **Where tests live (HARD):** every test is under `test/` (`Main.t.sol`, `App.t.sol`,
  `Setup.sol`, `Helpers.sol`, `invariant/`, `fork/`), at the path that mirrors its source file —
  see `context/architecture.md` → **Test structure**. No test contract in `src/`.
- New behaviour ships with a happy-path test plus a revert test for every custom error it can
  raise and for every role check (an unauthorised caller). Functions with numeric inputs get a
  fuzz test (`testFuzz_…`, inputs narrowed with `bound`, not `vm.assume`, where possible); the
  default profile has no fuzz `seed`.
  Every invariant in the locked `### Invariants` gets an `invariant_…` test through a handler.
- Events are asserted with `vm.expectEmit`; reverts by selector and arguments.
- A fuzz or invariant failure is a finding: record the counterexample in the bug, never
  narrow the bound or lower the runs to make it pass.
- Pre-existing tests stay green; a change that breaks them is not done. `.gas-snapshot`
  changes only with developer approval.

## Comments, TODOs, dependencies

- Comments explain *why*. NatSpec explains *what* for every external item. No TODO/FIXME/HACK
  without a linked bug or feature.
- Prefer OpenZeppelin and `forge-std`; a new dependency requires developer approval (note it
  in the build report), is installed at a named tag with `forge install <owner>/<repo>@<tag>`,
  and `foundry.lock` is committed.
- Before using a library API, read the installed version's source in `lib/<dependency>/` —
  OpenZeppelin moves and renames files between major versions.
