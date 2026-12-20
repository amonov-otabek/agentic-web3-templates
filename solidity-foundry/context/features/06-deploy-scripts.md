# Feature 06 — Deploy Scripts

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-02 … FEAT-05 (the contracts being deployed)
- App: `solidity-foundry`
- Contract: not needed (scripts deploy the locked contracts — no on-chain interface of their own)

> Build it with "build FEAT-06"; `/review 06` records what works. Code in `script/`, wiring test in `test/Main.t.sol`, records in `deployments/`.

## Goal

One scripted, repeatable deployment: proven on local `anvil` and in a fork simulation by the
agent, then run on public networks by the developer with their own signer, verified, and
recorded.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `script/Deploy.s.sol` (started in FEAT-01, extended by each contract feature) deploys and wires every contract from one plain `deploy(...)` function wrapped by `run()` in `vm.startBroadcast()` / `vm.stopBroadcast()`; a UUPS proxy is created with its `initialize` calldata in the same transaction; all addresses and parameters come from env or arguments — no literal address, key or URL in the script.
- [ ] `test/Setup.sol` deploys through the same `deploy(...)` function and `test/Main.t.sol` asserts the result: constructor arguments, every role holder, initial state, and that the deployer keeps no role the lock does not give it.
- [ ] The script runs end to end against local `anvil` (`cast chain-id --rpc-url local` prints `31337` first; then `--rpc-url local --broadcast --unlocked --sender <anvil account address>`) without any private key; running it twice from a fresh chain gives the same addresses.
- [ ] Fork simulation: the script runs with `--fork-url $<CHAIN>_RPC_URL` and no `--broadcast` for every target chain, and the report lists the simulated addresses, constructor arguments, role holders and estimated gas.
- [ ] The developer hand-off is written: the exact `forge script … --broadcast --verify` command per chain with the signer flag left to the developer, and the pre-deploy checklist from `context/security-rules.md` filled in — the agent runs neither.
- [ ] After the developer's deploy, `deployments/<chain>.json` records address, transaction hash, block, constructor arguments, commit and compiler settings from the developer's output, and a read-only check (`cast call` / `cast code`) confirms the recorded addresses hold the expected contracts and roles.
- [ ] Verification commands (`forge verify-contract <address> src/<Name>.sol:<Name> --chain <chain> --watch`, with constructor arguments) are prepared per contract for the developer; explorer API keys are read from env only.

## Contract

Not an on-chain interface. Inputs and outputs of the scripts:

### Environment variables (names only)

`ADMIN_ADDRESS` and the other role-holder addresses, `<CHAIN>_RPC_URL`,
`<CHAIN>_FORK_BLOCK`, the explorer API key. Never a private key or seed phrase.

### Records

`deployments/<chain>.json` — format in FEAT-01.

## Notes

### Rules

- An agent never holds, reads or asks for a private key or seed phrase and never broadcasts to a public network, testnet included (`security-rules.md` → Keys and deploys).
- Capabilities that depend on the developer's public deploy stay `[ ]` until the developer has run it and shared the output.
- Deterministic (CREATE2) addresses across chains are a developer decision, recorded before the script is written.

## Implementation home

Per `context/architecture.md` § Folder structure; tests at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
