# CustomerLabs plugin, early access

Ask Claude or Codex about the events, sources and deliveries of your CustomerLabs accounts. The `early-access` branch gives you the current version while the plugin is under review for the Claude and OpenAI directories. Use the steps on this page, because the `main` branch holds an older version. When the plugin is listed there, move to that version with the steps under [Move to the directory version](#move-to-the-directory-version).

- You need your CustomerLabs login and authenticator. You must be an admin or standard member of the account.
- Access is read-only. Personal data is masked. Unmasking is not available yet.
- Each chat works on one account that you pick in your browser.
- Each query that runs is billed to that account in usage units, and the answer states them.

The full guide is at https://www.customerlabs.com/docs/mcp/.

## Install in Claude Code

If you added CustomerLabs by hand before, first run `claude mcp remove --scope user customerlabs-mcp` in a terminal. Otherwise that connector hides the one from the plugin.

1. In Claude Code, run these commands in order.

   ```text
   /plugin marketplace add customerlabs/ai-plugins#early-access
   /plugin install customerlabs@customerlabs
   /reload-plugins
   ```

2. Run `/mcp`, select `plugin:customerlabs:customerlabs-mcp` and choose **Authenticate**. Sign in with your CustomerLabs login and authenticator.
3. Run `/customerlabs:activate-customerlabs`. Open the link, check that the page shows the same chat code, pick the account and return to say "done".

## Install in Claude Desktop and claude.ai

1. Download `customerlabs-plugin-for-claude-<version>.zip` from the latest release on the **Releases** page of this repository. Do not unzip it. Do not use the **Source code** downloads or GitHub's **Download ZIP**.
2. Open **Customize**, then **Plugins**. Choose **Add**, then **Upload plugin**, and select the zip.
3. Open the plugin's **Connectors** tab and add **customerlabs-mcp**. If Claude asks for a sign-in method, choose **OAuth**, even if it suggests **No sign-in**.
4. Choose **Connect**. The CustomerLabs login page must open. Sign in with your login and authenticator.
5. In a new chat, type `/activate-customerlabs`. Open the link, check that the page shows the same chat code, pick the account and return to say "done".

**It says connected, but no CustomerLabs login page opened?** You are not signed in yet. Open the connector, choose **Disconnect**, then **Connect**, and complete the login. Then start a new chat.

If you added CustomerLabs by hand as a custom connector before, remove that one. Keep one connector for this address.

On Team and Enterprise plans, an Owner may have to allow plugins and add the connector first. To give the plugin to everyone, an Owner uploads the same zip under **Organization settings**, then **Plugins & skills**.

## Install in Codex

This works in Codex CLI and in Codex in the ChatGPT desktop app. It does not work in normal ChatGPT chats yet.

1. In a terminal, run these commands in order.

   ```text
   codex plugin marketplace add customerlabs/ai-plugins@early-access
   codex plugin add customerlabs@customerlabs
   codex mcp login customerlabs-mcp
   ```

2. Sign in with your CustomerLabs login and authenticator.
3. In a new chat, type `$activate-customerlabs`. Open the link, check that the page shows the same chat code, pick the account and return to say "done".

## Every day

- A sign-in lasts up to 24 hours. After that, sign in again and activate each chat again.
- For another account, open a new chat and activate it there.
- Your sign-ins and active chats are listed at https://mcp.customerlabs.com/monitoring/sessions. You can end them there.

## Get a newer version

- **Claude Code**. In a terminal, run `claude plugin marketplace update customerlabs`, then `claude plugin update customerlabs@customerlabs`.
- **Claude Desktop and claude.ai**. Download the zip of the newest release and upload it the same way.
- **Codex**. Run `codex plugin marketplace upgrade customerlabs`.

## Move to the directory version

Your data and accounts are not affected. Remove this version first, so that you do not have two copies.

- **Claude Code**. Run `/plugin uninstall customerlabs@customerlabs`, then `/plugin marketplace remove customerlabs`.
- **Claude Desktop and claude.ai**. Open **Customize**, then **Plugins**, open **CustomerLabs** and choose **Remove**.
- **Codex**. Run `codex plugin remove customerlabs@customerlabs`, then `codex plugin marketplace remove customerlabs`.

Then install **CustomerLabs** from the directory, sign in and activate a new chat.

## License

MIT. See [LICENSE](LICENSE).
