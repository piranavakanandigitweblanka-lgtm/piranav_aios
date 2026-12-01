---
name: dm-led-inventory-consolidation-2026-11-30
description: Evidence for LED Inventory tab consolidation — SKU Listings + Listing ID Lookup merged into one tab with bulk CSV and sample CSV download
metadata:
  type: evidence
---

# Evidence — LED Inventory Tab Consolidation

**Date:** 2026-11-30
**Branch:** `piranv-work`
**Repository:** `websitetecteam-arch/dm-dashboard`
**Task ID:** DM-CONSOLIDATE-2026-11-30-001

---

## Objective

Consolidate 3-tab LED Inventory page (SKU Listings / Stock Lookup / Listing ID Lookup) into 2-tab page (SKU Listings / Stock Lookup). SKU Listings tab gains a Bulk CSV section with sample CSV download, reusing the existing listing IDs backend.

---

## Files Modified

| File | Change |
|---|---|
| `frontend/src/admin/pages/LedInventory.jsx` | Removed `SingleSkuListingIdsTab`, `ListingIdsTab` components. Added `downloadSampleCsv()`. Added Bulk CSV section to `ListingsTab`. Updated `FEATURE_TABS` (3→2). Updated root render. |

## Files NOT Modified (kept as-is)

| File | Reason |
|---|---|
| `backend/app/dashboard_pages/led_inventory_listing_ids.py` | Backend reused unchanged — both endpoints remain active |
| `backend/app/dashboard_pages/led_inventory_listings.py` | Tab 1 single SKU backend unchanged |
| `backend/app/dashboard_pages/led_inventory_stock.py` | Stock Lookup backend unchanged |
| `backend/app/main.py` | No new router registration needed |

---

## Sample CSV

**Filename:** `led_inventory_sample.csv`
**Column:** `SKU`
**Example SKUs (verified in production DB, 2026-11-30):**
- `LSCY290BM` — verified DE: 68 Combo + 23 ENC = 91 total; UK: 42 Combo + 22 ENC = 64 total
- `CBFA200BM2PK` — verified in DE DB (sub_source=108)
- `CBFA200WH2PK` — verified in DE DB (sub_source=108)

---

## Architecture Decision

**Why not create a new bulk backend?**
The existing `/api/led-inventory/listing-ids/upload` endpoint already satisfies all bulk requirements:
- Parameterised SQL, no hardcoding
- Batch DB round-trip via `ANY(%(skus)s)`
- One output row per listing match
- Unmatched SKUs preserved with `match_status=UNMATCHED`
- `item_id`, `sku_type`, `listing_url`, `match_status` appended
- `tools.LedInventoryListings` UAM enforced
- 43 tests covering all edge cases

**Why remove `SingleSkuListingIdsTab`?**
The existing `ListingsTab` single SKU search already returns `item_id` as part of its richer result set (plus price, stock, status, variant title). The dedicated lighter Tab 3 search was redundant.

---

## Test Evidence

```
tests/test_led_inventory_listing_ids.py — 43 passed, 0 failed (2026-11-30)
```

Brace balance check (Node.js): 0 (balanced)
FEATURE_TABS count: 2
ListingIdsTab references: 0
SingleSkuListingIdsTab references: 0
CsvBulkListingIdsTab present: YES
downloadSampleCsv present: YES

---

## Data Consistency Verification (conducted same session)

DE market, SKU LSCY290BM:
- Tab 1 (SKU Listings): 91 rows, Combo=68, ENC=23
- Tab 3 (Listing ID Lookup): 91 rows, Combo=68, ENC=23
- item_id match: 100% (0 mismatches)
- sku match: 100%
- sku_type match: 100%
- listing_url match: 100%
- ENC duplicate risk: 0 (no item_id appears in both branches)

UK market, SKU LSCY290BM:
- Tab 1: 64 rows, Combo=42, ENC=22
- Tab 3: 64 rows, Combo=42, ENC=22
- All fields match: 100%

**Verdict: PASS**

---

## Status

Implementation complete. Awaiting Piranav review and approval before commit/push.
