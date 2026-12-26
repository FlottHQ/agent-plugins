---
name: flott-scenes
description: "How to keep a workspace's scenes with `manage_scenes` — dated 3D scenes of chosen places and routes, built from the photos its cameras send there. Read this before turning a place's or route's scenes on (\"build the depot in 3D\", \"show me the yard as it was on Monday\"), switching a camera's photos in or out (\"use the road camera of truck 12 for the scenes\"), judging a scene (\"is the new scene any good\"), taking a photo out (\"remove that photo, it shows a person\"), placing a site's scene on the map, or importing a 3D model made elsewhere onto a place (\"load this Blender model of the yard\", \"put the drone survey on the depot\")."
---

# Flott Scenes

The full guide is served by the Flott MCP server, so it always matches the tools you are about to call. Read it before doing this work:

Call the Flott server's `use_skills` tool with `{ "action": "read", "skill": "flott-scenes" }`, then follow it.

It teaches `manage_scenes`. If `use_skills` is not available, the Flott MCP server is not connected yet: ask the person to connect it (it signs them in to Flott the first time), or to follow https://mcp.flotthq.com/connect.
