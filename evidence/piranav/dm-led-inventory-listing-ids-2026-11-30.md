# Evidence: LED Inventory — Listing ID Lookup (Tab 3)

**Date:** 2026-11-30
**Branch:** piranv-work
**Task ID:** DM-LISTING-IDS-2026-11-30-001
**Status:** PASS

---

## What Was Built

A third tab on the LED Inventory admin page that enables staff to look up Shopify Variant IDs (item_id) for any SKU in either the UK or DE market.

---

## Files Created or Modified

| File | Action | Description |
|---|---|---|
| `backend/app/dashboard_pages/led_inventory_listing_ids.py` | CREATED | New FastAPI router — 2 endpoints (GET /search, POST /upload) |
| `backend/app/main.py` | MODIFIED | Added import + app.include_router at lines 136 and 373 |
| `frontend/src/admin/pages/LedInventory.jsx` | MODIFIED | Added LISTING_IDS_BASE constant, FEATURE_TABS entry, 3 new components |
| `backend/tests/test_led_inventory_listing_ids.py` | CREATED | 43 pytest tests |
| `prompts/implementation/dm-dashboard-led-inventory-listing-id-lookup.md` | CREATED | Reusable prompt |

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/led-inventory/listing-ids/search?sku={}&market={uk\|de}` | Single SKU lookup — returns JSON with rows, counts |
| POST | `/api/led-inventory/listing-ids/upload?market={uk\|de}` | Bulk CSV upload — returns expanded CSV |

---

## No-Hardcoding Compliance

- Market config resolved via `get_market(market_id)` from `market_config.py` — no hardcoded sub_source, store domains, or warehouse values
- UAM key: `tools.LedInventoryListings` — reused, no new key
- SQL structure reused from `led_inventory_listings.py` with narrowed SELECT
- Frontend market list from `MARKETS` object from `marketConfig.js`

---

## Test Results

```
tests/test_led_inventory_listing_ids.py    43 passed
tests/test_led_inventory_listings.py       32 passed  (regression)
tests/test_led_inventory_stock.py          15 passed  (regression)
─────────────────────────────────────────────────────
Total                                      90 passed
```

All tests run with `python3 -m pytest` on Python 3.14.2 / pytest 9.1.1.

---

## Safety Verification

- Database: read-only. No INSERT, UPDATE, DELETE, schema changes, or new tables.
- File upload: processed in memory only — never written to disk.
- Branch: `piranv-work` — no commit, no push, no deploy.

---

## Git Status at Completion

Branch: `piranv-work` (HEAD = cff858c0 — up to date with origin/main)

New untracked files in `dm-dashboard/`:
- `backend/app/dashboard_pages/led_inventory_listing_ids.py`
- `backend/tests/test_led_inventory_listing_ids.py`

Modified:
- `backend/app/main.py`
- `frontend/src/admin/pages/LedInventory.jsx`

---

## Next Steps (pending Piranav review)

1. Review implementation on `piranv-work`
2. If approved: commit + push to `websitetecteam-arch/dm-dashboard` using **websitetecteam-arch** GitHub account
3. Open PR into main
4. After merge: GitHub Actions deploys to live server automatically
