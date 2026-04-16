# Contracts Module

Foundry project. Two contracts: `BandwidthNFT.sol` (ERC-721) and
`BandwidthEscrow.sol` (the escrow with atomic swap).

## Local stack

- Solidity 0.8.26
- Foundry latest stable
- OpenZeppelin contracts for ERC-721 base and ReentrancyGuard

## State machine (escrow)

`REQUESTED` → `PENDING` → `ACTIVE` → `CLOSED`

- `REQUESTED`: ETH locked, waiting for provider deposit. Consumer can
  cancel and reclaim ETH from here.
- `PENDING`: transient. Exists for the cancel path if something stalls
  after both assets are in flight. In the happy path the swap fires
  atomically inside `deposit()` and you go straight to `ACTIVE`.
- `ACTIVE`: swap complete, NFT with consumer, ETH with provider, service
  should be live.
- `CLOSED`: terminal. Reached via `close()` (either party, when service
  expires) or cancel paths.

## Trust model reminder

The contract guarantees the exchange is fair. It does NOT verify that
the provider actually has the bandwidth. That's a paper-level
limitation, documented as future work. Do not try to "fix" this with
oracles in this demo.

## Tests

- `forge test` for unit tests
- `forge test --match-contract Invariant` for invariants
- `forge test --match-contract Fuzz` for fuzz tests

Invariants that must hold:
- No path leaves both assets locked in the contract after termination.
- No path lets one party walk away with both assets.
- State transitions only happen along the documented edges.

## Deliverables per milestone

- **1.1 NFT contract:** mintable ERC-721 with metadata struct encoding
  bandwidth (Mbps), duration (seconds), provider endpoint (string),
  start timestamp. Tests cover mint, transfer, metadata retrieval.
- **1.2 Escrow happy path:** `request()`, `deposit()` with atomic swap,
  `close()`. Test walks REQUESTED → ACTIVE → CLOSED.
- **1.3 Cancel and failure paths:** cancel from REQUESTED and PENDING,
  timeout semantics, reentrancy guards, events for every transition,
  invariant and fuzz tests.
- **1.4 Deployment and CLI:** Foundry script deploys both to Anvil. A
  small Python or `cast`-based CLI drives a full cycle by hand.

## Out of scope here

- Anything that requires the agents, network, or UI.
- Gas optimisation beyond obvious wins.
- Upgradability / proxies.

## Before starting a milestone

Read `docs/plan.md` Phase 1 and confirm the milestone scope with the
user. Then write the tests first, then the implementation.
