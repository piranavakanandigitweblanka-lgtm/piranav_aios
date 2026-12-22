# source-map/ — Source File Locations and Data Mapping

---

## What This Is

This folder maps every production source file that piranav's work touches to its location, purpose, and git tracking status. It also records where each data source (Shopify store, theme, config) lives and how to access it.

---

## Why This Exists

Without a source map:
- A new session cannot find the correct file to edit without re-deriving it
- Two sessions may edit different copies of the same file
- Evidence paths in reports cannot be verified without knowing the canonical file location

The source map is the single place to look up "where does this file live?"

---

## Business / Operational Question Supported

> "For any task, can I find the exact production file path, its git tracking status, and where its evidence lives — without searching the whole repo?"

---

## Git Repository Map

| Repo | Local Root | Remote | Branch | Notes |
|---|---|---|---|---|
| Parent home repo | `C:\Users\PC` | `https://github.com/piranavakanandigitweblanka-lgtm/aios-piranav.git` (remote name: `aios`) | `master` | Tracks all piranav work — Desktop session files and Downloads theme snapshot |
| piranav_aios subfolder | `C:\Users\PC\Documents\piranav_aios` | _(inherits from parent — no standalone remote yet)_ | `master` | This AIOS workspace; empty until starter build 2026-06-25 |
| Expected AIOS repo (per assignment) | _(not yet cloned as standalone)_ | `https://github.com/piranavakanandigitweblanka-lgtm/piranav_aios` | _(unknown — awaiting Varmen confirmation)_ | Name mismatch with actual remote — to be resolved |
| dm-dashboard | `C:\Users\PC\Documents\piranav_aios\dm-dashboard\` | `https://github.com/websitetecteam-arch/dm-dashboard.git` (remote name: `origin`) | active: `piranv-work`, stable: `main` | Verified 2026-10-26. HEAD `103de7b` matches origin/main. piranv-work ahead 111 of origin/piranv-work (code all on origin/main — no lost work). Push account: `websitetecteam-arch`. |
| Piranav-work (daily work log) | `C:\Users\PC\Documents\piranav_aios\Piranav-work\` | `https://github.com/ledsone-tech/Piranav-work.git` (remote name: `origin`) | `main` | Daily work log — theme file copies + dm-dashboard session notes. Folders: website/LEDSONE UK, US, DE, FR, Vintage, Homingmbh + dm-dashboard. Push account: `ledsone-tech`. Added 2026-12-01. |

---

## Theme Source Map

| Component | Local Path | Git Tracked | Shopify Store | Notes |
|---|---|---|---|---|
| Full theme snapshot (UK) | `C:\Users\PC\Downloads\uk 2026.06.09\` | YES — in parent repo | `ledsone.myshopify.com` | Updated 2026-06-25 with predictive search fix, search input, 404 redesign |
| LEDSone UK theme | `C:\Users\PC\Documents\piranav_aios\shopify_projects\ledsone-uk-theme\` | YES — tracked in piranav_aios repo (modified, unstaged) | `ledsone.myshopify.com` | Umino v1.6.0 base, heavily customised. Live JS/CSS load `.min` files. Deploy via Shopify CLI only. Architecture: `docs/shopify/ledsone-uk-theme-architecture.md`. Added 2026-12-08. |
| LEDSone DE theme | `C:\Users\PC\Documents\piranav_aios\shopify_projects\ledsone_de\` | YES — tracked in piranav_aios repo (modified, unstaged) | `ledsone.de` (confirm myshopify domain) | Umino/Bluesky base, heavily customised. 8 files modified locally. Deploy via Shopify CLI only. Architecture: `docs/shopify/ledsone-de-theme-architecture.md`. Added 2026-10-30. |
| Homin GmbH staging theme | `C:\Users\PC\Documents\piranav_aios\shopify_projects\homingmbh-de-homingmbh-staging\` | NO — untracked in parent repo | `homingmbh.myshopify.com` | Dawn-based, heavily customised. Phase 1 audit 2026-10-29. Commit before any push. |
| Homingmbh Umino 2.4.0 theme (go-live candidate) | `C:\Users\PC\Documents\piranav_aios\shopify_projects\mega-store\` | YES — tracked in piranav_aios | `homingmbh.myshopify.com` theme `mega-store-fixed-umino-2-4-0` (214393061713, UNPUBLISHED) | Umino 2.4.0. Deploy via Shopify CLI `--only`; pull fresh first (team edits in theme editor). Evidence: `evidence/piranav/homingmbh-umino-2-4-0-theme-setup-2026-12-22.md`. Added 2026-12-22. |
| Homingmbh Umino 2.8.0 theme (trial, not chosen) | `C:\Users\PC\Documents\piranav_aios\shopify_projects\umino-2-8-0\` | YES — tracked in piranav_aios | `homingmbh.myshopify.com` theme `umino-2-8-0` (214392635729, UNPUBLISHED) | Reverted to 2.4.0 on 2026-12-22. Do not edit — see DR-011. Added 2026-12-22. |
| Predictive search grid | `Downloads/uk 2026.06.09/sections/search-predictive-grid.liquid` | YES | ledsone | Fixed 2026-06-24: removed `product.available` filter |
| Predictive search list | `Downloads/uk 2026.06.09/sections/search-predictive-list.liquid` | YES | ledsone | Same fix as grid — 2026-06-24 |
| Main search section | `Downloads/uk 2026.06.09/sections/main-search.liquid` | YES | ledsone | Search input restored 2026-06-24 |
| 404 page section | `Downloads/uk 2026.06.09/sections/page-404.liquid` | YES | ledsone | Full redesign 2026-06-24 |
| 404 icon snippet | `Downloads/uk 2026.06.09/snippets/icon-404.liquid` | YES | ledsone | New burnt bulb SVG — 2026-06-24 |
| 404 template | `Downloads/uk 2026.06.09/templates/404.json` | YES | ledsone | Cleaned 2026-06-24 |
| Theme JS | `Downloads/uk 2026.06.09/assets/theme.js` | YES | ledsone | Updated 2026-06-25 |
| Predictive search CSS | `Downloads/uk 2026.06.09/assets/predictive-search-redesign.css` | YES | ledsone | New file added 2026-06-25 |
| Promo widget (FR) | `Downloads/uk 2026.06.09/sections/piranav-promo.liquid` | YES | ledsone | Promo banner work 2026-06-18 |

---

## dm-dashboard New DB Tables (2026-12-01)

| Table | Schema | DB | Purpose | Git Tracked |
|---|---|---|---|---|
| `promotion_runs` | `staff_pages` | App DB (DATABASE_URL) | One row per promotion scan run — account, config, summary counts, measurement status | YES — `promotion_automation_db.py` |
| `promotion_run_skus` | `staff_pages` | App DB (DATABASE_URL) | One row per SKU per run — decision, velocity, MOS, stock, sales, discount range, worked flag, cooldown | YES — `promotion_automation_db.py` |

---

## Evidence / Session File Map

| Session Date | Evidence Path | Content | Git Tracked |
|---|---|---|---|
| 2026-06-09 | `Desktop/Website technical - piranav/2026-06-09/` | Daily log, product review, theme audit | YES |
| 2026-06-12 | `Desktop/Website technical - piranav/2026-06-12/` | Daily log, FAQ schema fix, promo widget redesign | YES |
| 2026-06-15 | `Desktop/Website technical - piranav/2026-06-15/` | Daily log, breadcrumb audit, SEO audit, collection fix | YES |
| 2026-06-16 | `Desktop/Website technical - piranav/2026-06-16/` | Daily log, 7 Lighthouse accessibility fix reports | YES |
| 2026-06-17 | `Desktop/Website technical - piranav/2026-06-17/` | Daily log, megamenu aria-label fix, INP investigation | YES |
| 2026-06-18 | `Desktop/Website technical - piranav/2026-06-18/` | Daily log, promo banner fix, layout audit, Shopify CLI workflow doc (×2 — duplicate DR-003) | YES |
| 2026-06-19 | `Desktop/Website technical - piranav/2026-06-19/` | Daily log, layout audit, featured products fix, metafield bulk update, AI readiness audit | YES |
| 2026-06-22 | `Desktop/Website technical - piranav/2026-06-22/` | Daily log, hero section fix, search grid fix, search grid assessment plan, implementation plan | YES |
| 2026-06-23 | `Desktop/Website technical - piranav/2026-06-23/` | Daily log, search intent technical design, AI advisor design, SEO improvements, predictive search audit | YES |
| 2026-06-24 | `Desktop/Website technical - piranav/2026-06-24/` | Daily log, predictive search fix, 404 redesign, GMC fix, search input fix, product ID audit | YES |
| 2026-06-25 | `C:\Users\PC\Documents\piranav_aios\` | AIOS starter build (this file and 8 others) | NO — pending commit decision |

---

## Shopify Store Map

| Store | Myshopify Domain | CLI Command | Notes |
|---|---|---|---|
| LEDsone (UK) | `ledsone.myshopify.com` | `shopify theme pull --store ledsone.myshopify.com` | Primary store for piranav's work |
| Electricalsone | _(confirm with Varmen)_ | _(confirm)_ | Referenced in 2026-06-18 and 2026-06-19 session logs |
| Blueskytechco | _(confirm with Varmen)_ | _(confirm)_ | Referenced in 2026-06-16 accessibility fix |
| Wholesale Trendy | _(confirm with Varmen)_ | _(confirm)_ | Referenced in 2026-06-16 accessibility fix |

---

## Reference Documents / Guides

| Document | Local Path | Format | Git Tracked | Notes |
|---|---|---|---|---|
| PostgreSQL on Contabo Ubuntu — Setup Guide | `C:\Users\PC\Downloads\PostgreSQL on Contabo Ubuntu — Setup Guide.pdf` | PDF | NO — Downloads folder | Standalone install guide: apt install, DB/user setup, pg_dump restore, Nginx, troubleshooting. Source HTML at `docs/infrastructure/postgresql-on-contabo-ubuntu-guide.html` |
| PostgreSQL on Contabo — Source HTML | `piranav_aios/docs/infrastructure/postgresql-on-contabo-ubuntu-guide.html` | HTML | YES | Print-to-PDF source for the guide above |

---

## Data Source Map

| Data Source | Access Method | Auth Required | Notes |
|---|---|---|---|
| Shopify Admin — LEDsone | Shopify MCP / `shopify auth login` | YES — stored per machine | Used for GraphQL queries, product/order management |
| Google Merchant Center | GMC web UI | YES | Referenced in 2026-06-24 GMC fix |
| Google Search Console | GSC web UI | YES | Reference guides imported to `evidence/seo/gsc-pages-2026-08-23/` — covers 5xx errors, crawled-not-indexed, canonical/Shopify Markets |
| GitHub remote | `git push aios master` | YES — SSH/HTTPS auth | Remote: `aios-piranav` |
| SEMrush API (backlinks) | SEMrush MCP tools (`mcp__Semrush__backlinks_research`, `mcp__Semrush__execute_report`) | YES — MCP config | Backlinks overview + refdomains for ledsone.co.uk. Added 2026-10-26. Script: `Staff-requirements-02/scripts/semrush-backlinks-upsert.js` |
| Neon PostgreSQL — Staff-requirements-02 | `pg` Client or `@neondatabase/serverless` | YES — connection string in task config | Host: `ep-soft-leaf-zavu7dmm.c-2.eu-west-2.aws.neon.tech` DB: `neondb`. Tables: `semrush_backlinks` (DATE PK), `semrush_refdomains` (DATE+domain PK). NOTE: blocked from remote container proxy — use local machine. Added 2026-10-26 |

---

## Source / Evidence Used to Build This File

- 2026-06-25 discovery scan — `git ls-files` output, latest commit detail, remote inspection
- Varmen coordinator instruction for Mini-AIOS build

---

## Owner / Reviewer

| Role | Name |
|---|---|
| Assigned Staff | piranav |
| Coordinator / Reviewer | Varmen |
| Last Updated | 2026-06-25 |

---

## Status

STARTER — populated from 2026-06-25 discovery. Shopify store map has gaps (Electricalsone, Blueskytechco, Wholesale Trendy domains need confirmation).

---

## Pass / Fail Rule

Source map PASSES if: every production file referenced in a closure entry has a corresponding row in this file, with its git tracking status and store confirmed.
Source map FAILS if: a task evidence path cannot be resolved using this map.

---

## Next Step

1. Confirm missing Shopify store domains with Varmen
2. Add rows for any new production files touched in future sessions before closing those tasks

---

## Database Source Map (ledsone-db-mcp)

| Table | Schema | Purpose | Key Columns | Notes |
|---|---|---|---|---|
| `shopify_listings` | `listings` | All Shopify listings across all stores and sites | `sku`, `item_id` (variant ID), `listing_url`, `site`, `status`, `is_parent` | `site` = UK/France etc. — NOT store domain. Filter by `listing_url` for store-specific queries. `item_id` = variant ID on child rows |
| `shopify_listings_parent_child_mapping` | `listings` | Maps child listing rows to parent product rows | `parent_id`, `child_id` | Join to get parent `item_id` = Shopify product ID |

**Access method:** `ledsone-db-mcp` MCP tool → `execute_sql_ledsone`
**First used for:** ledsone-uk never-sold Shopify parent ID lookup, 2026-10-12

---

## External Evidence Source Files (non-git, read-only)

| File | Local Path | Git Tracked | Purpose | Do Not Modify |
|---|---|---|---|---|
| Screaming Frog crawl export | `C:\Users\PC\Downloads\Robesan - DigitWeb Lanka.xlsx` | NO — Downloads folder | Original 429 crawl data for LEDSone US (117 URLs). Sheet2 = "Internal Link Error - 429 Error". | YES — preserve as original evidence |
| 429 Investigation Report | `C:\Users\PC\Downloads\LEDSone_US_HTTP_429_Investigation_Report.pdf` | NO — Downloads folder | Full investigation report (19 Oct 2026): Screaming Frog vs GSC vs PowerShell findings, Evidence A–K. | YES — preserve as original evidence |

AIOS evidence derived from these files: `evidence/shopify/ledsone-us/ledsone-us-429-investigation-2026-10-19.md`

---

## Known Limits

- Store domains for Electricalsone, Blueskytechco, and Wholesale Trendy are not confirmed — do not use these store names in production commands without verifying
- This map reflects state as of 2026-06-25 — theme files may have been pushed to Shopify after the snapshot was taken
