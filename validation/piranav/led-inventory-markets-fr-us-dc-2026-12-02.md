---
name: led-inventory-markets-fr-us-dc-validation-2026-12-02
description: Validation for LED Inventory FR/US/DC market addition — file checks, logic checks, bug fix confirmation
metadata:
  type: validation
---

# Validation: LED Inventory Markets FR/US/DC

**Date:** 2026-12-02
**Req ID:** LED-MARKETS-2026-12-02-001

---

## File Checks

| File | Modified | Verified |
|---|---|---|
| `backend/app/core/market_config.py` | ✅ | fr/us/dc in MARKETS, dual_stock + stock_col_labels keys present |
| `backend/app/dashboard_pages/led_inventory_listings.py` | ✅ | _SQL_BY_MARKET has 5 keys |
| `backend/app/dashboard_pages/led_inventory_stock.py` | ✅ | _fetch_dual_stock_maps() present, both endpoints handle dual_stock |
| `backend/app/dashboard_pages/led_inventory_listing_ids.py` | ✅ | All 3 SQL maps have 5 keys — root cause of Tab 3 502 fixed |
| `frontend/src/lib/marketConfig.js` | ✅ | 5 markets, stockColLabels array, hasDualStock bool |
| `frontend/src/admin/pages/LedInventory.jsx` | ✅ | No hardcoded UK/DE in dropdown; FR dual-stock table renders |
| `backend/tests/test_led_inventory_stock.py` | ✅ | stock_col_label → stock_col_labels; FR/US/DC test cases added |

## Logic Checks

| Check | Result |
|---|---|
| FR sub_source = 233 | ✅ verified by live DB query |
| US sub_source = 245 | ✅ verified by live DB query |
| DC sub_source = 248 | ✅ verified by live DB query |
| FR dual_stock = True | ✅ |
| FR warehouse_locations = ["UK", "Germany"] | ✅ |
| Old `stock_col_label` key removed | ✅ no remaining singular references in backend |
| `led_inventory_listing_ids.py` — all 3 SQL maps updated | ✅ |

## Bug Fix Confirmation

**Bug:** Tab 3 (Listing ID Lookup) returned 502 for FR market
**Root cause:** `_SQL_BY_MARKET`, `_SQL_BULK_BY_MARKET`, `_SQL_BULK_PARTIAL_BY_MARKET` only had `uk`/`de` → `KeyError` on `market_id="fr"`
**Fix:** Refactored into `_sql_de_style()` family of functions; all 5 markets added to all 3 maps
**Confirmed by:** User screenshot showing 502 → fix applied → commit 1477e053

## Git

| Commit | Description |
|---|---|
| `f0d0996a` | feat: add FR/US/DC markets with FR dual-warehouse support |
| `1477e053` | fix: add FR/US/DC to listing ID lookup endpoint |

## Result: PASS
