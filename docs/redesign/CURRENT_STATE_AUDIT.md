# Current State Audit

Audit date: 2026-12-04. Scope: the `ekretailde.b2bnew@3.0.11` store theme in this repository, the `ekretailde` catalog it renders, and the two live workspaces. No application code was changed during this audit.

Related documents: [Creative direction](CREATIVE_DIRECTION.md) · [Design system](DESIGN_SYSTEM.md) · [Page specifications](PAGE_REDESIGN_SPECIFICATIONS.md) · [Implementation plan](VTEX_IO_IMPLEMENTATION_PLAN.md) · [Demo experience](DEMO_EXPERIENCE.md) · [Backlog](PRIORITIZED_BACKLOG.md)

Backlog IDs (for example `B-03`) point to the full change specification in [PRIORITIZED_BACKLOG.md](PRIORITIZED_BACKLOG.md).

---

## 1. Summary

The storefront does not look bad because of a few weak components. It looks bad because it has no identity. Four unrelated stores are layered on top of each other, and none of them is the business the catalog represents:

| Layer | Where it shows | What it says |
|---|---|---|
| Real estate developer | Header logo ("SOBHA Realty", hotlinked from a Google image cache), homepage hero (tower renders) | A Dubai property company |
| Construction and DIY supplier | Category tiles (Heavy Machinery, PPE, Tiles & Bricks), campaign banners (Bosch, paints, cement), PLP SEO text ("Our Safety Department…") | A builders' merchant |
| Multi-category B2B template | Drawer (Apparel, Food & Beverage, Sporting, Agribusiness), placeholder icons (Coca-Cola, football) | VTEX B2B Store Theme defaults |
| VTEX itself | "Why shop with VTEX", VTEX logo and "All Right Reserved to VTEX" in the footer, "Sell with VTEX" | A technology vendor's sample store |

The catalog, meanwhile, is a German home and electronics assortment: Bosch and Siemens kitchen machines, Moccamaster coffee makers, wine fridges, washing machines, and "WURM Selection" home decor with German product names. The seller is "EK RETAIL", and 47 of 50 sampled products are offered by more than one seller.

A prospect sees a property developer's logo above Christmas ornaments, next to a cement promotion, with a VTEX copyright notice and Lorem Ipsum below. That is the main finding. The rest of this document is detail.

The answers to the seven final-assessment questions are at the end of [PRIORITIZED_BACKLOG.md](PRIORITIZED_BACKLOG.md#final-assessment).

---

## 2. Environment findings (read first)

These determine what a prospect actually sees, before any design question.

**E1. Master and `demo` run different themes.** `https://ekretailde.myvtex.com` (master) renders `vtex.b2bstore@5.0.0`: "A&B Corp" logo, stock blue palette, Coca-Cola and football category icons, three identical "Keep cool with trusted air conditioning brands" banners with Lorem Ipsum. This repository only renders on `https://demo--ekretailde.myvtex.com`, where it is linked. Any redesign is invisible to prospects until this theme is published and installed in master, and the stock theme is removed or replaced.
Evidence: `evidence/master-home-desktop.jpg`, `evidence/master-home-mobile.jpg` vs `evidence/demo-home-desktop.jpg`.

**E2. The storefront is password protected.** Anonymous visitors to either workspace get the VTEX admin login ("Hello! Log in to your admin"). A link sent to a prospect shows a VTEX login form, not a store.

**E3. Prices are hidden even for an admin.** Logged in as an admin, every product card shows "Log in or sign up to view prices". `check-permission` blocks only show prices to B2B roles (`customer-buyer` and others), and the demo user is not attached to a B2B organization. A Solution Engineer cannot show a price without first setting up a demo buyer. This is configuration outside the repository (`B-04`).

**E4. The seller table bypasses price gating.** The seller table merged into this branch (`flex-layout.row#sellers` → `seller-table#pdp` in `store/blocks/product.jsonc`) is not wrapped in `check-permission`. On the PDP, the buy box says "Log in or sign up to view prices", and directly below it the seller table shows `€1,850.80` and an "ADD TO CART" button. In a B2B demo this contradicts itself, and in a real B2B store it would leak prices (`B-05`).
Evidence: `evidence/demo-pdp-desktop.jpg`.

**E5. No store name or page titles.** Page titles render as "Appliances - undefined" and the homepage title is empty. Store name and SEO settings are not configured in the Admin (`B-06`).

**E6. Build warnings.** `vtex link` reports four CSS files for apps that are not dependencies (`vtex.auth-challenge`, `vtex.orderquote`, `vtex.organizations-challenge`, `vtex.pickup-availability`) and duplicate block definitions (`form-input.text#email`, `rich-text#successSubmit`). The linked project is 21 MB, including a 3.4 MB animated GIF (`assets/anime-avoiding-responsibilities.gif`), 2021 screenshots and a 5.9 MB PNG banner (`B-07`).

---

## 3. Architecture inventory

- **Type:** VTEX IO Store Framework theme (builders: `store 0.x`, `styles 2.x`, `assets 0.x`, `checkout-ui-custom 0.x`). There is no `react` builder and no custom component, so everything is native blocks plus CSS handles. This makes the redesign cheaper.
- **Origin:** A fork of the VTEX B2B Store Theme, adapted as a "B2B Decathlon Theme" (see `docs/README.md`). Unused Decathlon Pro banner files remain in `assets/` (`BANNIERE-WEB-DECATHLON-PRO-…webp`, `bm-*.webp`). The hero uses `slide-desktop-mobilite.webp` and `slider-desktop-reassurances-2025.webp`, which follow the same naming.
- **B2B stack:** `vtex.b2b-suite@2.x` (peer), `b2b-organizations`, `b2b-quotes`, `storefront-permissions-ui`, `quickorder`, `telemarketing`, `check-permission` gating on prices and buy buttons.
- **Commerce blocks in use:** Intelligent Search (`search-result 3.x`, `filter-navigator.v3`, `autocomplete-result-list.v2`), `product-kit` (buy together), `seller-selector`, `location-availability`, `shopper-location`, `product-comparison`, `wish-list`, `reviews-and-ratings`, `wordpress-integration`, `store-newsletter`.
- **Layouts:** separate `responsive-layout.desktop` and `responsive-layout.mobile` trees for home, search and PDP. Each change has to be made in both trees.
- **Styling:** `styles/configs/style.json` (tokens) plus 45 per-app CSS files. Token values and hardcoded CSS disagree (see section 6).
- **Routes:** 24 custom routes, mostly institutional pages that contain only an H1 (for example `institutional/about-us/company.jsonc` has a single text prop, "# Company"). The `/services` route overrides the catalog's real "Services" department.

---

## 4. Findings by area

Severity: **Blocker** (cannot show to a prospect), **High** (reads as unfinished), **Medium** (reads as generic), **Low** (polish).

### 4.1 Brand and content integrity

| # | Severity | Finding | Evidence | Backlog |
|---|---|---|---|---|
| C1 | Blocker | Header logo is a hotlinked Google image-cache thumbnail of "SOBHA Realty", a real company (`header.jsonc` → `logo.url = encrypted-tbn0.gstatic.com/...`). Using a real third party's brand is an IP risk. The hotlink also fails intermittently (the logo is missing on mobile and on the `/apparel` capture). | demo-home-desktop, demo-pdp-mobile, demo-dead-category-apparel | B-01 |
| C2 | Blocker | Hero image `assets/Untitled.png` shows the same developer's towers. The second slide and the unused banners are Decathlon Pro assets. | demo-home-desktop | B-01 |
| C3 | Blocker | Footer contains two Lorem Ipsum paragraphs (desktop and mobile variants), "2020 @ All Right Reserved to VTEX", the VTEX logo, "Sell with VTEX", `tel:+1999999999` and `mailto:mailto@mail.com`. | all pages | B-02 |
| C4 | Blocker | Trust section is titled "Why shop with VTEX" and repeats one item four times: the same truck icon and "Free shipping, Over $50 in more than 1 million items", in a EUR store. | demo-home-desktop | B-02 |
| C5 | High | The same "Our Safety Department offers… PPE… 3M, Wurth, Bosch" paragraph (`search.jsonc` → `rich-text#SEOText`) appears on every PLP, including Appliances and coffee search. | demo-plp-desktop, demo-search-desktop | B-08 |
| C6 | High | Every desktop PLP ends with a blog row: a JBL headphones product description repeated twice as "SEO text", plus a WordPress preview that renders "No posts found." (`components/blog.jsonc`). | demo-plp-desktop | B-08 |
| C7 | High | Campaign banners contradict themselves. "Back to School" sells cement and gravel, "Escalade" sells paints, "Bosch discount Week" links nowhere (the "See More" buttons are `rich-text`, not links). | demo-home-desktop | B-12 |
| C8 | Medium | "Costumer Services" typo in the header stripe, footer and mobile footer. | all pages | B-02 |
| C9 | Medium | Image alt text is "something something" on hero slides. `image#singleBanner` has `src: ""`. | `home.jsonc` | B-12 |
| C10 | Medium | Language is mixed. UI is English (`en-GB`), product names are German, category facets mix both ("colour", "Category 4", "Becher & Tassen"). | demo-plp-desktop | B-24 |

### 4.2 Navigation and information architecture

| # | Severity | Finding | Backlog |
|---|---|---|---|
| N1 | Blocker | All six homepage category tiles link to slugs that don't exist in this catalog (`/apparel`, `/beverage`, `/safety`, `/Agribusiness`, `/home-appliance`, `/computer`), and their labels don't match their own links ("Heavy Machinery" → `/apparel`). `/apparel` returns "OOPS! We didn't find any results". | B-09 |
| N2 | Blocker | The drawer's eight departments use category IDs 9281–9288. This catalog's top-level IDs are 1–66, so none of the drawer entries reach a real department. | B-09 |
| N3 | High | Footer links `/about`, `/policy`, `/orders`, `/service`, `/shipping`, `/support` have no routes. The institutional routes that do exist render only a heading. | B-02 |
| N4 | High | The header stripe ("Today's Deals", "New Releases", "Top Sales", "Gift Cards") leads to custom pages sorted by release date. "Gift Cards" has no gift card product. The links are generic, not tied to this catalog. | B-10 |
| N5 | Medium | The `/services` custom route overrides catalog department 7 "Services". The catalog also has two departments named "Services" (IDs 7 and 66). | B-09 (catalog part outside repo) |
| N6 | Medium | The desktop sticky header stacks four rows: telemarketing bar, B2B organization widget, main row and link stripe. The PDP buy box needs a hardcoded `verticalSpacing: 186` to clear it. | B-11 |

### 4.3 Merchandising

| # | Severity | Finding | Backlog |
|---|---|---|---|
| M1 | High | "Deals of the Week", "Popular Picks", "What's trending" and "Customers also viewed" all use `OrderByReleaseDateDESC`, so they show the same six items (currently WURM Christmas decorations). A kitchen machine PDP recommends ornaments. Deals are not sorted by discount and "Popular" is not sorted by sales. | B-13 |
| M2 | High | Homepage structure has no story: hero, then categories, then a "Deals" shelf, then three banners, then the same shelf again, then the same products as a list, then trust and newsletter. | B-12 |
| M3 | Medium | `product-price-savings` badges appear on few products (2 of 50 sampled have list price above selling price), so badge presence looks random. | B-14 (promotion config outside repo) |
| M4 | Medium | The catalog carries exactly one image per SKU (50 of 50 sampled), so galleries, thumbnails and zoom have nothing to show. | B-25 (catalog, outside repo) |

### 4.4 Product listing page

| # | Severity | Finding | Backlog |
|---|---|---|---|
| P1 | High | Product cards are dominated by a bordered "Log in or sign up to view prices" box (two lines, about 60px tall). The ghost button competes with the product name and makes card heights uneven. | B-15 |
| P2 | High | Desktop cards stack ten elements: image, savings, percentage, brand, name, rating, price, buy, wishlist "Add to Cart" (an `add-to-list-btn` with a misleading `text` prop), quickview and compare. Mobile uses a different card (`#normal`), so the two layouts never match. | B-15 |
| P3 | Medium | Filter labels come straight from catalog specifications ("Category 4", "colour", "Sub-Category"). Filters show 25 brands with no search and no "show more". | B-24 (catalog), B-16 |
| P4 | Medium | The PLP header is title, then about 90 words of off-topic SEO text, then the product count. Products start roughly 250px below the title. | B-08, B-16 |
| P5 | Low | Images sit on a white background with no frame, so packshots with different crops look misaligned. | B-15 |

### 4.5 Product detail page

| # | Severity | Finding | Backlog |
|---|---|---|---|
| D1 | Blocker | Price-gating contradiction from E4. | B-05 |
| D2 | High | Right column: brand, name, "Reference: 30", then about 300px of empty space next to a 448px image. The buy box is a separate third column that only says "Sold by EK RETAIL" and "Log in…". | B-17 |
| D3 | High | The postal code field and the seller table render as a full-width admin-style grid (grey header band, five centred columns). On mobile it collapses into an unlabeled stack with a duplicated product name. | B-18 |
| D4 | High | The description section shows a grey "no image" placeholder (`description-and-gallery.jsonc` second gallery). "Features & details" and "Specifications" render as empty accordions. | B-19 |
| D5 | Medium | Reviews show "No reviews." in a large empty panel. The TODO in `TODO.md` ("Espaçamento Shelfs quando não tem reviews") shows this is a known gap. | B-19 |
| D6 | Medium | "Customers also viewed" ignores the current product (see M1). | B-13 |
| D7 | Medium | Mobile sticky buy bar (`stickyBuy.jsonc`) is only rendered for B2B roles. With no role, mobile has no persistent CTA. | B-20 |

### 4.6 Mobile

| # | Severity | Finding | Backlog |
|---|---|---|---|
| X1 | Blocker | No logo in the mobile header. "Organization Signup" text sits where the brand should be. | B-01, B-11 |
| X2 | High | The header link stripe is a slider that cuts the third item ("Top Sale…") at the viewport edge. | B-11 |
| X3 | High | The mobile homepage has no hero above the fold, and category tiles render as large empty boxes before their images load. | B-12 |
| X4 | Medium | Mobile footer payment and social icons render as grey circles, because the images fail to load. | B-02 |
| X5 | Medium | A "What's trending" list of six full-width rows produces a lot of scrolling for little information. | B-12 |

Capture note: the mobile screenshots were taken headless with a fixed render budget, and some lazy-loaded product images had not resolved yet. Missing product thumbnails in `demo-plp-mobile.jpg` are partly a capture artifact. The missing logo, the cut stripe and the placeholder icons are not, because they fail the same way in every capture.

### 4.7 Visual system

See section 6 for measurements.

| # | Severity | Finding | Backlog |
|---|---|---|---|
| V1 | High | No type identity. Roboto everywhere, uppercase button labels, and a 3rem (48px) H1 that no page uses consistently. | B-21 |
| V2 | High | Palette conflict. The orange (`#f07e25`) sits on a brown footer (`#8a3d0d`) above a VTEX navy band (`#03044e`/`#002446`). Blue-grey values from the original B2B template remain hardcoded (`#717786` ×26, `#dee7ef`, `#e9eff5`, `#f3f9ff`). The emphasis token is still VTEX pink `#f71963`. | B-21 |
| V3 | High | Contrast. White text on `#f07e25` (primary buttons, "SAVE" chips, the newsletter band) measures about 2.7:1. That fails WCAG AA for normal text (4.5:1) and for large text (3:1). | B-21 |
| V4 | Medium | Three oranges (`#f07e25`, `#ff5f00`, `#ff7d30`). The PDP "Calculate shipping" and "Add to cart" buttons use `#ff5f00`, which differs visibly from the header button. | B-21 |
| V5 | Medium | Sixteen distinct font sizes, ten border-radius values, and 56 `!important` overrides (15 each in `vtex.slider-layout.css` and `vtex.store-components.css`). | B-22 |
| V6 | Medium | Filled orange "HELLO, DIEGO.CIO…" button. The account control carries more visual weight than any commercial CTA. | B-11 |

---

## 5. Page-by-page snapshot

**Homepage (demo):** hero (property towers), "Promoted Categories" with six construction tiles that all lead to empty results, "Deals of the Week" (six decor items, no prices), three construction promos, "Popular Picks" (the same six items), "What's trending" (the same six items as a list), "Why shop with VTEX" (one benefit four times), orange newsletter band, brown footer with Lorem Ipsum.

**PLP (`/appliances`):** strong filter data from Intelligent Search, buried under off-topic SEO copy. Cards are uneven because of the price-gate box. Ends with JBL text and "No posts found."

**PDP:** clean breadcrumb and product name, then the layout breaks: a dead right column, a seller table that contradicts the buy box, a placeholder image, empty accordions, and irrelevant recommendations.

**Search (`coffee`):** same PLP template, same Safety Department text above coffee machines.

**Not captured:** the open drawer, the autocomplete dropdown and the minicart need interaction and were not captured. Their configuration was reviewed in source (`header/drawer.jsonc`, `header/search-bar.jsonc`, `minicart.jsonc`). The drawer's category links are broken (N2). Autocomplete shows six suggested products with image, brand and name, which is a reasonable setup.

---

## 6. Measurements

| Metric | Value | Source |
|---|---|---|
| CSS files | 45 | `styles/css/` |
| `!important` | 56 | grep |
| Distinct hardcoded hex colors | 28 | grep |
| Distinct `font-size` values | 16 (12, 14, 16, 18, 20, 24, 28, 32px, plus rem variants) | grep |
| Distinct `border-radius` values | 10 (0 to 999px) | grep |
| Media queries | 35, mostly `max-width: 64rem`, against tokens that define `s/ns/m/l/xl` breakpoints | grep, `style.json` |
| Font families | Roboto only (self-hosted 400/500/700) | `font-faces.css` |
| White on `#f07e25` | ≈2.7:1 (fails AA) | computed |
| Images per SKU | 1 (50/50 sampled) | Catalog API |
| Multi-seller products | 47/50 sampled | Catalog API |
| Project upload size | 21 MB | `vtex link` |

---

## 7. What is good and should be kept

- The architecture is entirely native. There are no custom React components to maintain, so the redesign can stay in JSON and CSS.
- Intelligent Search facets are rich (brand, energy rating, power, colour, features), which gives a strong discovery demo once the labels are cleaned.
- The B2B capability set is real and installed: organizations, quotes, quick order, telemarketing, permission-gated pricing. These are differentiators to show deliberately, not hide.
- Multi-seller offers on almost every product, plus the new seller table, give a credible marketplace story.
- Location availability and the postal-code shipping simulation are already wired.

---

## 8. Assumptions and limitations

- The target narrative is a German home, kitchen and electronics business that sells to trade buyers. This is inferred from the catalog and the "EK RETAIL" seller name. If the demo is for a different prospect, the creative direction changes but the system and backlog largely hold. **Confirm before Milestone 1.**
- Screenshots were taken on 2026-12-04 with an admin session cookie. A real B2B buyer session, with prices visible, was not available. Price presentation was assessed from configuration and from the one price the seller table exposed.
- Site Editor overrides were not inspected. Content saved in Site Editor takes precedence over theme JSON, so some homepage content may differ from source after a publish (see the implementation plan, risk R2).
- Interaction states (hover, drawer, minicart, autocomplete) were assessed from configuration, not captured.
