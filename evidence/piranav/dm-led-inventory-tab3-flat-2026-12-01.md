---
name: dm-led-inventory-tab3-flat-2026-12-01
description: LED Inventory Tab 3 — exact match listing ID lookup with IDE column auto-check, dm-dashboard 2026-12-01
metadata:
  type: evidence
---

# Evidence — LED Inventory Tab 3 Flat Listing ID Lookup

**Date:** 2026-12-01  
**Task:** DM-LED-2026-12-01-001  
**Branch:** piranv-work  
**Commit:** b5d48cd6

## What Was Built

### Backend — `backend/app/dashboard_pages/led_inventory_listing_ids.py`

New endpoint: `POST /api/led-inventory/listing-ids/upload-flat`

- Accepts CSV with `SKU` column
- Deduplicates input SKUs
- Builds IDE SKU list: `[f"{sku}-IDE" for sku in all_skus]`
- One DB query: exact match `sl.sku = ANY(%(skus)s)` on all base + IDE SKUs
- Output: one row per input SKU with appended columns:
  - `Listing_ID` — base SKU listing item_id
  - `IDE_SKU` — auto-generated `-IDE` suffix SKU
  - `IDE_Listing_ID` — IDE variant listing item_id
  - `Status` — "OK" if Listing_ID found, "Listing ID not found" otherwise
- Response headers: `X-SKU-Total`, `X-SKU-Matched`, `X-SKU-Unmatched`, `X-IDE-Matched`

### Frontend — `frontend/src/admin/pages/LedInventory.jsx`

Updated `CsvBulkListingIdsTab` component:

- Calls `/upload-flat` endpoint (was `/upload`)
- Priority display columns: `SKU`, `Listing_ID`, `IDE_SKU`, `IDE_Listing_ID`, `Status`
- Status pill: green = OK, red = Listing ID not found
- KPI cards: SKUs input / Listing matched / Unmatched / IDE matched
- Upload hint updated to reflect new flat format

## User Requirement

> "Take the exact match only from the updated the csv with ide logic"

Spreadsheet spec: 5 steps — upload SKU CSV → exact match → one row per SKU → IDE lookup → Status column

## Queryability

- Output rows queryable by SKU in downloaded CSV
- Status column filterable: OK / Listing ID not found
