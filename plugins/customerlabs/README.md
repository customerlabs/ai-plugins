# CustomerLabs

Ask Claude about event, source and delivery data in a CustomerLabs account. Each chat works on one account, which you pick in your browser. Queries are read-only and billed to that account in usage units.

| Command | What it does |
| --- | --- |
| `/customerlabs:activate-customerlabs` | Activate this chat on one account that you pick in your browser. Signing in uses your CustomerLabs login and authenticator and picks no account. |
| `/customerlabs:reconnect-customerlabs` | Get sign-in steps when your sign-in ends. Sign-ins last up to 24 hours and do not renew. Activate each chat again afterwards. |
| `/customerlabs:enable-unmasked-data` | Request unmasked data for this chat only. An admin or standard member signs in again with an authenticator. |
| `/customerlabs:disable-unmasked-data` | Turn masking back on for this chat. Every new chat starts masked. |

For installation and connection steps for Claude Code, Claude Desktop and claude.ai, see the [README at the root of the public repository](../../README.md).
