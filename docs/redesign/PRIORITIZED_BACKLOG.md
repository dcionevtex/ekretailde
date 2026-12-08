# Prioritized Backlog and Roadmap

Each item carries the full change record. Complexity: **S** (under half a day), **M** (1 to 2 days), **L** (3 days or more), for one engineer familiar with Store Framework. Items tagged **[outside repo]** are Admin or catalog work.

---

## Roadmap

Milestone 0 is not in the original brief. It was added because six problems make the store unpresentable today, and none of them needs design decisions. Fixing them first means every later milestone is reviewed on a store that is at least honest.

| Milestone | Goal | Items | Effort |
|---|---|---|---|
| **M0 Stop the bleeding** | Nothing false, broken or someone else's on screen | B-01, B-02, B-05, B-07, B-08, B-09 + config B-04, B-06 | 2 to 3 days |
| **M1 Visual foundation** | Tokens, type, color, consistency | B-21, B-22 | 3 to 4 days |
| **M2 Homepage and navigation** | First impression and discovery | B-10, B-11, B-12, B-13 | 4 to 5 days |
| **M3 Product listing and cards** | Merchandising and browsing | B-14, B-15, B-16 | 3 to 4 days |
| **M4 Product detail and purchase** | Purchase confidence | B-17, B-18, B-19, B-20 | 4 to 5 days |
| **M5 Mobile and polish** | Mobile intent, accessibility, language | B-23, B-24 | 3 days |
| **M6 Enterprise demo readiness** | Data, publish, rehearsal | B-25, B-03, B-26 | 2 to 3 days + catalog work |

Total: roughly 4 to 5 weeks for one engineer, plus catalog and Admin work in parallel. The fastest path to a presentable demo is M0 plus B-04 plus B-03, about one week.

---

## Milestone 0: Stop the bleeding

### B-01 Replace third-party brand assets with a legitimate brand · Blocker
- **Problem:** The header logo is a hotlinked Google image-cache thumbnail of SOBHA Realty (a real company). The hero (`assets/Untitled.png`) shows its towers. Decathlon Pro banners sit in `assets/`. The hotlink fails intermittently, which removes the logo on mobile.
- **Solution:** Decide the brand (see Creative direction §1). Add `assets/logo.svg` (and an inverse variant). Point `logo.url` to it with `title` set to the brand name. Replace the hero slides with licensed lifestyle images (kitchen, coffee) with real `description` alt text and links. Delete unused third-party assets.
- **Visual improvement:** A stable, credible brand mark on every page and a hero that matches the catalog.
- **Component:** `logo` (store-components), `list-context.image-list`, `slider-layout`.
- **Files:** `store/blocks/header/header.jsonc`, `store/blocks/home.jsonc`, `assets/`.
- **Complexity:** S (code), plus asset sourcing.
- **Dependencies:** Brand decision and image licensing.
- **Acceptance:** No external image hosts in theme JSON (`grep -r "gstatic\|pexels" store/` returns nothing). The logo renders on mobile and desktop in 5 of 5 cold loads. No third-party brand assets in `assets/`.
- **Regression risk:** Low. The logo `width: "400"` prop must be revisited for an SVG.

### B-02 Remove placeholder, VTEX-branded and fake content from the footer and trust block · Blocker
- **Problem:** Lorem Ipsum (twice), "2020 @ All Right Reserved to VTEX", the VTEX logo, "Sell with VTEX", `tel:+1999999999`, `mailto@mail.com`, "Why shop with VTEX" with one benefit repeated four times ("$50" in a EUR store), "Costumer" typos, footer links to non-existent routes, and empty institutional pages.
- **Solution:** Rebuild the footer per Page specifications §6. Replace the benefits with four distinct, true service promises. Fix the typos. Add Imprint and Privacy routes. Delete or fill institutional routes per spec §7.
- **Visual improvement:** The footer reads as a real company. The trust block becomes believable.
- **Component:** `footer-layout`, `rich-text`, `link`, `image`, `flex-layout`.
- **Files:** `store/blocks/footer/footer.jsonc`, `store/blocks/footer/menu.jsonc`, `store/blocks/components/benefits.jsonc`, `store/blocks/header/header.jsonc` (typo), `store/routes.json`, `store/blocks/institutional/**`.
- **Complexity:** M.
- **Dependencies:** Brand name and legal copy (Imprint/Privacy can be marked "Demo store").
- **Acceptance:** `grep -ri "lorem\|amet minim\|vtex\|costumer\|999999" store/blocks` returns no customer-visible strings. Every footer link returns a page with content.
- **Regression risk:** Low.

### B-05 Gate the seller table behind B2B permissions · Blocker
- **Problem:** `flex-layout.row#sellers` shows price and Add to Cart to users who can't see the buy-box price (contradiction, and a price leak in B2B).
- **Solution:** Move `seller-table#pdp` into `allowed-content#product-price`, or wrap it in its own `check-permission` with the same roles. Then restyle it per B-18.
- **Visual improvement:** One consistent price state per page.
- **Component:** `check-permission` (storefront-permissions-ui), `seller-table` (seller-selector).
- **Files:** `store/blocks/product.jsonc`, `store/blocks/product/box.jsonc`, `store/blocks/sellers.jsonc`.
- **Complexity:** S.
- **Dependencies:** None.
- **Acceptance:** An anonymous session and an admin without an organization see no price anywhere on the PDP. A buyer sees the price in the buy box and the table.
- **Regression risk:** Medium. Test both layouts (the mobile tree lists the row separately).

### B-07 Build hygiene · High
- **Problem:** A 21 MB upload, unused heavy assets (3.4 MB GIF, 5.9 MB PNG, 2021 screenshots), CSS for apps that aren't dependencies, duplicate block definitions, `docs/` uploaded on every link.
- **Solution:** Delete unused assets after confirming nothing references them. Convert `banner1.png` to WebP at no more than 300 KB. Remove `vtex.auth-challenge.css`, `vtex.orderquote.css`, `vtex.organizations-challenge.css` and `vtex.pickup-availability.css`, or add the apps if they're needed. Deduplicate `form-input.text#email` and `rich-text#successSubmit`. Add `docs/` and `assets/Screen Shot*` to `.vtexignore`.
- **Visual improvement:** Faster LCP (largest contentful paint). No surprise styles.
- **Component:** n/a.
- **Files:** `assets/`, `styles/css/`, `.vtexignore`, `store/blocks/register.jsonc`, `store/blocks/newsletter.jsonc` (locate duplicates).
- **Complexity:** S.
- **Dependencies:** None.
- **Acceptance:** `vtex link` shows no warnings and an upload under 5 MB.
- **Regression risk:** Low. Grep each asset name before deleting.

### B-08 Remove off-topic SEO text and the broken blog from PLPs · High
- **Problem:** "Safety Department / PPE" text on every PLP. JBL headphone copy twice. WordPress "No posts found." Newsletter interrupting search.
- **Solution:** Remove `flex-layout.row#SEOText`, `flex-layout.row#blog` and `#blogMobile` from both search layouts, and `flex-layout.row#newsletter` from `store.search.*` blocks. Optionally render the category description from the catalog instead.
- **Visual improvement:** Products start right under the title. No embarrassing copy.
- **Component:** `search-result-layout`, `rich-text`, `wordpress-integration`.
- **Files:** `store/blocks/search.jsonc`, `store/blocks/components/blog.jsonc`.
- **Complexity:** S.
- **Dependencies:** None.
- **Acceptance:** `/appliances`, `/coffee` and a full-text search show no SEO paragraph, blog or newsletter. The first product row is visible at 1440×900 without scrolling.
- **Regression risk:** Low. `vtex.wordpress-integration` stays a peer dependency until removed deliberately.

### B-09 Make every navigation link land on real content · Blocker
- **Problem:** Six home category tiles point to non-existent slugs with mismatched labels. The eight drawer departments use category IDs 9281–9288 that don't exist. `/services` overrides catalog department 7.
- **Solution:** Rebuild the tiles with real slugs (Page specifications §2) and the drawer with real IDs (1, 12, 15, 17, 21, 23, 39, 48, 59, 60, 61). Rename the custom route to `/customer-service` and add a redirect. **[outside repo]** Merge the duplicate "Services" departments (7, 66).
- **Visual improvement:** Discovery works. No "OOPS!" pages during a demo.
- **Component:** `link`, `image`, `menu-item` (vtex.menu), routes.
- **Files:** `store/blocks/home.jsonc`, `store/blocks/mobile/home.jsonc`, `store/blocks/header/drawer.jsonc`, `store/routes.json`.
- **Complexity:** M.
- **Dependencies:** The category tree (stable), lifestyle tile images.
- **Acceptance:** An automated crawl of every `href` in the header, drawer, home and footer returns 200 with at least one product or real content.
- **Regression risk:** Low.

### B-04 Configure a demo B2B buyer **[outside repo]** · Blocker
- **Problem:** No user can see prices (E3).
- **Solution:** Create a demo organization and cost center, assign a price table and payment terms, and create buyer and approver users. Document the credentials in the demo runbook (not in the repo).
- **Visual improvement:** Prices, savings and the add-to-cart button appear. Cards stop being dominated by a gate box.
- **Component:** B2B Organizations, Storefront permissions.
- **Files:** none.
- **Complexity:** S.
- **Dependencies:** A price table with prices for the demo products.
- **Acceptance:** The buyer login shows prices on home, PLP, PDP and in the minicart.
- **Regression risk:** None to the theme.

### B-06 Store name and SEO settings **[outside repo]** · High
- **Problem:** Titles render as "… - undefined", and the homepage title is empty.
- **Solution:** Admin → Store settings → Storefront → Settings: store name, title, description.
- **Acceptance:** The browser tab shows "[Brand] – Kitchen, home & electronics" on home and "Appliances | [Brand]" on PLPs.
- **Complexity:** S. **Regression risk:** None.

---

## Milestone 1: Visual foundation

### B-21 Replace design tokens and typography · High
- **Problem:** Roboto, uppercase actions, failing contrast (white on `#f07e25` = 2.7:1), VTEX pink and navy in the tokens, grey body text.
- **Solution:** Apply DESIGN_SYSTEM §1 to §2 in `style.json` (semanticColors, typography styles, `sizes.regular` 2.75). Add IBM Plex Sans woff2 (400/500/600) to `assets/fonts/` and `font-faces.css`. Remove the Roboto files.
- **Visual improvement:** The largest single change. The whole store shifts from template to brand.
- **Component:** Theme styles (tokens).
- **Files:** `styles/configs/style.json`, `styles/configs/font-faces.css`, `assets/fonts/`.
- **Complexity:** M.
- **Dependencies:** Brand decision (accent color confirmed).
- **Acceptance:** All text and interactive pairs pass WCAG AA (axe or Lighthouse shows no contrast failures on home, PLP and PDP). One font family is loaded. Buttons are sentence case.
- **Regression risk:** High (R1). Every native component restyles, including My Account, Quotes and Quick Order. Review those pages.

### B-22 Consolidate CSS onto tokens · Medium
- **Problem:** 28 hardcoded hex colors, 16 font sizes, 10 radii, 56 `!important`, breakpoints that disagree with the tokens.
- **Solution:** Replace hex values with token classes in block props (`blockClass` + Tachyons) or with token-matching values. Normalize sizes to the type scale and radii to 0 or 4px. Remove `!important` where specificity allows. Align media queries to 40, 64 and 80rem. Delete rules for blocks that no longer exist.
- **Visual improvement:** Consistency. Nothing looks slightly off.
- **Component:** CSS handles.
- **Files:** `styles/css/*.css` (largest: `vtex.store-components.css`, `vtex.flex-layout.css`, `vtex.rich-text.css`, `vtex.product-summary.css`, `vtex.slider-layout.css`).
- **Complexity:** L.
- **Dependencies:** B-21.
- **Acceptance:** At most 8 distinct hex values remain in CSS. `!important` count is under 15. Font sizes are only the scale values. There is no `max-width` media query outside the token breakpoints.
- **Regression risk:** Medium. Screenshot diff home, PLP, PDP, cart and My Account at 4 widths.

---

## Milestone 2: Homepage and navigation

### B-10 Replace the generic link stripe · Medium
- **Problem:** "Today's Deals / New Releases / Top Sales / Gift Cards" lead to generic pages sorted by release date. On mobile the stripe is a cut-off slider.
- **Solution:** Remove the stripe. Replace it with the service bar (B-11). Keep `/deals` only if it's backed by a real "Offers" collection. Remove the `/gift-cards`, `/popular` and `/trending` routes unless used in the script.
- **Component:** `rich-text`, `slider-layout`, routes.
- **Files:** `store/blocks/header/header.jsonc`, `store/routes.json`, `store/blocks/{deals,releases,top-sales,popular,trending}.jsonc`.
- **Complexity:** S. **Dependencies:** B-13 collections. **Acceptance:** No header link leads to a page sorted only by release date. **Regression risk:** Low.

### B-11 Restructure the header · High
- **Problem:** Four stacked sticky rows on desktop, no logo on mobile, an orange filled account button, a cut stripe.
- **Solution:** Page specifications §1. Two rows on desktop with only the main row sticky. Mobile has a main row and a search row. The account becomes icon plus label. Telemarketing and org widget render only when relevant.
- **Visual improvement:** Calm, branded first 120px. More product above the fold.
- **Component:** `header-layout`, `sticky-layout`, `flex-layout`, `login`, `minicart.v2`, `drawer`, `condition-layout`.
- **Files:** `store/blocks/header/header.jsonc`, `store/blocks/header/drawer.jsonc`, `styles/css/vtex.flex-layout.css`, `vtex.login.css`, `vtex.sticky-layout.css`, `store/blocks/product/box.jsonc` (`verticalSpacing`).
- **Complexity:** M.
- **Dependencies:** B-01, B-21.
- **Acceptance:** Desktop header no taller than 120px (sticky ≤ 72px). Mobile shows the logo and cart on one row at 360px width without overflow. All header targets are at least 44px.
- **Regression risk:** Medium. B2B telemarketing and quotes-locking modal must still appear for reps.

### B-12 Recompose the homepage around one story · High
- **Problem:** Construction tiles and banners, duplicate shelves, an empty single banner, "something something" alt text, non-linked "See More" text.
- **Solution:** Page specifications §2. Nine sections, each with a purpose, matching on desktop and mobile. All marketing content is in Site Editor-editable blocks with real defaults.
- **Visual improvement:** The homepage reads as a retailer with an assortment and a promise.
- **Component:** `list-context.image-list`, `slider-layout`, `info-card`, `flex-layout`, `rich-text`, `image`, `link`, `newsletter-form`.
- **Files:** `store/blocks/home.jsonc`, `store/blocks/mobile/home.jsonc`, `store/blocks/components/{benefits,popular-picks,trending}.jsonc`, `styles/css/vtex.rich-text.css`, `vtex.slider-layout.css`, `vtex.store-components.css`.
- **Complexity:** L.
- **Dependencies:** B-01 imagery, B-09, B-13, B-21.
- **Acceptance:** Every section has a working CTA or product links. No two shelves show the same products. The mobile hero is at most 60% of the viewport height. LCP under 2.5s on a mid-range mobile profile (Lighthouse).
- **Regression risk:** Medium (R2: check Site Editor overrides first).

### B-13 Give every shelf a distinct source **[partly outside repo]** · High
- **Problem:** Four shelves and "also viewed" all use `OrderByReleaseDateDESC`.
- **Solution:** Use `collection` for "Offers" and "New in" (create the collections in Admin), `category` plus `OrderByTopSaleDESC` for category depth, and `shelf.relatedProducts` on the PDP.
- **Component:** `list-context.product-list`, `shelf.relatedProducts`.
- **Files:** `store/blocks/home.jsonc`, `store/blocks/mobile/home.jsonc`, `store/blocks/product/also-view.jsonc`.
- **Complexity:** S (code) + M (catalog).
- **Dependencies:** Collections and catalog associations.
- **Acceptance:** Home shelves share at most 1 product. The kitchen machine PDP shows kitchen or coffee products, not decor.
- **Regression risk:** Low.

---

## Milestone 3: Product listing and cards

### B-14 Real promotions and one badge system **[outside repo + optional app]** · Medium
- **Problem:** Discount badges appear seemingly at random (2/50 products with a list price difference).
- **Solution:** Create promotions on 10 to 20 demo products. Keep `product-price-savings` as the single discount badge, styled per the design system (sale red, mini, top-left). Optionally add `vtex.product-highlights` for "New" from a collection.
- **Component:** `product-price-savings`, optional `product-highlights`.
- **Files:** `store/blocks/product-summary.jsonc`, `styles/css/vtex.product-price.css`, `manifest.json` (if adding the app).
- **Complexity:** S. **Dependencies:** Promotions. **Acceptance:** Every badge corresponds to an active promotion or collection. At most one badge per card. **Regression risk:** Low.

### B-15 One product card · High
- **Problem:** Five card variants. Ten stacked elements. The price-gate box dominates. Uneven heights. The mislabelled wishlist text.
- **Solution:** A single `product-summary.shelf#card` per DESIGN_SYSTEM §8, used by all shelves, the gallery and search. The gated state is a one-line link. Images sit 1:1 on the `ground` color.
- **Visual improvement:** Grids look curated and consistent everywhere.
- **Component:** `product-summary.shelf`, `product-summary-image`, `product-summary-brand`, `product-summary-name`, `product-rating-inline`, `product-summary-price` / `product-selling-price`, `add-to-cart-button`, `add-to-list-btn`, `check-permission`, `stack-layout`.
- **Files:** `store/blocks/product-summary.jsonc`, `store/blocks/components/product-summary-prices.jsonc`, `store/blocks/search.jsonc` (`gallery`), `store/blocks/default.jsonc`, `styles/css/vtex.product-summary.css`, `vtex.product-price.css`, `vtex.wish-list.css`.
- **Complexity:** M.
- **Dependencies:** B-21, B-04 (to test the priced state).
- **Acceptance:** Cards in a row have equal height in both the gated and priced states. Names are clamped to 2 lines. There are no empty rating stars. The same card appears on home, PLP, search and the PDP shelf.
- **Regression risk:** Medium (R3: Site Editor content keyed to old IDs, compare drawer on PLP).

### B-16 PLP and search layout · Medium
- **Problem:** Long untruncated facets, catalog-raw labels, the mobile layout switcher, and too many sort options.
- **Solution:** Page specifications §3 filter props, `order-by.v2` `hiddenOptions`, a sticky mobile toolbar, the layout switcher removed, applied-filter chips.
- **Component:** `filter-navigator.v3`, `order-by.v2`, `total-products.v2`, `search-fetch-more`.
- **Files:** `store/blocks/search.jsonc`, `styles/css/vtex.search-result.css`.
- **Complexity:** M. **Dependencies:** B-24 (labels). **Acceptance:** The brand facet shows "See more" after 10 items. Mobile filter opens full screen with a result count. Five sort options. **Regression risk:** Low.

---

## Milestone 4: Product detail and purchase journey

### B-17 PDP two-column layout · High
- **Problem:** Three columns with a dead middle, a duplicate fake summary, a gallery capped at 448px.
- **Solution:** Page specifications §4. A 7/5 split. The right column merges name, rating, price, SKU selector, quantity, CTA, delivery and seller summary. Remove `flex-layout.row#fake-summary`.
- **Component:** `flex-layout`, `sticky-layout`, `product-images`, `product-name`, `product-brand`, `product-identifier`, `sku-selector`, `product-quantity`, `add-to-cart-button`.
- **Files:** `store/blocks/product.jsonc`, `store/blocks/product/{product-details,main,left-col,right-col,box,fake-summary,product-images,product-price,buy-buttons}.jsonc`, `styles/css/vtex.flex-layout.css`, `vtex.store-components.css`.
- **Complexity:** L.
- **Dependencies:** B-05, B-21.
- **Acceptance:** At 1440×900 the name, price and Add to cart are visible without scrolling. No empty region larger than 120px exists in the first viewport.
- **Regression risk:** Medium. Location availability and the assembly options rows must still render.

### B-18 Seller offers as a marketplace moment · Medium
- **Problem:** An admin-style grid with a grey header, duplicated product name, and a broken mobile stack. It duplicates the postal-code simulation.
- **Solution:** "Sold by X · N more offers" in the buy box (`seller-name`, condition `hasMoreSellersThan`). A gated "Other offers" list below the description. A single postal-code entry shared with `location-availability`.
- **Component:** `seller-table`, `seller-simulate-shipping`, `condition-layout.product`, `seller-name`.
- **Files:** `store/blocks/sellers.jsonc`, `store/blocks/product.jsonc`, `store/blocks/product/seller-name.jsonc`, `styles/css/vtex.seller-selector.css`.
- **Complexity:** M. **Dependencies:** B-05. **Acceptance:** Readable at 360px with no horizontal scroll. One postal-code input per PDP. **Regression risk:** Low.

### B-19 Content sections that hide when empty **[partly outside repo]** · High
- **Problem:** A placeholder image in the description, empty Features and Specifications accordions, a large "No reviews." panel, irrelevant related products.
- **Solution:** Remove the description's second gallery. Show specifications as a grouped table and hide it when empty. Collapse reviews to one line when there are none. Use `shelf.relatedProducts` (similars/accessories) with associations in the catalog.
- **Component:** `product-description`, `product-specification-group`, `condition-layout.product`, `reviews` / `product-reviews`, `shelf.relatedProducts`.
- **Files:** `store/blocks/product/{description-and-gallery,features,specification,reviews-and-ratings,also-view}.jsonc`, `styles/css/vtex.product-specifications.css`, `vtex.reviews-and-ratings.css`.
- **Complexity:** M. **Dependencies:** Catalog associations. **Acceptance:** No placeholder image or empty section on any demo-script PDP. **Regression risk:** Low.

### B-20 Mobile sticky purchase bar and minicart polish · Medium
- **Problem:** The sticky buy bar renders only for B2B roles. The minicart empty state is text only.
- **Solution:** The sticky bar renders for everyone, with price and CTA (priced) or "Sign in for price" (gated), and appears after the main CTA scrolls away. Minicart per Page specifications §5.
- **Component:** `sticky-layout`, `check-permission`, `minicart.v2`, `minicart-product-list`, `minicart-summary`.
- **Files:** `store/blocks/product/stickyBuy.jsonc`, `store/blocks/minicart.jsonc`, `styles/css/vtex.minicart.css`, `vtex.sticky-layout.css`.
- **Complexity:** M. **Dependencies:** B-05. **Acceptance:** On mobile a CTA is always reachable within one tap. Minicart quantity changes update the subtotal. **Regression risk:** Medium. The quote button in the minicart must keep working.

---

## Milestone 5: Mobile and polish

### B-23 Accessibility and responsive QA pass · Medium
- **Problem:** Missing alt text, small targets, no visible focus, untested widths.
- **Solution:** Run axe and Lighthouse on home, PLP, PDP, cart and search at 360, 390, 768, 1024, 1280 and 1440px. Fix alt text (Site Editor fields), focus rings, target sizes and horizontal overflow.
- **Component:** All.
- **Files:** `styles/css/*.css`, block props.
- **Complexity:** M. **Dependencies:** M1 to M4. **Acceptance:** Lighthouse Accessibility ≥ 95 and no horizontal scroll at any tested width. **Regression risk:** Low.

### B-24 One language and clean labels **[partly outside repo]** · Medium
- **Problem:** English UI, German product names, raw facet labels ("Category 4", "colour").
- **Solution:** Decide the default locale (recommended `de-DE` with an English switch through `locale-switcher` and Admin bindings). Rename specifications in the catalog. Translate theme strings through `messages` where needed.
- **Component:** `locale-switcher`, catalog specifications, `store/messages` (if needed).
- **Files:** `manifest.json` (`defaultLocale`), `store/blocks/**` text props, Admin bindings.
- **Complexity:** M. **Dependencies:** Language decision. **Acceptance:** No screen mixes UI languages. All facet labels are human-readable. **Regression risk:** Medium. A locale change affects checkout and email templates.

---

## Milestone 6: Enterprise demo readiness

### B-25 Catalog data for the demo script **[outside repo]** · High
- **Problem:** One image per SKU across the catalog. Few multi-SKU products. No kits or associations.
- **Solution:** For the roughly 30 products in the demo script: 3 to 5 images each, colour or size SKUs on 5 products, 3 product kits, accessories and similars associations.
- **Complexity:** M (catalog work). **Acceptance:** Every script PDP has a gallery, specs, a kit or accessories, and related products. **Regression risk:** None to the theme.

### B-03 Publish the theme to master · Blocker
- **Problem:** Prospects reaching master see `vtex.b2bstore`, not this theme. Anonymous visitors see the admin login.
- **Solution:** Release, install in a production workspace, validate, promote (Implementation plan §5). Decide storefront access: remove password protection or provide a controlled demo URL.
- **Complexity:** S. **Dependencies:** M0 at minimum. **Acceptance:** `https://ekretailde.myvtex.com` shows this theme to the intended audience. **Regression risk:** Medium. Confirm the binding uses the new theme and keep the previous version for rollback (`vtex install` of the prior version).

### B-26 Demo rehearsal and reset checklist · Medium
- **Problem:** No defined path, data or reset procedure.
- **Solution:** Run the DEMO_EXPERIENCE §3 script end to end on desktop and mobile. Write the reset checklist. Click-test every link.
- **Complexity:** S. **Acceptance:** Two people complete the script without hitting an empty state or error. **Regression risk:** None.

---

## Final assessment

**1. Why does the current storefront look bad?**
Because it has no single identity. A property developer's logo, construction merchandising, a multi-industry template and VTEX's own branding sit over a German home and electronics catalog. Placeholder content (Lorem Ipsum, "something something", JBL copy), broken links and hidden prices then confirm the impression that nobody finished it. The visual layer adds template typography, a loud low-contrast orange, a brown and navy footer and inconsistent CSS.

**2. What makes it immediately recognizable as a generic demo store?**
"Why shop with VTEX", the VTEX logo and copyright in the footer, Lorem Ipsum, identical benefit tiles, "Log in or sign up to view prices" on every card, and the stock B2B Store Theme layout on master (A&B Corp, Coca-Cola and football icons).

**3. Which five changes create the greatest visual transformation?**
1. A legitimate brand with imagery that matches the catalog (B-01).
2. New tokens and type: ink primary, restrained accent, IBM Plex Sans, sentence-case buttons (B-21).
3. One product card with prices visible to a demo buyer (B-15 + B-04).
4. A homepage recomposed as one story with real departments and distinct shelves (B-12, B-13, B-09).
5. A two-column PDP with the buy box, delivery and marketplace offers together (B-17, B-18).

**4. Which improvements need no custom React development?**
All of them. Every item in this backlog uses store blocks, tokens, CSS handles, Site Editor, Admin or catalog configuration. The only optional new app is `vtex.product-highlights`, which is native.

**5. Which architectural or platform limitations must be considered?**
- Separate desktop and mobile layout trees double the change surface.
- Site Editor content overrides theme JSON (R2).
- `style.json` changes are global and restyle B2B account pages (R1).
- Tokens hold one font size per style, so responsive type needs CSS.
- Related and personalized recommendations depend on catalog associations or a beta product.
- Price visibility depends on B2B organization setup, not the theme.
- The `b2b-suite` 2.x upgrade may change block names and handles (R5).
- Master runs a different theme, so nothing here is visible until published (B-03).

**6. What would prevent a Solution Engineer from confidently presenting this storefront?**
The six blockers in DEMO_EXPERIENCE §2: wrong theme or login wall on the shared URL, no prices, a third party's logo, VTEX and Lorem Ipsum branding, dead navigation, and the price-gating contradiction on the PDP.

**7. What is the fastest path to a premium, demo-ready experience?**
Week 1: M0 plus B-04 (demo buyer) plus B-06 (store name) plus B-03 (publish). The store becomes honest and presentable. Week 2: B-21 (tokens and type) and B-15 (card). That is where most of the "premium" perception comes from. Weeks 3 and 4: homepage, PDP and mobile. Catalog work (B-25) runs in parallel from day one, because no theme work makes a one-image product page look premium.
