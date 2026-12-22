# HARD MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-flindev-hard-mcp-e2ce0cb5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-flindev-hard-mcp-e2ce0cb5)

HARD's remote MCP server lets an AI agent check a message, link or phone number for a scam, and check a company before it signs in there on someone's behalf. It's the same scam check that [HARD](https://hard.fyi) runs in its browser extension and phone apps.

- **Endpoint:** `https://api.hard.fyi/mcp` (streamable HTTP)
- **Registry name:** `fyi.hard/hard` in the [official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=fyi.hard)
- **Sign-in:** none
- **Cost:** free

## Tools

| Tool | What it does |
|---|---|
| `check_for_scam` | Takes a message, email, link or phone number exactly as received. Returns a verdict (`scam`, `likely_scam`, `unclear`, `likely_safe`), a one-line headline, the reasons, what to do, and a page the user can share with family. |
| `check_company_for_agents` | Takes a domain such as `example.com`. Reads the company's Personal Agent Protocol card (`/.well-known/poppy.json`) and answers `ok`, `caution`, `danger` or `none`, with findings: lookalike domains, a brand name on someone else's domain, cards that fail the protocol's checks, sign-in that asks for the password, and permissions that can't be undone. |

Both tools are read-only.

## Connect

Claude (claude.ai or the desktop app): **Settings → Connectors → Add custom connector**, and paste `https://api.hard.fyi/mcp`.

Claude Code:

```bash
claude mcp add --transport http hard https://api.hard.fyi/mcp
```

Any client that reads a JSON config:

```json
{
  "mcpServers": {
    "hard": {
      "type": "http",
      "url": "https://api.hard.fyi/mcp"
    }
  }
}
```

## Try it

```bash
curl -s https://api.hard.fyi/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## About

HARD is scam protection for families, made in Sydney by Flindev Pty Ltd. The server runs on HARD's own infrastructure, so this repository holds only its registry manifest (`server.json`) and this guide. Questions: [hard.fyi/support](https://hard.fyi/support/).
