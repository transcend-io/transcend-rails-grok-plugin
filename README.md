# Transcend Rails for Grok Build

Connect [Grok Build](https://docs.grok.com/build/agents-window/mcp) to **Transcend Rails Agent Controls** — the governed Meta MCP gateway for your organization. Agents use MCP tools only within policy: allow, deny, or require approval, with an audited decision trail.

**MCP URL (US):** `https://mcp.us.withrails.ai/mcp/agent`

## Requirements

- A **Transcend Rails** workspace (organization) with Agent Controls enabled
- A Rails user account in that organization
- A client that supports remote MCP with **browser OAuth** (authorization code + PKCE)

Ask your Rails administrator if you are unsure whether your workspace is ready.

## Install

1. Install this plugin from the Grok Build Marketplace, or add the MCP URL manually.
2. Select **Connect** / sign in when prompted.
3. On the Transcend Rails consent screen, choose your organization and approve scopes.

This plugin declares the public OAuth client ID `myelin_cursor_plugin` with scopes `mcp` and `offline_access`. That client ID is a static public client — not a secret. Transcend Rails does not require a client secret for this flow.

First successful authorization auto-registers a connected agent for your user (empty MCP server assignment by default — fail-closed). An administrator must assign MCP servers / policy before tools appear.

## Manual `mcp.json` (without the plugin)

```json
{
  "mcpServers": {
    "transcend-rails": {
      "type": "streamable-http",
      "url": "https://mcp.us.withrails.ai/mcp/agent",
      "auth": {
        "CLIENT_ID": "myelin_cursor_plugin",
        "scopes": ["mcp", "offline_access"]
      }
    }
  }
}
```

## Smoke test

Ask: “Call `get_status` on Transcend Rails Agent Controls.”

Approve the tool call. Confirm `get_status` succeeds and reports connection / assignment health. If the tool list is empty after OAuth, ask an administrator to assign MCP servers.

## Docs and product

- [Transcend Rails](https://withrails.ai)
- [Rails app](https://app.withrails.ai)

## Network endpoints

| Endpoint                                  | Purpose                         |
| ----------------------------------------- | ------------------------------- |
| `https://mcp.us.withrails.ai/mcp/agent`   | Hosted Meta MCP gateway (US)    |
| `https://api.us.withrails.ai`             | Rails US API / OAuth            |
| `https://app.withrails.ai`                | Rails dashboard / consent UI    |

No API keys, client secrets, tenant IDs, or Bearer tokens are stored in this repository. Auth is browser OAuth only. This plugin uses the US Meta MCP URL only (not a path-tenant `/mcp/{tenant}/agent` URL).
