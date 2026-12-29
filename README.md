# NoctHost MCP server

[![NoctHost MCP connector](https://glama.ai/mcp/connectors/com.nocthost/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.nocthost/mcp)

Create, manage and destroy hourly-billed cloud servers from an AI assistant or coding agent.

NoctHost gives you one account, one prepaid USD balance (card or cryptocurrency) and one API for servers on **NoctHost Cloud (AS218109)**, **Hetzner**, **Vultr**, **DigitalOcean**, **Linode** and **OVHcloud**, plus Linux bare metal on **Cherry Servers**, including NVIDIA GPU servers and Windows Server BYOL.

- **Full endpoint (50 tools):** `https://mcp.nocthost.com/mcp` (Streamable HTTP)
- **Compact core endpoint (14 tools, <4.2k tokens):** `https://mcp.nocthost.com/mcp/core` (Streamable HTTP, ideal for clients with strict tool-schema budgets)
- **Auth:** **OAuth 2.1 (PKCE S256, CIMD & DCR)** one-click sign-in — no API key needed in Claude, ChatGPT, Claude Code, Codex or Cursor — or personal API key `Authorization: Bearer nh_...` (Profile → API keys)
- **Docs:** https://nocthost.com/docs/mcp
- **Official MCP Registry name:** `com.nocthost/mcp` (`v2.0.2`)

The server is hosted, so there is nothing to install. This repository holds the client configuration and the Official MCP Registry manifest (`server.json`).

## Connect

### One-click OAuth 2.1 (Recommended)

**Claude.ai / Claude Desktop / ChatGPT / Cursor**

Add the remote MCP URL with no custom headers:

- Full toolset (servers, volumes, backups, load balancers, domains, webhooks, billing, support): `https://mcp.nocthost.com/mcp`
- Compact core toolset (discovery, quote, deploy, power, destroy, top-up, support): `https://mcp.nocthost.com/mcp/core`

Your client discovers OAuth metadata automatically (`/.well-known/oauth-protected-resource/mcp`), signs you in at `nocthost.com`, and lets you set an explicit hourly spend cap.

**Claude Code**

```bash
claude mcp add --transport http nocthost https://mcp.nocthost.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "nocthost": {
      "url": "https://mcp.nocthost.com/mcp"
    }
  }
}
```

### API key authentication (`nh_...`)

For headless scripts or clients without MCP OAuth:

```json
{
  "mcpServers": {
    "nocthost": {
      "url": "https://mcp.nocthost.com/mcp",
      "headers": { "Authorization": "Bearer nh_your_key" }
    }
  }
}
```

## Guardrails

- Every spending call (`create_server`, `add_volume`, `create_load_balancer`, etc.) requires `max_hourly_usd` (and OAuth grants enforce an account-level hourly spend cap set at consent time).
- Destructive calls (`destroy_server`, `reinstall_server`, `delete_volume`, etc.) require `confirm: true` (and the exact server label for `destroy_server`). Without `confirm: true`, the tool only describes what would happen.
- Pass your SSH public key as `ssh_public_key`. Without one, a generated root password is returned once.

## Example prompts

- "Spin up a small Ubuntu server in Frankfurt for an hour, here is my key: ssh-ed25519 AAAA..."
- "What is the cheapest NVIDIA GPU available in Europe right now, and how long does my balance last?"
- "List my servers and destroy the ones labelled test."

## Links

- Docs: https://nocthost.com/docs/mcp
- Glama connector: https://glama.ai/mcp/connectors/com.nocthost/mcp
- REST API & OpenAPI 3.1: https://nocthost.com/docs/api · https://nocthost.com/openapi.json
- APIs.json discovery: https://nocthost.com/.well-known/apis.json
- Agent Card: https://mcp.nocthost.com/.well-known/agent-card.json
- Guide for AI agents: https://nocthost.com/llms.txt
- Website: https://nocthost.com
