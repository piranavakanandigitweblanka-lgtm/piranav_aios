# Electricalsone — Robesan SEO Task Tracker

**Source:** `Robesan - DigitWeb Lanka - Electricalsone.csv` (SEO team, received 2026-12-09; original kept in Downloads, not copied)
**Owner of theme tasks:** Piranav / Claude Code · **Admin tasks:** Piranav or SEO team (live store data — needs owner action)
**Status key:** DONE-LOCAL = code changed locally, awaiting duplicate-theme test + publish · OPEN · ADMIN = Shopify admin data task · WAIT = blocked on SEO confirmation / data

## 1. Homepage headings (theme)
| # | Item | Action asked | Status | Where |
|---|---|---|---|---|
| H1-1 | Logo H1 ("Electricalsone") | H1 → DIV | DONE-LOCAL | `snippets/header-design-1..4.liquid` (ES-H1-2026-12-09-001) |
| H1-2 | "Professional Lighting Components" | Keep | OK | hero block |
| H2-3 | Empty H2, homepage category grid | Add meaningful heading | DONE-LOCAL | `sections/category-grid.liquid`: new `heading` setting, default "Shop Lighting Components by Category" |
| HS-2 | Category H3s without parent H2 | Put under relevant H2 | DONE-LOCAL | same fix as H2-3 |
| HS-3 | Cart drawer H6 ×3 skip levels | Change to H3 | DONE-LOCAL | `snippets/cart-notification.liquid`: `<h3 class="h6">` (size kept) |
| HS-4 | Footer H2 duplicated text ("About us About us") | Fix repetition | DONE-LOCAL | `sections/footer.liquid`: hidden toggle-button text removed ×5 (aria-label kept) |
| H2-x | Other H2s (cart notification, Shop by Category, Featured, Just For You…) | Keep | OK | — |

## 2. Section A — page tasks
| # | Page | Task | Status |
|---|---|---|---|
| A1 | metal cone lamp shade + 4m black dimmer plug-in pendant | Publish to Online Store | ADMIN |
| A2 | modern-fabric-coolie-lampshade-3 | New SEO title + meta (Section B row 1) | ADMIN |
| A3 | /collections/power-adapters | Add 6 adapters (Section C) or smart rule Product type = Power_Supply_Adapter; new SEO title, meta, title "12V Power Adapters" | ADMIN |
| A4 | /collections/trade-products | Meta description; title "Trade Lighting Products"; intro text later | Theme part DONE-LOCAL (removed hidden "Collection:" H1 prefix, `sections/main-collection-banner.liquid`) · rest ADMIN |
| A5 | 3 junction box products | New SEO titles + metas (Section B rows 2–4) | ADMIN |
| A6 | Links to 99 deleted products | Search theme/menus/blogs/internal-link app; remove `second-product` metafield; fix app rule | Theme search OPEN (needs full deleted-handle list from SEO "URL Review Queue") · rest ADMIN |
| A7 | 5 old 2024 blog posts | 301 redirects per Section D | WAIT (SEO must confirm merge) → ADMIN |
| A8 | pages/metal-holders, pages/all-product-catalogue, /collections/chandelier | Conditional unpublish + 301; check chandelier published | ADMIN |
| A9 | vintage-metal-e27-spider-pendant… | SEO title; add to pendant collection | ADMIN |
| A10 | /collections/chain | Collection heading → H1 | DONE-LOCAL (`blocks/ai_gen_block_f11f0ae.liquid`, ES-H1-2026-12-09-002) · title rename "Lighting Chain for Pendant Lights & Chandeliers" = ADMIN |
| N1 | /collections/led-transformer | Title vs URL slug differ (note only, no action given) | Ask SEO |

## 3. Reference data in CSV
- Section B: new SEO title + meta for 4 products (A2, A5).
- Section C: 6 power adapter URLs (12V 1A–10A) for A3.
- Section D: 5 redirects (Section A says 6; only 5 listed — confirm with SEO).

## Progress
Theme: 7 DONE-LOCAL · 1 OPEN (A6 theme search) · Admin: 9 · Waiting on SEO: A7, N1, Section D count.
