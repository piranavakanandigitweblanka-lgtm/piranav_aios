# Prompt — dm-dashboard: Make a backend-only UAM key grantable (LED Inventory Stock)

Date: 2026-12-23
Category: dm-dashboard / implementation (bug fix)
Requirement ID: DM-LEDINV-UAM-2026-12-23-001
Reusable for: any dm-dashboard endpoint gated by a task key that is missing from `taskRegistry.jsx`

---

## Problem
A backend router is gated with `make_task_auth("<key>")`, but `<key>` has no entry in
`frontend/src/taskRegistry.jsx`. User Access Management (UAM) builds its checkbox list from
`TASKS` + `TOOLS` in that file, so the key can never be granted. Admin/dev bypass the check,
so they never see the problem; staff get `403 You do not have access to this task`.

Instance fixed here:
- Page: LED Inventory (`frontend/src/admin/pages/LedInventory.jsx`), page key `tools.LedInventoryListings`
- Stock Lookup tab calls `/api/led-inventory/stock/single` and `/upload`
- `backend/app/dashboard_pages/led_inventory_stock.py` line 42 gates them with `tools.LedInventoryStock`
- Design 2026-10-29 (`prompts/implementation/dm-dashboard-led-inventory-multi-market-page.md`) intended
  separate keys per tab, but `tools.LedInventoryStock` was never added to the registry.

## Decision (Piranav, 2026-12-23)
Option B — complete the original design: keep the separate key and make it grantable.
(Option A — reuse the page key in the backend — was rejected.)

## Task
1. Add ONE entry to `TOOLS` in `frontend/src/taskRegistry.jsx`, directly after the
   `tools.LedInventoryListings` entry:
   - `taskKey: 'tools.LedInventoryStock'`
   - `kind: 'tool'`, `permissionOnly: true` (shown in UAM, never a sidebar/Overview item —
     handled by `hooks/useGrantedTasks.js`; same pattern as `tools.OpenSerpSearch`)
   - clear `label` and `sub` saying it unlocks the Stock Lookup tab and needs LED Inventory too
   - reuse an existing icon from `ICONS`
   - a short comment explaining why
2. Do NOT change the backend key, endpoints or any other file.

## Constraints
- Branch `piranv` in `piranav_aios/dm-dashboard/`, never `main`.
- Follow `dm-dashboard/CONTRACT.md`: push under 400 lines / 30 files; commit message ends with the
  `Co-Authored-By: Claude …` line.
- No DB change. Grants are given by an admin in UAM after deploy.
- Commit only; push only when Piranav says "push" (account: websitetecteam-arch).

## Validation
- `grep` shows the key in both backend (`led_inventory_stock.py`) and `taskRegistry.jsx`.
- `npm run build` in `frontend/` passes.
- Backend tests `backend/tests/test_led_inventory_stock.py` unaffected (no backend change).
- Diff = 1 file, < 15 lines.

## Expected output
- 1 commit on `piranv`.
- After merge + deploy: UAM shows "LED Inventory — Stock Lookup" checkbox; admin grants it to the
  staff who use LED Inventory (originally: those who had `tools.SkuStockLookup`).
