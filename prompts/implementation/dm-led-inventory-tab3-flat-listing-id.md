---
name: dm-led-inventory-tab3-flat-listing-id
description: LED Inventory Tab 3 — exact match listing ID lookup with IDE column auto-check, one row per SKU output
metadata:
  type: prompt
  category: implementation
  project: dm-dashboard
  created: 2026-12-01
---

# Prompt — LED Inventory Tab 3: Flat Listing ID Lookup with IDE Column

## Task

Build a CSV upload endpoint and matching frontend tab component for the dm-dashboard LED Inventory feature. The user uploads a CSV with a SKU column. The system returns one row per input SKU with Listing ID, IDE SKU, IDE Listing ID, and Status.

## Which Files

- **Backend:** `backend/app/dashboard_pages/led_inventory_listing_ids.py`
- **Frontend:** `frontend/src/admin/pages/LedInventory.jsx` — `CsvBulkListingIdsTab` component
- **DB:** `listings.shopify_listings` (business DB — `BUSINESS_DATABASE_URL`)

## Key Technical Constraints

- Use exact match only: `sl.sku = ANY(%(skus)s)` — no LIKE, no partial match
- One row per input SKU in output — not one row per listing
- IDE SKU is auto-generated: `f"{sku}-IDE"` for every base SKU
- Fetch base SKUs and IDE SKUs in a single DB query (combine lists before querying)
- Output columns: `SKU`, `Listing_ID`, `IDE_SKU`, `IDE_Listing_ID`, `Status`
- Status: `"OK"` if base `Listing_ID` found, `"Listing ID not found"` otherwise
- Response headers: `X-SKU-Total`, `X-SKU-Matched`, `X-SKU-Unmatched`, `X-IDE-Matched`
- Market filter: `sub_source = %(sub_source)s` and `is_child = 1`
- Auth: endpoint protected by existing auth middleware — frontend must use `apiFetch` not `fetch`

## SQL Pattern

```sql
SELECT sl.item_id::text AS item_id, sl.sku
FROM listings.shopify_listings sl
WHERE sl.sub_source = %(sub_source)s
  AND sl.is_child = 1
  AND sl.sku = ANY(%(skus)s)
```

## Expected Output (one row per input SKU)

| SKU | Listing_ID | IDE_SKU | IDE_Listing_ID | Status |
|---|---|---|---|---|
| LEDS-PEND-001 | 11234 | LEDS-PEND-001-IDE | 99001 | OK |
| LEDS-CEIL-999 | — | LEDS-CEIL-999-IDE | — | Listing ID not found |

## Frontend Component Requirements

- Endpoint: `POST /api/led-inventory/listing-ids/upload-flat?market=<market>`
- KPI cards: SKUs input / Listing matched / Unmatched / IDE matched
- Priority display columns: SKU, Listing_ID, IDE_SKU, IDE_Listing_ID, Status
- Status pill: green = OK, red = Listing ID not found
- Download button: flat CSV of all result rows
- Paginated table (PAGE_SIZE rows per page)
