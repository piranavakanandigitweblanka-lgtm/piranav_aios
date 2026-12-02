# Prompt: Conduit Sold — UI/UX Redesign with Charts + Product Popup

**Category:** implementation
**Created:** 2026-12-01
**File:** `frontend/src/admin/pages/ConduitSold.jsx`

---

## What to Build

Redesign the Conduit Sold admin page to be visually clear with charts at both collection and product level, and a popup modal for per-product detail.

---

## Layout Structure

### Top — Collection Summary Cards
One card per collection + Component Stock. Each shows: collection name, total units, total revenue, trend arrow.

### Collection View (per tab)
1. **Collection chart** — SVG bar chart: monthly units (bars) + revenue line overlay, all products combined
2. **Product table below** — each row shows: product title, total units, total revenue, monthly sparkline
3. **Click any product row → opens popup modal**

### Product Popup Modal
- Header: product title + product ID
- Summary: total units, total revenue, months active
- Bar chart: monthly units per SKU (stacked or grouped)
- Revenue line: monthly revenue trend
- SKU breakdown table below chart
- Close button (X) + click outside to close

### Component Stock Tab
- Keep existing layout, no change needed

---

## Chart Pattern

Use plain SVG — same pattern as `CampaignOptimisation.jsx`:
- `MiniBarChart` for monthly units
- `MiniLineChart` for revenue trend
- Same `var(--j-line)`, `var(--j-muted)` CSS variables

---

## Key Constraints

- No new npm packages — SVG only
- Keep existing API shape unchanged (no backend changes)
- Access control unchanged (`require_conduit_access`)
- Mobile: charts scroll horizontally in overflow wrapper
- Popup: fixed overlay, z-index above sidebar
