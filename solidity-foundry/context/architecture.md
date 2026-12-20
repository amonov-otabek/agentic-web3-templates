# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the `solidity-foundry` template; keep it locked.

Contract kind for `/contract`: **Smart contract** — a feature's `## Contract` is its on-chain
interface (`### Functions`, `### Roles`, `### Invariants`, `### Storage`, events, custom errors,
value flows).

**Not an audit.** Deployed code cannot be patched and a mistake can lose real money. Passing
every gate in this kit is not a security audit: anything that will hold user funds needs an
independent audit before mainnet. That is the developer's line in
`context/progress-tracker.md` — not a checkbox an agent can tick.

## Stack

| Layer            | Technology                                                        | Role |
| ---------------- | ----------------------------------------------------------------- | ---- |
| Language         | Solidity 0.8.x — one exact compiler version in `foundry.toml` (`solc = "TBD (set at /setup)"`); deployable contracts use the same exact `pragma solidity 0.8.x;`, never a floating `^` | all source |
| Compiler settings | `optimizer = true`, `optimizer_runs = TBD (set at /setup)`, `evm_version = "TBD (set at /setup)"` — explicit, because target chains support different opcodes | bytecode |
| Toolchain version | Foundry: TBD (set at /setup — one exact release, e.g. `v1.5.1`; `forge lint`, `deny = "warnings"` and `foundry.lock` need a recent 1.x). The same version is pinned in CI (`foundry-toolchain` `version:`) and stated in the README — `forge fmt` and `forge lint` output change between releases | every gate |
| Toolchain        | Foundry: `forge` (build, test, fmt, lint, coverage, snapshot, script, inspect), `anvil` (local chain), `cast` (read-only chain queries) | build / test / deploy scripts |
| Dependencies     | `forge install <owner>/<repo>@<tag>` → git submodules in `lib/`, tag + commit recorded in `foundry.lock`; remappings in `foundry.toml` | libraries |
| Standard library | OpenZeppelin Contracts 5.x (`@openzeppelin/contracts`), plus `@openzeppelin/contracts-upgradeable` only when upgradeable | tokens, access control, pausing, reentrancy guard, safe transfers, signatures, proxies |
| Test library     | `forge-std` (`Test`, `Script`, cheatcodes, `StdInvariant`)        | tests and scripts |
| Static analysis  | Slither (`slither-analyzer==TBD (set at /setup)` from PyPI — one exact version, pinned in CI; CLI `slither`), settings in `slither.config.json`; `forge lint` (built into forge, runs on `forge build`) | gate 2 |
| Target chains    | EVM chains: TBD (set at /setup — e.g. Ethereum, Base, Arbitrum, BNB Chain), locked once | deploy targets |
| Upgradeability   | TBD (set at /setup): **immutable** or **UUPS** (`UUPSUpgradeable` behind `ERC1967Proxy`) — one choice per deployable contract, locked once, before that contract's `/contract`; changing it later breaks storage | lifecycle |
| Deploy records   | `deployments/<chain>.json` (addresses, tx hashes, block, commit, compiler settings), committed | source of truth for addresses |
| CI               | `foundry-rs/foundry-toolchain` action at the pinned Foundry version + the pinned `slither-analyzer` + the Commands below | every push |

`foundry.toml`, `foundry.lock`, `.gitmodules` and `.gas-snapshot` are committed. `lib/` is
third-party code at a pinned tag — never edited. OpenZeppelin is used as shipped: no
hand-written replacement of anything it provides (HARD — `security-rules.md`).

Required `foundry.toml` keys (profile `default`): `src`, `test`, `script`, `out`, `libs`,
`solc`, `evm_version`, `optimizer`, `optimizer_runs`, `deny = "warnings"`, `remappings`,
`[fuzz] runs` — and **no** `seed` in the default profile: a fixed seed makes every local and CI
run fuzz the same inputs forever, so the suites stop finding anything new —
`[invariant] runs` + `depth` + `fail_on_revert`, `[fmt]`, `[rpc_endpoints]`:
`local = "http://127.0.0.1:8545"` plus one alias per target chain whose value is read from env
(`"${<CHAIN>_RPC_URL}"`, never a literal URL with a key).

Gas snapshot seed: TBD (set at /setup — one fixed hex value). It is passed only to the two
Gas snapshot commands, as the env variable `FOUNDRY_FUZZ_SEED`, so their fuzz gas numbers are
reproducible while the test runs stay unseeded.

## Commands

| Action | Command |
| --- | --- |
| Install dependencies (fresh clone) | `forge install` |
| Add a dependency | `forge install <owner>/<repo>@<tag>` (developer approval first) |
| Format check | `forge fmt --check` |
| Format | `forge fmt` |
| Build (warnings are errors via `deny = "warnings"`) | `forge build` |
| Lint | `forge lint` |
| Tests (unit + fuzz + invariant) | `forge test --no-match-path "test/fork/**"` |
| One file / one test | `forge test --match-path test/<Name>.t.sol` · `forge test --match-test <regex>` |
| Invariant suites only | `forge test --match-path "test/invariant/**"` |
| Fork tests (needs `<CHAIN>_RPC_URL` + the pinned block) | `forge test --match-path "test/fork/**"` |
| Coverage of `src/` | the **Coverage command** in the fenced block under this table (it contains a pipe character, which a table cell cannot hold unescaped) |
| Gas snapshot check | `FOUNDRY_FUZZ_SEED=<snapshot seed> forge snapshot --check --tolerance <percent> --no-match-path "test/{fork,invariant}/**"` |
| Gas snapshot update (developer-approved only) | `FOUNDRY_FUZZ_SEED=<snapshot seed> forge snapshot --no-match-path "test/{fork,invariant}/**"` |
| Chain id of an RPC alias (before any `--broadcast`) | `cast chain-id --rpc-url local` — must print `31337` |
| Static analysis | `slither . --fail-medium` |
| Storage layout | `forge inspect <Contract> storageLayout` |
| ABI surface (functions / events / errors) | `forge inspect <Contract> methodIdentifiers` · `events` · `errors` |
| Local chain | `anvil` |
| Local chain forked at a pinned block | `anvil --fork-url $<CHAIN>_RPC_URL --fork-block-number <block>` |
| Deploy to local anvil | `forge script script/<Name>.s.sol:<Name> --rpc-url local --broadcast --unlocked --sender <anvil account address>` |
| Fork simulation (nothing is sent) | `forge script script/<Name>.s.sol:<Name> --fork-url $<CHAIN>_RPC_URL --sender <deployer address>` |
| Read chain state | `cast call <address> "<signature>" --rpc-url <alias>` · `cast block-number --rpc-url <alias>` |
| Public deploy — **developer only** | `forge script script/<Name>.s.sol:<Name> --rpc-url <chain> --broadcast --verify` with the developer's signer (`--ledger` / `--account <keystore name>`) |
| Verify — **developer only** | `forge verify-contract <address> src/<Name>.sol:<Name> --chain <chain> --watch` |

Coverage command (copy it exactly — no backslash before the `|`):

```
forge coverage --no-match-path "test/fork/**" --no-match-coverage "(script|test)/" --report summary
```

Build, `/review` and `/solve` run exactly these — keep them accurate. Agents never run the two
**developer only** rows and never pass `--private-key`, `--mnemonics`, `--password` or `--password-file` to
any command (`security-rules.md` → Keys and deploys). `--broadcast` is allowed only against the
local `anvil` chain: before every `--broadcast`, `cast chain-id --rpc-url local` must print
`31337` — anything else, stop. A forked `anvil` reports the forked chain's id, not 31337, so a
fork is never broadcast to: forks are simulated with `--fork-url` and no `--broadcast`.

Notes that keep the commands honest:

- Coverage has no built-in threshold flag: the gate reads the `Total` row of the summary (or
  `--report lcov`) and compares it with the thresholds below. If coverage fails with "stack too
  deep", add `--ir-minimum` and say so in the report.
- `forge snapshot --check --tolerance` is run without the invariant suites: their snapshot line
  carries run counts, not gas. `--check` exits non-zero when `.gas-snapshot` does not exist, so
  FEAT-01 commits the first one. Both snapshot commands carry `FOUNDRY_FUZZ_SEED`; no other
  command does.
- Run `forge inspect … storageLayout` after a full `forge build`; on "storage layout missing
  from artifact" run `forge clean && forge build` first.
- `slither .` drives `forge build` itself and reads `slither.config.json` (`filter_paths` for
  `lib/`, `test/`, `script/`); `--fail-medium` exits non-zero on any high or medium finding.

Coverage thresholds for `src/`: lines TBD (set at /setup), branches TBD (set at /setup).
Gas tolerance for `forge snapshot --check`: TBD % (set at /setup).

## Folder structure

```
foundry.toml               ← pinned solc, evm_version, optimizer, deny, remappings, fuzz / invariant / fmt, rpc_endpoints
foundry.lock               ← tag + commit of every dependency (committed)
.gitmodules                ← lib/ submodules
slither.config.json
.gas-snapshot              ← committed; changed only with developer approval
.env.example               ← variable NAMES only (RPC URLs, explorer API keys, admin addresses) — never a key
src/
├── <Name>.sol             ← one deployable contract per file, file name = contract name
├── interfaces/I<Name>.sol ← external interface: functions, events, custom errors, NatSpec
└── libraries/<Name>.sol   ← internal libraries (maths, validation) — no storage of their own
script/
└── <Name>.s.sol           ← deploy / admin scripts (forge-std `Script`), one action per script
test/                      ← see Test structure
lib/                       ← forge-std, openzeppelin-contracts(-upgradeable) — never edited
deployments/
└── <chain>.json           ← addresses + tx hashes per chain (committed, written from the developer's output)
security/                  ← threats.md, audit-package.md (FEAT-07 — the pre-audit package)
.github/workflows/         ← CI running the Commands
```

Generated, never committed: `out/`, `cache/`, `broadcast/*/31337/`, `broadcast/**/dry-run/`,
`lcov.info`, `.env`.

### Feature shape (every contract)

```
src/interfaces/I<Name>.sol        ← the locked interface: functions, events, custom errors, NatSpec
src/<Name>.sol                    ← `contract <Name> is I<Name>, <OpenZeppelin bases>`
src/libraries/<Name>Math.sol      ← optional: pure maths with the rounding direction in NatSpec
script/Deploy<Name>.s.sol         ← optional: when the contract is deployed on its own
test/<Name>.t.sol                 ← unit + fuzz tests
test/invariant/<Name>.invariant.t.sol + test/invariant/handlers/<Name>Handler.sol
```

Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── Main.t.sol             ← deployment wiring: the deploy script's result is the system under test (from FEAT-01 on)
├── App.t.sol              ← system-level flows across contracts
├── Setup.sol              ← base test contract: actors, deployment, labels (no assertions)
├── Helpers.sol            ← builders, mocks, assertion helpers (the assert site stays visible)
├── <Name>.t.sol           ← unit + fuzz tests for src/<Name>.sol
├── libraries/<Name>.t.sol ← mirrors src/libraries/
├── invariant/
│   ├── <Name>.invariant.t.sol
│   └── handlers/<Name>Handler.sol
└── fork/                  ← <Flow>.fork.t.sol — forked chain at a pinned block
```

`foundry.toml`:

```toml
[profile.default]
src = "src"
test = "test"
script = "script"
```

Source → test mapping:

```
script/Deploy.s.sol (wiring)              → test/Main.t.sol
src/Token.sol                             → test/Token.t.sol
src/libraries/FeeMath.sol                 → test/libraries/FeeMath.t.sol
src/Vault.sol (locked invariants)         → test/invariant/Vault.invariant.t.sol
```

1. **One location only.** Every test lives under `test/`. No test contract inside `src/` or
   `script/`, no `.t.sol` file outside `test/`, no second test folder.
2. **Fixed root files — nothing else at the root except mirrored files.** `Main.t.sol` tests
   deployment wiring only: it runs the deploy script and asserts constructor arguments, roles
   and initial state. `App.t.sol` covers system-level flows across contracts only. `Setup.sol`
   is the abstract base test contract (`is Test`): named actors (`makeAddr`), the deployment
   (through the deploy script, so tests and deploys cannot drift), `vm.label` — no assertions,
   no `.env` and no RPC required. `script/Deploy.s.sol` therefore exists from FEAT-01 (an empty
   `deploy()` returning a `Deployment` struct) and every contract feature adds its contract to it. `Helpers.sol` (`is Setup`) holds builders, mocks and
   assertion helpers that do not hide the assert site. Besides these four, the root holds only
   mirrored `<Name>.t.sol` files, mirrored folders, `invariant/` and `fork/`.
3. **Mirror the source tree.** Every other test sits at the path of the file it tests: same
   folder names, same file stem, plus `.t.sol` (`src/libraries/FeeMath.sol` →
   `test/libraries/FeeMath.t.sol`). The test contract is `<Name>Test`.
4. **One test file per source file.** Moving or renaming a source file moves or renames its
   test in the same change. Fuzz tests live in that same mirrored file — there is no
   `test/fuzz/` folder.
5. **No catch-all test file.** Logic shared across contracts is tested at the mirrored path of
   the library or contract that owns it.
6. **Tests exercise the external interface** of the contracts in `src/` and import only
   `src/`, `script/`, `forge-std`, the pinned libraries and `Setup.sol` / `Helpers.sol` — never
   another `.t.sol`. An internal function is tested through its external caller or, for a
   library, directly; never widen visibility or add a test-only function to `src/` — a harness
   contract lives in `test/Helpers.sol`.
7. **Fork tests** live only in `test/fork/`, named `<Flow>.fork.t.sol`; each selects its fork
   with `vm.createSelectFork(vm.rpcUrl("<chain>"), <pinned block>)` — a named block, never
   `latest`. They are excluded from the default run and need the developer's RPC URL in env.
   This is the template's end-to-end slot.
8. **Runner config follows the folder.** `test = "test"` in `foundry.toml`; fuzz and invariant
   settings live in `[fuzz]` / `[invariant]`, not in flags scattered through CI. Names carry the
   kind: `test_<function>_<behaviour>`, `test_RevertWhen_<function>_<condition>`,
   `testFuzz_<function>_<property>`, `invariant_<statement>`, `testFork_<flow>`. Invariant
   suites call the system only through a handler in `test/invariant/handlers/` and each
   `invariant_` function cites the invariant id it proves (`INV-<n>` from `storage.md`). If the
   config disagrees with this section, fix the config in the same change.
9. **Same tree in every template.** The root names (`main`, `app`, `setup`, `helpers`, and the
   end-to-end folder — `fork/` here) are identical across all stacks. Solidity's suffix is
   Foundry's `.t.sol`, accepted only inside `test/`.
10. **Legacy layout is drift, not precedent.** Tests beside sources, a `tests/` folder, or
    Hardhat-style `test/*.ts` in existing code are drift: new tests follow this section; moving
    the old ones is its own change — surface it to the developer.

## Boundary rules (HARD)

1. One deployable contract per file; its external surface is declared in
   `src/interfaces/I<Name>.sol` and nowhere else. No external function, event or custom error
   outside the locked `## Contract`.
2. Everything OpenZeppelin ships is imported, never re-implemented: ERC-20 / 721 / 1155 / 4626,
   `AccessControl*`, `Ownable2Step`, `Pausable`, `ReentrancyGuard`, `SafeERC20`, `EIP712`,
   `ECDSA`, `Nonces`, `Math`, `SafeCast`, proxies.
3. Contracts talk to each other through interfaces (`I<Name>`), never by importing another
   contract's implementation, and never by `delegatecall` to anything but a constant library.
4. Libraries in `src/libraries/` are `internal` and stateless; maths that rounds states the
   direction in NatSpec.
5. Scripts in `script/` deploy and configure; they hold no business logic and no secret.
   Addresses come from env or `deployments/<chain>.json`, never from a literal in `src/`.
6. `lib/` is read-only. A dependency change is `forge install` / `forge update` at a named tag,
   approved by the developer, with `foundry.lock` committed.
7. Storage is declared in one place per contract, in the order recorded in
   `context/storage.md`. When upgradeable: append-only, never reorder, retype or remove.
8. No assembly, no `unchecked` block and no low-level `call` without a comment that states why
   it is safe — and a test that covers the edge.

## Cross-cutting invariants

- **Typed errors.** Custom errors only (`error InsufficientBalance(uint256 requested, uint256
  available)`), declared in the interface; no revert strings, no bare `revert()`, no `assert`
  for input validation.
- **An event for every state change**, declared in the interface, emitted before any external
  call.
- **Access control on every state-changing external function**, as stated in the feature's
  locked `### Roles`; a function anyone may call says so explicitly.
- **Checks → effects → interactions** in every function that makes an external call;
  `nonReentrant` on every path that moves value.
- **Secrets never in files or logs.** No private key, seed phrase or RPC URL with an API key in
  the repo, in a script, in a test, in CI output or on chain. `.env.example` lists names only.
- **Units in names.** Amounts are integers in the token's smallest unit; rates are basis points
  (`feeBps`) or WAD (`rateWad`); durations end in `Seconds`; no assumed 18 decimals.
- **Rounding always favours the protocol**, stated per formula in NatSpec and in `storage.md`.
- **Reproducible builds.** The same commit + `foundry.toml` + `foundry.lock` produces the same
  bytecode; `deployments/<chain>.json` records the commit and compiler settings.
- **Deploys are the developer's.** Agents stop at local `anvil` and fork simulation.

## Decisions log

Locked decisions agents must not re-litigate.

- **Foundry over Hardhat** — tests in Solidity, fuzz and invariant testing built in, one
  toolchain.
- **Exact compiler version, explicit `evm_version`** — bytecode must not change because a
  machine has a newer compiler or a chain lacks an opcode.
- **OpenZeppelin 5.x, used as shipped** — audited code beats new code; no hand-written tokens,
  access control or safe transfers.
- **Slither is a gate** — zero high / medium findings; an accepted finding is a recorded
  developer decision, never a silent `slither-disable`.
- **Tests in `test/` with fixed root files** — the cross-template layout, expressed in
  Foundry's own `.t.sol` convention.
- **`Setup.sol` deploys through the deploy script** — what is tested is what is deployed.
- **Agents never sign for a public network** — keys, public testnet and mainnet deploys, and
  verification are run by the developer.
- **Upgradeability is decided once** — immutable or UUPS, per deployable contract, at `/setup`;
  recorded in `context/storage.md`. A UUPS contract is built upgradeable from its first line
  (its own feature lists `initialize`, `upgradeToAndCall` and the upgrader role) — never
  converted afterwards.
- **Unseeded fuzzing, seeded snapshot** — tests explore new inputs on every run; only the gas
  snapshot uses a fixed seed.
- **Pinned toolchain** — one Foundry release and one Slither version, the same locally and in CI.
