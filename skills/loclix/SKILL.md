---
name: loclix
description: Manage Loclix Cloud VMs, WAF websites, security rules, upload file-type validation, Zero Trust applications, Tunnels, and IPAM through the official Loclix MCP server (https://mcp.loclix.net).
---

# Loclix Platform Skill

Use the `loclix` MCP server (`https://mcp.loclix.net`) to inspect and manage Loclix Cloud and Web resources safely.

## Capabilities
- **Full platform coverage**: Manage Loclix Cloud VMs, firewalls, WAF websites, TLS, caching, IP lists, Zero Trust applications, Tunnels, and IPAM through typed `loclix_*` tools.
- **Least-privilege scopes**: Only tools permitted by the authenticated `lx_cust_...` API key's scopes appear in `tools/list`.
- **Built-in documentation**: Use `loclix_list_docs` and `loclix_read_doc` to consult up-to-date Loclix guides from `https://docs.loclix.dev` before making configuration changes.

## Recommended Workflow
1. **Verify identity & scopes first**: Call `loclix_get_me` (or `loclix_get_customer_me`) to see the active customer account, granted RBAC scopes, and enabled services (`waf`, `cloud`, `ipam`).
2. **Read before writing**: Fetch the current resource state (e.g., website details, VM configuration, IP lists, or Zero Trust config) before sending a `PUT`/`PATCH` update so you never overwrite unrelated settings.
3. **Confirm destructive actions**: Always ask the user before deleting websites, terminating/reinstalling VMs, purging all cache on production domains, or revoking active Zero Trust sessions.
4. **WAF upload validation**: When configuring strict upload file-type validation on a website, update `policy.upload_endpoints[]` with canonical lowercase types (`png`, `jpg`, `gif`, `webp`, `bmp`, `ico`, `avif`, `heic`, `tiff`, `mp4`, `mov`, `webm`, `mkv`, `mp3`, `wav`, `ogg`, `flac`, `pdf`, `zip`, `gz`, `bz2`, `xz`, `zst`, `7z`, `tar`).
5. **Security & Secrets**: Never echo or log the user's `LOCLIX_API_KEY` (`lx_cust_...`). All API calls are automatically authenticated over TLS 1.3 with post-quantum key exchange and audited by the Loclix API Gateway.
