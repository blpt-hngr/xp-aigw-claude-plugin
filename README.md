# xp-aigw

A Claude plugin for XP's ticket marketplace, with sign-in through LoginID AIGW. It connects Claude to `https://mcp.xp.tickets/aigw/mcp`. Finding events and all-in prices needs no sign-in; buying, selling and a person's own orders need them to sign in at LoginID with a verified US phone number.

## Install

Claude Code, in a terminal:

```
claude plugin install xp-aigw --marketplace https://github.com/blpt-hngr/xp-aigw-claude-plugin
```

Or inside a Claude Code session:

```
/plugin install xp-aigw --marketplace https://github.com/blpt-hngr/xp-aigw-claude-plugin
```

Claude on the web or desktop: Customize > Plugins > Add > Add marketplace, paste `https://github.com/blpt-hngr/xp-aigw-claude-plugin`, then add the xp-aigw plugin and connect it under Connectors.

To sign in from Claude Code, run `/mcp`, pick `plugin:xp-aigw:xp` and choose Authenticate.

To try it without installing: `claude --plugin-dir ./plugins/xp-aigw`.

## Validate

```
claude plugin validate .
```
