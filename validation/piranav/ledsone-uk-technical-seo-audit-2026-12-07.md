# Validation: LEDSone UK Technical SEO Audit
**Date:** 2026-12-07  
**Validated by:** Claude Code (read-only curl + WebFetch)

---

## Section Validation

| Audit Section | Method | Result |
|---|---|---|
| www → non-www redirect | `curl -sI https://www.ledsone.co.uk/` → 301 | PASS |
| HTTP → HTTPS redirect | `curl -sI http://ledsone.co.uk/` → 301 | PASS |
| Homepage 200 | `curl -sL https://ledsone.co.uk/` → 200 | PASS |
| robots.txt accessible | `curl robots.txt` → 200 | PASS |
| sitemap.xml accessible | WebFetch → 200, sitemap index confirmed | PASS |
| /collections/led-panel-lights 404 | `curl` → 404 | CONFIRMED ISSUE |
| /collections/led-strip-lights 404 | `curl` → 404 | CONFIRMED ISSUE |
| Seguno collection noindex | `curl` HTML inspection → no noindex | CONFIRMED ISSUE |
| Hreflang en:# invalid entries | HTML extraction on 3 page types | CONFIRMED ISSUE |
| Product AggregateRating missing | JSON-LD extraction on 2 products | CONFIRMED ISSUE |
| Breadcrumb "50+orders" | JSON-LD BreadcrumbList on product page | CONFIRMED ISSUE |
| Organization sameAs empty strings | JSON-LD extraction → 7 empty "" entries | CONFIRMED ISSUE |
| HSTS max-age 91 days | Response header inspection | CONFIRMED |
| robots.txt 3,205 lines duplicate | `curl robots.txt | wc -l` → 3205 | CONFIRMED ISSUE |
| Article author (real name) | JSON-LD Article block → Dilshad Hashideen | PASS |
| Canonical tags present | HTML extraction on all 7 tested pages | PASS |
| HTTPS active | Response code + HSTS header | PASS |
| JSON-LD server-rendered | Extracted via raw curl | PASS |
| PageSpeed Insights | API 429 quota exhausted | NOT TESTED |
| Core Web Vitals (CrUX) | Not available without GSC | NOT TESTED |

---

## Finding Count

| Severity | Count |
|---|---|
| HIGH | 6 (TSEO-UK-001, 002, 003, 004, 005, 006) |
| MEDIUM | 6 (TSEO-UK-007 through 013) |
| LOW | 3 (TSEO-UK-014, 015 + P4-C) |
| PASS | 4 (TSEO-UK-016, 017, 018, 019) |
| NOT TESTED | 1 (TSEO-UK-020 — Performance) |

---

## No Production Changes Made

Confirmed: audit conducted exclusively via public HTTP GET requests and curl header inspection. No Shopify files, admin, schema, redirects, robots.txt or tracking were modified.

---

## Files Saved

| File | Location | Saved |
|---|---|---|
| Full audit report | `reports/ledsone-uk/ledsone-uk-technical-seo-audit-2026-12-07.md` | ✓ |
| Evidence summary | `evidence/audits/ledsone-uk-technical-seo-audit-evidence-2026-12-07.md` | ✓ |
| Validation file | `validation/piranav/ledsone-uk-technical-seo-audit-2026-12-07.md` | ✓ (this file) |
| Prompt | `prompts/seo/ledsone-uk-live-technical-seo-audit.md` | ✓ |
