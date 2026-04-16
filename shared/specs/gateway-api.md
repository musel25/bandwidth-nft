# Gateway HTTP API

The provider gateway's HTTP API for bandwidth allocation and revocation.

The gateway runs on the provider node and controls Linux `tc` rules to
shape traffic for consumers who hold valid bandwidth NFTs.

## Endpoints (to be defined)

- `POST /allocate` — apply a `tc` rule shaping traffic for a consumer
- `POST /revoke` — remove the `tc` rule for a consumer

TODO: Phase 0 Milestone 0.2 — fill in request/response schemas, error
codes, authentication mechanism (NFT ownership proof), and idempotency
semantics.
