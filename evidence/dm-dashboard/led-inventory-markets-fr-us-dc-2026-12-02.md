---
name: led-inventory-markets-fr-us-dc-2026-12-02
description: Evidence for adding FR, US, DC markets to LED Inventory tool — backend + frontend changes, bug fix for listing ID lookup, commits f0d0996a + 1477e053
metadata:
  type: evidence
---

# Evidence: LED Inventory — Add FR, US, DC Markets

**Date:** 2026-12-02
**Req ID:** LED-MARKETS-2026-12-02-001
**Branch:** piranv-work
**Remote:** websitetecteam-arch/dm-dashboard

---

## Sub_source IDs (verified by live DB query)

| Market | sub_source | Store |
|---|---|---|
| UK | 104 | ledsone.co.uk |
| DE | 108 | ledsone.de |
| FR | 233 | ledsone.fr |
| US | 245 | ledsone.us |
| DC | 248 | dcvoltage.co.uk |

Query used: `SELECT id, name, company FROM order_management.sub_source WHERE source_id = 3`

---

## Changes Made

### Commit 1 — `f0d0996a`
`feat(led-inventory): add FR, US, DC markets with FR dual-warehouse support`

| File | Change |
|---|---|
| `backend/app/core/market_config.py` | Added `warehouse_locations[]`, `dual_stock`, `stock_col_labels[]` to MarketConfig TypedDict; added fr/us/dc entries |
| `backend/app/dashboard_pages/led_inventory_listings.py` | Refactored `_SQL_DE` into `_sql_de_style(store_label)`; all 5 markets in `_SQL_BY_MARKET` |
| `backend/app/dashboard_pages/led_inventory_stock.py` | Added `_fetch_dual_stock_maps()`; `/single` returns dual-stock response for FR; `/upload` appends two columns for FR |
| `frontend/src/lib/marketConfig.js` | 5 markets with `stockColLabels[]`, `hasDualStock` flag |
| `frontend/src/admin/pages/LedInventory.jsx` | Dropdown auto-renders all 5; FR single SKU shows 2 warehouse rows; CSV table highlights both FR stock cols |
| `backend/tests/test_led_inventory_stock.py` | Updated `stock_col_labels`, added FR/US/DC test cases |

### Commit 2 — `1477e053`
`fix(led-inventory): add FR, US, DC to listing ID lookup endpoint`

**Root cause:** `led_inventory_listing_ids.py` had its own `_SQL_BY_MARKET`, `_SQL_BULK_BY_MARKET`, `_SQL_BULK_PARTIAL_BY_MARKET` hardcoded to `uk`/`de` only. Selecting FR in Tab 3 caused `KeyError` → caught as generic exception → 502 "Database query failed".

| File | Change |
|---|---|
| `backend/app/dashboard_pages/led_inventory_listing_ids.py` | Refactored all 3 SQL maps into `_sql_de_style()`, `_sql_bulk_de_style()`, `_sql_bulk_partial_de_style()` functions; all 5 markets added to all 3 maps |
| `frontend/src/admin/pages/LedInventory.jsx` | Fixed hardcoded "Germany" subtitle in Tab 3 → now shows `m.storeLabel` |

---

## FR Dual-Warehouse Design

FR stock comes from two warehouses (UK + Germany) queried separately:
- `/single?market=fr` → `{ dual_stock: true, stocks: [{warehouse: "UK", stock: N}, {warehouse: "Germany", stock: N}] }`
- `/upload?market=fr` → appends `FR_UK_Stock` + `FR_DE_Stock` columns
- Values are always separate — never combined

---

## Verification

- Tab 1 (SKU Listings): FR dropdown → queries sub_source 233 ✅
- Tab 2 (Stock Lookup): FR single SKU → dual-stock response ✅
- Tab 3 (Listing ID Lookup): FR search → no longer 502 ✅ (fixed commit 2)
- Market dropdown shows: UK, DE, FR, US, DC ✅
