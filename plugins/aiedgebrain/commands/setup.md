---
description: Guided first-run setup for AIEdgeBrain — verify the connection, sign in, and connect your sources
---

Walk the user through getting AIEdgeBrain working end-to-end. Be concise and
do the checks yourself where possible — don't make the user run diagnostics
you can run.

1. **Check the connection.** Try calling the `aiedgebrain` MCP server's
   `search` tool with a trivial query (e.g. "test").
   - If the tools aren't available at all, tell the user to run `/mcp`,
     find `aiedgebrain`, and complete the browser sign-in it opens. If they
     don't have an account yet, they must first create one (next step).
   - If the call returns an auth error, same path: `/mcp` → authenticate.

2. **Account.** If sign-in fails because they have no account: they need a
   free account at https://agents.edgeteam.io/sign-up (the plugin is just a
   client — the brain lives on the platform). After signing up, they
   complete a short workspace setup, then retry `/mcp` authentication here.

3. **Sources.** If `search` works but returns nothing, the brain is empty.
   Point them to https://agents.edgeteam.io/brain/sources to:
   - Connect Zoom and/or Fathom (meetings backfill automatically), or
   - Upload video/audio/documents, or paste a public URL to ingest.
   Backfill of existing meetings takes a few minutes after connecting.

4. **Verify.** Once connected, run a real query for them — ask what topic
   or person to search for, call `search`, and show the cited results. Then
   suggest the patterns they'll use most: "who did I talk to about X",
   "what did I promise <person>", and meeting stats.
