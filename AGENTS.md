This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **shovels** (command): The Shovels CLI. The agent invokes it with `shovels addresses search`, `shovels contractors search`, `shovels jurisdictions search`, `shovels cities search`, `shovels zipcodes search`, `shovels permits search`, `shovels tags list`, and `shovels schema <command>` for offline schema lookups. The catalog entry wraps the CLI in a `bash -c` launcher that lazy-installs the binary into `$HOME/.local/bin/shovels` on first invocation, so no Dockerfile change is needed. The `SHOVELS_API_KEY` is injected into the process environment at runtime — the agent never sees the value.

### Channels

- **slack** (slack): The agent's per-agent Slack bot. Listens for @mentions and replies in-thread. Slack writes use the auto-injected outbound Slack MCP — the agent has full read/write access to the workspace, but SOUL.md restricts it to a single threaded reply per @mention (no DMs, no edits, no deletes, no reactions). Invite the bot to whichever channels you want it active in.

### Secrets

- `SHOVELS_API_KEY` — required. Mint at [app.shovels.ai](https://app.shovels.ai/). The trial key is enough to validate the deploy; upgrade to a paid plan for higher credit limits before pointing the agent at a busy channel.
- The per-agent Slack app is provisioned by the dashboard during deploy — no Slack token to paste.

### External Setup

1. Click **Deploy Agent** in the README (or run `valet agents create --from github.com/valet-agents/shovels-permit-intel`).
2. Paste a Shovels API key when the setup flow asks. The dashboard stores it encrypted; the agent reads it from `SHOVELS_API_KEY` at runtime via the catalog connector.
3. The setup flow then provisions the per-agent Slack bot in your workspace (one-time org-level Slack authorization required if your org hasn't connected Slack to Valet yet — see `valet topics channels` for the two-step Slack flow).
4. After deploy, invite the bot to whichever Slack channel(s) you want it active in. The agent only replies when @mentioned and only posts in the originating thread.

## Customizing

- **Tighten or loosen the brief shape**: edit *Phase 3: Distill* in `SOUL.md`. Defaults: max 5 bullets total, one "most recent" callout, and a single follow-up CLI command or Shovels record URL. Adjust the categories (highlights / most recent / standout) or the cap to match what your team wants.
- **Change the Slack reply format**: the `mrkdwn` template lives in `SOUL.md` under *Phase 4: Post*. Edit the structure, emoji, or 1,500-character cap there.
- **Default time windows**: `channels/slack.md` sets the implicit windows when the user doesn't specify (5 years for addresses, 12 months for contractors and jurisdictions). Tune those defaults to match how your team usually asks.
- **Restrict which entities the agent will research**: SOUL Phase 1 lists the qualifying question shapes. Narrow it to one entity type (e.g. address-only) by deleting the others, or add custom triage examples for your domain.
- **Add a daily heartbeat**: declare a `heartbeat` channel inline in `valet.yaml` (same shape as `granola-summaries`) and have the agent post yesterday's notable permit activity in a watched jurisdiction. Not enabled by default because the watch list is per-team — set it via `valet config set permit_watch_geo_id=<id>` after deploy and reference the env var in the heartbeat workflow.
- **Cap API credit burn**: the SOUL workflow uses `--limit 5` by default. Lower it further (or wrap heavy queries behind a confirm-then-execute prompt) if your team is on a tight Shovels plan.
