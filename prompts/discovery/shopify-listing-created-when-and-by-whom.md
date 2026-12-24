# Prompt — Shopify listing: when was it created, and who listed or transferred it

**Category:** discovery
**Created:** 2026-12-24
**Requirement ID:** SHOP-LISTING-OWNER-2026-12-24-001

## Original instruction (casual)
"15467938414978 from the data base this uk shopify listing when listed and who transfer list"
"Digital Bathroom Scale with LCD Display now find this"

## Reusable prompt
Given a Shopify product ID or a product title for a LEDSone store, find out when the listing
was created and which staff member is responsible for it. Use read-only SQL only.

1. **Find the listing.** Use `listings.shopify_listings` in the `ledsone` database (`ledsone-db-mcp`).
   - Search by product ID with `item_id = '<id>'`, or by title with `title ILIKE '%<title>%'`.
   - Keep the parent row (`is_parent = 1`) or single rows (`all_list = 1`).
   - Report `item_id`, title, site, channel, `sub_source` (104 = ledsone.co.uk), status, `created_at`, `updated_at` and `listing_url`.
2. **Get the variant SKUs.** Join `listings.shopify_listings_parent_child_mapping` on `parent_id = <parent row id>`, then go to the child rows. Parent rows have `sku = NULL`.
3. **Find who owns the SKUs.** Use the `ph_dashboard` database:
   - `analytics_overallasinlisting`: `sku`, `ph_name`, platform, `account_name`.
   - `analytics_listingchange`: `sku`, `"phName"`, `"teamName"`.
4. **Look for an earlier copy of the same SKUs** on other Shopify stores, for example BesBet (`sub_source` 198). This shows whether the listing was transferred from another store.
5. **Check the only user-attributed log.** That is `employee_management.logs` (`made_by` → `employee_management.staff.id`). Search it for the item ID, the internal ID and the SKUs.

## Known constraint (confirmed 2026-12-24)
The LMS does **not** record who creates or transfers a Shopify listing.
- `listing_management.ebay_products` (MySQL) and its copy `listings.shopify_listings` (Postgres) have no user column.
- `listings.bandq_transfers` covers B&Q only.

The answer is therefore always an inference: the SKU owner plus the timing.
The only record of the actual person is the product timeline in the Shopify admin ("X created this product").
Always state this limit in the answer.

## Expected output
- A listing table.
- Variant SKUs.
- The product handler and team.
- Any earlier source listing.
- An explicit statement that the person who did the transfer cannot be proven from the database.
