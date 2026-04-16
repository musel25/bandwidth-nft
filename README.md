# bandwidth-nft

Research demo: decentralized bandwidth marketplace using NFT-based service tokens, atomic escrow swaps, and Linux `tc` traffic shaping.

See `docs/plan.md` for the development plan and `PROGRESS.md` for current status.

## Modules

- `contracts/` — Solidity (Foundry): ERC-721 bandwidth NFT + escrow with atomic swap
- `network/` — ContainerLab topology + gateway service enforcing bandwidth via `tc`
- `agents/` — LangGraph consumer/provider agents with A2A negotiation
- `ui/` — Streamlit dashboard visualizing the full demo

## Stack

Solidity 0.8.26, Foundry, Python 3.12, uv, LangGraph, ContainerLab, Streamlit.
