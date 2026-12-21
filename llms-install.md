# Installing PrognosX Remote MCP Server in Cline

PrognosX is a **remote Streamable HTTP MCP server** — no local build, Python, or Node runtime is required, and **no API key** is needed for read-only guest access.

## Remote Endpoint
- **URL:** `https://prognosx.com/mcp`
- **Transport:** `streamableHttp` (MCP Streamable HTTP)
- **Auth:** None required for guest access (60 req/min per IP)

## Option 1: Cline CLI
```bash
cline mcp add prognosx https://prognosx.com/mcp --transport streamableHttp --yes
```

## Option 2: Cline MCP Settings JSON (`cline_mcp_settings.json`)
Add the following entry under `mcpServers`:

```json
{
  "mcpServers": {
    "prognosx": {
      "url": "https://prognosx.com/mcp",
      "transportType": "streamableHttp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## Verification
After adding the server, test it by calling `pick_of_the_day` or `big_money_radar`. No credentials are required.
