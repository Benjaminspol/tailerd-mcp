# Tailerd MCP Server

**Swedish second-hand fashion market intelligence for AI assistants** — real market price verification in SEK, true size & wool shrinkage checks, cross-platform second-hand search (Vinted, Plick, Sellpy), polite Swedish haggle offers, and physical store inventory (Stadsmissionen).

- **Remote Endpoint (Streamable HTTP):** `https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp`
- **Public Tier:** 5 read-only tools + market stats resource work out of the box with no API key (60 req/min per IP).
- **GPU Image Forensics (`forensic_image_verify`):** Requires an API key (`X-API-Key` or `Authorization: Bearer`) — request one at [tailerd.se/b2b](https://www.tailerd.se/b2b).

---

## Quick Setup (All Major AI Clients)

### Claude Code
```bash
claude mcp add --transport http --scope user tailerd https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp
```

### Antigravity / Cursor / Claude Desktop (`mcpServers` JSON)
Add to your `mcp_config.json`, `.cursor/mcp.json`, or `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "tailerd": {
      "url": "https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp"
    }
  }
}
```
*(If your client requires `serverUrl` instead of `url`, use `"serverUrl": "https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp"`.)*

### OpenAI Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.tailerd]
url = "https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp"
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "tailerd": {
      "type": "http",
      "url": "https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp"
    }
  }
}
```

### MCP Inspector
```bash
npx @modelcontextprotocol/inspector https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp
```

---

## Available Tools & Resources

| Tool | Access | Description |
|---|---|---|
| `verify_garment_price` | Public | Compare an asking price in SEK against verified market comps (`FYND`, `RÄTT_PRIS`, `ÖVERPRIS`, `OTILLRÄCKLIG_DATA`). |
| `check_true_size_and_shrinkage` | Public | Detect wool/cashmere shrinkage and true garment size from chest width in cm. |
| `search_stitch_listings` | Public | Search active second-hand listings with brand/price/exclude filters and cross-platform deduplication. |
| `search_exclusive_store_inventory` | Public | Search physical store inventory (Stadsmissionen) and non-Vinted/Tradera listings. |
| `get_haggle_recommendation` | Public | Compute clearing price, recommended bid, and a polite Swedish haggle message. |
| `forensic_image_verify` | API Key | AI garment inspection (brand, garment type, material, defects, authenticity indicator). |

**Resource:** `tailerd://market-stats/summary` — indexed garments and unique brands in Tailerd's Swedish market database.
