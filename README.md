<p align="left">
  <img src="assets/logo.svg" alt="Loclix" height="36" />
</p>

# Loclix Official MCP Server & AI Plugins

Connect **Antigravity**, **Claude Code**, **OpenAI Codex**, **T3 Code**, **Cursor**, **VS Code**, and any Streamable HTTP MCP client directly to your Loclix Cloud, WAF, Zero Trust, Tunnels, and IPAM services.

- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.loclix.net`
- **Authentication:** One-click visual browser sign-in via **OAuth 2.1 (PKCE)** — no manual API key setup required
- **Documentation & API Reference:** `https://docs.loclix.dev/api/mcp/`

## How Sign-In Works

After installing the plugin or adding `https://mcp.loclix.net`, click **Connect / Sign in** in your client:
1. Your browser opens **Sign in with Loclix**.
2. Choose the permissions and duration you want to grant (for example, full account access or read-only WAF access).
3. Click **Authorize** — your client connects automatically. You can revoke any connected client anytime in **Account → API Keys**.

## Install by Platform

### Google Antigravity
Install **Loclix** from the Antigravity Agent Marketplace, or install directly from this repository:
```bash
git clone https://github.com/LocLix/mcp.git ~/.gemini/config/plugins/loclix
```
Then click **Sign in** on the Loclix plugin card to authorize your account in the browser.

### Claude Code
```bash
/plugin marketplace add LocLix/mcp
/plugin install loclix@loclix
```
Run `/mcp` and select **loclix → Authenticate** to complete browser sign-in.

### OpenAI Codex CLI
Add to `~/.codex/config.toml` (see [configs/codex.toml](configs/codex.toml)):
```toml
[mcp_servers.loclix]
url = "https://mcp.loclix.net"
```
Then sign in visually via browser:
```bash
codex mcp login loclix
```

### T3 Code
T3 Code automatically inherits `loclix` if you already installed it in Claude Code, Codex, or Cursor. To add it directly in T3 Code:
1. Open **Settings → Tools → + Add server**.
2. Select **HTTP / Streamable HTTP** and enter `https://mcp.loclix.net`.
3. Click **Connect** to sign in with Loclix in your browser (see [configs/t3code-mcp.json](configs/t3code-mcp.json)).

### Cursor
Add to `.cursor/mcp.json` (see [configs/cursor-mcp.json](configs/cursor-mcp.json)) and click **Connect** in **Settings → MCP**:
```json
{
  "mcpServers": {
    "loclix": {
      "url": "https://mcp.loclix.net"
    }
  }
}
```

### VS Code
Copy [configs/vscode-mcp.json](configs/vscode-mcp.json) to `.vscode/mcp.json` and click **Start / Sign in** when prompted.

## Headless / CI Automation (Optional)
For non-interactive environments where a browser is unavailable, you can still pass a customer API key created in **Account → API Keys** as `Authorization: Bearer lx_cust_...`.
