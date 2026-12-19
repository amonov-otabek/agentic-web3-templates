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

- [ ] `foundry.toml` pins one exact `solc` version, an explicit `evm_version`, `optimizer` + `optimizer_runs`, `deny = "warnings"`, `src` / `test` / `script` / `libs`, remappings, `[fuzz]` (runs + fixed seed), `[invariant]`, `[fmt]` and `[rpc_endpoints]` reading URLs from env; `forge build` exits 0 and fails on an introduced compiler warning.
- [ ] `forge-std` and OpenZeppelin Contracts 5.x are installed with `forge install <owner>/<repo>@<tag>` as submodules in `lib/`; `foundry.lock` and `.gitmodules` are committed; a fresh clone followed by `forge install` and `forge build` succeeds.
- [ ] `forge fmt --check` passes on the whole tree and fails on an unformatted file.
- [ ] The `test/` harness exists (`Main.t.sol`, `App.t.sol`, `Setup.sol`, `Helpers.sol`, `invariant/handlers/`, `fork/`) and `forge test --no-match-path "test/fork/**"` collects and passes at least one test with no `.env` and no RPC.
- [ ] `slither . --fail-medium` runs with `slither.config.json` (filtering `lib/`, `test/`, `script/`) and reports zero high / medium findings; the install step for `slither-analyzer` is documented in the README.
- [ ] `.env.example` lists every variable by name only (`<CHAIN>_RPC_URL`, explorer API key, admin addresses, fork block); `.env`, `out/`, `cache/` and local / dry-run `broadcast/` output are gitignored; no key or keyed URL is anywhere in the repo.
- [ ] CI (`.github/workflows/`) checks out submodules and runs `forge fmt --check`, `forge build`, `forge test --no-match-path "test/fork/**"`, `forge coverage`, `forge snapshot --check` and Slither on every push; `deployments/` exists with a README describing the `<chain>.json` record format.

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

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
