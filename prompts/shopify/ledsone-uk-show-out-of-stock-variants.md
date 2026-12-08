# Prompt — LEDSone UK: Show Out-of-Stock Variant Swatches (Greyed Out)

**Category:** shopify
**Theme:** LEDSone UK — Umino v1.6.0 (`shopify_projects/ledsone-uk-theme/`)
**Created:** 2026-12-08
**Req ID:** LEDSONE-UK-OOS-VARIANT-2026-12-08-001

---

## Prompt (reusable)

On the LEDSone UK Shopify theme (Umino), out-of-stock product variant swatches are currently fully hidden on the product page. Make them visible again, but visually greyed out and struck through, so customers can see the variant exists but is sold out.

### Context
- Liquid (`sections/main-product.liquid`, `main-product-layout-2.liquid`, `product-quickview.liquid`, `product-single.liquid`) adds the `disabled` class to `.bls__option-swatch` elements when no in-stock variant matches.
- Live JS `assets/main-product.min.js` → `updateVariantStatuses()` / `setAvailability()` toggles the same `disabled` class on variant change.
- The hiding is done ONLY by CSS in `assets/product.css` (approx. lines 1715–1722):
  - `.bls__option-swatch.disabled { display: none !important; }`
  - `select option:disabled { display: none !important; }`

### Task
1. Edit `assets/product.css` only.
2. Replace the two hide rules with a greyed-out style:
   ```css
   .bls__option-swatch.disabled { opacity: 0.4; text-decoration: line-through; }
   ```
3. Remove the global `select option:disabled { display:none }` rule (it affects every `<select>` on pages loading product.css).
4. Do NOT change Liquid or JS — the `disabled` class logic stays as-is.

### Constraints
- Single-file change: `assets/product.css`.
- Upload to a duplicate/dev theme first — never directly to the live theme without Piranav approval.
- Clicking a greyed-out swatch must still work: Add to Cart shows "Sold out", stock-notify form appears (existing Umino behaviour).

### Expected output
- Updated `assets/product.css`.
- Browser check on a product with at least one out-of-stock variant (1-option and 2-option products, plus quickview).
- AIOS evidence + validation + closure entries.
