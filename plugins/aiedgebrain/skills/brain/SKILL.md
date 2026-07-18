---
name: brain
description: Use AIEdgeBrain (the user's second brain) to answer questions about their meetings, saved memories, uploaded videos/courses, and workspace files. Use whenever the user asks about past conversations, "who did I talk to about X", decisions, action items, or content from their recordings and documents.
---

# AIEdgeBrain — searching the user's second brain

AIEdgeBrain indexes the user's meeting recordings (Zoom, Fathom), saved
memories, ingested videos/courses/documents, and workspace files. It is
connected via the `aiedgebrain` MCP server.

## Core retrieval pattern

1. **Always start with `search`** — one query fans out across every corpus
   (meetings, memory, documents, files) and returns ranked, cited results
   with namespaced IDs (`meeting:…`, `memory:…`, `doc:…`, `file:…`).
2. **`fetch` before quoting.** Search snippets are 200 chars; `fetch(id)`
   returns the full document — for meetings that is the complete
   speaker-attributed transcript, not the summary. Never answer questions
   about what someone *said* from a snippet or summary alone.
3. **Cite with the `url`** from results — provider share links jump to the
   actual recording.

## Query patterns that work well

- "Who did I talk to about <topic>?" → `search` with the topic, then group
  results by meeting participants.
- "What did I promise <person>?" → `search` for the person's name with
  `sources: ["meetings"]`, `fetch` the recent hits, scan transcripts for
  commitments and action items.
- Date-bounded questions → use `search_meetings` directly; it supports
  `from`/`to`/`provider` filters that unified `search` doesn't.
- Aggregates ("how many meetings last month", "who do I meet most") →
  `meeting_stats` / `participant_stats`, not search.

## Saving to the brain

When the user states a durable fact, preference, or decision worth
remembering, offer to save it with `save_memory` (segment: `personal` or
`business`, plus a category like `decisions`, `contacts`, `projects`).
Don't save conversational trivia.

## Things to know

- Transcripts can be very long (60-min meeting ≈ 80–90K chars). When you
  only need part of one, `search` again with a narrower query instead of
  re-fetching whole transcripts.
- If `search` returns nothing, the content may not be ingested yet — point
  the user at https://agents.edgeteam.io/brain/sources to connect Zoom,
  Fathom, or upload media.
- Results are scoped to the authenticated user's own data.

## When the connection isn't working

AIEdgeBrain requires an account on the platform — the plugin is only the
client. Diagnose in this order instead of just reporting a failed tool call:

1. **Tools missing entirely** (no `aiedgebrain` tools available): the MCP
   server isn't connected. Tell the user to run `/mcp` and complete the
   sign-in for `aiedgebrain`, or run `/aiedgebrain:setup` for a guided
   walkthrough.
2. **Auth errors (401 / "Authentication failed")**: their sign-in expired
   or they don't have an account yet. Direct them to create one at
   https://agents.edgeteam.io/sign-up (free), then reconnect via `/mcp`.
3. **Empty results for everything**: account exists but no sources are
   connected. Send them to https://agents.edgeteam.io/brain/sources to
   connect Zoom/Fathom or upload content, and mention backfill takes a few
   minutes after connecting.

Never present an auth or empty-brain state as "I couldn't find anything" —
say what's missing and how to fix it.
