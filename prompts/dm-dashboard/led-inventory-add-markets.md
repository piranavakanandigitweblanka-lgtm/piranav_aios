---
name: led-inventory-add-markets
description: Add new market(s) to the LED Inventory tool — listings, stock lookup, and listing ID lookup tabs. Covers backend market_config, SQL maps, dual-warehouse support, and frontend dropdown + display.
metadata:
  type: prompt
  category: dm-dashboard
---

# Prompt: Add Markets to LED Inventory Tool

## What to build
Extend the LED Inventory admin tool to support one or more new Shopify market(s). Each market maps to a sub_source ID in `order_management.sub_source` and one or more warehouse locations in `inventory.local_inventory_current_stock_location_wise`.

## Files to change
| File | Change |
|---|---|
| `backend/app/core/market_config.py` | Add market entry to `MARKETS` dict with sub_source, warehouse_location(s), dual_stock, stock_col_labels, currency, store_label, filename_prefix |
| `backend/app/dashboard_pages/led_inventory_listings.py` | Add market to `_SQL_BY_MARKET` |
| `backend/app/dashboard_pages/led_inventory_stock.py` | Add market to warehouse resolution logic; handle dual_stock if needed |
| `backend/app/dashboard_pages/led_inventory_listing_ids.py` | Add market to all three SQL maps: `_SQL_BY_MARKET`, `_SQL_BULK_BY_MARKET`, `_SQL_BULK_PARTIAL_BY_MARKET` |
| `frontend/src/lib/marketConfig.js` | Add market entry with stockColLabels[], hasDualStock bool |
| `frontend/src/admin/pages/LedInventory.jsx` | Dropdown auto-renders from MARKETS — no manual change needed unless dual-stock display logic needed |
| `backend/tests/test_led_inventory_stock.py` | Add test cases for new market |

## Key technical constraints
- Sub_source IDs must be verified by querying: `SELECT id, name, company FROM order_management.sub_source WHERE source_id = 3`
- Warehouse location strings must match exactly what is in `inventory.local_inventory_current_stock_location_wise.warehouse_location`
- Clients must NEVER supply sub_source or warehouse_location — always resolved server-side from `market_config.py`
- `led_inventory_listing_ids.py` has THREE separate SQL maps — all three must be updated or FR/US/DC will get KeyError → 502

## Dual-warehouse markets (e.g. FR)
- Set `dual_stock: True`, `warehouse_locations: ["UK", "Germany"]`, `stock_col_labels: ["FR_UK_Stock", "FR_DE_Stock"]`
- `/single` endpoint returns `{ dual_stock: true, stocks: [{warehouse, status, stock}, ...] }`
- `/upload` endpoint appends two stock columns instead of one
- Frontend SingleSkuStockTab renders a row per warehouse; CsvBulkStockTab highlights both columns

## Expected output
All 5 markets (uk, de, fr, us, dc) accessible from the market dropdown. FR shows dual-warehouse stock. All tabs (Listings, Stock Lookup, Listing ID Lookup) work for all markets.
