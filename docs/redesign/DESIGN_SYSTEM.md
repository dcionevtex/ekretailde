# Design System

A lightweight system that lives where VTEX IO expects it:

- **Tokens:** `styles/configs/style.json`. These drive the Tachyons classes (`c-*`, `bg-*`, `t-*`, `pa*`, `br*`) that every native component uses.
- **Fonts:** `styles/configs/font-faces.css`.
- **Component styling:** `styles/css/<app>.css` through CSS handles and `blockClass`.

**Rule:** change the token first. Use CSS only for what tokens can't express, and never hardcode a hex value that exists as a token. Today 28 hardcoded hex colors live in CSS, many of which contradict `style.json`.

Contrast ratios below were computed with the WCAG 2.x formula.

---

## 1. Color

### Neutrals

| Token role | Value | Use | Contrast on white |
|---|---|---|---|
| ink | `#141414` | Body text, headings, primary button fill | 18.4:1 |
| ink-soft | `#3D3D3D` | Secondary text | 10.9:1 |
| muted | `#6B6B6B` | Meta text, labels (minimum for text) | 5.3:1 (4.9:1 on `#F6F4F1`) |
| subtle | `#8C877F` | Placeholder text, disabled labels (not for body copy) | 3.6:1 |
| line | `#E4E2DE` | Dividers, input borders, card outlines | n/a |
| line-strong | `#CFCAC2` | Hover borders | n/a |
| ground | `#F6F4F1` | Image grounds, alternate sections, footer | n/a |
| white | `#FFFFFF` | Page | n/a |

### Brand and status

| Role | Value | Use | Contrast |
|---|---|---|---|
| accent | `#B54708` | Links, active filter, focus ring, wordmark accent | 5.4:1 both ways |
| accent-hover | `#933A06` | Hover on links and accent elements | higher |
| sale | `#C8102E` | Selling price when discounted, discount badge | 5.9:1 both ways |
| success | `#1E7A3C` | In stock, delivery available | 5.4:1 |
| warning | `#8A5A00` | Low stock | 5.9:1 |
| danger | `#B42318` | Errors | > 5:1 |

What this replaces: `#f07e25` with white text (2.7:1, fails), `#ff5f00` (3.1:1, fails for normal text), the brown footer `#8a3d0d`, VTEX navy `#03044e`/`#002446`, VTEX pink `#f71963` as the emphasis color, and the blue-grey template leftovers `#717786`, `#dee7ef`, `#e9eff5`, `#f3f9ff`, `#a3afbc`, `#bdc9d6`.

### Mapping to `style.json` semanticColors

```
background.base               #FFFFFF
background.base--inverted     #141414
background.action-primary     #141414   hover #2E2E2E  active #000000
background.action-secondary   #FFFFFF   (outlined; border.action-secondary #141414)
background.emphasis           #C8102E   (sale badges)
background.muted-5            #F6F4F1   (ground)
background.muted-4            #E4E2DE
background.success/warning/danger  as above; *--faded variants at ~8% tint
text.link                     #B54708   hover #933A06  visited #B54708
text.action-primary           #141414
text.emphasis                 #C8102E
text.muted-1                  #3D3D3D
text.muted-2                  #6B6B6B
text.muted-3                  #8C877F
on.base                       #141414   (currently #3f3f40)
on.action-primary             #FFFFFF
on.action-secondary           #141414
border.muted-4                #E4E2DE
border.muted-3                #CFCAC2
border.action-primary         #141414
```

Change `on.base` from `#3f3f40` to `#141414`. The current grey body text is part of why the store looks washed out.

---

## 2. Typography

**Family:** IBM Plex Sans (SIL Open Font License), self-hosted as woff2 in `assets/fonts/`, weights 400, 500 and 600. It is chosen for its clear German glyphs, a narrower set width that suits long compound product names ("Filterkaffeemaschine"), tabular figures for prices, and a technical-but-warm tone that fits appliances.

Alternatives with similar properties: Instrument Sans, Figtree. Avoid Inter and Roboto, which read as default.

**Scale (desktop / mobile):**

| Style (`style.json` key) | Size | Weight | Line height | Use |
|---|---|---|---|---|
| heading-1 | 40 / 30 px | 600 | 1.15 | Page title (home hero only) |
| heading-2 | 30 / 24 px | 600 | 1.2 | Section title |
| heading-3 | 22 / 20 px | 600 | 1.25 | PDP product name, PLP title |
| heading-4 | 18 px | 600 | 1.3 | Card group titles, accordion titles |
| heading-5 | 16 px | 600 | 1.4 | Small titles |
| heading-6 | 14 px | 600 | 1.4 | Eyebrows (uppercase, +0.06em tracking) |
| body | 16 px | 400 | 1.5 | Body |
| small | 14 px | 400 | 1.45 | Card name, meta |
| mini | 12 px | 400/500 | 1.4 | Badges, legal |
| action | 15 px | 500 | 1 | Buttons, sentence case (change `textTransform` from `uppercase` to `none`) |

Mobile sizes need CSS on the handles where headings render (`vtex-rich-text-0-x-heading*`, `vtex-store-components-3-x-productBrand`). The tokens only hold a single size.

**Prices:** `font-variant-numeric: tabular-nums`, weight 600. Selling price 22px on PDP and 16px on cards. List price 14px, muted, struck through.

---

## 3. Spacing

Keep the existing `spacing` token array: `[0.125, 0.25, 0.5, 0.75, 1, 1.5, 2, 3, 4, 8, 16]` rem, which is 2, 4, 8, 12, 16, 24, 32, 48, 64, 128 and 256 px. It is already a sound 4/8 scale, and every native component depends on it. Changing it reflows the whole store.

| Context | Value |
|---|---|
| Inside cards | 12 to 16px |
| Between related elements | 8px |
| Between components in a section | 24px |
| Between homepage sections | 64px desktop, 40px mobile |
| Page gutters | 16px mobile, 24px tablet, 32px desktop |

---

## 4. Radius, borders, elevation

- `borderRadius` token: `[0, 0.125, 0.25, 0.5, 1]` (unchanged). Use `br0` for images, cards and banners, `br2` (4px) for buttons, inputs, chips and badges, and `br-pill` only for the cart counter. Remove the 8, 10, 50 and 999px values in CSS.
- Borders: 1px `line`. No double borders on cards.
- Elevation: none on cards. One shadow token only for floating layers (minicart drawer, autocomplete, sticky bars): `0 4px 16px rgba(20,20,20,.08)`.

---

## 5. Layout

| Breakpoint (`customMedia`) | Width | Columns | PLP grid |
|---|---|---|---|
| s (phone) | < 40rem / 640px | 4 | 2 cards |
| m (tablet) | ≥ 40rem | 8 | 3 cards |
| l (desktop) | ≥ 64rem / 1024px | 12 | 3 cards + filters |
| xl | ≥ 80rem / 1280px | 12 | 4 cards + filters |

- **Container:** max content width 1280px, centred. Full-bleed only for the hero and the alternate-ground sections.
- CSS media queries must use the same rem breakpoints as the tokens. Today, 23 rules use `max-width: 64rem` while the layout switches at different points.

---

## 6. Buttons

| Level | Style | Use | Rule |
|---|---|---|---|
| Primary | `#141414` fill, white text, 48px tall (`sizes.large`), 4px radius | Add to cart, Checkout, Submit | One per view region |
| Secondary | White fill, 1px `#141414` border | Request quote, View all | |
| Tertiary | Text link in `accent`, underline on hover | See more, Edit | |
| Icon | 44×44px hit area minimum | Wishlist, cart, menu, search | |

- **Sizes token:** raise `regular` from 2.5 to 2.75rem (44px). This is the touch-target minimum.
- **Account control:** the "Hello, Diego…" filled orange button becomes an icon plus a short label in ink. It is not a filled button.

---

## 7. Forms

- Inputs are 48px tall with a 1px `line` border. Hover uses `line-strong`. Focus uses a 2px `accent` ring with offset.
- The label sits above the field. Placeholder text is not used as a label.
- Errors use `danger` text below the field.
- Postal code input and "Calculate" sit on one row on desktop and stack on mobile. The button is secondary, not a second orange primary.

---

## 8. Product card anatomy

One card (`product-summary.shelf#card`) everywhere: shelves, PLP and search, desktop and mobile.

```
┌───────────────────────────┐
│ [badge]          [♡]      │  1:1 image on #F6F4F1, object-fit: contain, 12% inner padding
│                           │  badge: max one (discount OR new), mini, sale red / ink
│        packshot           │  wishlist: icon only, 44px target
│                           │
├───────────────────────────┤
│ BOSCH                     │  eyebrow (heading-6), muted
│ Kitchen machine Series 8  │  small/500, 2 lines max, ink
│ OptiMUM 1600 W            │
│ ★★★★☆ (12)                │  only when reviews > 0 (no empty stars)
│ €1,850.80  €2,035.88      │  selling 16/600 (sale red if discounted); list struck, muted
│ excl. VAT · 3 sellers     │  mini, muted (B2B and marketplace context)
│ [ Add to cart ]           │  secondary on desktop hover / always on mobile; B2B gated
└───────────────────────────┘
```

**Price gating state:** a single line "Sign in for trade prices" (tertiary link, 14px) in the price slot. No bordered box, so cards keep the same height.

**Removed from the card:** quickview and compare on shelves (keep compare on the PLP only), and the mislabelled `add-to-list-btn` text "Add to Cart".

---

## 9. Iconography

`vtex.store-icons` (outline) or a single custom SVG sprite in `styles/iconpacks/iconpack.svg`, with a 1.5px stroke at 24px and the `ink` color. Remove PNG icons (`truck.png`, social PNGs, payment PNGs) in favour of SVG. Payment marks use the official SVGs in monochrome.

---

## 10. Interaction states

| State | Treatment |
|---|---|
| Hover (card) | Image ground darkens 2%, name underlines. No lift or shadow. |
| Hover (button) | Primary `#2E2E2E`. Secondary fills `#F6F4F1`. |
| Focus | 2px `accent` outline, 2px offset, on every interactive element (`:focus-visible`) |
| Active filter | `accent` checkbox fill, chip in the applied-filter row |
| Disabled | 40% opacity, `not-allowed` cursor |
| Loading | Skeletons on the `ground` color matching card anatomy, not spinners |
| Add to cart | Minicart opens (existing `customEvent` feedback) plus a button label change for 2s ("Added") |

Motion: 150ms ease-out for color and opacity only. No parallax and no auto-advancing hero on mobile.

---

## 11. Responsive behavior summary

- **Mobile header:** one row (menu, logo, search icon, cart) plus a full-width search field. The link stripe moves into the drawer.
- **Shelves:** 2.2 cards visible on mobile (peek), 4 on desktop, arrows on desktop only.
- **PLP:** filters open in a full-screen drawer with a sticky "Show N results" button.
- **PDP:** gallery first, then the buy box, then a sticky bottom bar with price and CTA after the buy box scrolls away.
- **Touch targets:** at least 44×44px. Body text at least 16px on inputs, to stop iOS zoom.
