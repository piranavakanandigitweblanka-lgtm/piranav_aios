# Prompt — Shopify Theme Upload: Empty `settings_schema.json` Diagnosis & Fix

**Category:** shopify
**Created:** 2026-12-22
**Requirement ID:** HOMING-THEME-SCHEMA-2026-12-22-001
**Status:** ACTIVE — reusable for any Shopify theme uploaded via zip or CLI

---

## When to use

A theme uploaded to Shopify (Admin → Themes → Add theme → Upload zip) shows **no Theme settings** in the editor, and `config/settings_schema.json` on Shopify contains only `[]` — even though the same file is complete in the local zip / folder, and an older live theme with the identical file works fine.

## Root cause pattern

Shopify validates `settings_schema.json` **at save/upload time**. If any setting fails validation (e.g. a `select` / `text` setting with no `label`), Shopify silently stores `[]` instead of showing an error. Themes saved before a stricter rule was introduced keep working because stored files are not re-validated — but any new upload of the same file is rejected.

## Prompt

> Diagnose why theme `[THEME NAME / ID]` on store `[STORE DOMAIN]` has an empty `config/settings_schema.json` after upload.
>
> 1. **Confirm the upload result (read-only):** list the store's themes via Admin GraphQL `themes { id name role }`, then read `config/settings_schema.json` size/content on the uploaded theme. Compare against the live theme's schema to rule out a tool-read artefact.
> 2. **Confirm the source file is intact (read-only):** open the local zip with Python `zipfile` (no extraction), report entry count, `config/settings_schema.json` byte size, JSON validity, and `theme_info` block.
> 3. **Find the rejection reason:** run `shopify theme check --output json` in the local theme folder. Filter `config/settings_schema.json` offenses — `ValidJSON` / `ValidSchema` errors (e.g. `Missing property "label"`) are one cause. **Theme check does NOT catch every server-side rule.** The authoritative error comes from `shopify theme push --path <folder> --theme <unpublished id> --only config/settings_schema.json` — the zip upload hides it, the CLI prints it. Known server-only rejections: richtext `default` containing `href="javascript:void(0)"` (fix: `href='#'`), `t:` translation keys missing from `locales/en.default.schema.json`, `//` comments in JSON.
>    - Verify the stored result with Admin GraphQL `theme(id){ files(filenames:["config/settings_schema.json"]){ nodes{ size checksumMd5 updatedAt } } }` — `theme_bash` may show a stale cached copy.
> 4. **Fix locally:** apply the minimum edit to `config/settings_schema.json` (e.g. add `"label": "<sensible label>"` to the offending setting). Do not change setting `id`s — that would orphan saved values in `settings_data.json`.
> 5. **Re-run theme check** and confirm zero `config/settings_schema.json` errors.
> 6. **Report** other theme-check error categories (LiquidHTMLSyntaxError, MissingAsset, ValidSchema in sections, missing locales) with impact rating, but do not fix them without approval.
> 7. **Upload only after Piranav approves:** push to an UNPUBLISHED theme only (`shopify theme push --theme <id> --only config/settings_schema.json` or re-upload the zip). Never publish.

## Constraints

- Read-only on Shopify until Piranav approves a push.
- Never touch the live (MAIN) theme.
- If the same schema exists in a live theme of another store (e.g. LEDSone FR), flag it — editing that file in the live code editor will trigger the same rejection.

## Expected output

- Root cause (file + line + check name)
- Local fix applied + theme check before/after counts
- Other error summary table with impact
- Next step for upload
