# Evidence — LEDSone UK Shopify listings: created when, and by whom (2026-12-24)

**Requirement ID:** SHOP-LISTING-OWNER-2026-12-24-001
**Prompt:** `prompts/discovery/shopify-listing-created-when-and-by-whom.md`
**Sources:** `ledsone` database (`listings.shopify_listings`, `listings.shopify_listings_parent_child_mapping`, `employee_management.logs`); `ph_dashboard` database (`analytics_overallasinlisting`, `analytics_listingchange`); ledsone-aios-knowledge-base (`database/mysql/listing_management/tables/ebay_products.md`, `database/postgresql/schemas/listings/tables/shopify_listings.md`).

## 1. LEDSone Heavy Duty Waterproof Shower Curtain

| Field | Value |
|---|---|
| Shopify product ID | 15467938414978 (internal ID 1074833) |
| Store | UK / LEDSone, `sub_source` 104, status active |
| Created | 2026-12-23 12:00:32 (updated 12:01:08) |
| URL | https://ledsone.co.uk/products/ledsone-heavy-duty-waterproof-shower-curtain/15467938414978 |
| Variants | SUAB027JMPI Pink (57176760222082), SUAB027JMWH White (57176760254850) |
| SKU owner (product handler) | mathumathy, Thuwaraga Team. Seen on Amazon DCVoltage and LEDSone accounts (UK, DE, FR, IT). |

## 2. Digital Bathroom Scale with LCD Display

| Field | Value |
|---|---|
| Shopify product ID | 15467936973186 (internal ID 1074829) |
| Store | UK / LEDSone, `sub_source` 104, status active |
| Created | 2026-12-23 11:53:51 |
| URL | https://ledsone.co.uk/products/digital-bathroom-scale-with-lcd-display/15467936973186 |
| Variants | WMS2003A31, WMS2003A32, WMS2003A33 (Style 1–3) |
| SKU owner (product handler) | mathumathy, Thuwaraga Team. Seen on Amazon DCVoltage and LEDSone accounts, and on eBay (ledsone). |
| Likely source | BesBet listing 11045512839435, "Round Glass Bathroom Scale – Hearts, Strawberries or Gemstones Print". It has the same three SKUs and was created 2026-09-22. |

## 3. Who did the transfer: cannot be proven from the database

- No creator or user column exists in `listing_management.ebay_products` (MySQL) or in its copy `listings.shopify_listings` (Postgres). The knowledge base table docs confirm this.
- `employee_management.logs` has no rows for either item ID, internal ID or any of the SKUs.
- `listings.bandq_transfers` covers B&Q only.
- The two listings were created about 7 minutes apart, on the same store, and all their SKUs have the same owner. This fits one person transferring both in one sitting.
- **Conclusion:** most likely mathumathy (Thuwaraga Team). This is an inference, not a record.
- The only record of the actual person is the product timeline in the Shopify admin. The Shopify connector check was dropped: the connector was connected to Homingmbh, re-authentication was needed, and Piranav said to leave it.
