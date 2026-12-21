---
name: flott-services
description: "How to build in a Flott SERVICE with `manage_services` — a piece of the org's work that owns FUNCTIONS (its reads and writes), TOOLS and INTERFACES. An interface is a LIVE app people use to look things up and do the work — forms, edits, uploads, statements — re-reading the data each time: a JSX program calling its service's functions, DESKTOP (a large screen, at its own address) or MOBILE (the phone app and chats), and a mobile one built as the phone version of a desktop one is paired with it so the terminals show the two as one. Read this whenever what is wanted has to stay current: \"track the deliveries done per day\", \"let the customer see where their trucks are\", \"a form for the gate\", \"a link I can send them\". Also for any chart, map, form or summary over a table, a 3D view of a site, or an interface's document; for who may do what (RBAC, a login): roles per function, never a login you build; and for TOOLS: operations in the org's own words that their agents call over MCP. A one-off write-up of a past moment is an artifact (manage_artifacts). Scheduled work: a service's LOOP, or a routine (flott-routines)."
---

# Flott Services

The full guide is served by the Flott MCP server, so it always matches the tools you are about to call. Read it before doing this work:

Call the Flott server's `use_skills` tool with `{ "action": "read", "skill": "flott-services" }`, then follow it.

It teaches `manage_services`. If `use_skills` is not available, the Flott MCP server is not connected yet: ask the person to connect it (it signs them in to Flott the first time), or to follow https://mcp.flotthq.com/connect.
