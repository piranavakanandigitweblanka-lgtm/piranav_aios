---
name: dm-dashboard-led-inventory-consolidate-sku-listings
description: Consolidate LED Inventory SKU Listings tab and Listing ID Lookup tab into one SKU Listings tab with single SKU search + bulk CSV lookup + sample CSV download
metadata:
  type: feedback
---

# Prompt: LED Inventory — Consolidate SKU Listings + Listing ID Lookup

## Task description

Consolidate the existing SKU Listings tab (single SKU, listings with price/stock) and Listing ID Lookup tab (single SKU + bulk CSV, item_id only) into one unified SKU Listings tab. Remove the separate Listing ID Lookup tab from the UI. Reuse existing backend without duplication.

## Files to modify

- `frontend/src/admin/pages/LedInventory.jsx` — primary frontend file
- **No backend changes required** — `backend/app/dashboard_pages/led_inventory_listing_ids.py` stays

## Specific changes

### Frontend — LedInventory.jsx

1. Add `downloadSampleCsv()` module-level function (pure JS blob download):
   - Filename: `led_inventory_sample.csv`
   - Column: `SKU` (matches `_SKU_COLUMN_CANDIDATES` in backend)
   - Include 3–5 verified real SKUs (from live DB verification)
   - No other columns

2. In `ListingsTab` component, before the footnotes div, add a bulk CSV section:
   - Use `jreq-tablebox cmg-box` wrapper with `cmg-tbar` layout
   - Title: "Bulk CSV Lookup — Listing IDs"
   - Sub: "Upload a CSV with a SKU column to get Shopify Variant IDs for all matching listings"
   - Header-right: "Download Sample CSV" button calling `downloadSampleCsv()`
   - Body: `<CsvBulkListingIdsTab market={market} />`

3. Update footnotes in `ListingsTab` to mention bulk + item_id.

4. Remove `SingleSkuListingIdsTab` function component (single SKU search in old Tab 3 — Tab 1 already serves this better with more data).

5. Remove `ListingIdsTab` function component (wrapper for old Tab 3).

6. Update `FEATURE_TABS` from 3 entries to 2: `listings` and `stock` only.

7. Update root render from 3-way to 2-way conditional (remove `ListingIdsTab` branch).

8. Keep `CsvBulkListingIdsTab` component unchanged.
9. Keep `LISTING_IDS_BASE` constant (still used by `CsvBulkListingIdsTab`).

## Key constraints

- Do NOT modify `led_inventory_listing_ids.py` or any other backend file
- Do NOT introduce new UAM permissions (keep `tools.LedInventoryListings`)
- Do NOT hardcode market IDs, store domains, currencies, or sub_source values
- Do NOT duplicate SQL or market configuration
- Backend bulk endpoint `/api/led-inventory/listing-ids/upload` remains active
- Sample CSV must use column name `SKU` exactly
- Sample CSV SKUs must be verified as existing in production DB

## Expected output

- 2 tabs (was 3): SKU Listings, Stock Lookup
- SKU Listings tab contains:
  - Existing single SKU search (unchanged)
  - New bulk CSV section with Download Sample CSV button
- No regression in Stock Lookup tab
- 43 backend tests continue to pass
