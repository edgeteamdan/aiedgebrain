# AIEdgeBrain — your second brain, in Claude Code

AIEdgeBrain indexes your meeting recordings (Zoom, Fathom), videos, courses,
documents, and saved memories — and makes all of it searchable from the AI
agents you already use. This plugin connects **Claude Code** to your brain
and teaches Claude the retrieval patterns that make it useful:

- *"Who did I talk to about the Austin event?"*
- *"What did I promise Sarah in our last three calls?"* — answered from
  **full transcripts**, not summaries, with links to the exact recording
- *"Summarize every decision we made about pricing this quarter"*

## Setup (5 minutes)

> **You need an AIEdgeBrain account first** — the plugin is just the client;
> your brain lives on the platform.

**1. Create your account (free)**

Sign up at **[agents.edgeteam.io/sign-up](https://agents.edgeteam.io/sign-up)**
and complete the short workspace setup.

**2. Connect your sources**

At **[agents.edgeteam.io/brain/sources](https://agents.edgeteam.io/brain/sources)**,
connect Zoom and/or Fathom (your existing meetings backfill automatically),
or upload videos, audio, and documents. Everything is transcribed with
speaker labels and indexed for search. We store transcripts, never your
media files.

**3. Install the plugin**

In Claude Code:

```
/plugin marketplace add edgeteamdan/aiedgebrain
/plugin install aiedgebrain@edgeteam
```

**4. Sign in**

The first brain query opens a browser sign-in — approve it and you're done.
Or run `/aiedgebrain:setup` for a guided walkthrough that checks each step.

## What's inside

| Component | What it does |
|---|---|
| MCP connector | Points Claude Code at your brain (`agents.edgeteam.io/api/v1/mcp`) with OAuth sign-in — no API keys |
| `brain` skill | Retrieval playbook: fetch full transcripts before quoting, cross-corpus search patterns, when to use stats tools |
| `/aiedgebrain:setup` | Guided first-run: connection check → account → sources → first query |

## Using it elsewhere

The same brain works in **claude.ai, Claude Desktop, mobile, and ChatGPT**
as a custom connector (no plugin needed) — see
[agents.edgeteam.io/brain/connect](https://agents.edgeteam.io/brain/connect)
for one-click instructions per client.

## Troubleshooting

- **No aiedgebrain tools available** → `/mcp`, find `aiedgebrain`, complete sign-in
- **Auth errors** → your session expired or you have no account yet: [sign up](https://agents.edgeteam.io/sign-up), then `/mcp` to reconnect
- **Empty results** → no sources connected yet: [connect them here](https://agents.edgeteam.io/brain/sources); backfill takes a few minutes
- **Your data** → export everything anytime as an Obsidian-compatible markdown vault from the Sources page

---

Questions? dan@edgeteam.io · Built by [EdgeTeam](https://agents.edgeteam.io)
