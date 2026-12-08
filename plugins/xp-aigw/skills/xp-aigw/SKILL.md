---
name: xp-aigw
description: Signing in to XP through LoginID AIGW. Load when a tool on the xp-aigw plugin's xp server says sign-in is required, or when the person wants to buy, sell, make an offer, or see their own orders and tickets on XP.
---

# XP through LoginID AIGW

The `xp` server in this plugin is XP's MCP at `https://mcp.xp.tickets/aigw/mcp`. Its sign-in runs through LoginID AIGW, not XP's own sign-in page.

- Finding events, seats and all-in prices works without signing in.
- Buying, making offers, selling, and a person's own orders and tickets need them signed in. They sign in at LoginID with a verified US phone number and allow access.
- An account tool called before sign-in answers that sign-in is required. In Claude Code the person signs in from `/mcp`, under `plugin:xp-aigw:xp`; in Claude on the web or desktop, with the connector's Connect button. The same tool call works once they are signed in.
- Tools that spend money or change a listing or an offer take `confirm`. With `confirm=false` they return a preview; with `confirm=true` they complete it, and that call stands for the person's yes to that preview.
