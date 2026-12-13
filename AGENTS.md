# Loclix MCP Instructions

When working with Loclix infrastructure (Cloud VMs, WAF websites, Zero Trust, Tunnels, IPAM):

1. Use the `loclix` MCP server (`https://mcp.loclix.net/mcp`) authenticated via `LOCLIX_API_KEY` (`lx_cust_...`).
2. Start by checking `loclix_get_me` to confirm available services and granted scopes.
3. Always read current configuration before applying `PUT` or `PATCH` updates.
4. Consult `loclix_list_docs` / `loclix_read_doc` whenever you need exact Loclix WAF, Zero Trust, Tunnel, or API semantics.
5. Ask for explicit confirmation before destructive actions (deleting sites, reinstalling/stopping production VMs, removing firewall rules).
