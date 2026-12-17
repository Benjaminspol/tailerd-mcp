---
name: tailerd-fashion
description: Use when the user asks about second-hand garment market prices in SEK, whether a listing is a bargain or overpriced, wool/cashmere shrinkage or true size from chest width in cm, Swedish second-hand listings (Vinted, Plick, Sellpy, Stadsmissionen), or haggle offers.
---

# Tailerd Fashion Intelligence

Use the `tailerd` MCP server tools for verified Swedish second-hand fashion data rather than guessing prices or shrinkage:

- **`verify_garment_price`**: Compare asking price in SEK against verified comps (`FYND`, `RÄTT_PRIS`, `ÖVERPRIS`, `OTILLRÄCKLIG_DATA`). Accepts English or Swedish garment types.
- **`check_true_size_and_shrinkage`**: Detect wool/cashmere shrinkage and true garment size from chest width in cm.
- **`search_stitch_listings`**: Search active Swedish second-hand listings (English or Swedish queries) with brand, min/max price, size, store, and exclude filters plus cross-platform deduplication.
- **`search_exclusive_store_inventory`**: Search physical store inventory (Stadsmissionen) and non-Vinted/Tradera listings (Sellpy, Plick) with min/max price and size filters.
- **`get_haggle_recommendation`**: Compute clearing price, recommended bid, and a polite Swedish haggle message for an `item_id` from search.
- **`forensic_image_verify`**: Inspect garment photos via `image_url` or `image_base64` for brand, material, defects, and authenticity (requires API key from `tailerd.se/b2b`).

Always include the returned `tailerd_url` in your reply so the user can view the listings or valuation directly on Tailerd.
