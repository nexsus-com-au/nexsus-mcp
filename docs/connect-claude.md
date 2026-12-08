## Connect Nexsus to Claude

At the end of this page Claude can use your Nexsus workspace in a chat: it saves and reads your records there through a connector, Claude's word for a link to another service.

## From Claude's directory

Nexsus is in Claude's directory: [Open Nexsus in Claude](https://claude.ai/directory/connectors/nexsus) and, on Claude's page, press Connect. New to Nexsus? [Get started](/docs/nexsus-getting-started/0-get-started.html) walks you through it, your free workspace included.

## As a custom connector

The steps below add the same address by hand.

## Before you start

- A Nexsus workspace: [Getting started with Nexsus](/docs/nexsus-getting-started/2-getting-started-with-nexsus.html).
- A Claude account. Anthropic's page says custom connectors are "available on Claude, Cowork, and Claude Desktop for users on Free, Pro, Max, Ultra, Team, and Enterprise plans. Free users are limited to one custom connector."
- On a Team or Enterprise plan, an Owner first adds the connector under Organization settings > Connectors; you then connect it under Customize > Connectors.

The steps inside Claude are Anthropic's own, from its page:

<p class="docs-checked" data-guide="claude">Checked against <a href="https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp">Get started with custom connectors using remote MCP</a> on 16 November 2026; not yet walked.</p>

## Steps

1. Copy your MCP address: https://app.nexsus.com.au/mcp. Your dashboard's bar shows it beside **Your MCP endpoint — connect your AI here**, with a **Copy** button.
2. In Claude, go to **Customize**, then **Connectors**.
3. Press **+ Add**, then **Add custom connector**.
4. Enter a name, such as Nexsus, and paste the address. Press **Continue**.
5. Claude shows the authentication settings it detected. Anthropic's page says to change them only if your server needs something different. Press **Continue**, then **Add**.
6. Press **Connect**. Nexsus's own sign-in page, **Authorize access**, opens.
7. Type your Nexsus **Email** and **Password** and press **Sign in & authorize**.
8. If two-factor sign-in is on, the page asks you to **Enter the 6-digit code from your authenticator app**, or a backup code. Do that and press **Verify & authorize**.
9. In a chat, press the **+** button, then **Connectors**, and switch Nexsus on for that chat.

## When a step fails

See [Troubleshooting](/docs/nexsus-getting-started/9-troubleshooting.html).

## Next

Save your first note and find it on your dashboard: [Your first session](/docs/nexsus-getting-started/2a-your-first-session.html).
