# Page Redesign Specifications

Target structure per page, with the native VTEX IO block for each element. Full change records (problem, files, acceptance criteria and risks) are in [PRIORITIZED_BACKLOG.md](PRIORITIZED_BACKLOG.md) under the IDs shown.

Content marked *(Site Editor)* should be editable by a business user and must not be hardcoded beyond sensible defaults.

---

## 1. Global header (`B-11`)

### Desktop: two rows, 120px total instead of the current four rows

| Row | Content | Block |
|---|---|---|
| Service bar (32px, `ground`) | Left: a service line *(Site Editor)*, for example "Delivery in 2–3 working days · Free returns within 30 days". Right: shopper location, "Trade account" link. | `rich-text`, `shopper-location`, `link` |
| Main (72px) | Menu, logo, search (grows), account (icon and label), quick order icon, cart | `drawer`, `logo`, `search-bar`, `login`, `link#quickorder`, `minicart.v2` |

- **Remove:** the "Today's Deals / New Releases / Top Sales / Costumer Services / Gift Cards" stripe. Departments move into the drawer and an optional desktop mega-menu.
- **Telemarketing and the B2B user widget:** render only when active, through `condition-layout` or existing app behaviour. They must not reserve height permanently.
- **Sticky:** only the main row sticks, so the PDP `sticky-layout#box` `verticalSpacing` drops from 186 to about 88.
- **Logo:** a local SVG in `assets/` (`logo.url`), 32px tall, with a `title` that carries the brand name.

### Mobile

| Row | Content |
|---|---|
| Main (56px) | Menu, logo (centred), account icon, cart |
| Search (52px) | Full-width `search-bar#mobile` |

The link-stripe slider (`slider-layout#menuLinks`) is removed. "Organization Signup" moves into the drawer.

### Navigation drawer (`B-09`)

- Departments built from the real category tree, using `menu-item` with `type: "category"` and the real IDs (1 Appliances, 12 Phones, 15 TV & Audio, 17 Gaming, 21 PC & Laptops, 23 Cameras, 39 Coffee, 48 Home & Living, 59 Toys & Baby, 60 Office & Stationery, 61 Lighting) or `type: "custom"` hrefs to the real slugs.
- Second level: subcategories via `submenu`.
- Trade block at the bottom: Quick order, My quotes, Organization signup.

### Search (`B-16`)

- Keep `autocomplete-result-list.v2` (Intelligent Search). It already shows suggested products, top searches and history.
- Suggested product card: image, name and price (when permitted), 64px thumbnails.
- Placeholder text: "Search 1,000+ products, brands, article numbers" *(Site Editor)*, with real numbers only.
- **Outside the repo:** Intelligent Search synonyms (Kaffeemaschine ↔ coffee machine), merchandising rules for "coffee" and "Bosch", and redirects for "quick order".

---

## 2. Homepage (`B-12`, `B-13`)

Each section has one job. Sections that do not serve the story are removed.

| # | Section | Purpose | Block | Notes |
|---|---|---|---|---|
| 1 | Hero | Who we are and the main offer | `list-context.image-list` + `slider-layout`, max 3 slides, or a single `info-card` *(Site Editor)* | Desktop height 480px. Mobile uses a 4:5 crop at no more than 60% of the viewport. No auto-advance on mobile. Real alt text. CTA linked to a real category. |
| 2 | Departments | Find what you came for | `flex-layout.row` of `link` + `image` + `rich-text` (6 to 8 tiles) | Real slugs: `/appliances`, `/coffee`, `/home---living`, `/tv---audio`, `/pc---laptops`, `/phones`. Images are lifestyle crops on `ground`, labels below in 16px. |
| 3 | Promotion shelf | What is worth buying now | `list-context.product-list` with a `collection` (catalog collection "Deals") | Only products with a real promotion or list price difference. Title *(Site Editor)*: "This week's offers". |
| 4 | Two editorial tiles | Inspiration | `flex-layout.row` with two `image` + `rich-text` + `link` columns *(Site Editor)* | For example "Coffee, done properly" → `/coffee`, and "The kitchen machine guide" → `/appliances/cooking`. Replaces the three construction promos. |
| 5 | Category shelf | Depth in a key category | `list-context.product-list` with `category: "39"` (Coffee), `orderBy: OrderByTopSaleDESC` | Shows breadth of brands. |
| 6 | Brands strip | Credibility | `list-context.image-list` + `slider-layout` (logo SVGs, monochrome) | Only brands that exist in the catalog (Bosch, Siemens, Moccamaster, De'Longhi, Melitta, WMF, Krups, Dyson), with permission for logo usage in demos. Each links to `/{brand}`. |
| 7 | Service promises | Why us | `flex-layout.row` of 4 `icon` + `rich-text` | Four different, true promises: delivery time, multi-seller assortment, trade pricing and invoices, returns. Remove "Why shop with VTEX". |
| 8 | Trade banner | B2B capability as benefit | `flex-layout.row` (`ground`) + `rich-text` + `link`s | "Buying for your business? Open a trade account, reorder in seconds with Quick Order, request quotes." Links to `/organization-request`, `/quickorder`, `/b2b-quotes`. |
| 9 | Newsletter | Retention | `newsletter-form` | Neutral ground, not a full orange band. |

**Removed:** "Popular Picks" and "What's trending" (both duplicated the first shelf), `image#singleBanner` (empty `src`), and the deprecated shop-by-brand blocks.

**Mobile:** the same order. Shelves become horizontal sliders with peek, departments become a 2×3 grid of 120px tiles, and the editorial tiles stack.

---

## 3. Product listing page (`B-08`, `B-15`, `B-16`)

### Desktop structure

```
Breadcrumb
H1 (search-title.v2)          [applied filter chips]
Category intro: 1–2 lines, per category (Site Editor / catalog description), or nothing
──────────────────────────────────────────────────────
Filters (280px)  │  "101 products"            Sort ▾
                 │  [card][card][card][card]
                 │  ...
                 │  Show more (secondary button) + "Showing 20 of 101"
──────────────────────────────────────────────────────
Footer
```

- **Remove** `rich-text#SEOText` (the Safety Department text) from the template. If SEO copy is needed, use the category description from the catalog, rendered per category, or nothing.
- **Remove** `flex-layout.row#blog` and `#blogMobile` from all PLPs, since WordPress returns nothing. Reinstate only if a WordPress category with real posts is configured (outside the repo).
- **Remove** the newsletter row from search pages (`store.search.*` `blocks`). It interrupts browsing.
- **Filters:** `filter-navigator.v3` with `truncateFilters: true` (facets with more than 10 options get "See more"), `maxItemsCategory: 8`, `appliedFiltersOverview: "show"` and `priceRangeLayout: "inputAndSlider"`. Props: https://developers.vtex.com/docs/guides/vtex-search-result Facet names are fixed in the catalog (outside the repo): "Category 4" becomes "Type", "colour" becomes "Colour", and German/English is unified.
- **Grid:** 4 columns at ≥ 1280px, 3 at 1024px. `gallery` uses `product-summary.shelf#card`.
- **Product count:** `total-products.v2` left. `order-by.v2` right, with the options limited to Relevance, Best sellers, Newest, Price ↑ and Price ↓ (`hiddenOptions`).

### Mobile

- Sticky toolbar under the header: "Filter (n)" and "Sort", both opening a drawer. The layout switcher is removed. Keep one 2-column grid.
- Filter drawer: `filter-navigator.v3` with `fullWidthOnMobile: true`, `navigationTypeOnMobile: "collapsible"`, `updateOnFilterSelectionOnMobile: true`, `totalProductsOnMobile: "show"` and `appliedFiltersOverview: "show"` (see [Improving filter navigator experience](https://developers.vtex.com/docs/guides/vtex-io-documentation-improving-filter-navigator-experience)).
- The same card as desktop.

### Product card

Per [DESIGN_SYSTEM.md §8](DESIGN_SYSTEM.md#8-product-card-anatomy). One block definition replaces `#complete`, `#normal`, `#minimum`, `#trending` and `.product-comparison#complete`. Compare stays on the PLP card through a separate definition only if compare is part of the demo script.

---

## 4. Product detail page (`B-05`, `B-17` to `B-20`)

### Desktop structure (two columns, 7/5 split)

```
Breadcrumb
┌────────────────────────────────┬────────────────────────────────┐
│ Gallery                        │ BOSCH                     ★ 4.6 (12) │
│ main image 1:1 on ground       │ Kitchen machine Series 8 OptiMUM      │
│ thumbnails left (vertical)     │ 1600 W – Red, Silver                  │
│ when > 1 image                 │ Art. no. 30 · EAN …                   │
│                                │ ───────────────────────────── │
│                                │ €1,850.80  €2,035.88  –9%            │
│                                │ incl. VAT · Trade price for [Org]     │
│                                │ Colour: ● Red ○ Silver (sku-selector) │
│                                │ [–] 1 [+]  [ Add to cart ]           │
│                                │ [ Request a quote ] (B2B)            │
│                                │ ───────────────────────────── │
│                                │ Delivery to 10115: 2–3 days  Change  │
│                                │ Click & collect: 3 stores nearby      │
│                                │ Sold by EK RETAIL · 2 more offers ▸  │
└────────────────────────────────┴────────────────────────────────┘
Buy together (product-kit) — only when a kit exists
Description (2 columns: text + key facts)
Specifications (grouped table, not accordion, when ≤ 20 rows)
Other offers (seller table, gated)       ← marketplace moment
Reviews (summary + list; "Be the first to review" when none)
Related products (category shelf, not release-date shelf)
```

- **Merge** `flex-layout.col#right-col` and `sticky-layout#box` into one right column. Remove `flex-layout.row#fake-summary` from the box (a duplicate thumbnail, name and SKU, shown only when sticky).
- **Gallery:** `product-images` with `thumbnailsOrientation: "vertical"` (the default) and `aspectRatio: "1:1"` (https://developers.vtex.com/docs/guides/vtex-store-components-productimages). Hide thumbnails when there is one image (catalog constraint `M4`).
- **Price:** `product-selling-price` and `product-list-price`, with savings as one badge. Fix `message` so it says "incl. VAT" or "excl. VAT" correctly for the trade price table. Today it says "(with taxes)".
- **Gating:** price, quantity, add to cart and seller table all sit inside the same `check-permission#product-price` `allowed-content`. The disallowed state shows one line plus "Sign in" and "Open a trade account" buttons.
- **Delivery:** keep `location-availability` (already configured) in compact mode. Remove the standalone "Postal code / Calculate shipping" block that duplicates the seller table's simulation.
- **Seller table:** move it below the description as "Other offers", gated, styled as a list (seller, price, delivery, button) rather than a grey-header grid. Show "2 more offers" in the buy box linking to it.
- **Description gallery:** remove the second `product-images` from `description-and-gallery.jsonc`. It renders a placeholder when there are no extra images.
- **Specifications:** `product-specification-group` table. Hide the section when empty (`condition-layout.product` on the specification group).
- **Reviews:** show the summary and a "Write a review" button. When there are no reviews, collapse to one line.
- **Related:** `list-context.product-list` with `category` from the product context is not supported natively. Use the native `shelf.relatedProducts` (`vtex.shelf`, already a dependency) with `recommendation: "similars"`, `"view"` or `"accessories"` ([docs](https://developers.vtex.com/docs/guides/vtex-io-documentation-building-a-product-details-page)). `similars` and `accessories` need product associations in the catalog (outside the repo). `view` depends on navigation history, so it will be thin on a demo account. Personalised VTEX Recommendations is in beta and needs enablement, so it is not assumed here.

### Mobile

Order: breadcrumb (one line, truncated), gallery (swipe and dots), brand and rating, name, price, SKU selector, quantity and add to cart, delivery, seller summary, description, specifications, other offers, reviews, related.

- **Sticky bottom bar** (`sticky-layout#stickyBuy`) with price and "Add to cart". It appears once the main CTA scrolls out of view. For the gated state it shows a "Sign in for price" CTA instead of disappearing.

---

## 5. Minicart (`B-20`)

- `minicart.v2` as a drawer (desktop 420px, mobile full width).
- Line item: image, name, SKU attributes, quantity stepper, price, remove.
- Footer: subtotal (incl./excl. VAT label), primary "Checkout", secondary "Request a quote" (B2B Quotes, already configured as "Create a Quote").
- Empty state: "Your cart is empty" plus links to the three top departments. Today it shows only text.

---

## 6. Footer (`B-02`)

| Column | Content |
|---|---|
| Brand | Logo, a one-sentence positioning *(Site Editor)*, social links (only real ones, otherwise none) |
| Shop | The top 5 departments (real slugs) |
| Service | Delivery, Returns, Contact, Help centre (each to a real route with content, or removed) |
| Trade | Trade account, Quick order, Quotes |
| Bottom bar | © 2026 [Brand] · Imprint · Privacy · Terms · payment marks (SVG, monochrome) |

- Background `ground` (`#F6F4F1`) with ink text. No brown, no navy band.
- **Remove:** Lorem Ipsum (both), the VTEX logo and copyright, "Sell with VTEX", the fake phone and email, "Investor Relations", "Careers", "Advertise with us" (empty pages).
- **German market:** "Impressum" and "Datenschutz" links are expected on any German storefront. Their absence is noticeable to a German audience.

---

## 7. Institutional pages

Either give each route minimal real content *(Site Editor `rich-text`)* or delete the route and its footer link. Keep Contact, Returns, Delivery, Help centre, Imprint and Privacy. Delete Careers, Investors, Advertise, Locations, Recalls and Gift Cards unless the demo script needs them. Fix the `/services` route so it no longer overrides catalog department 7: rename the custom page to `/customer-service`.

---

## 8. Not found and empty states

- **Search not found:** keep `not-found`, add "Popular departments" links and a top-sellers shelf so the dead end becomes a path.
- **404 category:** solved at the source by fixing the links (`B-09`).
