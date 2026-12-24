# Validation — FR Promo Banner `plafonniers` — 2026-12-24

**Requirement ID:** FR-PROMO-PLAFOND-2026-12-24-001
**Evidence:** `evidence/fixes/promo-banner-config-plafonniers-2026-12-24.md`

| # | Check | Result |
|---|---|---|
| 1 | Prompt saved/extended before the edit (Rule 1) | PASS |
| 2 | Duplicate handle check (`plafonniers` not in CONFIG) | PASS |
| 3 | Code conflict check (`PLAFOND10` unused) | PASS |
| 4 | Existing 4 CONFIG entries unchanged (git diff: only the trailing comma on `abat-jour`) | PASS |
| 5 | Threshold matches the Shopify rule (min 3) | PASS |
| 6 | JS syntax check (`node` `new Function` on the script body, Liquid tag stubbed) | PASS |
| 7 | Diff size: 1 file, +9 / −3 | PASS |
| 8 | Live snippet pulled and compared | PENDING — CLI has no FR store access |
| 9 | Pushed to the FR theme + pull-back verify | PENDING — awaiting live pull + Piranav "go" |
| 10 | Browser test (plafonniers qty 3 unlock; abat-jour qty 2 unlock) | PENDING |

**Result:** 7 PASS / 0 FAIL / 3 PENDING → OPEN
