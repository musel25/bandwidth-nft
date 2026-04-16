# UI Module

Streamlit app visualising the demo.

## Local stack

- Python 3.12, uv
- Streamlit
- `web3.py` for reading chain events
- Plotly or Altair for the bandwidth chart

## Panels

- Contract state machine visualisation — four states, current one
  highlighted, transitions animated on event.
- A2A message log — chronological feed of messages between consumer and
  provider.
- NFT card — metadata of the currently active token.
- Bandwidth chart — live `iperf3` measurements through the shaped link.

## Milestones

- **4.1 Mocked UI:** build against a fixtures file (canned events). UI
  runs and looks right end-to-end without the rest of the stack.
- **4.2 Real data:** point at a small aggregator service that watches
  chain events, tails agent logs, and samples `iperf3`.

## Out of scope here

- Production polish beyond what Streamlit gives for free.
- Auth, deployment, multi-user.

## Revisit

If the demo video needs higher production value, migrate to Next.js in
a separate branch. Record the decision in a new ADR.
