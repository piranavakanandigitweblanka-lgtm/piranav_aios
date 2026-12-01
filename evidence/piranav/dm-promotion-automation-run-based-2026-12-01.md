# Evidence: dm-dashboard Promotion Automation — Run-Based Scan System

**Date:** 2026-12-01
**Project:** dm-dashboard
**Branch:** piranv-work
**Remote:** websitetecteam-arch/dm-dashboard

---

## What Was Built

A complete run-based promotion eligibility scanner replacing the old brief/approval workflow. Each scan produces a list of Shopify UK SKUs that are safe to discount, with velocity classification and recommended discount range. The user takes the list to Shopify and creates discounts manually.

---

## Commits (piranv-work branch)

| Commit | Description |
|---|---|
| `c736a9f8` | Full rebuild — run-based scan system (new DB tables, 7 endpoints, frontend rewrite) |
| `271123be` | Fix: add Content-Type header to POST /runs (Pydantic body parse error) |
| `92f623bf` | Fix: CREATE SCHEMA IF NOT EXISTS staff_pages before creating tables |
| `0b28bc2f` | Fix: cap MOS at 9999.99 to prevent NUMERIC(6,2) overflow on zero-sales SKUs |
| `228093f8` | Feat: add How It Works + Decision Legend help panels |
| `25836f5c` | Fix: persist last run to localStorage + fix CSV download auth token |
| `52cb06e4` | Fix: uppercase SKU keys in sales/stock maps (case mismatch) |
| `ceb1fe75` | Fix: hard reject fast sellers with days_cover ≤ 120 |
| `33dc0c4c` | Fix: product type filter + CSV exports filtered rows only |

---

## Files Changed

### Backend
- `backend/app/dashboard_pages/promotion_automation_db.py` — added `staff_pages` schema creation + `promotion_runs` + `promotion_run_skus` tables
- `backend/app/dashboard_pages/promotion_automation.py` — added `RunConfig` model, `_get_active_exclusions()`, `_measure_previous_run()`, and 7 new endpoints

### Frontend
- `frontend/src/admin/pages/PromotionAutomation.jsx` — full rewrite (891 deletions, 948 insertions). Components: HowItWorks, DecisionLegend, RunConfigPanel, ResultsTable, RunHistoryTab

---

## New DB Tables

| Table | Schema | Purpose |
|---|---|---|
| `promotion_runs` | `staff_pages` | One row per scan run — account, config, summary counts, measurement status |
| `promotion_run_skus` | `staff_pages` | One row per SKU per run — decision, velocity, MOS, stock, sales, discount, worked flag |

---

## Eligibility Rules Applied

1. Permanent exclusion list → HARD REJECT
2. Stock cover < 45 days → HARD REJECT
3. Fast seller + days_cover ≤ 120 → HARD REJECT ("Already selling fast")
4. Active cooldown from previous worked run → EXCLUDED
5. All pass → ELIGIBLE

---

## Bugs Found and Fixed This Session

| Bug | Root Cause | Fix |
|---|---|---|
| Pydantic 422 on POST /runs | Missing Content-Type: application/json header | Added header in apiFetch call |
| HTTP 500 on Run Scan | staff_pages schema did not exist | Added CREATE SCHEMA IF NOT EXISTS |
| HTTP 500 on large accounts | MOS overflow NUMERIC(6,2) for zero-sales SKUs | Capped MOS at 9999.99 |
| Sales/stock showing 0 for many SKUs | SKU case mismatch (listings uppercase, orders/inventory mixed) | Uppercase all map keys |
| Fast sellers appearing as eligible | No velocity gate — good sellers were being recommended for discount | Hard reject fast velocity + days_cover ≤ 120 |
| Product type filter not working | Trailing spaces in product_type values | Added .trim() normalization |
| CSV download failing | window.open() has no auth token | Switched to apiFetch + blob download |
| Data lost on refresh | Run result in React state only | Persisted to localStorage |

---

## Deployment

- Server: Contabo VPS (`/var/www/dashboard-dm`)
- Service: `systemctl restart dm-dashboard`
- Pull command: `git pull origin piranv-work`
