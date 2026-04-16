# Contract ABI Summary

Public interface and event schema for BandwidthNFT and BandwidthEscrow
contracts. Other modules (agents, gateway) build against this spec.

## BandwidthNFT (to be defined)

- `mint(...)` — provider mints a new bandwidth token
- `tokenURI(tokenId)` / metadata access

## BandwidthEscrow (to be defined)

- `request()` — consumer locks ETH
- `deposit(nftContract, tokenId)` — provider deposits NFT, triggers atomic swap
- `close(dealId)` — either party closes an active deal
- `cancel(dealId)` — cancel from REQUESTED or PENDING states

## Events (to be defined)

- `Requested`, `Deposited`, `Active`, `Closed`, `Cancelled`

TODO: Phase 0 Milestone 0.2 — fill in full function signatures, parameter
types, return values, event fields, and error conditions.
