# Security Rules

HARD CONTRACT for every change to `src/` and `script/`. Deployed contracts cannot be patched
and a mistake can lose real money, so these rules are stricter than anything else in the kit.
`context/architecture.md` names the tools; this file is the behaviour every contract change
follows. Agents read it before any contract work; gates 2, 6 and 7 enforce it.

**Not an audit.** Following every rule here and passing every gate is not a security audit.
Anything that will hold user funds needs an independent audit before mainnet — a
developer-owned line in `context/progress-tracker.md`.

## Rules (HARD)

Each rule with its reason. A rule that cannot be met is a question for the developer, never a
silent exception.

### Control flow and external calls

1. **Checks → effects → interactions** in every function — state is final before control
   leaves the contract, so a callback sees consistent state.
2. **`nonReentrant` (OpenZeppelin `ReentrancyGuard`) on every external call path that moves
   value** — ordering alone is not enough once two functions share state.
3. **Pull over push payments** — a recipient that reverts or burns gas must not block anyone
   else; credit a balance, let the owner withdraw it.
4. **No `delegatecall` to a non-constant target** — the callee runs with this contract's
   storage and balance.
5. **No `selfdestruct`** — deprecated, chain-dependent behaviour, and it can strand funds.
6. **No unbounded loop over a user-growable array** — the function becomes uncallable when the
   array outgrows the block gas limit; paginate or use a mapping.
7. **No assembly, `unchecked` or low-level `call` without a why-safe comment and a test** —
   these switch off the compiler's protection.

### Tokens and maths

8. **`SafeERC20` for every token transfer; never assume a return value or 18 decimals** — real
   tokens return nothing, return `false`, or use 6 or 8 decimals.
9. **Fee-on-transfer and rebasing tokens are out of scope unless the locked contract says
   otherwise** — accounting that trusts `amount` breaks when the balance moves on its own; an
   in-scope token is accounted by balance difference.
10. **Explicit rounding direction that always favours the protocol, stated per formula** (NatSpec
    + `storage.md`) — a rounding error in the user's favour is a drain repeated in a loop. Use
    `Math.mulDiv` with `Math.Rounding`, never bare `a * b / c`.
11. **No narrowing cast without `SafeCast`** — a silent truncation is a wrong balance.

### Access and identity

12. **Access control on every state-changing external function, stated in the contract lock**
    (`### Roles`) — a missing modifier is the most common critical finding.
13. **Two-step ownership / role-admin transfer** (`Ownable2Step`,
    `AccessControlDefaultAdminRules`) — a typo in a one-step transfer loses the contract forever.
14. **No `tx.origin` for authorisation** — any contract the user calls can pass that check.
15. **Signatures use EIP-712 with nonce, deadline and chain id** (`EIP712`, `ECDSA`, `Nonces`) —
    without them a signature replays on another call, another contract or another chain.
16. **Initializers are protected, the implementation's initializers are disabled, and a proxy is
    never left un-initialized** (`initializer` modifier; `_disableInitializers()` in the
    constructor; the proxy is created as
    `new ERC1967Proxy(impl, abi.encodeCall(<Name>.initialize, (...)))` — deploy and initialize in
    one transaction) — an open initializer lets anyone take ownership of the proxy or the
    implementation.
17. **Pause / emergency path is a developer decision** — who can pause, what pausing stops and
    whether withdrawals stay open are recorded before build; agents never add or omit a pause
    on their own.

### Data and time

18. **Custom errors, not revert strings** — cheaper, typed, and testable by selector.
19. **An event for every state change** — indexers, monitoring and incident response depend on
    it; emit before the external call.
20. **Oracle reads are validated (staleness, bounds, sequencer status on L2) and a spot price is
    never used as an oracle** — a pool price can be moved inside one transaction with a flash loan.
21. **`block.timestamp` tolerance** — a block producer can shift it by seconds; never use it for
    randomness or for a window shorter than the tolerance recorded in `storage.md`, and never
    compare it with `==`.
22. **Front-running is considered for every function whose outcome depends on ordering** —
    slippage and `deadline` parameters, or commit-reveal; the choice is written in the feature's
    `## Contract`.
23. **No secrets or private keys on chain or in the repo** — all contract storage is public,
    `private` included.

### Library and upgrades

24. **No hand-written replacement of anything OpenZeppelin ships** — audited code beats new code.
25. **Upgradeable storage is append-only** — reordering, retyping or removing a variable
    corrupts every deployed proxy; `forge inspect <Contract> storageLayout` is diffed against
    `context/storage.md` before every upgrade (gate 7).
26. **`_authorizeUpgrade` is role-gated and tested** — an open upgrade function is a full takeover.
27. **An upgradeable contract is upgradeable from its first line.** It inherits the
    `@openzeppelin/contracts-upgradeable` variant of every base that has one (read
    `lib/openzeppelin-contracts-upgradeable/` at the pinned tag; a base from
    `@openzeppelin/contracts` is used only when the upgradeable package ships no variant of it);
    its constructor contains nothing but `_disableInitializers()`; `initialize` calls each base's
    `__<Base>_init` exactly once and sets every role — a constructor behind a proxy runs on the
    implementation, so the proxy would have no name, no admin and no cap.
28. **Namespaced storage is not covered by the layout diff.** `forge inspect … storageLayout`
    does not list ERC-7201 namespaces, which is where OpenZeppelin's upgradeable bases keep their
    state. So: the `openzeppelin-contracts-upgradeable` tag never changes between two versions
    of a deployed proxy without a developer decision; the project's own state is never put in a
    hand-written ERC-7201 struct; and every upgrade of a live proxy has a fork test
    (`test/fork/Upgrade<Name>.fork.t.sol`) that reads every public value and every role holder
    of the LIVE proxy before and after `upgradeToAndCall` and asserts they are equal. Adding
    OpenZeppelin's upgrade validator (`openzeppelin-foundry-upgrades`, needs `ffi`) is a
    developer decision at `/setup`.

### Accounting and calls

29. **Accounting never reads `token.balanceOf(address(this))` or `address(this).balance` as the
    amount owed or as a share price** — anyone can raise both (a donation, forced ETH). Track
    internal totals; a share-based vault uses OpenZeppelin `ERC4626` with a non-zero
    `_decimalsOffset()` (first-depositor inflation).
30. **No external call whose target or calldata comes from the caller** — an arbitrary `call`
    spends every approval users gave this contract.
31. **Renouncing is one step and permanent** — `renounceOwnership` and
    `renounceRole(DEFAULT_ADMIN_ROLE, …)` bypass the two-step transfer of rule 13. Overriding
    them to revert, or keeping them, is a developer decision recorded in the feature's
    `### Roles`; an agent never leaves the default without that record.
32. **Signatures from contracts and packed hashes** — verify with `SignatureChecker` when a
    signer may be a contract (smart wallets, multisigs); never hash dynamic types with
    `abi.encodePacked` (two different inputs can give the same bytes).
33. **`msg.value` is never read inside a loop or inside a multicall / delegatecall batch** — the
    same value is counted once per iteration.
34. **On L2s `block.number` is not the L2 block** — time windows use `block.timestamp` only.
35. **View functions other protocols price from are consistent in the middle of a call, or are
    documented as unsafe to read then** (read-only reentrancy) — a `nonReentrant` state change
    does not protect a view read from inside the callback.

## Keys and deploys (HARD)

- An agent never holds, reads, generates for real use, or asks for a private key or seed
  phrase. If one appears in a file, a prompt or tool output: stop, say so, and tell the
  developer to rotate it. Never repeat it.
- An agent never broadcasts a transaction to a public network — mainnet **or** public testnet.
- Agents write `script/*.s.sol` and run them against local `anvil` (`--broadcast --unlocked
  --sender <anvil account address>`, chain id 31337) and as a fork simulation (`--fork-url`,
  no `--broadcast`). Tests use `makeAddr` actors and `vm.prank`, never a real key.
- Before every `--broadcast`: `cast chain-id --rpc-url local` must print `31337`; anything else,
  stop and say so. Never `--broadcast` to a forked `anvil` — it carries the forked chain's id,
  and its `broadcast/` output would look like a real deploy record.
- An upgrade or admin action whose caller is a multisig cannot be broadcast by `forge script`:
  the hand-off is the target address and the calldata (`cast calldata …`) for the developer's
  multisig, plus the fork simulation that shows its effect.
- Public testnet and mainnet deploys are run by the developer with their own signer (hardware
  wallet, encrypted keystore or multisig). The agent prepares the exact command and the
  pre-deploy checklist below, and afterwards records addresses and transaction hashes in
  `deployments/<chain>.json` from the developer's output.
- Contract verification commands are prepared by the agent and run by the developer.
- RPC URLs with API keys and explorer API keys live in env only; `.env.example` lists names.
  They never appear in `foundry.toml`, scripts, logs, CI output or reports.
- `cast` is used read-only (`cast call`, `cast block-number`, `cast storage`, `cast code`).
  `cast send` and `cast wallet` are developer-only outside local `anvil`.

### Pre-deploy checklist (the agent prepares it, the developer signs it off)

1. Every feature being deployed is `done`, reviewed, with no open bug.
2. All gates pass on the exact commit: format, Slither, build, tests, coverage, gas snapshot,
   contract, storage layout (if upgradeable).
3. Fork simulation of the deploy script against the target chain passes; the simulated
   addresses, constructor arguments, roles and admin addresses are listed for the developer.
4. Admin / owner / upgrader addresses are the developer's multisig or hardware-wallet addresses
   — confirmed by the developer, not taken from a default.
5. Compiler version, optimizer runs and `evm_version` match `foundry.toml` and are supported by
   the target chain; the Foundry release is the pinned one.
6. Independent audit: status stated by the developer (`progress-tracker.md` → Audit).
7. The exact `forge script … --broadcast --verify` command, with the signer flag left for the
   developer to fill.

## Static analysis

- `slither . --fail-medium` is gate 2: zero high / medium findings in `src/`.
- A finding is fixed, or it is a developer decision: recorded in `context/memory/decisions.md`
  (detector, location, why it is accepted, date) and marked in code with two lines directly
  above the statement: `// accepted <date>: <reason> (decisions.md)` then
  `// slither-disable-next-line <detector>`. No file-wide or unnamed disable.
- Low / informational findings are triaged in FEAT-07 and listed in its report.
- `forge lint` runs on build; its `high` / `med` findings are treated like compiler errors.

## Do not

- Ask for, paste, log or store a private key, seed phrase, keystore password or keyed RPC URL.
- Run `forge script … --broadcast`, `cast send` or `forge create` against anything but local
  `anvil`.
- Add an external function, role, event, error or storage variable that is not in the locked
  `## Contract`.
- Silence Slither, the compiler or a failing invariant to get a gate green.
- Update `.gas-snapshot` or weaken a fuzz / invariant bound to hide a regression.
- Put a fixed fuzz `seed` in the default profile, or deploy a proxy without its initializer call.
- Call a gate-green contract "audited" or "safe".
