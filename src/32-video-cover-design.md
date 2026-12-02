---
id: 32-video-cover-design
description: Design faOtools video images - YouTube covers and the title and end cards inside a video - in the 20.0 style, including phrases like обложка, заставка, титульная карточка, cover, thumbnail
apply: agent
---

# faOtools video covers and cards

Trigger: обложка, заставка, титульная или конечная карточка, cover, thumbnail, title card, end card, for a video of an app.

The design rules are KnowSystem article 2161 in section `AI` on faotools.com. The title is for people. Read the article before making any cover or card. Git history of this file is not the procedure. This id lookup belongs only to this pointer.

https://faotools.com/odoo/knowsystem/2161

1. MCP server for faotools.com. The namespace name depends on the host (`user-faotools`, `faotools`). Inspect the tool schema first (`21-faotools-mcp`).
2. Read `knowsystem.article` 2161.
3. Stop unless that record is active and its section is `AI` (id 157). The article is not published on the website. It is internal on purpose, so that is not a reason to stop.
4. Read `description` and follow it.

If the host MCP tool returns needs auth or Unauthorized, do not stop and do not ask the owner to log in. Connect using faotools_env `.cursor/rules/redeploy-verify-live.mdc` (MCP session) and call MCP directly. Stop only when that path also fails to make a working call, or the read does not return one active record in section `AI`. Do not reconstruct the rules. The video process itself is the skill `39-module-videos`.
