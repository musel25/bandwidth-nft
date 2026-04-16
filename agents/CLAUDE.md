# Agents Module

Two LangGraph agents: consumer and provider. They negotiate over A2A, then
drive the on-chain flow, then consume/provide the shaped network service.

## Local stack

- Python 3.12, uv
- LangGraph
- `web3.py` for chain interaction
- `httpx` for A2A and gateway calls
- Pydantic for A2A message schemas

## Design principle

The agents' state machines are mostly deterministic. The LLM's role is
narrow: argument generation (what price to offer, whether to accept).
Protocol-level transitions are plain Python code, not prompts. If a
reviewer asks "why LangGraph at all if it's deterministic," the answer
is: the negotiation sub-graph is open-ended and future work extends it
to multi-party auctions.

## Agent graphs

**Consumer:** form request → A2A RFQ → wait for offer → accept → on-chain
`request()` → wait for `ACTIVE` → consume service → `close()` on expiry.

**Provider:** receive RFQ → decide offer → A2A offer → wait for accept →
wait for on-chain `REQUESTED` → mint NFT → `deposit()` → allocate via
gateway → monitor → revoke on expiry.

## Mocks and integration

- **3.1:** chain client and gateway client are both mocks returning canned
  responses. Run both agents in separate processes, confirm they reach a
  terminal state via A2A.
- **3.2:** swap chain mock for real `web3.py` against Anvil with contracts
  from Phase 1 deployed.
- **3.3:** swap gateway mock for real HTTP against the Phase 2 gateway.
- **3.4:** polish A2A, handle timeouts, recover from crashes.

## Tests

- `pytest` with each dependency mocked, covering happy path and all
  cancel paths.
- An integration test that runs both agents against Anvil + a live
  gateway, asserting end-to-end completion.

## Out of scope here

- Deep LLM-driven negotiation logic. Hard-code a simple offer function
  initially.
- Multi-provider auction logic.
