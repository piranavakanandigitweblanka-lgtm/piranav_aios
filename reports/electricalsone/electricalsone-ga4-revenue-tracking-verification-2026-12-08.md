# Electricalsone.co.uk — GA4 Revenue Tracking Verification

| Field | Value |
|---|---|
| Task ID | BOT-20261126-ORGANIC-ES-GA4-01 (related: SEO-URL-INTEL-P0-007) |
| Requested by | Muguntha (website team) |
| Prepared by | Piranav (AIOS) with Claude Code |
| Date | 2026-12-08 |
| Data period | 1–7 Dec 2026 |
| Status | **Tracking PASS — reporting access / DB load OPEN** |
| Word version | `reports/electricalsone/electricalsone-ga4-revenue-tracking-verification-2026-12-08.docx` (14 screenshots, in order) |
| Screenshots | `evidence/electricalsone/ga4-2026-12-08/screenshots/01…14` (customer PII redacted) |

## 1. Executive summary

electricalsone.co.uk is correctly connected to GA4. The Shopify Google & YouTube app sends page_view, view_item, add_to_cart, begin_checkout and purchase (with revenue) to **UK Electricalsone — property 433058040 (G-2J8HTMWT2Q)**. For 1–7 Dec, GA4 recorded **9 orders / £1,339.42** vs Shopify **15 orders / £1,567.96**. All gaps explained: 2 Shop-app orders (not web-trackable) + 4 website orders with no tracking data even in Shopify (cookie consent declined / blocker).

**Still open:** property 433058040 is not in `google_search_console.ga4_organic_landing_page_revenue` — reporting service account has no read access yet.

| Step | Requirement | Result |
|---|---|---|
| 1 | Identify existing GA4 integration | PASS |
| 2 | GA4 property exists and receives data | PASS |
| 3 | Page views, purchases, revenue captured | PASS |
| 4 | Reporting account read access | OPEN |
| 5 | Organic landing-page rows in reporting DB | OPEN |

**Official electricalsone GA4 property ID: `433058040`**

## 2. Findings

### 2.1 Reporting DB baseline (last load 2026-12-06)
| Property | Site | Rows | Range |
|---|---|---|---|
| 408110563 | ledsone.co.uk | 1,121,218 | 2026-03-12 → 2026-12-06 |
| 431077345 | homewares store (not electricalsone) | 11,071 | 2026-07-08 → 2026-12-06 |
| 433058040 | electricalsone | **0 — not present** | — |

### 2.2 Live site tags
G-2J8HTMWT2Q and G-03Z7F2C3X7 (GA4), AW-16583580616 (Ads), MC-HVPE6BZEFT (Merchant Center) via Google & YouTube app pixel. Theme loads GTM-5M9B69L, which also contains a GA4 tag for G-03Z7F2C3X7.

### 2.3 GA4 properties (Figs 1–3)
| Property | ID | Measurement ID | Status |
|---|---|---|---|
| Electricalsone | 273432321 | G-03Z7F2C3X7 | Active |
| **UK Electricalsone** | **433058040** | **G-2J8HTMWT2Q** | Active — connected to Shopify app (Fig 4) |

### 2.4 Ecommerce data 1–7 Dec (Figs 5, 8)
| Metric | 433058040 | 273432321 |
|---|---|---|
| Items viewed | 1,734 | 1,341 |
| Added to cart | 127 | 127 |
| Purchased | 119 | 119 |
| Revenue | £1,339.42 | £1,339.42 |

Identical purchases/revenue → **no double counting**.

### 2.5 Transactions (Figs 6, 9) and Shopify (Figs 7, 10)
9 GA4 transactions: 6767517663387 £1,247.69 · 6770464817307 £16.09 · 6774885154971 £14.99 · 6769346281627 £13.96 · 6759811317915 £12.78 · 6775140778139 £11.85 · 6781232087195 £9.39 · 6782194974875 £7.18 · 6781549641883 £5.49 = **£1,339.42**.

### 2.6 Reconciliation
Shopify Total sales includes shipping + VAT; GA4 revenue excludes shipping → per-order difference ~£5–7. Matched by sequence and amount.

| Order | Channel | Shopify £ | GA4 £ | Result |
|---|---|---|---|---|
| ES3574 | Online Store | 18.93 | 12.78 | Tracked |
| **ES3575** | Online Store | 13.63 | — | Missing — no conversion data (Fig 11) |
| **ES3576** | Online Store | 41.18 | — | Missing — no conversion data (Fig 12) |
| ES3577 | Online Store | 1,262.80 | 1,247.69 | Tracked |
| ES3578 | Online Store | 20.34 | 13.96 | Tracked |
| ES3579 | Online Store | 22.90 | 16.09 | Tracked |
| **ES3580** | Shop app | 16.15 | — | Not web-trackable |
| ES3581 | Online Store | 21.57 | 14.99 | Tracked |
| **ES3582** | Shop app | 31.99 | — | Not web-trackable |
| ES3583 | Online Store | 17.81 | 11.85 | Tracked |
| ES3584 | Online Store | 14.86 | 9.39 | Tracked |
| ES3585 | Online Store | 10.18 | 5.49 | Tracked |
| **ES3586** | Online Store | 5.26 | — | Missing — no conversion data (Fig 13), placed 7 Dec |
| ES3587 | Online Store | 12.21 | 7.18 | Tracked |
| **ES3588** | Online Store | 58.15 | — | Missing — no conversion data (Fig 14), placed 7 Dec 23:05 |

Capture: 13 website orders → **9 tracked (69%)**, 4 lost to consent/blocker (Shopify itself shows "no conversion details"). Revenue capture 85%.

## 3. Conclusions
- GA4 tracking correctly set up; official property **433058040**.
- No double counting.
- ~31% of web orders untrackable (consent/blocker) → organic revenue understated ~20–30%.
- Remaining blocker: reporting access + loader config.

## 4. Next steps
| # | Action | Owner | Status |
|---|---|---|---|
| 1 | Reply to Muguntha with property ID 433058040 | Piranav | Ready |
| 2 | Identify reporting service account on 408110563 → Admin → Property access management | Piranav | Open |
| 3 | Add service account as Viewer on 433058040 | Piranav / GA4 admin | Open |
| 4 | Add 433058040 to GA4 → DB loader config | Loader owner | Open |
| 5 | Verify rows for 433058040 in DB after next load | Claude Code | Open |
| 6 | Recheck GA4 for ES3586 / ES3588 on 9–10 Dec | Piranav | Open |
| 7 | Optional: review cookie banner (Settings → Customer privacy) | Website team | Recommendation |

Original deadlines (26 Nov / 30 Nov 2026) have passed — agree a new date with Muguntha.
