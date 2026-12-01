# CustomerLabs MCP

Ask Claude about event, source and delivery data in one CustomerLabs account. Queries are read-only and billed to that account in usage units.

| Command | What it does |
| --- | --- |
| `/customerlabs-mcp:activate-customerlabs` | Check your connection and see how to sign in with your CustomerLabs login and authenticator. |
| `/customerlabs-mcp:reconnect-customerlabs` | Get sign-in steps when your session ends. Sessions last up to 24 hours and do not renew. |
| `/customerlabs-mcp:enable-unmasked-data` | Request unmasked data for this session. An admin or standard member signs in again with an authenticator. |
| `/customerlabs-mcp:disable-unmasked-data` | Turn masking back on. Every new session starts masked. |

For installation and connection steps for Claude Code, Claude Desktop and claude.ai, see the [README at the root of the public repository](../README.md).
