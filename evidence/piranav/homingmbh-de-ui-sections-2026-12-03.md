# Evidence — Homingmbh DE: UI Sections Redesign

**Date:** 2026-12-03 (Session 2)
**Theme:** homingmbh-de-homingmbh-staging
**Working theme ID:** `gid://shopify/OnlineStoreTheme/212301218129`

---

## Tasks Completed

### 1. Collection Card Redesign
**Files:** `snippets/card-collection.liquid`, `assets/component-card.css`

- Full rewrite of Dawn `card-collection` snippet to `.homin-coll-card`
- White card, 16px radius, soft shadow, image fills top, title centered below
- Hover: card lifts, image scales 1.04x, title turns teal
- Added `custom_image` parameter — overrides collection featured image
- CSS appended to `assets/component-card.css`

### 2. Collection List — Custom Image Picker
**File:** `sections/collection-list.liquid`

- Added `image_picker` block setting so each collection block can have its own photo
- `custom_image` passed to `render 'card-collection'`
- In snippet: `display_image = custom_image | default: card_collection.featured_image`

### 3. Image Tile Grid Redesign
**File:** `sections/image-tile-grid.liquid`

- Complete `{% stylesheet %}` rewrite to editorial style
- Label moved inside media span — left-aligned white text on cinematic gradient
- Large tile gets "Jetzt entdecken →" CTA that fades in on hover
- White gap fix: `line-height: 0; font-size: 0` on tile `<a>`
- Black tile fix: `background: #e0dedd` placeholder
- Desktop: `height: 100%` + `aspect-ratio: unset` on all tiles — fills grid rows fully
- Section heading with horizontal rule line

### 4. Newsletter Section Redesign
**File:** `sections/newsletter.liquid`

- Full 2-column pro layout: left editorial + right glassmorphism form card
- Section: `#f4f6f9` light background, radial blue glow
- Left: badge, heading (from block), subtext (from block), 3 blue trust checkmarks
- Right: glassmorphism card (`rgba(255,255,255,0.55)` + `backdrop-filter: blur(24px)`)
- Gradient border ring, dark navy pill badge, glass input, navy button
- Stats row: 10K+, 2×/month, 100% free
- Schema preserved — all blocks intact

### 5. Category Circles Responsive (Session 1 continuation)
**File:** `sections/category-circles.liquid`

- Mobile: fluid width `calc((100vw - 3.2rem - 2.4rem) / 3.3)` — ~3 items + peek
- Tablet (750–989px): wrap into rows, 4 per row
- Desktop: `1fr` grid via section-scoped `{% style %}`

---

## Bugs Fixed

| Bug | Fix |
|---|---|
| White gap below tile images | `line-height: 0; font-size: 0` on `.tile-grid__tile` |
| Black empty tiles | `background: #e0dedd` on `.tile-grid__media` |
| Small tiles not filling grid height | `height: 100%; aspect-ratio: unset` at desktop |
| Newsletter dark theme (unwanted) | Rewrote to light `#f4f6f9` section, glassmorphism card only on form |

---

## Push Instructions (Piranav)

```
shopify theme push --only snippets/card-collection.liquid assets/component-card.css sections/collection-list.liquid sections/image-tile-grid.liquid sections/newsletter.liquid sections/category-circles.liquid
```

Select working theme when prompted.
