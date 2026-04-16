# Integration

Final phase. Each module has been tested in isolation. Here we wire them
together and run the full scenario end-to-end.

## Deliverables

- A `make demo` (or equivalent) that starts Anvil, deploys contracts,
  starts the ContainerLab topology, starts the gateway with the on-chain
  check enabled, starts both agents, starts the Streamlit UI.
- A walk-through script covering the happy path and every cancel path.
- A recorded video of the demo.

## Integration-time additions

- Gateway's on-chain ownership and state check (the
  `# TODO(integration)` in `network/`).
- Agents' real chain and gateway clients (swapped in at 3.2 and 3.3 but
  re-verified here with the full stack running).
- UI's real data sources.

## Before starting

Every prior phase must be green. If any module has open known issues in
`PROGRESS.md`, resolve or explicitly defer before integration starts.
