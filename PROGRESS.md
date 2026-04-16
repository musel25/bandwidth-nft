# Progress

This document is the living status of the project. The agent reads it at the
start of every session and updates it at the end of every milestone.

## Current state

- **Phase:** 0 — Scaffolding
- **Milestone:** 0.1 — Repo setup and interface specs
- **Branch:** `main`
- **Last updated:** 2026-04-16

## Phase status

- [ ] Phase 0 — Scaffolding and shared specs
- [ ] Phase 1 — Smart contracts (Foundry)
  - [ ] 1.1 NFT contract
  - [ ] 1.2 Escrow happy path
  - [ ] 1.3 Cancel paths and failure modes
  - [ ] 1.4 Deployment scripts and CLI harness
- [ ] Phase 2 — ContainerLab network
  - [ ] 2.1 Topology
  - [ ] 2.2 Gateway service (mock on-chain check)
  - [ ] 2.3 Gateway hardened
- [ ] Phase 3 — Agents (LangGraph + A2A)
  - [ ] 3.1 Skeletons against mocks
  - [ ] 3.2 Real chain client
  - [ ] 3.3 Real gateway client
  - [ ] 3.4 A2A polish
- [ ] Phase 4 — UI (Streamlit)
  - [ ] 4.1 Mocked UI
  - [ ] 4.2 Real data
- [ ] Phase 5 — Integration

## Session log

Most recent first. Each entry: date, what changed, what passes, what's next.

### 2026-04-16 — Initial scaffolding

- Changed: Created full repo structure, all CLAUDE.md files, subagents, slash commands, shared spec stubs, ADR 0001, plan.
- Passing: N/A (no code yet)
- Next: Phase 0 Milestone 0.2 — fill in shared specs
- Open questions: None yet

## Open questions / decisions pending

(Things the user needs to decide before the next milestone.)

## Known issues / tech debt

(Things deferred. Do not silently fix — discuss first.)
