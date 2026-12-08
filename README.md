# xp-aigw

A Claude plugin for XP's ticket marketplace, with sign-in through LoginID AIGW. It connects Claude to `https://mcp.xp.tickets/aigw/mcp`. Finding events and all-in prices needs no sign-in; buying, selling and a person's own orders need them to sign in at LoginID with a verified US phone number.

## Install

```
/plugin marketplace add blpt-hngr/xp-aigw-claude-plugin
/plugin install xp-aigw@xp-aigw
```

Then run `/mcp`, pick `plugin:xp-aigw:xp` and choose Authenticate when an account tool asks you to sign in.

To try it without installing: `claude --plugin-dir ./plugins/xp-aigw`.

## Validate

```
claude plugin validate .
```
