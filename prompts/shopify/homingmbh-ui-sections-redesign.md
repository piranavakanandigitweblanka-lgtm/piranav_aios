---
name: homingmbh-ui-sections-redesign
description: Reusable prompt for redesigning Homingmbh DE theme sections to premium UI — collection card, image tile grid, collection list image picker, newsletter glassmorphism
metadata:
  type: feedback
---

# Prompt — Homingmbh DE: UI Sections Redesign

## Context
Theme: homingmbh-de-homingmbh-staging (Dawn-based custom theme)
Working theme ID: `gid://shopify/OnlineStoreTheme/212301218129`
Files: local at `shopify_projects/homingmbh-de-homingmbh-staging/`

---

## Task A — Collection Card Redesign (`snippets/card-collection.liquid`)

Rewrite the Dawn `card-collection` snippet to a new `.homin-coll-card` premium design:
- White card, `border-radius: 16px`, `border: 1px solid #e8e8e8`, soft shadow
- Image fills card top (`object-fit: cover`), scales `1.04x` on hover
- Title centered below image — no arrow icon, no description
- Hover: card lifts `translateY(-4px)`, title turns teal `#4a9d8f`
- Add CSS to `assets/component-card.css`
- Accept `custom_image` parameter — overrides collection featured image

## Task B — Collection List Block: Custom Image Picker

Add `image_picker` setting to `sections/collection-list.liquid` block schema:
```json
{ "type": "image_picker", "id": "image", "label": "Custom image (overrides collection image)" }
```
Pass `custom_image: block.settings.image` to `render 'card-collection'`.
In snippet: `assign display_image = custom_image | default: card_collection.featured_image`

## Task C — Image Tile Grid Redesign (`sections/image-tile-grid.liquid`)

Redesign `{% stylesheet %}` block to editorial style:
- Section heading with horizontal rule line extending right
- Tiles: `border-radius: 2rem`, shadow, lifts on hover
- Label moved **inside** `<span class="tile-grid__media">` — absolutely positioned at bottom-left
- Cinematic gradient overlay (`transparent 40% → rgba(0,0,0,0.72) 100%`)
- Label: left-aligned white text, no pill — `font-size: 1.8rem; font-weight: 700`
- Large tile (first block): adds `<span class="tile-grid__label-cta">Jetzt entdecken →</span>` that fades in on hover
- Fix white gap: `line-height: 0; font-size: 0` on `.tile-grid__tile` (removes inline span gap)
- Fix black empty tiles: `background: #e0dedd` on `.tile-grid__media`
- Desktop: all tiles `height: 100%` + `aspect-ratio: unset` so small tiles fill grid rows fully

## Task D — Newsletter Redesign (`sections/newsletter.liquid`)

Replace Dawn newsletter with 2-column pro layout:
- Section background: `#f4f6f9` (light blue-grey), soft radial blue glow on right
- **Left column**: badge pill, editable heading, editable subtext, 3 trust checkmarks (blue icons)
- **Right column**: glassmorphism form card
  - `background: rgba(255,255,255,0.55)`, `backdrop-filter: blur(24px)`
  - Gradient border ring (blue glow)
  - Dark navy pill badge centered at top of card
  - Email input: glass style, blue focus ring
  - Submit button: dark navy, lifts + deepens shadow on hover
  - Privacy note below
  - Stats row below card: `10K+ Abonnenten · 2× pro Monat · 100% kostenlos`

**Key constraint:** Keep all schema blocks (heading, paragraph, email_form, @app) and schema settings intact so existing content is not lost.

## Expected output files
- `snippets/card-collection.liquid`
- `assets/component-card.css` (appended)
- `sections/collection-list.liquid` (schema + render call updated)
- `sections/image-tile-grid.liquid`
- `sections/newsletter.liquid`
