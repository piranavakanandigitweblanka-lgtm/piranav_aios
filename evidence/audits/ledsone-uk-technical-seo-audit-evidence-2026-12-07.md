# Evidence: LEDSone UK Live Technical SEO Audit
**Date:** 2026-12-07  
**Audit report:** `reports/ledsone-uk/ledsone-uk-technical-seo-audit-2026-12-07.md`

---

## URLs Checked and HTTP Status Codes

| URL | Method | Status | Notes |
|---|---|---|---|
| https://www.ledsone.co.uk/ | curl -sIL | 301 → 200 | Redirects to non-www |
| https://ledsone.co.uk/ | curl -sL | 200 | Canonical domain |
| http://ledsone.co.uk/ | curl -sI | 301 | → https://ledsone.co.uk/ |
| https://www.ledsone.co.uk/collections/ceiling-lights | curl -sI | 301 → non-www | |
| https://ledsone.co.uk/collections/ceiling-lights | curl -sL | 200 | |
| https://ledsone.co.uk/collections/led-panel-lights | curl | 404 | BROKEN |
| https://ledsone.co.uk/collections/led-strip-lights | curl | 404 | BROKEN |
| https://ledsone.co.uk/collections/recommended-products-seguno | curl | 200 | No noindex — HIGH |
| https://ledsone.co.uk/collections/50-orders | curl | 200 | Internal collection |
| https://ledsone.co.uk/products/e27-4w-g80-dimmable-led-vintage-filament-classic-light-bulb | curl | 200 | |
| https://ledsone.co.uk/products/ceiling-rose-pendant-light-lamp-fitting | curl | 200 | |
| https://ledsone.co.uk/blogs/new/how-energy-saving-light-bulbs-save-both-energy-and-money | curl | 200 | |
| https://ledsone.co.uk/pages/about-us | curl | 200 | |
| https://ledsone.co.uk/robots.txt | curl | 200 | 3,205 lines |
| https://ledsone.co.uk/sitemap.xml | WebFetch | 200 | Sitemap index, 41 child sitemaps |
| https://ledsone.co.uk/sitemap_collections_1.xml | WebFetch | 200 | lastmod dates present |
| https://ledsone.co.uk/sitemap_articles_1.xml | curl | 200 | 147 article URLs |
| https://ledsone.co.uk/collections/ceiling-lights?page=2 | curl | 200 | Self-canonical paginated |
| https://ledsone.nl/ | curl | 200 | Return hreflang to ledsone.co.uk confirmed |

---

## Structured Data Blocks Found

| Page | @types present | AggregateRating | Author | Issues |
|---|---|---|---|---|
| Homepage | WebSite, Organization+LocalBusiness | — | — | sameAs has 7 empty strings; logo protocol-relative |
| /collections/ceiling-lights | WebSite, Organization, BreadcrumbList, ItemList, CollectionPage | — | — | PASS for collection schema |
| /products/e27-4w-g80... | WebSite, Organization, BreadcrumbList, Product, ProductGroup | **MISSING** | Organization | Breadcrumb shows "50+orders"; dateModified: null |
| /products/ceiling-rose... | WebSite, Organization, BreadcrumbList, Product | **MISSING** | — | Breadcrumb shows "ALL PRODUCTS" |
| /blogs/new/how-energy-saving... | WebSite, Organization, Article | — | Person: Dilshad Hashideen | PASS |

---

## Hreflang Summary

Confirmed on: homepage, /collections/ceiling-lights, product page.

| Locale | URL | Valid? |
|---|---|---|
| en-GB | https://ledsone.co.uk/ | ✓ |
| en | https://ledsone.co.uk/ | Redundant (duplicates en-GB) |
| x-default | https://ledsone.co.uk/ | ✓ |
| es | https://ledsone.co.uk/es | ✓ |
| pl | https://ledsone.co.uk/pl | ✓ |
| nl | https://ledsone.co.uk/nl | ✓ |
| nl-NL | https://ledsone.nl/ | ✓ (return link confirmed) |
| en | # | **INVALID** — appears on all pages |
| es | # | **INVALID** — appears on all pages |
| pl | # | **INVALID** — appears on all pages |
| nl | # | **INVALID** — appears on all pages |

---

## Security Headers (ledsone.co.uk homepage)

| Header | Value | Assessment |
|---|---|---|
| strict-transport-security | max-age=7889238 | MEDIUM — ~91 days, below 1-year best practice |
| content-security-policy | block-all-mixed-content; frame-ancestors 'none'; upgrade-insecure-requests | PASS |
| x-frame-options | DENY | PASS |
| X-Content-Type-Options | nosniff | PASS |
| X-XSS-Protection | 1; mode=block | PASS (deprecated but present) |
| X-Permitted-Cross-Domain-Policies | none | PASS |
| Referrer-Policy | NOT PRESENT | LOW gap |
| Permissions-Policy | NOT PRESENT | LOW gap |
| powered-by | Shopify | Exposes tech stack (minor) |

---

## Robots.txt Key Facts

- **Length:** 3,205 lines (expected: ~50–100 lines for a Shopify store)
- **User-agent blocks:** `User-agent: *` block is duplicated at least twice with identical Disallow directives
- **AI bots blocked:** ChatGPT-User, OAI-SearchBot, PerplexityBot (x2), ClaudeBot, Google-Extended (x2), GPTBot, Claude-Web
- **Sitemap directive:** `Sitemap: https://ledsone.co.uk/sitemap.xml` (non-www — matches canonical ✓)
- **Notable disallows:** `/search`, `/*?q=*`, `/*?filter`, `/collections/*sort_by*`, `/blogs/new/tagged/`
- **Issue:** `/blogs/new/tagged/` path is disallowed AND returns 404 — legacy rule pointing to dead path

---

## Sitemap Facts

- **Type:** Sitemap index (41 child sitemaps)
- **Languages:** English (default), Spanish (/es/), Polish (/pl/), Dutch (/nl/)
- **Product sitemaps:** 6 partitioned sitemaps per language (ID range filtering)
- **lastmod on collections:** Present (ISO 8601, e.g. 2026-12-07T00:14:16+00:00)
- **lastmod on products:** All identical (2026-12-07T04:23:17+00:00) — indicates bulk update, not individual timestamps
- **Notable:** `recommended-products-seguno` present in collections sitemap

---

## PageSpeed Insights

**Status: NOT TESTED**  
API quota exhausted (HTTP 429). Manual run required at https://pagespeed.web.dev/  
Server edge observed: `x-dc: gcp-asia-southeast1,gcp-us-west1` — may not reflect UK user experience.

---

## Audit Section Pass/Fail Summary

| Section | Result |
|---|---|
| A. Crawlability | PARTIAL — 2× 404 collections; internal collections indexable |
| B. Indexability | PARTIAL — no noindex issues on main pages; seguno collection unguarded |
| C. URL Architecture | PASS — clean structure; self-canonical pagination |
| D. On-page technical SEO | PASS with minor issues (~3377 in H1; 5 empty alts) |
| E. Structured data | PARTIAL — schema present but AggregateRating missing; breadcrumb issues; sameAs empty strings |
| F. Core Web Vitals | NOT TESTED |
| G. Mobile SEO | PARTIAL — viewport present; no JS rendering issues; PSI NOT TESTED |
| H. International SEO | PARTIAL — hreflang present but invalid `en: #` entries on all pages |
| I. JavaScript rendering | PASS — full server-side render confirmed |
| J. HTTPS and security | PASS with minor gaps (HSTS max-age) |
