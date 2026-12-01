# CustomerLabs for Claude

Connect Claude to one CustomerLabs account and ask questions about its events, sources and deliveries. Access is read-only. Personal data starts masked, and queries are billed to the account in usage units.

You need your CustomerLabs login and authenticator to sign in. A session lasts up to 24 hours.

## Install in Claude Code

Run these commands in Claude Code, in order.

```text
/plugin marketplace add customerlabs/ai-plugins
/plugin install customerlabs-mcp@customerlabs
```

## Connect in Claude Code

1. Run `/customerlabs-mcp:activate-customerlabs` to check whether you are connected.
2. If you need to sign in, run `/mcp`, select `plugin:customerlabs-mcp:bigquery` and choose **Authenticate**.
3. Sign in with your CustomerLabs login and authenticator, choose one account and select **Allow access**.
4. Return to Claude Code and run `/customerlabs-mcp:activate-customerlabs` again. Claude reports the account, data mode and when the session ends.

<!-- PENDING owner: Try the bare /activate-customerlabs command in Claude Code, Claude Desktop and claude.ai. -->

## Claude Desktop and claude.ai

<!-- PENDING owner: Confirm both setup routes, chat and Cowork commands, and reconnection at expiry and at the 24-hour prompt in Claude Desktop and claude.ai. -->

### Install the plugin with its connector and skills

1. Open **Customize**, then **Plugins**. Choose **Add**, then **Add marketplace**.
2. Enter `customerlabs/ai-plugins` and add **CustomerLabs MCP**.
3. Open the plugin, select its **Connectors** tab and choose **Connect**. Complete the CustomerLabs sign-in.
4. In chat, type `/` and pick a CustomerLabs command, or ask in words. In Cowork, type `/customerlabs-mcp:activate-customerlabs` to check your connection.

### Add just the connector

1. Open **Customize**, then **Connectors**. Choose **Add**, then **Add custom connector**.
2. Name it **CustomerLabs** and enter the server address `https://mcp.customerlabs.com/bigquery/mcp`.
3. Leave the OAuth client set to **Use Claude's published identity (Recommended)**. Choose **Add**, then **Connect** and sign in.
4. In a chat, use **+**, then **Connectors** to enable CustomerLabs. You can ask about your data. The plugin commands and skills require the plugin install above.

Free plans allow one custom connector. On Team and Enterprise plans, an Owner adds the connector and each member connects with their own login. To edit a custom connector, remove it and add it again.

Keep one connector for this address. If you install the plugin after adding a custom connector, remove the custom one. If you keep the custom connector, disconnect the plugin's connector.

When a session ends in Claude Desktop or claude.ai, find CustomerLabs under **Connectors**, choose **Connect** and sign in again.

## Signing in

Use your CustomerLabs login and authenticator every time. The consent page names the client and tells you that your data will be sent to it. Choose one account and allow access. To use a different account, sign in again and choose it. Each new session starts masked.

## Commands

| Command | When to use it |
| --- | --- |
| `/customerlabs-mcp:activate-customerlabs` | Check your account, data mode and session end time, or get sign-in steps. |
| `/customerlabs-mcp:reconnect-customerlabs` | Check an ended session and get the steps to sign in again. |
| `/customerlabs-mcp:enable-unmasked-data` | Get a link to sign in again and see unmasked data for this session. |
| `/customerlabs-mcp:disable-unmasked-data` | Return the current session to masked data. |

## Skills

Claude loads these skills from the plugin when your question needs them.

| Skill | What it helps you do |
| --- | --- |
| `customerlabs-query-guide` | Query the right tables for the dates you need and understand the result. |
| `customerlabs-analysis-recipes` | Count events, compare trends, measure funnels and find top campaigns or pages. |
| `customerlabs-delivery-troubleshooting` | Trace a missing event from its source through a workflow to its destination. |
| `customerlabs-usage-and-cost` | Estimate a query, check account usage and understand a charge or limit. |

## When a session ends

Sessions last up to 24 hours and do not renew automatically.

- **Claude Code**. Run `/customerlabs-mcp:reconnect-customerlabs` and follow the sign-in steps.
- **Claude Desktop and claude.ai**. Follow the reconnection step in [Claude Desktop and claude.ai](#claude-desktop-and-claudeai).

## Data and cost

Claude has read-only access. Personal data is masked by default. An admin or standard member can enable unmasked data by signing in again with an authenticator. Enter the code on the CustomerLabs sign-in page. Unmasked access lasts for the rest of the session unless you turn masking back on sooner.

Each query that runs is billed to your account in usage units. Claude states those units with the result. Ask Claude how much you have used today or request an estimate before running a query.

## How changes are reviewed

- Every change goes through a pull request, including changes prepared by the reviewed release process.
- Every pull request needs two approvals.
- Every pull request must pass the `server-url` check. It checks that every `.mcp.json` points to `https://mcp.customerlabs.com/bigquery/mcp`.

## License

MIT. See [LICENSE](LICENSE).
