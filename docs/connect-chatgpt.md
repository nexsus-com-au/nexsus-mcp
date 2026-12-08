## Connect Nexsus to ChatGPT

At the end of this page ChatGPT can use your Nexsus workspace in a conversation: OpenAI's page calls Nexsus a custom MCP server, which ChatGPT adds as a plugin.

## Before you start

- A Nexsus workspace: [Getting started with Nexsus](/docs/nexsus-getting-started/2-getting-started-with-nexsus.html).
- A ChatGPT account. OpenAI's page says: "Account and workspace policies apply to adding and using custom MCP servers." It names no plan, so this page does not say which plans can do this.

The steps inside ChatGPT are OpenAI's own, from its page:

<p class="docs-checked" data-guide="chatgpt">Checked against <a href="https://developers.openai.com/plugins/deploy/connect-chatgpt">Connect and test your plugin</a> on 16 November 2026; not yet walked.</p>

## Steps

1. Copy your MCP address: https://app.nexsus.com.au/mcp. Your dashboard's bar shows it beside **Your MCP endpoint — connect your AI here**, with a **Copy** button.
2. Go to ChatGPT Plugins (chatgpt.com/plugins).
3. Select the plus button, then **Add custom MCP server**.
4. Enter a name, such as Nexsus, and a description.
5. Under **Connection**, enter the address. It ends in /mcp.
6. Configure authentication, read the risk warning and select **I understand and want to continue**.
7. Select **Create as a plugin**, then review the tools it found: Nexsus lists five. What each may do: [Five doors, all watched](/pillars/governance.html#five-doors).
8. Install the plugin, start a new conversation, type @ in the prompt box and select it.
9. OpenAI's page does not say at which step the Nexsus sign-in page opens. When **Authorize access** opens, type your Nexsus **Email** and **Password** and press **Sign in & authorize**. With two-factor sign-in on, **Enter the 6-digit code from your authenticator app**, or a backup code, and press **Verify & authorize**.

## When a step fails

See [Troubleshooting](/docs/nexsus-getting-started/9-troubleshooting.html).

## Next

Save your first note and find it on your dashboard: [Your first session](/docs/nexsus-getting-started/2a-your-first-session.html).
