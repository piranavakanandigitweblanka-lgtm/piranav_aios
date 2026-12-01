# Prompt: LED Inventory — Listing ID Lookup (Tab 3)

**Category:** implementation
**Project:** dm-dashboard
**Date saved:** 2026-11-30
**Status:** Executed and validated

---

## Purpose

Build a third tab on the LED Inventory admin page that lets staff look up Shopify Variant IDs (item_id) for any SKU, in either the UK or DE market. The page already has Tab 1 (SKU Listings) and Tab 2 (Stock Lookup).

---

## Deliverables

1. **Backend:** `backend/app/dashboard_pages/led_inventory_listing_ids.py`
   - `GET /api/led-inventory/listing-ids/search?sku={}&market={uk|de}` — single SKU lookup
   - `POST /api/led-inventory/listing-ids/upload?market={uk|de}` — bulk CSV upload; returns expanded CSV
2. **Backend registration:** add import + `app.include_router(...)` in `backend/app/main.py`
3. **Frontend:** add `ListingIdsTab` component (single search + CSV upload sections) to `frontend/src/admin/pages/LedInventory.jsx`
4. **Tests:** `backend/tests/test_led_inventory_listing_ids.py` — 20+ tests covering all endpoints and helpers

---

## No-Hardcoding Rules (strict — never violate)

- DO NOT hardcode market IDs, sub_source values, store domains, warehouse identifiers, or currencies.
- DO NOT duplicate the UK/DE configuration objects — resolve all market values from `backend/app/core/market_config.py` via `get_market(market_id)`.
- DO NOT create a new UAM task key — reuse `tools.LedInventoryListings` on all new endpoints.
- DO NOT hardcode database credentials or connection strings.

---

## Key Files

| File | Role |
|---|---|
| `backend/app/core/market_config.py` | Authoritative market config — `get_market(market_id)` → sub_source, store_label, filename_prefix, etc. |
| `backend/app/dashboard_pages/led_inventory_listings.py` | Reuse `_SQL_UK` / `_SQL_DE` structure for SKU matching logic |
| `backend/app/core/task_auth.py` | `make_task_auth("tools.LedInventoryListings")` |
| `frontend/src/lib/marketConfig.js` | Client-side `MARKETS` / `getMarket()` |
| `frontend/src/admin/pages/LedInventory.jsx` | Add LISTING_IDS_BASE constant, FEATURE_TABS entry, ListingIdsTab component |

---

## SQL Design

Reuse the UK/DE SQL structure from `led_inventory_listings.py` with a narrowed SELECT:
- Keep: `item_id::text`, `sku`, `sku_type`, `listing_url`, `store`
- Drop: `price`, `quantity`, `status`, `variant_title`

For bulk upload, use `ANY(%(skus)s)` instead of `LIKE %(pattern)s` so one DB round-trip covers all unique input SKUs. ENC matches use `ip.sku_original = ANY(%(skus)s)`.

---

## CSV Expansion Rules

- One output row per matching listing (input may expand if a SKU has multiple listings).
- Unmatched input SKUs preserved as one row with empty appended columns + `match_status=UNMATCHED`.
- Repeated input SKUs each produce their own expanded rows independently.
- Appended columns: `item_id`, `sku_type`, `listing_url`, `match_status`.

---

## Response Headers (POST /upload)

```
X-SKU-Total       — total input rows
X-SKU-Matched     — unique input SKUs with at least one listing
X-SKU-Unmatched   — unique input SKUs with no listing
X-Listings-Total  — total output rows from matched listings
Access-Control-Expose-Headers — all four X- headers
```

---

## Safety Constraints

- Database is **read-only**. No INSERT, UPDATE, DELETE, schema changes, or new tables.
- File is never written to disk — processed in memory only.
- UAM gates both endpoints — reuse existing task key, no new registry entry needed.
- All market values resolved server-side; client supplies only `'uk'` or `'de'`.

---

## Validation Evidence

- 43 new tests: `backend/tests/test_led_inventory_listing_ids.py` — 43/43 passed
- 47 regression tests: `test_led_inventory_listings.py` + `test_led_inventory_stock.py` — 47/47 passed
- Frontend build: not runnable in sandbox (no node_modules), but JSX structure verified by grep
