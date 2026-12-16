# DateRail for Hermes Agent and OpenClaw

Keep your [DateRail](https://daterail.com) gig agenda up to date from a chat. Say
"zet 14 maart Paradiso Amsterdam 20:30 erbij, kaartjes €15" or "make Vera sold out",
and the agent turns it into a proper gig, shows it to you first and only saves it after you say yes.
It can also list what is coming up, change gigs and remove them (always after an explicit yes).

This is an [Agent Plugins v1](https://agent-plugins.org) package with two parts:

- **MCP server** `daterail` at `https://daterail.com/mcp` (Streamable HTTP), tools
  `get_agenda`, `list_gigs`, `preview_gigs`, `add_gigs`, `update_gig`, `delete_gig`, `delete_gigs`;
- **skill** `daterail-gigs`: how to turn chat text into gigs (dates, start vs. doors time, venue and city, status, price)
  and the preview → confirm → save flow.

## What it does on your machine

- It makes HTTPS requests to `daterail.com` only, with your DateRail API key in the `Authorization` header.
- The key comes from the environment variable `DATERAIL_API_KEY` (in `~/.hermes/.env` or `~/.openclaw/.env`). It is not stored by the plugin and never belongs in the chat.
- No shell commands, no background processes, no files outside the agent's own plugin and skill folders, no telemetry.

## 1. Create a key

In DateRail open **Optredens › API en AI-assistenten** and create a key named after the agent, so you can revoke it on its own.
Choose **Mag: testomgeving** to try it first: that key starts with `dr_test_` and works on a separate test agenda that is never
published and never notifies followers. Going live means only swapping the key.

## 2a. Hermes Agent

```bash
echo 'DATERAIL_API_KEY=dr_…' >> ~/.hermes/.env
hermes plugins install daterail/agent-plugin --enable
```

Start a new session (or `/reload mcp`). Tools appear as `mcp__daterail__…`, the skill as `daterail:daterail-gigs`.

## 2b. OpenClaw

```bash
echo 'DATERAIL_API_KEY=dr_…' >> ~/.openclaw/.env      # then restart the Gateway
openclaw mcp set daterail '{"url":"https://daterail.com/mcp","transport":"streamable-http","headers":{"Authorization":"Bearer ${DATERAIL_API_KEY}"}}'
openclaw mcp probe daterail                            # should report 7 tools
mkdir -p ~/.openclaw/skills/daterail-gigs
curl -fso ~/.openclaw/skills/daterail-gigs/SKILL.md https://daterail.com/developers/daterail-skill/SKILL.md
```

Keep the single quotes, so OpenClaw stores `${DATERAIL_API_KEY}` as a reference instead of the key itself.
The skill is also on ClawHub as `daterail-gigs`. Or install everything as one bundle from a checkout: `openclaw plugins install ./agent-plugin`.

## Try it

"Wat staat er in mijn DateRail-agenda?" or "zet 14 maart Paradiso Amsterdam 20:30 erbij".
With a `dr_test_` key the agent tells you once that it is working in the test environment.

API, limits and errors: https://daterail.com/developers

License: MIT-0.
