# Validation — LEDSone UK: Show Out-of-Stock Variant Swatches

**Req ID:** LEDSONE-UK-OOS-VARIANT-2026-12-08-001
**Date:** 2026-12-08

| # | Check | Method | Result |
|---|---|---|---|
| 1 | Only `assets/product.css` changed for this task | `git diff --stat` | PASS — 1 file, +3/−7 |
| 2 | No other `swatch.disabled` / `option:disabled` hide rule left in theme CSS | `grep -rn` across `assets/*.css` | PASS — only the new greyed rule remains |
| 3 | Liquid `disabled` class logic untouched | Not edited | PASS |
| 4 | `main-product.min.js` untouched | Not edited | PASS |
| 5 | OOS swatch visible + greyed + struck-through on PDP | Browser | PENDING — needs dev theme upload |
| 6 | Click OOS swatch → ATC shows "Sold out" + stock-notify form | Browser | PENDING |
| 7 | 2-option product: option 2 values update correctly after option 1 change | Browser | PENDING |
| 8 | Quickview shows greyed OOS swatches | Browser | PENDING |
| 9 | Dropdown selector type: disabled options visible (native grey) | Browser | PENDING |

**Overall:** 4/9 PASS (static), 5 PENDING browser verification.
