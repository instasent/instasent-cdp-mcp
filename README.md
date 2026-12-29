# Instasent Platform MCP

<img src="assets/logo.svg" alt="Instasent" width="64" align="right">

The official MCP server of [Instasent](https://www.instasent.com) Platform. Messaging infrastructure for
marketing: RCS and SMS campaigns, flows and audiences for AI agents. Connect the assistant you already use to
your Instasent project and work with your audience, segments, campaigns, flows and reports in plain language.

This is a **remote server** hosted by Instasent. There is nothing to install or run: you add its URL to
your MCP client and log in with your Instasent account. This repository holds its public listing
(`server.json`, logo and this guide); the server itself is not open source.

```
https://mcp.instasent.com/platform
```

- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE and dynamic client registration. Your client registers itself, you
  log in to Instasent, approve the permissions and pick a project. No API key to copy.
- Registry name: `com.instasent/platform`

## Connect it

Full step-by-step guide, kept current for each client:
**[Connect your AI (MCP)](https://docs.instasent.com/platform/en/developers-and-apps/connect-your-ai/)**.

**Claude**: Customize → Connectors → Add custom connector, paste `https://mcp.instasent.com/platform`, then
enable Instasent per conversation from + → Connectors.

**ChatGPT**: enable developer mode (Settings → Apps & Connectors → Advanced settings), then Settings →
Connectors → Create, paste the same URL and choose OAuth.

**Claude Code**:

```bash
claude mcp add --transport http instasent https://mcp.instasent.com/platform
claude mcp login instasent
```

**Cursor**, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "instasent": {
      "url": "https://mcp.instasent.com/platform"
    }
  }
}
```

**Any other MCP client** that supports remote servers with OAuth: use the URL above. Clients that only
speak stdio can go through [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "instasent": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.instasent.com/platform"]
    }
  }
}
```

## What it does

The tools your assistant sees depend on the permissions you approve when you connect. With all of them:

- **Project and audience**: project setup and brand, attributes and event types, audience overview,
  contact counts and search, attribute coverage, event volumes and journeys.
- **Segments**: list, inspect and see where a segment is used; save new segments and edit them.
- **Campaigns**: list and read RCS and SMS campaigns; create drafts, edit, estimate and delete them.
- **Flows (automations)**: list and read flows and templates; create and edit flows as drafts.
- **Senders and readiness**: senders, registration checklists, channel and project readiness.
- **Reports**: reports, time series and comparisons.
- **Media library** and the **project memory** your team keeps.
- **Help**: search the Instasent knowledge base and developer docs from the conversation.

Every tool declares MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`,
`openWorldHint`), so your client can ask before anything that changes data.

## What it never does

It never sends a message and never activates a campaign or a flow. It prepares the work; a person
confirms it in the Instasent dashboard. You can revoke the connection at any time from **Connected apps**
in the dashboard.

## Support

- Documentation: [docs.instasent.com](https://docs.instasent.com)
- Support: from the Instasent dashboard, or through [instasent.com](https://www.instasent.com)

## License

The contents of this repository are under the [MIT License](LICENSE). The Instasent service is governed by
its own terms of service.
