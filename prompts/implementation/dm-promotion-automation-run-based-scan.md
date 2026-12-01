# Prompt: dm-dashboard Promotion Automation — Run-Based Scan System

**Category:** implementation
**First used:** 2026-12-01
**Project:** dm-dashboard (`piranv-work` branch, `websitetecteam-arch/dm-dashboard`)

---

## Purpose

Build a run-based promotion eligibility scanner for Shopify UK accounts inside the dm-dashboard. Each scan saves a "run" record. The next run measures whether previous promotions worked, applies cooldown to successful SKUs, then produces a fresh eligible list.

---

## What to Build

### Backend (`promotion_automation.py` + `promotion_automation_db.py`)

**New DB tables (staff_pages schema):**
- `staff_pages.promotion_runs` — one row per scan run (account, config, summary counts, measurement status)
- `staff_pages.promotion_run_skus` — one row per SKU per run (decision, velocity, MOS, stock, sales, discount range, worked flag, cooldown)

**New endpoints:**
- `POST /runs` — full scan: measure prev run → get active exclusions → scan all active SKUs → score → save run + SKU rows
- `GET /runs?account_id=104` — run history (last 50)
- `GET /runs/{run_id}` — full run detail with all SKUs
- `GET /product-types?account_id=104` — distinct product types
- `POST /runs/{run_id}/measure` — manual measurement trigger
- `GET /runs/{run_id}/export/csv` — CSV download

**RunConfig Pydantic model fields:**
- `account_id: int` — must be in VERIFIED_UK_SHOPIFY_ACCOUNTS (104, 109, 112)
- `worked_definition: str` — one of: `any_sales`, `sales_increase`, `units_threshold`, `mos_improved`
- `worked_units_threshold: int` — used only when `worked_definition = units_threshold`
- `cooldown_days: int` — 1–365, default 30

---

### Eligibility Rules (applied in this order)

1. **Permanent exclusion list** — `staff_pages.promotion_sku_exclusions` → HARD REJECT
2. **Stock cover < 45 days** — `days_cover = current_stock / (units_90d / 90)` → HARD REJECT
3. **Fast seller with normal stock** — velocity = `fast` AND `days_cover ≤ 120` → HARD REJECT ("Already selling fast — no promotion needed")
4. **Active cooldown** — SKU worked in previous run AND `cooldown_expires_at > NOW()` → EXCLUDED
5. **All gates pass** → ELIGIBLE

---

### Velocity Classification

| MOS | Class |
|---|---|
| ≤ 3 months | fast |
| ≤ 8 months | medium |
| > 8 months | low |
| no sales data | UNKNOWN |

MOS = `current_stock / avg_monthly_sales` where `avg_monthly_sales = units_90d / 3`. Cap MOS at 9999.99 to prevent NUMERIC(6,2) overflow.

---

### Discount Recommendation by Velocity

| Velocity | Range |
|---|---|
| fast (overstock only, days_cover > 120) | 0–5% |
| medium | 5–12% |
| low | 10–20% |
| UNKNOWN | no recommendation |

---

### "Worked" Measurement Definitions

| Value | Logic |
|---|---|
| `any_sales` | sales_during_window ≥ 1 |
| `sales_increase` | sales_during_window > sales_before_window |
| `units_threshold` | sales_during_window ≥ worked_units_threshold |
| `mos_improved` | MOS at measurement < MOS at run time |

---

### Key Data Sources (business DB)

- SKUs: `listings.shopify_listings` WHERE `sub_source = account_id AND status = 'active'`
- Sales: `order_management.order_item_info` JOIN `order_management.orders` WHERE `sub_source_id = account_id`
- Stock: `inventory.products` JOIN `inventory.physical_product_stock`
- Always uppercase SKU keys before map lookup to prevent case mismatch

---

### Frontend (`PromotionAutomation.jsx`)

**Tabs:** Run Scan | Run History

**RunConfigPanel:** account selector, worked-definition pills (4 options), cooldown days input, units threshold input (shown only for `units_threshold`), Run Scan button

**ResultsTable:**
- Decision filter tabs: Eligible / Excluded / Hard Rejected / All (with counts)
- Product type dropdown filter (normalized with `.trim()`)
- Table columns: SKU, Title, Type, Status, Velocity, MOS, Days Cover, Price, Sales 30d, Sales 90d, Stock, Discount, Reason
- Export CSV button — exports filtered visible rows only (client-side, includes auth token)
- Last run result persisted to `localStorage` key `promo_last_run` — survives page refresh

**RunHistoryTab:** past runs table with CSV download (uses apiFetch blob download, not window.open) and Measure button

**Help panels (collapsible):**
- Blue "How it works" panel above tabs
- Grey "Decision Legend" panel after results load — explains ELIGIBLE/EXCLUDED/HARD REJECT + all columns

---

## Technical Constraints

- Schema must be `staff_pages` — add `CREATE SCHEMA IF NOT EXISTS staff_pages` at start of `ensure_promotion_automation_schema()`
- Section A financial scoring is BLOCKED (Q1–Q7 unresolved) — do not calculate margin
- `window.open()` does not send auth token — always use `apiFetch` + blob for downloads
- MOS column is `NUMERIC(6,2)` — cap at 9999.99 in Python before INSERT

---

## Expected Output

A working scan that returns eligible SKUs with velocity, MOS, days cover, and discount range. User takes the eligible list to Shopify and creates discounts manually. System tracks runs and measures results on the next scan.
