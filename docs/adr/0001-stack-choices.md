# 0001 — Initial stack choices

**Status:** Accepted
**Date:** 2026-04-16

## Context

Project kickoff. Needed to pin language/tool versions and framework choices
so modules can be developed independently without integration-time surprises.

## Decision

- Solidity 0.8.26, Foundry latest stable.
- Python 3.12, uv for environment management.
- LangGraph for agent orchestration. A2A over HTTP + JSON.
- ContainerLab for network simulation, Linux `tc` for bandwidth shaping.
- Streamlit for UI (chosen over Next.js for speed; revisit if demo needs
  higher production polish for paper video).

## Alternatives considered

- **Next.js for UI:** better aesthetics, slower to build. Deferred — can
  migrate later if needed.
- **Poetry/pip for Python:** uv is faster and the user prefers it.
- **Hardhat instead of Foundry:** Foundry's fuzz and invariant testing is
  a better fit for a research demo where correctness guarantees matter.

## Consequences

- Commits to these choices freeze the per-module `CLAUDE.md` files. Any
  change requires updating them and superseding this ADR.
- Streamlit limits UI polish. If the demo video needs something slicker,
  budget a Next.js rewrite in Phase 4.
