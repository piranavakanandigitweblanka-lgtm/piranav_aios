# Prompt — Electricalsone GA4 Organic Revenue Tracking Verification + Report

**Category:** discovery
**Created:** 2026-12-08
**Linked task:** BOT-20261126-ORGANIC-ES-GA4-01 (also closes gap noted in SEO-URL-INTEL-P0-007)
**Reusable for:** any Shopify site that must be connected to GA4 revenue tracking and loaded into `google_search_console.ga4_organic_landing_page_revenue`

---

## Objective

Verify that a Shopify store (here: electricalsone.co.uk) sends correct ecommerce data (page views, purchases, revenue) to GA4, identify the official GA4 property, measure how many orders GA4 captures vs Shopify, and confirm whether the property is loaded into the reporting database. Produce a stakeholder report (Markdown + Word .docx) with ordered screenshots.

## Inputs

- Store domain (e.g. `electricalsone.co.uk`) and Shopify admin access
- GA4 account access (Admin → Data streams, Reports → Monetization)
- Local theme copy: `shopify_projects/<theme>/layout/theme.liquid`
- Reporting DB: `google_search_console.ga4_organic_landing_page_revenue` (Postgres connector, source `order_management_copy`)
- Screenshots folder: `C:\Users\PC\Pictures\Screenshots`

## Steps

1. **DB baseline (read-only):** `SELECT property_id, count(*), min(date_start), max(date_end), max(run_date) FROM google_search_console.ga4_organic_landing_page_revenue GROUP BY 1;` — confirm whether the store's property is present.
2. **Live tag scan:** fetch the live homepage HTML; extract `G-`, `GTM-`, `AW-` IDs and the Google & YouTube web pixel `google_tag_ids`. Fetch the public GTM container (`gtm.js?id=GTM-XXXX`) and list GA4 IDs + ecommerce events inside it. Flag possible double counting.
3. **GA4 property mapping:** list properties under the account; for each, record Property ID, Measurement ID, Stream URL, status.
4. **Shopify app check:** Google & YouTube → Settings — which GA4 Measurement ID is connected (= official property).
5. **Revenue check (same 7 days):** GA4 Monetization → Ecommerce purchases + Transactions (order count, revenue) for each property; Shopify Analytics report with Order name, Sales channel, Payment status, Total sales.
6. **Order reconciliation:** GA4 Transaction ID = Shopify order ID. Match by order/amount (Shopify Total sales includes shipping; GA4 revenue excludes it). For each missing order, open it in Shopify and read Sales channel + Conversion panel ("no conversion details" = consent declined / blocker).
7. **Reporting access:** find the service account used on an already-loading property (Admin → Property access management) and add it as Viewer on the official property.
8. **Report:** Markdown report + Word .docx in `reports/<site>/`, screenshots in step order with captions. Redact customer PII (names, emails, addresses) on order screenshots before embedding.

## Constraints

- Read-only on GA4, Shopify, DB — no tag/GTM/app changes without Piranav approval
- Never embed unredacted customer personal data in a report
- Do not invent the reporting service account — confirm it from an existing loading property

## Expected Output

- `reports/<site>/<site>-ga4-revenue-tracking-verification-YYYY-MM-DD.md` + `.docx`
- Evidence, validation, closure row, PROMPT_REGISTER row
- PASS/OPEN per step: integration found, property active, ecommerce captured, reporting access, DB rows
