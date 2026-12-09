# Audit — Auto-Select Cheapest Available Variant on PDP Load (Electricalsone) — READ-ONLY

**Req ID:** ES-CHEAPVAR-2026-12-08-001
**Date:** 2026-12-08
**Theme:** `shopify_projects/electricalsone-theme/` (Grocee v1.3.0) — see `docs/shopify/electricalsone-theme-architecture.md` §6.1
**Prompt:** `prompts/shopify/shopify-cheapest-variant-default-audit.md`
**Status:** AUDIT COMPLETE — awaiting Piranav approval. No files, data, prices or inventory changed. Not deployed.

---

## 1. Current behaviour

- Initial variant = Shopify's `product.selected_or_first_available_variant`:
  - URL has `?variant=ID` → that variant
  - otherwise → **first available variant in admin variant order** (not cheapest)
- Set once in Liquid: `sections/main-product.liquid:55` `assign current_variant = product.selected_or_first_available_variant` — but many places bypass `current_variant` and call `product.selected_or_first_available_variant` directly.
- Live picker = **dropdown** (`<variant-selects>`); selected option comes from Shopify's `option.selected_value` (L349), not from `current_variant`.
- `assets/product-variant.js` has **no on-load initialisation** — it only reacts to `change`. Initial state is 100 % server-rendered Liquid.

## 2. Files and line references that define the initial variant

| Area | File:line | Uses |
|---|---|---|
| Master assign | `sections/main-product.liquid:55` | `current_variant` |
| On-sale flag | `main-product.liquid:57–59` | `current_variant.compare_at_price` |
| Price block | `main-product.liquid:167` → `snippets/price.liquid:16, 86–96` | `product.selected_or_first_available_variant` (hard-coded in snippet when `use_variant: true`) |
| Discount % | `main-product.liquid:170` | `product.selected_or_first_available_variant` |
| Installment form id | `main-product.liquid:177` | `product.selected_or_first_available_variant.id` |
| Stock / inventory block | `main-product.liquid:215–234` | `current_variant` |
| Dropdown selected values | `main-product.liquid:349` | `option.selected_value` (Shopify-derived) |
| No-JS select | `main-product.liquid:382` | `product.selected_or_first_available_variant` |
| **ATC hidden id** | `main-product.liquid:414` | `product.selected_or_first_available_variant.id` |
| ATC disabled state | `main-product.liquid:461` | `product.selected_or_first_available_variant.available` |
| ATC label / price / pre-order | `main-product.liquid:466–477` | `current_variant` |
| Notify-me opener | `main-product.liquid:494` | `current_variant` |
| Pickup availability | `main-product.liquid:500–505` | `product.selected_or_first_available_variant` |
| Barcode / SKU | `main-product.liquid:540–547` | `current_variant` |
| Media gallery default | `main-product.liquid:634–648`, `snippets/product-page-layout-1.liquid:13–22, 118, 143` | `product.selected_or_first_available_variant.featured_media` |
| Sticky ATC | `main-product.liquid:826` → `snippets/product-sticky-add-cart.liquid:128–164` + `assets/product-sticky-cart.js:20–26` | see conflict C2 |
| JSON-LD | `main-product.liquid:888–889` (sku), offers loop L896+ | sku from first-available; offers list all variants (OK) |
| OG price | `snippets/meta-tags.liquid:32` | `product.price` (= min price — already cheapest) |
| Sale badge | `snippets/product-badge.liquid:15` | `product.selected_or_first_available_variant` |

Templates affected via `main-product`: `product.json`, `product.sonya.json`, `product.wall-mounting-bracket.json`. **Not** covered: `product.matrix.json` (`main-product-matrix.liquid:5`), `product-quick-view.liquid:2` (quick view setting currently off), product cards.

## 3. Conflicts and risks

| # | Conflict / risk | Severity |
|---|---|---|
| C1 | **Mixed sources** — ~20 refs use `product.selected_or_first_available_variant` directly; changing only `current_variant` would show cheapest price in some places and first-available in others (price ≠ ATC id ≠ image) | HIGH |
| C2 | **Existing bug — sticky ATC desync:** sticky `<select>` has no `selected` attribute; `product-sticky-cart.js` copies its value (first non-disabled option) into the sticky hidden id on load, and is never synced with the main dropdown → sticky "Add to cart" can add a different variant than the one shown (already true today for `?variant=` URLs) | HIGH (pre-existing) |
| C3 | **Explicit `?variant=` URLs** (Google Shopping/Ads, Merchant Center, emails, shared links) must keep their variant — overriding would break price match with the feed (Merchant Center disapproval risk) | HIGH |
| C4 | Dropdown uses Shopify `option.selected_value` — must switch to `current_variant.options[index]` or the select shows a different variant than the price | HIGH |
| C5 | **Pre-order variants**: `available == true` also for OOS variants with "continue selling" — a cheap pre-order variant could become default over an in-stock one | MEDIUM — business rule needed |
| C6 | **Ties** (same price) — need deterministic rule (keep admin order) | LOW |
| C7 | All variants sold out → fallback to `selected_or_first_available_variant` (first variant) | LOW |
| C8 | `snippets/price.liquid` is shared with product cards/search (`use_variant` false there) — add an optional `variant` param rather than changing the default | MEDIUM |
| C9 | Analytics: Shopify pixel `product_viewed` / GA4 `view_item` may still report the first-available variant, not the displayed cheapest — verify after change | LOW |
| C10 | Gallery: cheapest variant's `featured_media` becomes first image; variants without media keep product featured image | LOW |
| C11 | Matrix template and quick view keep old behaviour unless included in scope | LOW |
| C12 | MCZR customizer button (`main-product.liquid:461` data-mczr) reads availability from first-available — check it still uses selected variant | LOW |

## 4. Options

| Option | How | Verdict |
|---|---|---|
| **A. Server-side Liquid (recommended)** | Compute cheapest variant in `main-product.liquid` only when `product.selected_variant == blank` (no `?variant=`); replace every direct `product.selected_or_first_available_variant` in PDP files with `current_variant` | No flicker, no extra request, SEO/feeds safe, ATC correct on first paint |
| B. Client-side JS | On load, if no `?variant=`, set dropdowns to cheapest and dispatch `change` | Price/image flicker, extra fetch, URL rewritten to `?variant=`, worse CLS |
| C. Reorder variants in admin | Cheapest first | Changes backend data — out of scope, manual, breaks on price changes |

## 5. Recommended implementation (Option A) — for approval

```liquid
{%- liquid
  assign current_variant = product.selected_or_first_available_variant
  if product.selected_variant == blank
    assign in_stock = product.variants | where: 'available', true
    if in_stock.size > 0
      assign current_variant = in_stock | sort: 'price' | first
    endif
  endif
-%}
```
(Optional C5 rule: first filter to variants with `inventory_quantity > 0` or `inventory_management == blank`, fall back to all `available`.)

Changes (all in theme, local first → dev/unpublished theme → browser test → publish):
1. `sections/main-product.liquid` — cheapest logic at L55; replace direct refs at L170, 177, 382, 414, 461, 500–505, 634–648, 888–889 with `current_variant`; dropdown L349 `selected` from `current_variant.options[forloop.index0]`; pass `variant: current_variant` to `price` and `product-page-layout-1` renders.
2. `snippets/price.liquid` — accept optional `variant` param (`target = variant | default: product.selected_or_first_available_variant`); card behaviour unchanged.
3. `snippets/product-page-layout-1.liquid` — use passed variant for featured media.
4. `snippets/product-badge.liquid` — use passed variant if provided.
5. `snippets/product-sticky-add-cart.liquid` — add `selected` to the option matching `current_variant` (fixes C2); optionally sync sticky select from main `variant-selects` change.
6. No change needed to `assets/product-variant.js` (it reads the DOM state).
7. Out of scope unless approved: `main-product-matrix.liquid`, `product-quick-view.liquid`, product cards.

## 6. Test plan (after approval)

- Multi-variant product, cheapest variant not first in admin → opens on cheapest (price, dropdown, image, SKU, stock, ATC id, sticky id all match)
- Same product with `?variant=<expensive>` → expensive variant kept
- Cheapest variant sold out → next cheapest available selected
- All variants sold out → first variant, Sold out state
- Pre-order variant cheaper than in-stock → behaves per approved C5 rule
- Single-variant product → unchanged
- Add to cart from main button and sticky bar → cart contains displayed variant
- GA4 DebugView `view_item` variant check; Rich Results Test on PDP

## 7. Decisions needed from Piranav
1. Approve Option A (server-side)?
2. C5: should pre-order (OOS + continue selling) variants be eligible as default, or prefer in-stock first?
3. Include fix for existing sticky ATC desync (C2)? (recommended)
4. Scope: also `product.matrix` template / quick view?

---

# PHASE 2 — Implementation Plan (2026-12-08) — NOT IMPLEMENTED, awaiting approval

Scope = 12 corrections requested by Piranav. No files changed, no backend data, no deploy, no commit.

## P1. Additional findings while planning
| # | Finding | Effect on plan |
|---|---|---|
| F1 | ATC button price `<span class="atc-price-value" data-product-price>` (`main-product.liquid:477`) is **never updated by JS** on manual variant change → stale price on button (pre-existing bug) | Fix in `product-variant.js` (item 2) |
| F2 | `on_sale` flag (`main-product.liquid:57–59`) uses `compare_at_price != nill` → shows discount box when compare-at ≤ price ("-0%") | Change to `compare_at_price > price` (item 2/11) |
| F3 | Discount % box sits inside `#price-{section}` → already refreshed by `renderProductInfo` fetch | No JS change needed for discount on manual change |
| F4 | `renderProductInfo` fetches `?variant=ID&section_id=…` → server sees explicit variant → manual selection stays consistent with new Liquid rule | Item 7 satisfied by design |
| F5 | `product-badge.liquid` is used only by product cards (not PDP). PDP badges = `price.liquid` badges (`show_badges: true`) + discount box | Item 11 handled via price snippet + F2 |
| F6 | `product-page-layout-1` also rendered by `sections/feature-product.liquid:158` | Snippet change must keep default fallback |
| F7 | `price.liquid` also used by predictive search, quick view, feature-product, cards | Add optional `variant` param only |
| F8 | Liquid `render` cannot return variables → reusable logic returns the variant **ID** via `capture` | New snippet + lookup in section |
| F9 | Matrix: `variant-matrix.liquid` JS starts with `selectedSize = null` (no auto-selection); header price/ATC from `current_variant` (first available) | Item 12 — separate decision |
| F10 | Quick view: `templates/product.quickview.json` → `product-quick-view` section, fetched by `quick_view_modal.js` (`?view=quickview`); feature currently OFF (`show_quick_view_button` unset) | Item 12 — not active, defer |

## P2. Files to modify
| # | File | Type |
|---|---|---|
| 1 | `snippets/pdp-initial-variant-id.liquid` | **NEW** |
| 2 | `sections/main-product.liquid` | edit |
| 3 | `snippets/price.liquid` | edit (optional param) |
| 4 | `snippets/product-page-layout-1.liquid` | edit (optional param) |
| 5 | `snippets/product-sticky-add-cart.liquid` | edit |
| 6 | `assets/product-variant.js` | edit (ATC price + sticky sync) |
| — | `snippets/product-badge.liquid` | optional (cards only) — see item 11 |
| — | `sections/main-product-matrix.liquid`, `sections/product-quick-view.liquid` | NOT in phase 1 (item 12) |

## P3. Proposed changes per file

### 1. NEW `snippets/pdp-initial-variant-id.liquid` (items 1, 6, 8)
Outputs the initial variant ID. Rule:
1. URL has `?variant=` (`product.selected_variant` present) → that variant (item 8)
2. else cheapest **in-stock** variant: `available` and (`inventory_management == blank` or `inventory_quantity > 0`)
3. else cheapest **available** variant (pre-order / continue selling)
4. else `product.selected_or_first_available_variant` (all sold out)
Ties keep admin order (strict `<`).
```liquid
{%- liquid
  assign result = product.selected_or_first_available_variant
  unless product.selected_variant
    assign t1 = nil
    assign t2 = nil
    for v in product.variants
      if v.available
        if v.inventory_management == blank or v.inventory_quantity > 0
          if t1 == nil or v.price < t1.price
            assign t1 = v
          endif
        elsif t2 == nil or v.price < t2.price
          assign t2 = v
        endif
      endif
    endfor
    if t1
      assign result = t1
    elsif t2
      assign result = t2
    endif
  endunless
  echo result.id
-%}
```

### 2. `sections/main-product.liquid`
| Line | Item | Change |
|---|---|---|
| 55 | 1 | `capture` ID from `pdp-initial-variant-id` → `current_variant = product.variants \| where: 'id', id_number \| first`, `default: product.selected_or_first_available_variant` |
| 57–59 | 2, 11 | `on_sale = current_variant.compare_at_price > current_variant.price` |
| 110–118 | 4 | pass `featured_variant: current_variant` to `product-page-layout-1` |
| 167 | 2, 11 | pass `variant: current_variant` to `price` |
| 170 | 2 | discount % from `current_variant` |
| 177 | 5 | installment form `name="id"` → `current_variant.id` |
| 336–355 | 3 | outer loop `assign option_index = forloop.index0`; label value + `<option selected>` from `current_variant.options[option_index]` (replaces Shopify `option.selected_value`) |
| 382 | 3 | no-JS select `selected` → `current_variant` |
| 414 | 5 | ATC form `name="id"` → `current_variant.id` |
| 461 | 6 | button `disabled` → `current_variant.available` |
| 500–505 | 6 | pickup availability → `current_variant` |
| 634–648 | 4 | product modal featured media → `current_variant.featured_media` |
| 888–889 | 10 | JSON-LD sku → `current_variant.sku` |
| 215–234, 466–477, 494, 540–547 | 6, 10 | already `current_variant` — no change, inherit new value |

### 3. `snippets/price.liquid` (items 2, 11)
L16: `assign target = variant | default: product.selected_or_first_available_variant`; L86–96 unit price from `target`. Callers that don't pass `variant` unchanged (F7).

### 4. `snippets/product-page-layout-1.liquid` (item 4)
Top: `assign fv = featured_variant | default: product.selected_or_first_available_variant`; replace refs at L13–14, 21–22, 118, 143 with `fv`. feature-product unaffected (F6).

### 5. `snippets/product-sticky-add-cart.liquid` (item 9)
L134: add `{% if variant.id == current_variant.id %}selected="selected"{% endif %}` → `product-sticky-cart.js` on-load copy now reads the correct variant. L164 already `current_variant.id`.

### 6. `assets/product-variant.js` (items 2, 9)
- `updateVariantInput()`: also update `#product-sticky-form-${section}` `input[name="id"]` and set `#sticky__variant` value to `currentVariant.id` (main → sticky sync).
- `renderProductInfo()`: copy `[data-product-price]` (ATC button price) from fetched HTML into page (F1).
- Optional: sticky select change → set main dropdowns from variant options + dispatch `change` (two-way sync). Recommend phase 1 = main → sticky only; sticky change keeps its own hidden id (current behaviour).

### Item 11 — sale badges
PDP: covered by price snippet `variant` param + F2. Cards (`product-badge.liquid`): % uses first-available variant while "Sale" condition uses product-level price — optional: accept `variant` param or compute % from cheapest; recommend separate small task.

### Item 12 — Matrix & Quick View (separate)
- **Matrix:** no auto-selected row by design (customer picks size × pack by qty). Option M1: only set header price/compare/ATC default to cheapest via same snippet (`main-product-matrix.liquid:5`). Option M2: also pre-highlight cheapest row in `variant-matrix.liquid` JS. Recommend M1 after phase 1 passes.
- **Quick view:** feature OFF. When enabled, reuse snippet at `product-quick-view.liquid:2` + replace refs L528, 555, 698, 729 + pass `variant` to price L459, 629. Recommend defer until quick view is switched on.

## P4. Implementation sequence (after approval)
1. Piranav decisions (P7).
2. `shopify theme pull` live theme into local copy → confirm local = live (avoid stale overwrite).
3. Duplicate live theme in Shopify admin as backup ("Backup – pre cheapest-variant 2026-12-xx").
4. Create snippet → edit main-product → price → layout-1 → sticky → product-variant.js.
5. `shopify theme check` on changed files.
6. Git commit (local, Rule 2) on Piranav instruction.
7. Push to **unpublished dev theme** only.
8. Run test cases (P6) on dev theme preview.
9. Piranav approval → publish.
10. Post-publish: spot-check 5 PDPs, GA4 DebugView `view_item`/`add_to_cart`, Merchant Center diagnostics after 48 h.
11. AIOS evidence/validation/closure update.

## P5. Risks
| # | Risk | Mitigation |
|---|---|---|
| R1 | Missed direct ref → mixed variant on page | grep `selected_or_first_available_variant` in PDP files must = 0 after change (except fallback defaults) |
| R2 | `?variant=` overridden → Shopping price mismatch | Rule step 1 + test T3 |
| R3 | `where: 'id'` type mismatch returns nil | `plus: 0` cast + `default:` fallback; test T1 |
| R4 | Tier rule surprises merchandising (pre-order cheaper) | Decision D2; test T6 |
| R5 | £0 / sample variants become default | Decision D3 (exclude price 0?) |
| R6 | Products > 250 variants: Liquid loop limit | None expected on electricalsone; note only |
| R7 | GA4/Shopify pixel `product_viewed` may report first-available variant | Verify in DebugView; accept or follow-up |
| R8 | Live theme edited in admin after pull → overwritten | Pull immediately before push; dev theme first |
| R9 | Apps (Essential Upsell, Judge.me, MCZR) read variant from DOM/URL | Test T11 |
| R10 | Gallery opens on variant image instead of lifestyle image | Expected; confirm acceptable (D5) |

## P6. Test cases (dev theme)
| # | Case | Expected |
|---|---|---|
| T1 | Multi-variant, cheapest not first in admin, no URL param | Opens on cheapest: dropdowns, label, price, discount %, ATC price, image, SKU, barcode, stock, ATC id, sticky id all = cheapest |
| T2 | Manual change to another variant | All fields update; ATC button price updates (F1); URL `?variant=`; sticky select + id follow |
| T3 | Open with `?variant=<expensive>` | Expensive variant kept everywhere |
| T4 | Reload after manual change (URL has `?variant=`) | Manual choice kept |
| T5 | Cheapest variant sold out (deny) | Next cheapest in-stock selected |
| T6 | Cheapest is pre-order (continue, qty ≤ 0), dearer one in stock | Per D2 (default: in-stock chosen) |
| T7 | All variants sold out | First variant, Sold out button, notify-me shown |
| T8 | Single-variant product | Unchanged |
| T9 | Variant with compare-at > price / = price / blank | Badge + % only when compare-at > price |
| T10 | Add to cart from main button and from sticky bar | Cart line = displayed variant |
| T11 | MCZR customizer product, Essential Upsell, Judge.me | Still work |
| T12 | `product.sonya` + `product.wall-mounting-bracket` templates | Same behaviour as default |
| T13 | Featured-product section on homepage, predictive search prices, product cards | Unchanged |
| T14 | No-JS view | Select defaults to cheapest |
| T15 | Rich Results Test on PDP | Valid Product JSON-LD, sku = displayed variant |
| T16 | Mobile + desktop | Same results |

## P7. Decisions needed
| # | Decision | Recommendation |
|---|---|---|
| D1 | Approve plan (server-side Liquid + small JS) | Yes |
| D2 | Pre-order variants: tier after in-stock, or equal | Tier after in-stock |
| D3 | Exclude £0 variants from "cheapest" | Yes, if any exist |
| D4 | Sticky sync one-way (main → sticky) or two-way | One-way in phase 1 |
| D5 | Matrix M1 / Quick view defer / cards badge task | M1 later; defer QV; cards separate |

## P8. Rollback plan
1. **Fastest:** publish the backup theme duplicated in step 3 (Shopify admin → Themes → Publish) — instant, no code.
2. **Code:** `git revert <commit>` in `piranav_aios` → `shopify theme push` the 6 files (or delete new snippet) to the theme.
3. **Partial:** revert only `assets/product-variant.js` if JS issue; Liquid change alone still renders correctly.
4. No backend data changed → nothing to restore in Shopify admin (prices/inventory untouched).

---

# PHASE 3 — Implementation (2026-12-08) — LOCAL ONLY

Approved by Piranav ("ok do it", recommended decisions D1–D5). Edited directly in `shopify_projects/electricalsone-theme/` (Piranav instruction — no live pull; local copy last synced 2026-10-05, see R-LOCAL below). **Not committed, not pushed to Shopify, not published.**

## Changes made
| File | Change | Items |
|---|---|---|
| `snippets/pdp-initial-variant-id.liquid` (NEW) | Outputs initial variant ID: `?variant=` kept → cheapest in-stock → cheapest available (pre-order) → fallback. £0 variants excluded (D3). Ties keep admin order. | 1, 6, 8 |
| `sections/main-product.liquid` | L53–68: capture ID → `current_variant` (fallback to first available); `on_sale` = compare-at **>** price. Pass `featured_variant` to gallery and `variant` to price. Dropdown label + `selected` from `current_variant.options[option_index]`. 15 direct `selected_or_first_available_variant` refs → `current_variant` (discount %, installment id, no-JS select, ATC id, ATC disabled, pickup, modal media, JSON-LD sku). ATC label span gets class `atc-label-text`. | 1–6, 10, 11 |
| `snippets/price.liquid` | Optional `variant` param (+ unit price from same variant); callers without it unchanged | 2, 11 |
| `snippets/product-page-layout-1.liquid` | Optional `featured_variant` (`fv`) for first slide / active thumbnail; fallback for feature-product section | 4 |
| `snippets/product-sticky-add-cart.liquid` | Sticky `<option>` `selected` = `current_variant` | 9 |
| `assets/product-variant.js` | (a) main picker change → sticky hidden id + sticky select synced; (b) ATC button price `[data-product-price]` refreshed from fetched section; (c) new `setButtonText()` — button state changes only `.atc-label-text`, so cart icon + price are no longer wiped (6 `textContent` writes routed) | 2, 9 |

## Additional pre-existing bug fixed
- F11: `toggleAddButton()` / `setUnavailable()` replaced the whole ATC button content with plain text on every variant change → cart icon and price disappeared after first change. Fixed via `setButtonText()` (fallback to old behaviour where no label span exists, e.g. other sections using `variant-selects`).

## Static validation
- `node --check assets/product-variant.js` → OK
- `shopify theme check` → 0 offenses from new code; 25 pre-existing offenses in touched files (ImgWidthAndHeight, VariableName, DeprecatedFilter img_url, MissingTemplate `customize-button.mczr.liquid.liquid`, LiquidComplexity JSON-LD) — unchanged
- `grep selected_or_first_available_variant sections/main-product.liquid` → 1 (fallback only); `option.selected_value` → 0

## R-LOCAL — stale local copy risk
Local theme last synced 2026-10-05. Before pushing, Piranav must confirm live `main-product.liquid`, `price.liquid`, `product-page-layout-1.liquid`, `product-sticky-add-cart.liquid`, `product-variant.js` were not edited in Shopify admin since then — otherwise pushing overwrites those edits. Recommended: push to an **unpublished/duplicate theme** only, then compare.

## Not done (pending instruction)
Git commit · push to dev/unpublished theme · browser tests T1–T16 · publish. Matrix / Quick View / card badge deferred (D5).

## Phase 3b — Button-type pickers synced (2026-12-09)
Gap: Phase 3 synced only the live **dropdown** picker. If `picker_type` is switched to **button**, `variant-radios.liquid` / `variant-color-swatch.liquid` still checked Shopify's `option.selected_value` (first available) → highlighted swatch ≠ displayed price/ATC.
| File | Change |
|---|---|
| `sections/main-product.liquid` | pass `current_variant` to both `render 'variant-color-swatch'` and `render 'variant-radios'` |
| `snippets/variant-radios.liquid` | `cv = current_variant \| default: selected_or_first_available_variant`; legend label + `checked` from `cv.options[index]` |
| `snippets/variant-color-swatch.liquid` | same (`cv.options[index]`, existing `index` var) |
Check: no `option.selected_value` left in the 3 files; `VariantRadios` JS reads checked radio + updates legend span (unchanged, compatible). Theme check: 0 new offenses (pre-existing `LiquidHTMLSyntaxError` in swatch label markup, now reported at L73 = old L71, untouched).
