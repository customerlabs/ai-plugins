# CustomerLabs for Claude

Ask Claude about the events, sources and deliveries of your CustomerLabs accounts. Each chat works on one account that you pick in your browser. Access is read-only. Personal data starts masked, and queries are billed to the account in usage units.

You need your CustomerLabs login and authenticator to sign in. A sign-in lasts up to 24 hours. Adding the plugin or the connector asks for nothing. The sign-in starts the first time Claude needs CustomerLabs.

The full guide is at https://www.customerlabs.com/docs/mcp/.

## Install in Claude Code

Run these commands in Claude Code, in order.

```text
/plugin marketplace add customerlabs/ai-plugins
/plugin install customerlabs@customerlabs
```

## Install in Codex

Codex CLI and the Codex app read the same repository. Run these commands in a terminal, in order.

```text
codex plugin marketplace add customerlabs/ai-plugins
```

Then open the Codex plugin directory, choose **CustomerLabs** and install it. The first time Codex needs CustomerLabs it asks you to sign in. In a terminal, run **codex mcp list** to see the CustomerLabs server name and **codex mcp login** followed by that name to sign in. Sign in with your CustomerLabs login and authenticator, exactly as in Claude.

In Codex, the commands below are skills: type `$activate-customerlabs` instead of `/customerlabs:activate-customerlabs`, and the same for the others. Each chat works on one account that you pick in your browser. A sign-in lasts up to 24 hours. After that, run **codex mcp login** again.

## Upgrade from version 0.4.1

Version 0.5.0 renamed the plugin from `customerlabs-mcp` to `customerlabs` and its connector from `monitoring` to `customerlabs-mcp`. Switch over by hand. Otherwise you can keep the old skills and end up with two connections to the same server.

In Claude Code, run these commands in order.

```text
/plugin uninstall customerlabs-mcp@customerlabs
/plugin marketplace update customerlabs
/plugin install customerlabs@customerlabs
```

Then reconnect.

1. Run `/mcp`, select `plugin:customerlabs:customerlabs-mcp` and choose **Authenticate**. Sign in with your CustomerLabs login and authenticator. The old sign-in does not carry over to the new connector.
2. Run `/customerlabs:activate-customerlabs` in each chat. The old `/customerlabs-mcp:` commands no longer exist.
3. Verify that one CustomerLabs connector remains. Run `/mcp` and check that `plugin:customerlabs-mcp:monitoring` is gone. If you also added CustomerLabs by hand as a custom connector for the same address, remove that one too.

In Claude Desktop and claude.ai, open **Customize**, then **Plugins**, and remove the old **CustomerLabs MCP** plugin. Sync `customerlabs/ai-plugins` again, add **CustomerLabs**, then choose **Connect** on its **customerlabs-mcp** connector and sign in. Open **Customize**, then **Connectors**, and check that only one CustomerLabs connector is listed. Remove any custom connector you added for the same address.

On Team and Enterprise plans, an Owner removes the old plugin and uploads the zip of the new release as a new plugin, because the plugin name changed. See [Team and Enterprise organizations](#team-and-enterprise-organizations).

## Connect in Claude Code

1. In a chat, run `/customerlabs:activate-customerlabs`.
2. If you need to sign in, run `/mcp`, select `plugin:customerlabs:customerlabs-mcp` and choose **Authenticate**. Sign in with your CustomerLabs login and authenticator. Signing in does not choose an account.
3. Return to Claude Code. Claude shows a link and a chat code. Open the link in your browser, check that the page shows the same chat code, pick the account for this chat and confirm.
4. Return to Claude Code and say "done". Claude reports the account, data mode and when the sign-in ends.

The short form `/activate-customerlabs` also works in Claude Code and in claude.ai. You can also just ask a question about your data. Claude then starts the same steps.

Each chat works on one account. For another account, open a new chat and run the command there.

## Claude Desktop and claude.ai

### Install the plugin with its connector and skills

1. Open **Customize**, then **Plugins**. Choose **Add**, then **Add marketplace**, then **Add from a repository**.
2. Enter `customerlabs/ai-plugins` and choose **Sync**. Open **CustomerLabs** and choose **Add**.
3. On the plugin page, the connector is listed as **customerlabs-mcp**. Choose **Add** and keep the suggested settings. Nothing is asked until Claude first needs CustomerLabs. Then choose **Connect** and complete the CustomerLabs sign-in. Signing in does not choose an account.
4. In chat, type `/activate-customerlabs` (or `/` and pick it from the list), or ask a question in words. Claude shows a link and a chat code. Open the link, check the code, pick the account for this chat in your browser, then return and say "done".

### Add just the connector

1. Open **Customize**, then **Connectors**. Choose **Add**, then **Add custom connector**.
2. Name it **CustomerLabs** and enter the server address `https://mcp.customerlabs.com/monitoring/mcp`.
3. Leave the OAuth client set to **Use Claude's published identity (Recommended)**. Choose **Add**. Nothing is asked until Claude first needs CustomerLabs. Then choose **Connect** and sign in.
4. In a chat, use **+**, then **Connectors** to enable CustomerLabs. Ask about your data. Claude shows a link to pick the account for this chat. The plugin commands and skills require the plugin install above.

Free plans allow one custom connector. On Team and Enterprise plans, an Owner adds the connector and each member connects with their own login. To edit a custom connector, remove it and add it again.

### Team and Enterprise organizations

An Owner sets this up once for everyone:

1. Download `customerlabs-<version>.zip` from the latest release on the **Releases** page of this repository. Do not use GitHub's **Download ZIP**: that file holds the whole repository, not the plugin.
2. Open **Organization settings**, then **Plugins & skills**. Choose **Add**, then **Upload a plugin**, and select the zip. Set its access, for example **Installed by default**.
3. Open **Organization settings**, then **Connectors**. Choose **Add**, then **Custom**, and add the server address `https://mcp.customerlabs.com/monitoring/mcp` as a web connector, not as a desktop extension.
4. Each member connects CustomerLabs with their own login.

**Sync from GitHub** in organization settings accepts only private repositories, so it cannot add this public repository. To update, upload the zip of a newer release with **Upload new version**.

Keep one connector for this address. If you install the plugin after adding a custom connector, remove the custom one. If you keep the custom connector, disconnect the plugin's connector.

When a sign-in ends in Claude Desktop or claude.ai, find CustomerLabs under **Connectors**, choose **Connect** and sign in again.

## Signing in and activating a chat

There are two steps, and each has its own purpose.

1. **Sign in.** You prove who you are with your CustomerLabs login and authenticator. The consent page names the client and tells you that your data will be sent to it. Signing in does not choose an account. Each Claude app has its own sign-in. You can have up to 3 sign-ins at once. A fourth ends the oldest.
2. **Activate a chat.** In each chat, you pick one account in your browser. The page shows the same chat code as the chat, and it asks for no second authenticator code. You can have up to 5 activated chats at once across your Claude apps. Claude never picks the account for you.

A chat stays on its account until the sign-in ends. To work on another account, open a new chat and activate there. Chats on different accounts can run side by side. After you sign in again, activate each chat again.

The sessions page at https://mcp.customerlabs.com/monitoring/sessions lists your sign-ins and the chats activated under each. End a chat or a sign-in there. Each new chat starts masked.

## Commands

| Command | When to use it |
| --- | --- |
| `/customerlabs:activate-customerlabs` | Activate this chat on one account, picked in your browser, and check the account, data mode and end time. |
| `/customerlabs:reconnect-customerlabs` | Check an ended sign-in and get the steps to sign in again. Each chat is activated again afterwards. |
| `/customerlabs:enable-unmasked-data` | Get a link to sign in again and see unmasked data in this chat only. |
| `/customerlabs:disable-unmasked-data` | Return this chat to masked data. |

## Skills

Claude loads these skills from the plugin when your question needs them.

| Skill | What it helps you do |
| --- | --- |
| `customerlabs-query-guide` | Query the right tables for the dates you need and understand the result. |
| `customerlabs-analysis-recipes` | Count events, compare trends, measure funnels and find top campaigns or pages. |
| `customerlabs-delivery-troubleshooting` | Trace a missing event from its source through a workflow to its destination. |
| `customerlabs-usage-and-cost` | Estimate a query, check account usage and understand a charge or limit. |

## When a sign-in ends

Sign-ins last up to 24 hours and do not renew automatically. Activated chats end with their sign-in.

- **Claude Code**. Run `/customerlabs:reconnect-customerlabs` and follow the sign-in steps.
- **Claude Desktop and claude.ai**. Follow the reconnection step in [Claude Desktop and claude.ai](#claude-desktop-and-claudeai).

## Data and cost

Claude has read-only access. Personal data is masked by default. An admin or standard member can enable unmasked data by signing in again with an authenticator. Enter the code on the CustomerLabs sign-in page. Unmasked access applies to that chat only. Your other chats keep their existing data mode. Unmasked access can end before the sign-in ends, for example when you turn masking back on or when its own time limit passes. For the deadline, ask Claude to read `unmasked_until` from `session_status`.

Each query that runs is billed to your account in usage units. Claude states those units with the result. Ask Claude how much you have used today or request an estimate before running a query.

## How changes are reviewed

- Every change goes through a pull request, including changes prepared by the reviewed release process.
- Every pull request must pass the `server-url` check. It checks that every `.mcp.json` points to `https://mcp.customerlabs.com/monitoring/mcp`.

## License

MIT. See [LICENSE](LICENSE).
