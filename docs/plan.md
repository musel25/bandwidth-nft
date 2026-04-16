# Development Plan

Authoritative plan for the project. The agent refers to this before starting
any milestone. If the plan needs to change, change it here and record the
reason in an ADR.

---

## Phase 0 — Scaffolding and shared specs

### Milestone 0.1 — Repo setup

- Create repo structure with per-module directories and CLAUDE.md files.
- Set up subagents, slash commands, shared spec stubs.
- Create initial ADR recording stack choices.

### Milestone 0.2 — Interface specs

- Fill in `shared/specs/nft-metadata.md` with the ERC-721 metadata schema.
- Fill in `shared/specs/contract-abi.md` with the escrow ABI and event schema.
- Fill in `shared/specs/a2a-messages.md` with full A2A message schemas.
- Fill in `shared/specs/gateway-api.md` with the gateway HTTP API spec.
- Each spec should be complete enough that a module developer can build
  against it without reading another module's code.

## Phase 1 — Smart contracts (Foundry)

### Milestone 1.1 — NFT contract

- `BandwidthNFT.sol`: ERC-721 with metadata struct encoding bandwidth
  (Mbps), duration (seconds), provider endpoint (string), start timestamp.
- Only the provider can mint (owner or role-based, keep it simple).
- Tests: mint, transfer, metadata retrieval, access control.

### Milestone 1.2 — Escrow happy path

- `BandwidthEscrow.sol`: `request()` locks ETH (state → REQUESTED),
  `deposit(nft_contract, token_id)` performs atomic swap (state → ACTIVE),
  `close()` marks terminal (state → CLOSED).
- Atomic swap: in one transaction, NFT moves to consumer, ETH moves to
  provider.
- Tests: walk REQUESTED → ACTIVE → CLOSED, verify balances and ownership
  at each step.

### Milestone 1.3 — Cancel paths and failure modes

- Cancel from REQUESTED: consumer reclaims ETH.
- Cancel from PENDING: handle the case where something stalls.
- Timeout semantics: if provider doesn't deposit within N blocks, consumer
  can cancel.
- Reentrancy guards on all external calls.
- Events for every state transition.
- Invariant tests: no path leaves both assets locked; no path lets one
  party take both; state transitions follow documented edges.
- Fuzz tests on all public functions.

### Milestone 1.4 — Deployment scripts and CLI harness

- Foundry script deploys both contracts to Anvil.
- A small Python or `cast`-based CLI drives a full cycle: request → deposit
  → close. This is for manual testing and demo purposes.

## Phase 2 — ContainerLab network

### Milestone 2.1 — Topology

- ContainerLab topology: consumer, provider, internet node.
- Scaffold a second provider (unused).
- `containerlab deploy` works, consumer can ping provider.

### Milestone 2.2 — Gateway service (mock on-chain check)

- FastAPI gateway with `POST /allocate` and `POST /revoke`.
- `allocate` applies a `tc` rule; `revoke` removes it.
- No on-chain verification yet — just trust the request.
- Test: allocate, `iperf3` confirms shaping, revoke, confirm removal.

### Milestone 2.3 — Gateway hardened

- Concurrent allocation handling.
- Idempotent revocation.
- No orphan `tc` rules on restart.
- Stress tests.

## Phase 3 — Agents (LangGraph + A2A)

### Milestone 3.1 — Agent skeletons against mocks

- Consumer and provider agents as LangGraph graphs.
- Chain client: mock returning canned responses.
- Gateway client: mock.
- A2A: HTTP POST JSON between two processes.
- Test: both agents reach terminal state via A2A exchange.

### Milestone 3.2 — Real chain client

- Swap chain mock for real `web3.py` against Anvil with deployed contracts.
- Test: agents drive a full on-chain cycle.

### Milestone 3.3 — Real gateway client

- Swap gateway mock for real HTTP against the Phase 2 gateway.
- Test: agents allocate and revoke bandwidth.

### Milestone 3.4 — A2A polish

- Timeout handling.
- Crash recovery.
- Clean error messages.

## Phase 4 — UI (Streamlit)

### Milestone 4.1 — Mocked UI

- Build all panels against a fixtures file (canned events).
- Panels: state machine visualization, A2A message log, NFT card,
  bandwidth chart.
- UI runs end-to-end without the rest of the stack.

### Milestone 4.2 — Real data

- Point UI at a small aggregator service watching chain events, agent
  logs, and `iperf3` samples.

## Phase 5 — Integration

- Wire all modules together.
- Gateway gets on-chain ownership check.
- `make demo` starts everything.
- Walk-through script: happy path + every cancel path.
- Recorded demo video.
