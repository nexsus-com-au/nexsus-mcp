## Connect another assistant

At the end of this page your assistant, or your own code, can reach your Nexsus workspace at its MCP address, the one address every assistant connects to: https://app.nexsus.com.au/mcp.

## Before you start

You need a Nexsus workspace: [Getting started with Nexsus](/docs/nexsus-getting-started/2-getting-started-with-nexsus.html). There are two ways in.

## By signing in

Add the MCP address your dashboard shows to your assistant as a connector, then sign in and approve. An assistant that supports MCP's sign-in needs the address alone: it opens our page **Authorize access**, where you sign in as in [Connect Nexsus to Claude](/docs/nexsus-getting-started/1a-connect-nexsus-to-claude.html).

## With an API key

An API key is a secret your own code sends instead of signing in. The steps below are the ones the release walk makes on a test account at every product deploy:

<p class="docs-checked" data-guide="key_path">Walked on 16 November 2026.</p>

1. On your dashboard, press **Governance**.
2. In the section **API keys**, type a name in the box **A label for the new key**, then press **Mint a key**.
3. Copy the key at once: it is shown only now, and Nexsus keeps only a hash of it. [You hold the keys](/pillars/sovereignty.html#you-hold-the-keys); the exact terms are on the [Security page](/security.html#connections).
4. Send the key with every request to the MCP address, as one header: `Authorization: Bearer <your key>`.
5. To end it, press **Revoke** beside the key. The section says: **a revoked key is refused at once**.

The walk's own request lists the five tools. Put your key in place of the brackets:

```text
curl -X POST https://app.nexsus.com.au/mcp \
  -H "Authorization: Bearer <your key>" \
  -H "Accept: application/json, text/event-stream" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": {}}'
```

## Claude Desktop

<p class="docs-checked" data-guide="claude">Checked against <a href="https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp">Get started with custom connectors using remote MCP</a> on 16 November 2026; not yet walked.</p>

The custom connector you add in Claude is on Claude Desktop too: Anthropic's page says remote connectors "are configured and brokered through your Claude account". Follow [Connect Nexsus to Claude](/docs/nexsus-getting-started/1a-connect-nexsus-to-claude.html). Claude Desktop's file claude_desktop_config.json is for servers on your own computer, which Nexsus is not.

## Claude Code

<p class="docs-checked" data-guide="claude_code">Checked against <a href="https://code.claude.com/docs/en/mcp">Connect Claude Code to tools via MCP</a> on 16 November 2026; not yet walked.</p>

Add Nexsus with your key, in one command:

```text
claude mcp add --transport http nexsus https://app.nexsus.com.au/mcp --header "Authorization: Bearer <your key>"
```

Or leave out the header, then type /mcp in Claude Code and choose Nexsus to sign in.

## Cursor

<p class="docs-checked" data-guide="cursor">Checked against <a href="https://cursor.com/docs/mcp">Model Context Protocol (MCP)</a> on 16 November 2026; not yet walked.</p>

Add one entry to the file ~/.cursor/mcp.json, the form Cursor's page gives, and set NEXSUS_API_KEY in your environment to your key:

```json
{"mcpServers": {"nexsus": {"url": "https://app.nexsus.com.au/mcp", "headers": {"Authorization": "Bearer ${env:NEXSUS_API_KEY}"}}}}
```

## When a step fails

See [Troubleshooting](/docs/nexsus-getting-started/9-troubleshooting.html).

## Next

Save your first note and find it on your dashboard: [Your first session](/docs/nexsus-getting-started/2a-your-first-session.html).
