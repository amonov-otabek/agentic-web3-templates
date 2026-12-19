# Agentic Web3 Templates

Smart-contract templates for the build kit (`agentic-features`): each folder is a project starting
point with `CLAUDE.md`, `AGENTS.md`, `context/` (architecture, rules, feature specs, tracker)
and `.claude/skills/` (`setup`, `adopt`, `contract`, `build`, `review`, `solve`).

| Template | Stack | What it is |
| --- | --- | --- |
| `solidity-foundry` | Solidity 0.8 · Foundry (`forge`, `anvil`, `cast`) · OpenZeppelin Contracts 5 · Slither | EVM contracts: access control, a core contract, value flows, upgrade policy, deploy scripts, security review, unit + fuzz + invariant + fork tests |

Rules that differ from every other template:

- **Decide before code.** `/contract NN` locks functions, roles, events, errors, storage and
  invariants. Every locked invariant becomes an invariant test.
- **Agents never hold a key and never broadcast to a public network.** They write scripts and
  run them on a local chain and as fork simulations; testnet and mainnet deploys are run by the
  developer with their own signer.
- **Passing the gates is not an audit.** Anything that holds user funds needs an independent
  audit before mainnet.

Start: copy a template folder, run `/setup`, then `/contract 01`.
Skills are synced from `agentic-features` (`python3 scripts/sync_skills.py`); never edit the copies here.
