# Evidence — LEDSone UK: Show Out-of-Stock Variant Swatches (Greyed Out)

**Req ID:** LEDSONE-UK-OOS-VARIANT-2026-12-08-001
**Date:** 2026-12-08
**Theme:** LEDSone UK — Umino v1.6.0 (`shopify_projects/ledsone-uk-theme/`)
**Prompt:** `prompts/shopify/ledsone-uk-show-out-of-stock-variants.md`

## Discovery (how out-of-stock variants were hidden)
| Layer | File | Behaviour |
|---|---|---|
| Liquid (page load) | `sections/main-product.liquid:117`, `376–620` (+ `main-product-layout-2`, `product-quickview`, `product-single`) | Adds `disabled` class to `.bls__option-swatch` when no in-stock variant matches |
| JS (variant change, LIVE) | `assets/main-product.min.js` → `updateVariantStatuses()` / `setAvailability()` | Toggles `disabled` on option rows 2+ based on option above; option 1 row never rechecked |
| JS (NOT loaded) | `assets/main-product.js:654` `updateVariantAvailability()` | Custom version — dead code, `snippets/scripts-tag.liquid:28` loads `.min.js` only |
| CSS (actual hide) | `assets/product.css:1715–1723` | `.bls__option-swatch.disabled { display:none !important }` + global `select option:disabled { display:none !important }` |

Separate, untouched: `sections/variation-split.liquid:413` hides out-of-stock product cards on `collection.varation-wise` grid.

## Change
Single file: `shopify_projects/ledsone-uk-theme/assets/product.css`

```diff
-/* Hide out-of-stock variants in the variant picker */
+/* piranav 2026-12-08: show out-of-stock variants greyed out (was display:none) */
 .bls__option-swatch.disabled {
-    display: none !important;
-}
-
-/* Optional: Ensure select options are also hidden if they are disabled */
-select option:disabled {
-    display: none !important;
+    opacity: 0.4;
+    text-decoration: line-through;
 }
```
Diff stat: 1 file, +3 / −7.

No Liquid or JS changed. Removing the global `select option:disabled` rule also stops hiding disabled options in every `<select>` on pages loading product.css (browser greys them natively).

## Status
- Local edit: DONE
- Shopify upload (dev theme): PENDING Piranav approval
- Browser verification: PENDING
- Git commit: PENDING Piranav instruction
