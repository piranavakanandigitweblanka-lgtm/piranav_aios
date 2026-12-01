# Capability: dm-dashboard Promotion Automation — Run-Based Scan

**Date:** 2026-12-01
**Project:** dm-dashboard
**Status:** ACTIVE

---

## What This Capability Does

Scans all active Shopify UK SKUs for a given account and returns a list of products that are eligible for a promotion discount. Each scan is saved as a "run" record. On the next run, the system measures whether previous promotions worked and applies a cooldown to successful SKUs so they are not over-promoted.

---

## Where It Lives

| Component | Path |
|---|---|
| DB schema init | `backend/app/dashboard_pages/promotion_automation_db.py` |
| Backend endpoints | `backend/app/dashboard_pages/promotion_automation.py` |
| Frontend page | `frontend/src/admin/pages/PromotionAutomation.jsx` |
| DB tables | `staff_pages.promotion_runs`, `staff_pages.promotion_run_skus` |
| App DB | `DATABASE_URL` (app Postgres, staff_pages schema) |
| Business DB | `BUSINESS_DATABASE_URL` (listings, orders, inventory) |

---

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/admin/promotion-automation/runs` | Run a full scan |
| GET | `/api/admin/promotion-automation/runs?account_id=104` | List run history |
| GET | `/api/admin/promotion-automation/runs/{id}` | Full run detail |
| GET | `/api/admin/promotion-automation/product-types?account_id=104` | Distinct product types |
| POST | `/api/admin/promotion-automation/runs/{id}/measure` | Manual measurement trigger |
| GET | `/api/admin/promotion-automation/runs/{id}/export/csv` | CSV download |

---

## Accounts Supported

| account_id | Name |
|---|---|
| 104 | LEDSone UK |
| 109 | VintageLite UK |
| 112 | Electricalsone UK |

---

## Eligibility Logic

1. Not on permanent exclusion list (`staff_pages.promotion_sku_exclusions`)
2. Stock cover ≥ 45 days
3. If velocity = fast → days_cover must be > 120 (overstock exception only)
4. Not in active cooldown from a previous worked run
5. All pass → ELIGIBLE

---

## Key Design Decisions

- **No automatic Shopify discount creation** — user takes eligible list and creates discounts manually
- **Section A financial scoring BLOCKED** — Q1–Q7 cost data decisions pending; scoring uses B/C/D/E only
- **MOS capped at 9999.99** — prevents NUMERIC(6,2) DB overflow for zero-sales SKUs
- **SKU keys always uppercased** — prevents case mismatch between listings (uppercase) and orders/inventory (mixed)
- **Last run persisted to localStorage** — survives page refresh

---

## How to Reuse

Call `POST /runs` with `{ account_id, worked_definition, worked_units_threshold, cooldown_days }`. The endpoint handles measurement of the previous run automatically before scanning.

---

## Evidence

`evidence/piranav/dm-promotion-automation-run-based-2026-12-01.md`
