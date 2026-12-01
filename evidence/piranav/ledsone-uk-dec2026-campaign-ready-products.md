# Evidence: LEDSone UK Dec 2026 Campaign-Ready Products — Consolidated Export

**Date:** 2026-12-01
**Requirement IDs:** LEDSONE-UK-2026-12-01-004 / LEDSONE-UK-2026-12-01-005
**Queryable:** YES

---

## Task

From 175 products that sold in Dec 2025 but had zero orders in 2026, identify which still have real warehouse stock and export a consolidated campaign-ready CSV for a December 2026 re-engagement campaign.

---

## Stock Verification Approach

Piranav asked: "are you make sure is it in stock data are you collect?"

Confirmed two stock data sources:
1. `listings.shopify_listings.quantity` = Shopify-listed qty (capped, updated 2026-12-01 09:29) — NOT real warehouse stock
2. `inventory.physical_product_stock.quantity - reserved_quantity` = real available warehouse stock

The existing CSV was updated to add: `Warehouse Stock Total`, `Reserved Qty`, `Available Stock` from `inventory.physical_product_stock`.

**Stock join path:**
`shopify_listings.sku → inventory.products.sku/sku_original → physical_product_stock.inventory`

---

## Combo Product Stock Discovery

Piranav asked: "before tell me any other combo product exit there"

Most combo SKUs showed 0 warehouse stock because `physical_product_stock` tracks individual components, not assembled combo SKUs. Resolution: queried `order_management.order_combo` to get component SKUs per combo, then checked each component's available stock. Products were included only if MIN(component available stock) > 0.

---

## Results

### Singles (available warehouse stock, has Shopify Product ID)
- 22 unique SKUs identified from existing CSV (available_stock > 0 AND product_id not empty)
- 21 of these appear in the combo query results (confirmed via order_combo)
- 1 pure single not found in combo query: **PHSHF1PBRYB** (available=3,243)

### Combos (component-level stock available)
- 97 unique combo SKUs with available stock
- 117 total rows (some SKUs have multiple listing variants)

### Consolidated Export
- **Total rows: 118** (117 combos + 1 pure single)
- Sorted by Dec 2025 Qty Sold (highest first)

---

## Top 10 by Dec 2025 Sales Volume

| SKU | Type | Dec 2025 Qty | Available Stock | Listing Title |
|---|---|---|---|---|
| WSWTBM+ICT45E2760 | Combo | 12 | 49 | (unlisted) |
| ENC3402 | Combo | 10 | 72 | Green Brass / Yes |
| CRSF100CO+PHMU1PBRCO+LSDO210BC | Combo | 8 | 99 | Brushed Copper |
| LHHGE27WH2PK | Combo | 6 | 83 | 2 Pack |
| CRSF100CO+WSNW170CO+SCRN70CO+LSFT220CO | Combo | 6 | 269 | Copper / Without Bulb |
| CO332AGYFPK | Combo | 5 | 539 | 3 way / 100 |
| CCGNNWE362PK | Combo | 5 | 530 | 2 Pack |
| LSCO360BM2PK+RPR44WH2PK | Combo | 5 | 16 | Black / Pack 2 |
| CRSF120YB+WSRH230YB+LSMS320YE | Combo | 4 | 204 | Yellow / No |
| CRFF140GL+LHNSE27YB+SCRN70BM+LSFT220BC | Combo | 4 | 1851 | Brushed Copper / No |

---

## Report File

`reports/ledsone-uk/ledsone-uk-dec2026-campaign-ready-products.csv`
- 118 data rows + 1 header
- 16 columns: SKU, Type, Dec 2025 Qty Sold, Dec 2025 Orders, Shopify Product ID, Listing Title, Shopify Handle, Current Price (GBP), Compare Price (GBP), Product Type, Shopify Listed Qty, Available Stock, Image URL, Listing Status, Listing URL, Components Stock

---

## Prompt File

`prompts/discovery/ledsone-uk-dec2025-sold-campaign-ready-stock-check.md`

---

## GitHub / Commit

Pending commit — AIOS docs to be committed to `piranavakanandigitweblanka-lgtm/piranav_aios`
