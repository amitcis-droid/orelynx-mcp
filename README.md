# OreLynx Remote MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.amitcis--droid%2Forelynx--mcp-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=orelynx)
[![OreLynx Mining Operations & Compliance MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.github.amitcis-droid/orelynx-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.amitcis-droid/orelynx-mcp)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/amitcis-droid/orelynx-mcp)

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

## Directory Listings
- **Official MCP Registry:** `io.github.amitcis-droid/orelynx-mcp`
- **Glama MCP Connector:** https://glama.ai/mcp/connectors/io.github.amitcis-droid/orelynx-mcp
- **mcpservers.org:** https://mcpservers.org/servers/amitcis-droid/orelynx-mcp

## Tools (13 Annotated Single-Tenant Tools)
- **Read (`mcp.read`):** `list_tenants`, `get_tenant_billing_entitlements`, `list_projects`, `get_project_summary`, `list_sites`, `list_mineral_rights`, `list_samples`, `list_lab_requests`, `list_work_queue`, `search_workspace`
- **Write (`mcp.write`, paid entitlement + FORCE RLS):** `create_corrective_action`, `complete_corrective_action`, `verify_corrective_action`.

## Pricing & Support
Commercial plans start at $3,600/year USD (Laboratory Essentials) and $7,200/year USD (Explorer); see https://www.orelynx.com/pricing/.

Support: `help@orelynx.com` · Privacy: https://www.orelynx.com/legal/privacy/ · Terms: https://www.orelynx.com/legal/terms/
