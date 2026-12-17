# Tailerd MCP — Fashion & Second-Hand Intelligence for AI Agents

[![MCP Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0E9F6E)](https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**The fashion & circular resale intelligence MCP server.** Give Claude, Antigravity, Codex, Cursor, Windsurf, or any MCP-compatible AI agent instant access to:

- **Verified second-hand market pricing in SEK** (`FYND` / `RÄTT_PRIS` / `ÖVERPRIS` / `SUPERFYND`)
- **True garment sizing & wool/cashmere shrinkage detection** from chest width in cm
- **Cross-platform second-hand search** across Vinted, Plick, and Sellpy with duplicate clustering
- **Polite Swedish haggle offers** computed from real clearing-price curves
- **Physical store inventory** (Stadsmissionen) for local 24h holds
- **Garment photo forensics** (brand, material, defects, authenticity indicator — API key tier)

**Live Public Endpoint:** `https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp`
*(5 read-only tools + market stats resource are open with zero auth at 60 req/min per IP. GPU image forensics requires an API key from [tailerd.se/b2b](https://www.tailerd.se/b2b).)*

---

## Quick Install

### Claude Code
```bash
claude mcp add --transport http --scope user tailerd https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp
```

### Antigravity (Plugin or `mcp_config.json`)
This repository is also a ready-to-install Antigravity plugin (`plugin.json` + `mcp_config.json` + `skills/tailerd-fashion/SKILL.md`). Or add directly to `mcp_config.json`:
```json
{
  "mcpServers": {
    "tailerd": {
      "serverUrl": "https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp"
    }
  }
}
```

### Cursor / Windsurf / Claude Desktop
Add to your MCP config (`.cursor/mcp.json` or `claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "tailerd": {
      "url": "https://benjaminspol--tailerd-stitch-core-web.us-east.modal.run/mcp"
    }
  }
}
```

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

## Example Prompts

- *"Is 700 SEK a fair price for Acne Studios jeans in good condition?"*
- *"Check if this size L Filippa K merino wool sweater with 50 cm chest width has shrunk."*
- *"Find Acne Studios wool scarves on Swedish second-hand platforms, excluding multicolor logos."*
- *"Generate a polite Swedish haggle message for the cheapest listing from a search."*

Example verified response from `verify_garment_price`:
```json
{
  "estimated_market_median_sek": 400,
  "fair_price_range_sek": [260, 580],
  "price_delta_pct": 75.2,
  "verdict": "ÖVERPRIS",
  "confidence": "medel",
  "expected_sale_price_sek": 308,
  "recommended_max_bid_sek": 360,
  "sample_size": 97,
  "is_superfynd": false,
  "data_source": "comps",
  "tailerd_url": "https://www.tailerd.se/?q=Acne%20Studios%20jeans"
}
```

---

## Tools & Resources

| Tool | Access | Description |
|---|---|---|
| `verify_garment_price` | Public | Compare an asking price in SEK against verified market comps (`FYND`, `RÄTT_PRIS`, `ÖVERPRIS`, `OTILLRÄCKLIG_DATA`). Accepts English or Swedish garment types. |
| `check_true_size_and_shrinkage` | Public | Detect wool/cashmere shrinkage and true garment size from chest width in cm. |
| `search_stitch_listings` | Public | Search active second-hand listings (English or Swedish queries) with brand, min/max price, size, store, and exclude filters plus cross-platform deduplication. |
| `search_exclusive_store_inventory` | Public | Search physical store inventory (Stadsmissionen) and non-Vinted/Tradera listings (Sellpy, Plick) with min/max price and size filters. |
| `get_haggle_recommendation` | Public | Compute clearing price, recommended bid, and a polite Swedish haggle message for an `item_id` returned by search. |
| `forensic_image_verify` | API Key | AI garment inspection via `image_url`, `image_base64`, or `image_path` (brand, garment type, material, defects, authenticity indicator). |

**Resource:** `tailerd://market-stats/summary` — indexed garments and unique brands in Tailerd's Swedish market database.
