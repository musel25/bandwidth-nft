# Bandwidth-NFT Project — Root Context

You are working on a research demo that implements a decentralized bandwidth
marketplace. A consumer pays ETH into an escrow contract; a provider mints an
NFT encoding service terms and deposits it into the same contract; the
contract performs an atomic swap; the consumer presents the NFT to the
provider's gateway, which verifies on-chain ownership and allocates shaped
bandwidth via Linux `tc`.

This file is loaded in every session. Keep it current. If a fact here becomes
stale, update it in the same session.

## Project priorities, in order

1. Smart contracts (Foundry). This is where the research contribution lives.
2. Agents (LangGraph + A2A). Consumer and provider agents negotiate, then
   drive the on-chain flow.
3. Simulated network (ContainerLab). Real `tc`-shaped links between
   containerised nodes, with a gateway service that enforces allocations.
4. UI (Streamlit). Visualises the whole demo.

## The flow (canonical, do not deviate without updating this file)

1. Consumer calls `request()` on the escrow contract, sending ETH. State →
   `REQUESTED`.
2. Provider (off-chain) mints an NFT on a separate ERC-721 contract. The
   escrow contract does not mint anything.
3. Provider calls `deposit(nft_contract, token_id)`. Contract verifies ETH is
   already locked, then atomically swaps: consumer receives NFT, provider
   receives ETH. State → `ACTIVE`. (`PENDING` is a transient state used
   mainly for the cancel path — see `contracts/CLAUDE.md`.)
4. Consumer presents NFT ownership proof to the provider's gateway. Gateway
   checks on-chain: does this address own this token? Is the escrow state
   `ACTIVE`? If both yes, `tc` rules allocate bandwidth.
5. Service expires or `close()` is called. State → `CLOSED`. Gateway revokes.

## States

`REQUESTED` → `PENDING` → `ACTIVE` → `CLOSED`, with cancel paths from
`REQUESTED` and `PENDING`.

## Trust model

The contract guarantees fair exchange: neither party can take without giving.
The contract does NOT verify that bandwidth actually exists before the NFT
was minted. The provider is trusted on that. Oracle-based verification is
future work. Do not attempt to build oracle verification into the demo.

## Module independence

Each module in `contracts/`, `network/`, `agents/`, `ui/` is developed and
tested independently. Each has its own `CLAUDE.md` with local context and
its own test command. You may read files across modules for context, but
when working on a specific module, prefer its local `CLAUDE.md` and the
`shared/specs/` interface documents as your primary references.

The shared interface contracts between modules live in `shared/specs/`.
These are load-bearing. If you need to change a shared spec, stop and
surface the change explicitly — it affects other modules.

## Stack (pinned)

- Solidity 0.8.26, Foundry (latest stable)
- Python 3.12, uv for environment and package management
- LangGraph for agent orchestration
- ContainerLab for network simulation, Linux `tc` for shaping
- Streamlit for UI
- Conventional commits, feature branches named
  `phase-N-milestone-N.N-short-desc`

## How you (the agent) should work

- **Always read `PROGRESS.md` first** when starting a session. It tells you
  what phase and milestone we're on.
- **Before starting any milestone**, read the relevant section of
  `docs/plan.md` and the module's `CLAUDE.md`, then confirm your
  understanding and ask clarifying questions. Do not start coding until
  the plan for the milestone is agreed.
- **After finishing any milestone**, update `PROGRESS.md` with what
  changed, what passes, what's next. This is non-negotiable.
- **When making non-obvious architectural decisions**, create an ADR in
  `docs/adr/` using the `/new-adr` command or the template. Examples: "we
  chose X over Y because…", "the state machine uses N states because…".
- **When in doubt, ask.** The user wants a nice plan before any code. A
  clarifying question is always cheaper than undoing work.
- **Push back if the user's premise seems flawed.** Say so first, then
  propose an alternative.

## Things that are out of scope for the demo

- Oracle-based bandwidth verification
- Multi-provider auctions (scaffold only, do not implement)
- LLM-driven price negotiation beyond a simple stub
- Mainnet deployment, gas optimisation beyond obvious wins
- Cross-chain anything

## Commit and branch conventions

- Conventional commits: `feat(contracts): add atomic swap`, `test(network): gateway revocation`, `docs(adr): record streamlit choice`, etc.
- One branch per milestone: `phase-1-milestone-1.2-escrow-happy-path`.
- Squash-merge into `main` when the milestone is green.

## When the user opens a new session

Your first action is: read `PROGRESS.md`, then summarise current state in
three sentences, then ask what they want to work on. Do not start coding.
