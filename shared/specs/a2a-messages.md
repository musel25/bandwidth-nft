# A2A Message Schemas

Agent-to-agent protocol messages between consumer and provider agents.

Transport: HTTP POST with JSON body. Schemas defined as JSON Schema or
Pydantic models (TBD).

## Messages (to be defined)

- `RequestForQuote` — consumer asks provider for bandwidth offer
- `Offer` — provider responds with terms and price
- `Accept` / `Reject` — consumer's decision
- `OnChainRequestNotice` — consumer notifies provider that ETH is locked
- `NFTDepositedNotice` — provider notifies consumer that NFT is deposited
- `CloseNotice` — either party announces service closure

TODO: Phase 0 Milestone 0.2 — fill in full schema with field-by-field
definitions, error cases, timeout semantics.
