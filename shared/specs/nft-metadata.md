# NFT Metadata Schema

On-chain and off-chain metadata for the BandwidthNFT ERC-721 token.

The metadata struct is stored on-chain (not as a URI) because the escrow
contract and gateway need to read fields like bandwidth and duration
directly. The struct encodes the service terms agreed during negotiation.

## Fields (to be defined)

- `bandwidth` — allocated bandwidth in Mbps
- `duration` — service duration in seconds
- `providerEndpoint` — provider gateway URL or IP
- `startTimestamp` — when the service window begins
- Additional fields TBD (consumer address? price? service class?)

TODO: Phase 0 Milestone 0.2 — fill in full schema with field types,
validation rules, and how the gateway interprets each field.
