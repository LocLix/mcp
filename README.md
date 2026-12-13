# Loclix Official MCP Server & AI Plugins

Connect **Antigravity**, **Claude Code**, **OpenAI Codex**, **Cursor**, **VS Code**, and any Streamable HTTP MCP client directly to your Loclix Cloud, WAF, Zero Trust, Tunnels, and IPAM services.

- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.loclix.net/mcp`
- **Discovery Metadata:** `https://mcp.loclix.net/.well-known/mcp.json`
- **Live OpenAPI 3.1.0 Spec:** `https://api.loclix.net/v1/openapi.json`
- **Documentation & Playground:** `https://docs.loclix.dev/api/mcp/`

## Self-Populating Architecture

The Loclix MCP server compiles its tool catalog dynamically from the live federated OpenAPI 3.1.0 specification at `https://api.loclix.net/v1/openapi.json`. Whenever new endpoints are added to Loclix Cloud, WAF, or future services, they automatically appear in `tools/list` with full JSON Schema validation, safety annotations, and per-key RBAC scope filtering.

## Prerequisites

1. Sign in to the Loclix customer portal (`https://billing.loclix.io`) and open **Account → API Keys**.
2. Create an account-level API key (`lx_cust_...`) with the scopes you want to grant your AI agent (for example, `customer:waf:read` for read-only inspection or `customer:*` for full automation).
3. Export it in your environment:
   ```bash
   export LOCLIX_API_KEY="lx_cust_..."
   ```

## Install by Platform

### Claude Code
```bash
/plugin marketplace add LocLix/mcp
/plugin install loclix@loclix
```

### Google Antigravity
Copy or clone this repository into `~/.gemini/config/plugins/loclix` (or install from the Antigravity Agent Marketplace once listed):
```bash
git clone https://github.com/LocLix/mcp.git ~/.gemini/config/plugins/loclix
```

### OpenAI Codex CLI
Add to `~/.codex/config.toml` (see [configs/codex.toml](configs/codex.toml)):
```toml
[mcp_servers.loclix]
url = "https://mcp.loclix.net/mcp"
bearer_token_env_var = "LOCLIX_API_KEY"
```

### T3 Code
T3 Code automatically inherits `loclix` if you already installed it in Claude Code, Codex, or Cursor. To add it directly in T3 Code's MCP Gateway:
1. Open **Settings → Tools → + Add server** in T3 Code.
2. Select **HTTP / Streamable HTTP** and enter:
   - **URL:** `https://mcp.loclix.net/mcp`
   - **Header:** `Authorization: Bearer lx_cust_...`
3. All coding agents running inside T3 Code immediately share the self-populating Loclix tools (see [configs/t3code-mcp.json](configs/t3code-mcp.json)).

### Cursor
Add to `.cursor/mcp.json` (see [configs/cursor-mcp.json](configs/cursor-mcp.json)):
```json
{
  "mcpServers": {
    "loclix": {
      "url": "https://mcp.loclix.net/mcp",
      "headers": {
        "Authorization": "Bearer ${env:LOCLIX_API_KEY}"
      }
    }
  }
}
```

### VS Code
Copy [configs/vscode-mcp.json](configs/vscode-mcp.json) to `.vscode/mcp.json`—VS Code will securely prompt for your `lx_cust_...` key.
