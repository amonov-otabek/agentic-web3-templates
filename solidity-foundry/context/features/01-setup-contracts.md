# Feature 01 — Contracts Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation — every other feature depends on it)
- App: `solidity-foundry`
- Contract: not needed (project scaffold — no on-chain interface of its own)

> Source of truth for the project scaffold. Build it with "build FEAT-01"; `/review 01` records what works.
> No contract feature may start until this feature builds and tests green.

## Goal

Stand up the Foundry project: pinned compiler and EVM version, pinned dependencies, the
format / build / test / Slither wiring, the `test/` harness, CI and the `deployments/` layout —
so every later feature only adds contracts. This is the first thing proven runnable.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `foundry.toml` pins one exact `solc` version, an explicit `evm_version`, `optimizer` + `optimizer_runs`, `deny = "warnings"`, `src` / `test` / `script` / `libs`, remappings, `[fuzz] runs` (no `seed` in the default profile), `[invariant]`, `[fmt]` and `[rpc_endpoints]` (`local = "http://127.0.0.1:8545"` plus one alias per target chain reading its URL from env); `forge build` exits 0 and fails on an introduced compiler warning.
- [ ] `forge-std` and OpenZeppelin Contracts 5.x are installed with `forge install <owner>/<repo>@<tag>` as submodules in `lib/`; `foundry.lock` and `.gitmodules` are committed; a fresh clone followed by `forge install` and `forge build` succeeds.
- [ ] `forge fmt --check` passes on the whole tree and fails on an unformatted file.
- [ ] The `test/` harness exists (`Main.t.sol`, `App.t.sol`, `Setup.sol`, `Helpers.sol`, `invariant/handlers/`, `fork/`) together with `script/Deploy.s.sol` — a plain `deploy()` returning an (empty) `Deployment` struct that `Setup.sol` calls — and `forge test --no-match-path "test/fork/**"` collects and passes at least one test with no `.env` and no RPC.
- [ ] `slither . --fail-medium` runs with `slither.config.json` (filtering `lib/`, `test/`, `script/`) and reports zero high / medium findings; the README states the pinned Foundry release and the install step for the pinned `slither-analyzer==<version>`.
- [ ] `.env.example` lists every variable by name only (`<CHAIN>_RPC_URL`, explorer API key, admin addresses, fork block); `.env`, `out/`, `cache/` and local / dry-run `broadcast/` output are gitignored; no key or keyed URL is anywhere in the repo.
- [ ] CI (`.github/workflows/`) installs the pinned Foundry release and the pinned Slither, checks out submodules and runs the exact rows of `context/architecture.md` → Commands on every push: Format check, Build, Tests, the Coverage command, Gas snapshot check (with `FOUNDRY_FUZZ_SEED`) and Static analysis; a first `.gas-snapshot` is committed (created with the Gas snapshot update command, developer-approved); `deployments/` exists with a README describing the `<chain>.json` record format.

## Contract

### Environment variables (names only)

`<CHAIN>_RPC_URL` per target chain, `<CHAIN>_FORK_BLOCK`, `ETHERSCAN_API_KEY` (or the
chain explorer's key), `ADMIN_ADDRESS` and the other role-holder addresses. No private key,
seed phrase or keystore password is ever a variable of this project.

### `deployments/<chain>.json`

One file per chain: chain id, and per contract its address, deploy transaction hash, block
number, constructor arguments, the git commit, compiler version, optimizer runs and
`evm_version`. Written only from the developer's deploy output (FEAT-06).

## Notes

- The compiler version, `evm_version`, optimizer runs, coverage thresholds and gas tolerance
  are confirmed at `/setup` and written into `context/architecture.md`.
- `forge init` example files (`Counter.sol` and its test and script) are removed.
- `script/Deploy.s.sol` starts here as an empty `deploy()`; FEAT-03, FEAT-04 and FEAT-05 add to
  it and FEAT-06 finishes `run()`, the env inputs and the hand-off.
- The Foundry release, the `slither-analyzer` version and the gas snapshot seed are confirmed
  at `/setup` (`context/architecture.md` → Stack).

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
