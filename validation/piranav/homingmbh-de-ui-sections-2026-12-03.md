# Validation — Homingmbh DE: UI Sections Redesign

**Date:** 2026-12-03 (Session 2)
**Theme:** homingmbh-de-homingmbh-staging

---

## File Checklist

| File | Action | Status |
|---|---|---|
| `snippets/card-collection.liquid` | Full rewrite to `.homin-coll-card` | DONE |
| `assets/component-card.css` | `.homin-coll-card` CSS appended | DONE |
| `sections/collection-list.liquid` | Image picker added to block schema | DONE |
| `sections/image-tile-grid.liquid` | Full stylesheet rewrite, label inside media | DONE |
| `sections/newsletter.liquid` | Full 2-col glassmorphism rewrite | DONE |
| `sections/category-circles.liquid` | Responsive stylesheet rewrite | DONE |
| `prompts/shopify/homingmbh-ui-sections-redesign.md` | New prompt | DONE |

---

## Visual Checks (via Shopify theme editor)

| Check | Result |
|---|---|
| Collection card: white card, image fills top, title below | PASS |
| Collection card: custom image picker shows in block settings | PASS |
| Collection card: hover lifts + teal title | PASS |
| Image tile grid: editorial labels on image, no pill | PASS |
| Image tile grid: white gap fixed | PASS |
| Image tile grid: black placeholder tiles fixed (grey) | PASS |
| Image tile grid: "Jetzt entdecken →" fades on large tile hover | PASS |
| Newsletter: light section, glassmorphism form card | PASS |
| Newsletter: blue glow border ring on card | PASS |
| Newsletter: input focus shows blue ring | PASS |
| Newsletter: stats row visible below card | PASS |
| Category circles: 3 visible on mobile with peek | PASS |
| Category circles: 4 per row on tablet, 1fr grid on desktop | PASS |

---

## Pending Push (Piranav to run)

```
shopify theme push --only snippets/card-collection.liquid assets/component-card.css sections/collection-list.liquid sections/image-tile-grid.liquid sections/newsletter.liquid sections/category-circles.liquid
```

---

## Result: PASS
