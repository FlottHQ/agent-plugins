---
name: flott-feeds
description: "How to follow conversations and have them act, with `manage_feeds` — a site's WhatsApp group, a customer's booking chat, a supplier's mail thread. Read this before creating a feed (\"follow our site group\"), before adding or changing a capture that calls a tool when the chat holds something (\"record the receipts people send in the group\", \"log every delivery they confirm\"), when somebody asks why a feed did or did not do something (\"why wasn't Moussa's receipt recorded?\"), and when calls wait for a person. It carries the loop for checking a capture on what the chat already said — backtest, dry run, why one was missed — before it is trusted."
---

# Flott Feeds

The full guide is served by the Flott MCP server, so it always matches the tools you are about to call. Read it before doing this work:

Call the Flott server's `use_skills` tool with `{ "action": "read", "skill": "flott-feeds" }`, then follow it.

It teaches `manage_feeds`. If `use_skills` is not available, the Flott MCP server is not connected yet: ask the person to connect it (it signs them in to Flott the first time), or to follow https://mcp.flotthq.com/connect.
