---
description: Build in a Flott service — its reads, its tools for agents, and live interfaces that re-read their data every time they are opened.
argument-hint: what it should show or answer, and who uses it
---

# Build in a service

The person wants: $ARGUMENTS

1. Use the Flott MCP server. If its tools are not available, ask the person to connect it (https://mcp.flotthq.com/connect) and stop.
2. Read the guide first: call `use_skills` with `{ "action": "read", "skill": "flott-services" }`, and follow it over anything below. If what they describe is a one-off write-up of a moment that has passed, it is an artifact (`manage_artifacts`) instead.
3. If the workspace, the reader (a colleague or someone outside the company) or the figures that matter are unclear, ask before building.
4. Find the service the work belongs to, or create one, and build inside it with `manage_services` as the guide describes; preview it, and fix what the preview shows.
5. Give the person its address (or the tool's name) and say who can open it. Publish only once they say so.
