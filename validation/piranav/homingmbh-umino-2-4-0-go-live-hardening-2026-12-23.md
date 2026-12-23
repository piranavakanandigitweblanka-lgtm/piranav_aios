# Validation — Homingmbh Umino 2.4.0 go-live hardening (2026-12-23)

**Requirement ID:** HOMING-UMINO240-2026-12-23-B
**Theme:** 214393061713 (unpublished). Evidence: `evidence/piranav/homingmbh-umino-2-4-0-go-live-hardening-2026-12-23.md`

| # | Check | Method | Result |
|---|---|---|---|
| 1 | `breadcrumbs.liquid` matches the theme after push | pull-back diff | PASS |
| 2 | Breadcrumb shows a category on a direct product URL | mobile screenshot | PASS ("Startseite / Außenleuchten / …") |
| 3 | Seasonal section + snippet + index.json match the theme after push | pull-back diff (3/3) | PASS |
| 4 | index.json keeps the team's latest edits | structured diff against a fresh pull | PASS (only `homin_seasonal_banners` added) |
| 5 | Seasonal section renders with real images | screenshot | PENDING (merchant uploads images; section disabled) |
| 6 | UK seasonal files pass theme check | `shopify theme check` | PASS. One false OrphanedSnippet warning: the snippet is rendered twice. |
| 7 | UK theme: no other file modified | `git status` | PASS |
| 8 | Product JSON-LD availability is valid schema.org | code review + pull-back diff (2/2) | PASS |
| 9 | Footer "Rechtliches" has the Widerrufsbelehrung link | `menuUpdate` response | PASS (3 items) |
| 10 | Schema snippets + wired files match the theme after push | pull-back diff (10/10, after the fix push) | PASS |
| 11 | First schema push uploaded every file | CLI output | FAIL, then fixed. `homin-schema-site` was rejected (Liquid braces); fixed in 3a1aee6. |
| 12 | Product and collection pages render after the schema change | mobile screenshots | PASS (no Liquid errors) |
| 13 | Rendered JSON-LD passes Google's Rich Results Test | external tool | PENDING (shop password-protected; storefront returns 429 to curl) |
| 14 | No new theme-check offences in changed files | `shopify theme check` | PASS (only the old ParserBlockingScript errors in main-product*) |
| 15 | Live theme 207642034513 untouched | every push used `--theme 214393061713 --only` | PASS |

**Summary:**
- 11 PASS.
- 1 FAIL that was fixed (#11).
- 2 PENDING, waiting on merchant action or publish.
- 1 PENDING image check (#5).

**Go-live verdict:** NOT READY. Remaining blockers:
- Umino licence.
- 14 vs 30 return days.
- Impressum.
- Real-browser check and test order.
