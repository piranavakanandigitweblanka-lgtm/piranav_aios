# Validation: dm-dashboard Promotion Automation — Run-Based Scan

**Date:** 2026-12-01
**Project:** dm-dashboard
**Branch:** piranv-work

---

## Validation Checklist

| Check | Result | Notes |
|---|---|---|
| POST /runs returns 201 with run_id | PASS | Confirmed live on Contabo server |
| Eligible SKUs appear in results table | PASS | LEDSone UK scan returned eligible products |
| Hard reject with stock cover < 45d | PASS | Logic confirmed in code |
| Hard reject fast seller (days_cover ≤ 120) | PASS | Added and deployed commit ceb1fe75 |
| Excluded SKUs show cooldown reason | PASS | Logic confirmed in code |
| Product type filter works | PASS | Fixed trailing space issue — commit 33dc0c4c |
| CSV download works from Run Scan tab | PASS | Switched to apiFetch blob — commit 25836f5c |
| CSV download works from Run History tab | PASS | Same fix applied |
| CSV exports only filtered rows | PASS | Client-side generation from filtered array |
| Data survives page refresh | PASS | localStorage persistence — commit 25836f5c |
| MOS overflow fixed | PASS | Capped at 9999.99 — commit 0b28bc2f |
| SKU case mismatch fixed | PASS | Uppercase map keys — commit 52cb06e4 |
| staff_pages schema auto-created | PASS | CREATE SCHEMA IF NOT EXISTS — commit 92f623bf |
| Help panels visible and collapsible | PASS | HowItWorks + DecisionLegend components |
| Run History tab loads past runs | PASS | GET /runs confirmed working |

---

## Bugs Fixed During This Session (not pre-existing)

| Bug | Fixed In |
|---|---|
| Content-Type missing → 422 Pydantic error | 271123be |
| staff_pages schema missing → 500 | 92f623bf |
| MOS NUMERIC overflow → 500 | 0b28bc2f |
| SKU case mismatch → 0 sales/stock | 52cb06e4 |
| Fast sellers showing as eligible | ceb1fe75 |
| Type filter no-op | 33dc0c4c |
| CSV auth failure | 25836f5c |
| Data lost on refresh | 25836f5c |

---

## Outstanding / Not Validated

| Item | Status |
|---|---|
| sub_source vs sub_source_id column match in DB | PENDING — Piranav to verify via SQL query |
| Section A financial scoring | BLOCKED — Q1–Q7 pending business decisions |
| Worked measurement on Run 2+ | NOT YET TESTABLE — requires a second run after first |
| VintageLite UK (109) and Electricalsone UK (112) accounts | NOT YET TESTED — only LEDSone UK tested live |

---

## Overall Result

**PASS** — core scan functionality working live on Contabo. Known outstanding items are non-blocking for current use.
