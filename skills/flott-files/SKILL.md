---
name: flott-files
description: "How to work everything the org KEEPS with the single `manage_files` tool — reading a file somebody put there, storing one you produced so it is still there next month, creating a table for a kind of record that does not exist yet, and — over MCP — moving a file between this machine and the workspace by link, or paging through a tool result too large to return whole. Read this whenever the thing in question is a file (\"send me the report\", \"here is the invoice, file it\", \"what does this spreadsheet say\", \"where did we put the insurance certificate\", \"we need somewhere to keep our suppliers\"), and read it before you decide whether something becomes a document or a table of records, because that choice is easy to get quietly wrong. Each world has one STORAGE whose top level is a list of FOLDERS — say \"folder\" and \"storage\", never \"bucket\" or \"space\", however the parameters and actions are spelled. NOT for attaching a file to a message — that is `reply`."
---

# Flott Files

The full guide is served by the Flott MCP server, so it always matches the tools you are about to call. Read it before doing this work:

Call the Flott server's `use_skills` tool with `{ "action": "read", "skill": "flott-files" }`, then follow it.

It teaches `manage_files`. If `use_skills` is not available, the Flott MCP server is not connected yet: ask the person to connect it (it signs them in to Flott the first time), or to follow https://mcp.flotthq.com/connect.
