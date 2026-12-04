# Demo Experience

Written from the Solution Engineer's chair: what can be shown with confidence today, what needs configuration first, and what would need new implementation. Nothing here asks the storefront to simulate a capability that isn't configured.

---

## 1. Capability status

| Capability | Status | Evidence / dependency | Demo moment |
|---|---|---|---|
| Search and discovery (Intelligent Search, autocomplete, facets) | **Exists** | `search-result 3.x`, `filter-navigator.v3`, rich facets (brand, energy rating, power, colour) | Type "kaffee" or "Bosch", filter by energy rating, sort by price |
| Search merchandising (synonyms, pinned results, redirects) | **Configuration** | Admin → Intelligent Search | Show a synonym (coffee ↔ Kaffee) and a pinned product |
| B2B price gating and organizations | **Exists, not configured** | `check-permission`, `b2b-organizations`; no demo buyer (E3) | Log in as a buyer and see organization-specific prices |
| Quotes | **Exists** | `b2b-quotes`, "Create a Quote" in the minicart | Cart → request quote → sales rep view |
| Quick order (SKU list, bulk, by category) | **Exists** | `vtex.quickorder`, 3 routes | Paste 5 SKUs, add all to cart |
| Telemarketing (sales rep impersonation) | **Exists** | `vtex.telemarketing` | A rep places an order on behalf of a buyer |
| Marketplace / multiple sellers | **Exists, poorly presented** | 47/50 products multi-seller, `seller-table#pdp` (ungated, E4) | Compare offers on the PDP, "Sold by" in the buy box |
| Buy together | **Exists** | `product-kit#buy-together` | Only on products that have a kit. Configure 3 kits (catalog) |
| Delivery estimation and location availability | **Exists** | `location-availability`, `shopper-location` | Enter postal code, see delivery and pickup |
| Promotions | **Configuration** | Few products with list > selling price | Show a promotion created live in Admin appearing on the PDP |
| Product variations | **Limited** | Espresso machine has 3 SKUs. Most products have 1 | Use a multi-SKU product in the script, add colour SKUs to 3 to 5 hero products |
| Personalized merchandising / recommendations | **Requires additional work** | `shelf.relatedProducts` needs catalog associations. VTEX Recommendations is beta and needs enablement | Don't promise personalization until configured |
| Cross-sell / upsell | **Configuration** | Catalog associations (similars, accessories) | Accessories on a coffee machine PDP (milk frother, descaler) |
| Omnichannel (pickup points, stores) | **Configuration** | Pickup UI commented out in `location-availability.jsonc`. Needs pickup points in logistics | Only if pickup points are configured |
| Business-user content management | **Exists** | Site Editor on `rich-text`, `image`, `image-list` blocks | Change the hero and a section title live in Site Editor |
| Mobile commerce | **Exists, needs redesign** | Separate mobile trees | Run the whole script on a phone |
| Product comparison | **Exists** | `product-comparison` | Compare 2 kitchen machines on the PLP |
| Content / blog | **Not working** | WordPress returns "No posts found." | Remove until a WordPress source is configured |

---

## 2. Blockers to presenting today

A Solution Engineer cannot confidently present this storefront while any of these are true:

1. The prospect-facing URL shows a different theme (master runs `vtex.b2bstore`) or an admin login.
2. No price is visible to the demo user.
3. The logo belongs to a real third party (SOBHA Realty), and Decathlon Pro assets sit in the theme.
4. Lorem Ipsum and "All Right Reserved to VTEX" appear on every page.
5. Homepage category tiles and drawer departments lead to empty results.
6. The PDP shows a price in the seller table while the buy box says to log in.

All six are fixed by Milestone 0 and the configuration items in the implementation plan. None of them needs design work.

---

## 3. Recommended demo script (about 15 minutes)

The order follows the buyer's journey. Each step shows one capability without having to point at it.

1. **Homepage, anonymous (1 min).** The brand, the service promise, real departments. The trade banner explains that prices are for business customers.
2. **Search (2 min).** Type "kaffee" and get autocomplete with products. Open the results, filter by brand and power, sort by price. *Capability: Intelligent Search.*
3. **Log in as a trade buyer (1 min).** Prices appear with the organization's price table. *Capability: B2B organizations and permissions.*
4. **PDP: kitchen machine (3 min).** Gallery, specifications, delivery estimate for a Berlin postal code, "Sold by EK RETAIL · 2 more offers", open the offers. *Capabilities: marketplace, logistics simulation.*
5. **Buy together / accessories (1 min).** Add a bundle. *Capability: product kits, cross-sell.*
6. **Quick order (2 min).** Paste a reorder list of SKUs. *Capability: B2B bulk ordering.*
7. **Cart → request quote (2 min).** Show the quote in the sales rep view. *Capability: B2B Quotes.*
8. **Site Editor (2 min).** Change the hero and a shelf title live, then refresh the storefront. *Capability: business-user autonomy.*
9. **Mobile (1 min).** Repeat steps 2 and 4 on a phone.

**Script data to prepare:** 1 organization with a price table, 2 buyer users (buyer and approver), 10 promoted products, 3 product kits, 5 products with 3 to 5 images and accessories, 1 multi-SKU hero product per category, and a 5-SKU reorder list.

---

## 4. Credibility rules for the demo

- Show what is configured. If a capability is in a later phase, say so verbally instead of faking it in the UI.
- Every link on the homepage and in the header must lead somewhere with content. Click-test before every demo.
- No VTEX branding on the storefront. The platform shows through what the store does, not through its logo.
- Use one language per screen.
- Keep a "demo reset" checklist: empty cart, logged-out state, Site Editor content restored, quotes cleared.
