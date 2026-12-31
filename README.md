# OreLynx Remote MCP Server

Official **OreLynx** Streamable HTTP Remote MCP Server (`https://web.orelynx.com/api/mcp`), authenticated via **OAuth 2.1 PKCE (S256) + Dynamic Client Registration (RFC 7591)**.

## Quick Connect
```json
{
  "mcpServers": {
    "orelynx": {
      "type": "http",
      "url": "https://web.orelynx.com/api/mcp"
    }
  }
}
```

## Discovery Endpoints
- Protected Resource (RFC 9728): `https://web.orelynx.com/.well-known/oauth-protected-resource`
- Authorization Server (RFC 8414): `https://web.orelynx.com/.well-known/oauth-authorization-server`

## Tools (13 Annotated Single-Tenant Tools)
- **Read (`mcp.read`):** `list_tenants`, `get_tenant_billing_entitlements`, `list_projects`, `get_project_summary`, `list_sites`, `list_mineral_rights`, `list_samples`, `list_lab_requests`, `list_work_queue`, `search_workspace`
- **Write (`mcp.write`, paid entitlement + FORCE RLS):** `create_corrective_action`, `complete_corrective_action`, `verify_corrective_action`.

Support: `help@orelynx.com` · Privacy: https://www.orelynx.com/privacy
