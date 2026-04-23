# Twitter / X Building

Repo-first BuildingHub package for Twitter / X.

Let agents monitor posts, draft replies, or manage social updates through a provider connector.

This package mirrors the reviewed BuildingHub manifest for `twitter`. Installing the building contributes setup guidance, Agent Town placement metadata, and agent-facing capability notes only. It does not grant credentials, run service actions, or install executable code from this repository.

## What It Connects

- Requires Twitter/X API access or an MCP connector configured in the agent provider. Local terminal agents do not receive social credentials from Vibe Research.
- Tool surface: `MCP`
- Tool surface: `API`
- Tool surface: `Twitter / X MCP`
- Endpoint: `Twitter / X MCP`
- Capability: `MCP`
- Capability: `API`
- Capability: `Twitter / X MCP`

## Setup Expectations

1. Create API access: Prepare the Twitter/X account, app, and scopes the agent should use.
2. Connect the provider: Configure the API or MCP in the agent host, not in a prompt.
3. Install the building: Add this building once the external connector is ready.

## Safety Notes

- Keep secrets, tokens, private keys, account IDs, local-only data, transcripts, screenshots, and private user content out of this package repository and the BuildingHub catalog.
- Treat this repository as declarative metadata. Executable helpers belong in separately reviewed integrations.
- No secret setup variables are declared in this manifest.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is the catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this version.


