# CustomerLabs for Claude

This repository is the home of the CustomerLabs plugin for Claude.

The plugin connects Claude to the CustomerLabs MCP server at
`https://mcp.customerlabs.com/bigquery/mcp`. You sign in with your CustomerLabs
login, pick one of your accounts, and ask questions about that account's data.

## Status

The plugin files arrive with the first release. Until then this repository holds
the license, the MCP settings and the check described below.

## How changes are reviewed

- Every change goes through a pull request.
- Every pull request needs two approvals.
- Every pull request must pass the `server-url` check. The check fails if the
  server address in any `.mcp.json` file is not
  `https://mcp.customerlabs.com/bigquery/mcp`.

This keeps the plugin pointed at the CustomerLabs server and nowhere else.

## License

MIT. See `LICENSE`.
