# Shared Interface Specs

These documents define the seams between modules. They are the contracts
(in the interface sense) each module builds against and mocks while working
independently.

If you need to change one of these specs, surface it explicitly — other
modules depend on it.

- `nft-metadata.md` — the ERC-721 token's metadata schema
- `a2a-messages.md` — agent-to-agent protocol messages
- `gateway-api.md` — the provider gateway's HTTP API
- `contract-abi.md` — escrow contract ABI summary and event schema
