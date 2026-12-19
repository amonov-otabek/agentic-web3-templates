# Project Overview

A concise, high-level summary of this project. Every agent reads this before any
feature work. Planned foundation of the `solidity-foundry` template.

## What we are building

A production-minded **EVM smart-contract project built with Foundry**: Solidity 0.8.x
contracts on OpenZeppelin Contracts 5.x, tested with unit, fuzz, invariant and fork tests,
checked by Slither, and deployed by scripts the developer runs with their own signer. The
template ships a neutral example — a capped, role-gated ERC-20 and an escrow-style vault — that
`/setup` replaces with the real product contract(s): TBD (set at /setup).

**Not an audit.** Deployed contracts cannot be patched and a mistake can lose real money.
Passing every gate in this kit is not a security audit: anything that will hold user funds
needs an independent audit before mainnet. The tracker carries that as an explicit
developer-owned line, not a checkbox an agent can tick.

## Goals

1. Ship contracts whose interface, roles, invariants and storage were decided and locked
   before a line of Solidity was written, and whose every locked invariant is proven by a test.
2. Keep keys and public deploys in the developer's hands: agents build, test, simulate and
   prepare; the developer signs.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| Contracts | Solidity 0.8.x, OpenZeppelin Contracts 5.x | users, integrators, other contracts |
| Target chains | TBD (set at /setup — EVM chains, e.g. Ethereum, Base, Arbitrum, BNB Chain) | everyone |
| Local chain | `anvil` (chain id 31337), plain or forked at a pinned block | agents, developer |
| Deploy scripts | `forge script` (`script/*.s.sol`) | developer (public networks), agents (local + fork simulation) |

## Core flows

1. A feature's on-chain interface is drafted (`/contract NN`), reviewed and locked: functions,
   roles, invariants, storage, events, custom errors, value flows.
2. Build writes the interface, the contract, and its unit, fuzz and invariant tests; the gates
   (format, Slither, build, tests + coverage + gas snapshot, contract, storage layout) pass.
3. `/review` checks the compiled ABI, storage layout and tests against the lock and records
   bugs; `/solve` fixes them with a regression test.
4. The deploy script runs against local `anvil` and as a fork simulation; the agent prepares
   the command and the pre-deploy checklist; the developer deploys and verifies with their own
   signer; addresses are recorded in `deployments/<chain>.json`.

## Roles

| Role | Description |
| --- | --- |
| default admin | grants and revokes roles; transferred in two steps; held by: TBD (set at /setup — multisig recommended) |
| operational roles | TBD (set at /setup — e.g. minter, pauser, fee manager, upgrader); each one a row in `context/storage.md` → Roles |
| user | any address using the public functions |

## Key constraints

- Upgradeability: TBD (set at /setup): immutable or UUPS — locked once; changing it later
  breaks storage.
- Compiler version, optimizer runs and `evm_version` are pinned in `foundry.toml` and must be
  supported by every target chain.
- Supported tokens: standard ERC-20 only; fee-on-transfer and rebasing tokens are out of scope
  unless a feature's contract says otherwise.
- An agent never holds, reads or asks for a private key or seed phrase and never broadcasts to
  a public network (mainnet or testnet).
- Independent audit before mainnet for anything holding user funds — the developer's decision
  and the developer's line in the tracker.

## In scope (this milestone)

- Feature areas become `context/features/` specs. The first is **01-setup-contracts**
  (Foundry project, pinned compiler, dependencies, gates, CI, `deployments/` layout). Access
  control, the core contract, value flows, upgrade policy, deploy scripts, the security review
  and the test suite follow.

## Out of scope

- Frontend / dApp UI, indexers, subgraphs, bots and off-chain services (sibling templates own
  those).
- Running public testnet or mainnet deploys, key management and the audit itself — the
  developer's.
- Non-EVM chains.
