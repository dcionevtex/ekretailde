# VTEX IO Implementation Plan

## 1. Principles

1. **Native first.** The theme has no `react` builder today, and nothing in this plan requires one. All changes are store blocks, tokens, CSS handles, catalog configuration or Admin settings.
2. **Tokens before CSS.** Change `style.json` first. Delete hardcoded CSS values that contradict the tokens instead of adding new overrides.
3. **Merchant-editable content stays editable.** Banners, titles, service lines and editorial tiles stay as `rich-text`, `image`, `list-context.image-list` and `info-card` blocks, which Site Editor exposes. The theme holds sensible defaults, not campaign copy.
4. **One definition per pattern.** One product card, one section header, one shelf. Today there are five product-card variants.
5. **Both layouts move together.** Home, search and PDP have separate `responsive-layout.desktop` and `.mobile` trees, and each change lands in both.

---

## 2. Mechanism by recommendation

| Area | Mechanism | Files / place | Backlog |
|---|---|---|---|
| Brand assets (logo, hero, imagery) | Assets + block props | `assets/`, `header/header.jsonc`, `home.jsonc` | B-01 |
| Footer and institutional content | Store blocks, routes | `footer/footer.jsonc`, `footer/menu.jsonc`, `routes.json`, `institutional/**` | B-02 |
| Demo buyer, organization, price table | **Admin, outside repo**: B2B Organizations, Price tables, Storefront permissions | Admin | B-04 |
| Price gating on seller table | Store blocks (`check-permission`) | `product.jsonc`, `product/box.jsonc` | B-05 |
| Store name, SEO titles | **Admin, outside repo**: Store settings → Storefront → Settings | Admin | B-06 |
| Build hygiene | Assets, CSS file removal, `.vtexignore` | `assets/`, `styles/css/`, `.vtexignore`, `register.jsonc`, `newsletter.jsonc` | B-07 |
| PLP SEO/blog removal | Store blocks | `search.jsonc`, `components/blog.jsonc` | B-08 |
| Navigation links | Store blocks + **catalog** (department names, duplicate "Services") | `header/drawer.jsonc`, `home.jsonc`, `routes.json` | B-09 |
| Header structure | Store blocks + CSS handles | `header/header.jsonc`, `vtex.flex-layout.css`, `vtex.sticky-layout.css` | B-11 |
| Homepage composition | Store blocks, Site Editor | `home.jsonc`, `mobile/home.jsonc`, `components/*.jsonc` | B-12 |
| Shelves with intent | Store blocks + **catalog collections** | `home.jsonc`, `product/also-view.jsonc` | B-13 |
| Promotions and badges | **Admin, outside repo**: Promotions; optional `vtex.product-highlights` | Admin, `product-summary.jsonc` | B-14 |
| Product card | Store blocks + CSS handles | `product-summary.jsonc`, `components/product-summary-prices.jsonc`, `vtex.product-summary.css`, `vtex.product-price.css` | B-15 |
| PLP/search layout | Store blocks | `search.jsonc`, `vtex.search-result.css` | B-16 |
| PDP layout | Store blocks + CSS handles | `product.jsonc`, `product/*.jsonc`, `vtex.store-components.css`, `vtex.flex-layout.css` | B-17 to B-20 |
| Tokens, fonts | Theme styles | `styles/configs/style.json`, `font-faces.css`, `assets/fonts/` | B-21 |
| CSS consolidation | CSS handles | `styles/css/*.css` | B-22 |
| Locale | Manifest + **Admin bindings** + messages | `manifest.json` (`defaultLocale`), Admin → Bindings, `vtex.locale-switcher` | B-24 |
| Catalog data quality | **Catalog, outside repo** | Specification names, images, associations | B-24, B-25 |
| Publish to master | CLI release | `vtex release` → `vtex install` in master; uninstall/replace `vtex.b2bstore` | B-03 |

---

## 3. New dependencies

Only one is proposed, and it is optional.

| App | Why | Alternative without it |
|---|---|---|
| `vtex.product-highlights@2.x` (optional) | Show "Offer" or "New" badges driven by promotions and collections, managed by merchandisers | Keep `product-price-savings` as the only badge (works today, discount only) |

Already-installed apps that cover the rest: `vtex.store-components` (`info-card`, `product-images`, `logo`), `vtex.shelf` (`shelf.relatedProducts`), `vtex.search-result` 3.x, `vtex.product-kit`, `vtex.seller-selector`, `vtex.location-availability`, `vtex.locale-switcher`, `vtex.condition-layout`, `vtex.sticky-layout`, `vtex.store-icons`.

Dependencies that look unused and can be removed after verification: `vtex.iframe`, `vtex.tab-layout`, `vtex.carousel`, `vtex.slider` (`slider-layout` covers both), `vtex.product-customizer` (`assembly-options` exists in the PDP. Keep it if a configurable product is in the demo), `vtex.store-video`. Fewer dependencies mean faster links and fewer surprise CSS overrides.

---

## 4. Work outside the repository

These are not code, but the storefront looks broken without them. Each needs an owner.

| Item | Where | Why it matters |
|---|---|---|
| Demo B2B organization, cost center, buyer user, price table | Admin → B2B Organizations | Without it, no price shows anywhere (E3) |
| Storefront access for prospects | Admin → Store settings → Password protection / a dedicated demo workspace or production binding | Prospects currently hit the admin login (E2) |
| Store name, title, meta description | Admin → Store settings → Storefront → Settings → SEO | Titles show "undefined" (E5) |
| Collections: "Offers", "New in", "Coffee essentials" | Admin → Catalog → Collections | Shelves need intent (B-13) |
| Promotions with real discounts on 10 to 20 hero products | Admin → Promotions | Badges and sale prices that mean something (B-14) |
| Specification names cleanup ("Category 4", "colour"), one language | Admin → Catalog → Specifications | Filter credibility (B-24) |
| 3 to 5 images on the 30 products used in the demo script | Admin → Catalog → Products | Gallery, zoom, thumbnails (B-25) |
| Similar and accessory associations for demo PDPs | Admin → Catalog | Related products and cross-sell (B-19) |
| Duplicate "Services" departments (IDs 7 and 66) | Admin → Catalog | Navigation cleanliness |
| Intelligent Search synonyms and merchandising rules | Admin → Intelligent Search | Search demo moments |
| Brand imagery licensing (lifestyle photos, brand logos) | Marketing / prospect | IP safety (B-01) |

---

## 5. Release approach

1. Work in a dev workspace (`demo`) with `vtex link`, one milestone per branch.
2. Review each milestone against its acceptance criteria and screenshots at 390, 768, 1280 and 1440px.
3. `vtex release minor stable` → `vtex install ekretailde.b2bnew@x.y.z` in a **production** workspace → validate → `vtex promote` to master.
4. Master currently runs `vtex.b2bstore@5.0.0`. Installing `ekretailde.b2bnew` makes it the active theme only if `vtex.b2bstore` is uninstalled from master or the store binding points to the new theme. Verify which theme the binding uses before promoting.

---

## 6. Risks

| ID | Risk | Mitigation |
|---|---|---|
| R1 | Changing `style.json` semantic colors restyles every native component, including B2B admin-facing storefront apps (organizations, quotes, my account). | Review My Account, Quotes, Organization request and Quick order pages after M1 at all breakpoints. |
| R2 | Site Editor content overrides theme JSON. If someone edited home blocks in Site Editor, theme changes to those props won't show. | Before M2, check Site Editor for saved content on home and the header. Reset or migrate the content deliberately. |
| R3 | Renaming block IDs (for example consolidating product cards) orphans Site Editor content saved against the old IDs. | Keep IDs for merchant-editable blocks, rename only structural blocks. |
| R4 | `check-permission` changes can expose prices to anonymous users if a block moves outside `allowed-content`. | An acceptance test as an anonymous session for every PDP and card change. |
| R5 | `vtex.b2b-suite` moved from 0.x to 2.x in this branch. Some block names and CSS handles may differ. | Smoke test B2B flows (organization request, quotes, quick order) in M1 before any visual work. |
| R6 | Removing the `/services` custom route changes a URL that may be bookmarked or linked from demos. | Add a redirect in Admin (Store settings → Redirects) from `/services` to `/customer-service`. |
| R7 | Font change affects line lengths and truncation in cards and menus. | Validate with the longest German product names in the catalog (for example "Filterkaffeemaschine AromaFresh Therm Pro 1030-11"). |
