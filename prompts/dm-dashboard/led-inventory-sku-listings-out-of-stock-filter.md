# Prompt — dm-dashboard: LED Inventory SKU Listings — add "Out of stock only" filter

Date: 2026-12-23
Category: dm-dashboard / implementation (UI enhancement)
Requirement ID: DM-LEDINV-OOS-2026-12-23-001
Reusable for: any dm-dashboard table with an "In stock only" filter that lacks the out-of-stock complement

---

## Problem
LED Inventory → SKU Listings tab (`frontend/src/admin/pages/LedInventory.jsx`, `ListingsTab`).
After a SKU search, the stock filter offers only "All stock levels" and "In stock only".
Users cannot list only out-of-stock listings, and the KPI row shows "In stock" with no
"Out of stock" count.

## Task (frontend only, 1 file)
1. Stock filter `<select>`: add option `value="outofstock"` label "Out of stock only".
2. Filter logic: `outofstock` keeps rows where `!(r.stock > 0)` (0, negative, or null) — the exact
   complement of `instock` (`r.stock > 0`), so All = In stock + Out of stock and no row is lost.
3. KPI row: add an "Out of stock" card next to "In stock" (`rows.length - inStockCount`).
4. CSV export already uses the filtered rows — no change needed.

## Constraints
- No backend, SQL or DB change. Stock here = Shopify listing quantity (`listings.shopify_listings.quantity`),
  not warehouse stock.
- Branch `piranv` in `piranav_aios/dm-dashboard/`, never `main`.
- Follow `dm-dashboard/CONTRACT.md`: push < 400 lines / 30 files; commit ends with `Co-Authored-By: Claude …`.
- Commit only; push only when Piranav says "push" (account: websitetecteam-arch).

## Validation
- `npm run build` in `frontend/` passes.
- Diff = 1 file, < 15 lines.
- Manual browser check (pending): search a SKU with mixed stock → In + Out counts = Total;
  "Out of stock only" shows only stock ≤ 0 / empty rows; CSV export matches the table.

## Expected output
1 commit on `piranv`.
