# Creative Direction

## 1. The decision this document makes

The storefront has to look like **one specific business**. The catalog already decides what that business is: a German specialist for kitchen, home and consumer electronics, selling branded appliances (Bosch, Siemens, Moccamaster, De'Longhi, Melitta) and a seasonal home-decor range, with multiple sellers per product and trade buyers who log in to see their prices.

Everything else currently in the theme (construction, PPE, sport, property, beverage, apparel) is removed. There is no "multi-industry" fallback. A demo that tries to look like every industry looks like none of them.

**Working positioning:** *The trade partner for kitchen, home and electronics. Branded assortment, reliable delivery, prices for your business.*

**Brand name:** still to be decided (`[Brand]` below). Two valid paths:

1. **Prospect-specific demo.** Use the prospect's own name, logo and imagery, with their written permission, plus a clear internal-only label. This makes the strongest impression and is the normal practice for enterprise demos.
2. **Neutral demo brand.** Use an invented name with a simple wordmark. It is safe to share widely and reusable across German home and electronics prospects.

Don't use a real third-party brand you have no permission for. That rules out the current SOBHA logo, the tower renders and the Decathlon Pro assets.

---

## 2. Why it currently looks generic

1. **No point of view.** Every section uses a different visual language: photo tiles, product cutouts, red and teal promo graphics, VTEX icons.
2. **Template typography.** Roboto with uppercase buttons is the default look of a 2019 VTEX starter theme.
3. **A loud accent, everywhere.** Orange fills the header button, three banner CTAs, the newsletter band, the footer and the PDP buttons. When everything is emphasised, nothing is.
4. **Merchandising without intent.** Shelves differ in name, not in content.
5. **Placeholders left in the visible layer.** Lorem Ipsum, "something something", a copied JBL paragraph and "No posts found." each break the illusion the moment they appear.

---

## 3. Principles borrowed from strong retailers

These are principles, not designs to copy.

| Reference | Principle to extract | How it applies here |
|---|---|---|
| Coolblue (NL/DE) | The service promise is the brand. Delivery date, installation and returns are stated plainly and repeated where they matter. | One honest delivery and service line in the header, and the same promise near the PDP CTA. No invented "1 million items". |
| Manufactum (DE) | Editorial restraint. Generous whitespace, typographic hierarchy, product photography given room. | A calm white and warm-neutral canvas, fewer and larger images, short editorial lines instead of banner slogans. |
| John Lewis (UK) | Trust through consistency. Every card, price and CTA behaves the same everywhere. | One product-card anatomy across shelves, PLP and search, on desktop and mobile. |
| Galaxus (CH) | Dense information that stays readable. Filters and specs are a feature, not clutter. | Treat Intelligent Search facets and specifications as selling points, with clean labels and grouped specs. |
| Bosch Home / Siemens Home | Product-led art direction. The appliance on a neutral ground is the hero. | Packshots on a light warm-grey ground, consistently framed, instead of white-on-white cutouts. |

---

## 4. Visual direction

**Mood:** quiet, precise, warm. A well-run German specialist store, not a discounter.

- **Canvas:** white with a warm off-white (`#F6F4F1`) for product image grounds and alternating sections. No blue-grey.
- **Ink:** near-black (`#141414`) for text and the primary button. Black primary buttons read as premium and pass contrast without effort.
- **Accent:** a deeper burnt orange (`#B54708`). It continues the existing orange lineage, passes AA on white, and is used sparingly for links, active states and the brand wordmark accent. It is never used for full-width bands.
- **Promotion:** one dedicated sale red (`#C8102E`), used only on price reductions and promo badges. The meaning of "red" stays reliable.
- **Typography:** one sans family with good German and long-word behaviour (see the design system: IBM Plex Sans). Sentence case everywhere, uppercase only for small eyebrow labels.
- **Shape:** square images, 4px radius on controls, no shadows on cards, a 1px warm-grey line for structure.
- **Imagery:**
  - Lifestyle: kitchens, coffee rituals, living spaces. Real light and neutral palettes. Licensed stock or prospect-supplied images.
  - Product: the catalog packshots, framed on the warm ground.
  - Banned: renders of buildings, construction sites, generic stock handshakes, and AI-looking gradients.
- **Iconography:** one outline set at a 1.5px stroke (VTEX `store-icons` where possible). No mixed PNG icons.

---

## 5. Voice

- Short, factual, specific: "Delivered in 2–3 working days", not "Unbeatable deals!".
- German-market truthful: EUR, VAT-inclusive and VAT-exclusive labelling for trade, and no "$50" thresholds.
- No exclamation marks in UI copy.
- Section titles say what the customer gets: "Coffee, done properly", "New in kitchen appliances", "Your reorder list". Avoid "What's trending" and "Popular Picks".

**Language decision (required):** a German retailer storefront in English with German product names is inconsistent.

- Recommended: `de-DE` as the default locale with an English toggle (the `locale-switcher` app is already a dependency), so an international audience can still follow the demo.
- Minimum: keep English UI, but clean the catalog-facing labels (facets, specification names) in one language.

---

## 6. The commercial story the homepage tells

1. **Who we are and what we promise.** Hero plus service line.
2. **Find what you came for.** Departments that actually exist.
3. **What is worth buying now.** A real promotion, with real discounts.
4. **Why us.** Brands, delivery, marketplace breadth, trade terms.
5. **Inspiration.** One editorial block tied to a category (coffee or kitchen).
6. **For trade customers.** Quick order, quotes, organization signup: the B2B capability as a benefit.

Each section maps to a step in the buying journey. Anything that does not is removed (see [PAGE_REDESIGN_SPECIFICATIONS.md](PAGE_REDESIGN_SPECIFICATIONS.md)).

---

## 7. What "premium" does not mean here

- Not more animation, carousels or gradients.
- Not dark mode or glassmorphism.
- Not bigger banners. On mobile the hero shrinks, it does not grow.
- Not fake social proof (invented review counts, "1,234 people viewing").

Premium here comes from consistency, restraint and data that is true.
