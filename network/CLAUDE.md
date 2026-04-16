# Network Module

ContainerLab topology plus a gateway HTTP service that enforces bandwidth
allocations via Linux `tc`.

## Local stack

- ContainerLab (latest)
- Python 3.12, uv, FastAPI for the gateway service
- Linux `tc` (iproute2) for shaping, `iperf3` for verification

## Topology (minimal)

- 1 consumer node
- 1 provider node (runs the gateway service)
- 1 "internet" node between them

Scaffold a second provider in the topology file but leave it unused — it's
there for a potential multi-provider extension, not for this demo.

## Gateway API

See `shared/specs/gateway-api.md`. Two endpoints:

- `POST /allocate` — apply a `tc` rule shaping traffic to a given address.
- `POST /revoke` — remove the rule.

During Phase 2 the gateway does NOT check on-chain. It trusts the request
and just applies the rule. The on-chain ownership check is plugged in at
integration time (Phase 5). Leave a clearly marked
`# TODO(integration): on-chain ownership check` where it belongs.

## Tests

- `pytest` for gateway unit tests (mocked `tc`).
- An integration test using a live ContainerLab topology that
  `allocate`s, runs `iperf3`, asserts the measured bandwidth is within
  tolerance of the requested rate, then `revoke`s.

## Deliverables per milestone

- **2.1 Topology:** `containerlab deploy` works, consumer can ping
  provider.
- **2.2 Gateway service:** `POST /allocate` applies a `tc` rule, `iperf3`
  confirms shaping, `POST /revoke` removes it.
- **2.3 Hardened:** concurrent allocations, idempotent revocation, no
  orphan `tc` rules on restart.

## Validate on day one

Before any other work in this module: confirm `tc`-based bandwidth
shaping actually works on the target host kernel. If it doesn't, escalate
immediately. Do not proceed until this is green.

## Out of scope here

- Anything that depends on real on-chain state.
- Real agents — mock the HTTP clients calling the gateway.
