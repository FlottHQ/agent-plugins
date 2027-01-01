---
name: flott-integrations
description: "How to connect an API Flott does not know — the workspace's own system, a supplier's portal, any service with an OpenAPI file or documentation — with `manage_integrations`, so services, routines and agents can use it like Stripe. Read this before \"connect our delivery API\", \"here is our OpenAPI file\", \"can Flott read from X\", and when a tool of an integration the workspace made answers wrong or has to change. It carries the shape of a definition, how to choose the few requests worth being tools, and what only an admin does."
---

# Flott Integrations

The full guide is served by the Flott MCP server, so it always matches the tools you are about to call. Read it before doing this work:

Call the Flott server's `use_skills` tool with `{ "action": "read", "skill": "flott-integrations" }`, then follow it.

It teaches `manage_integrations`. If `use_skills` is not available, the Flott MCP server is not connected yet: ask the person to connect it (it signs them in to Flott the first time), or to follow https://mcp.flotthq.com/connect.
