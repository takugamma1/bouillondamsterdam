# Bouillon d’Amsterdam: La boutique (Shopify Horizon)

Shopify **Horizon 4.3.0**, set up as a small merch shop. Layout, spacing and copy follow the “Bouillon Merch Shop v2” HTML template; colours, paper, red gradient, curves and lettering follow [bouillondamsterdam.nl](https://www.bouillondamsterdam.nl).

No theme files were changed or added: only the theme’s own sections, blocks and settings (`config/settings_data.json`, `templates/*.json`, `sections/*-group.json`) and wording in `locales/nl.json` and `locales/en.default.json`.

The one exception to “settings only” is a few short rules in the theme editor’s own **Custom CSS** boxes, because Horizon has no setting for them: the hero text is centred on phones (it is left on desktop), the hero and footer texts line up with the logo on very wide screens, and the language switcher in the header shows a flag (Dutch flag on the Dutch shop, British flag on the English one), the desktop header shows only the first menu item, and the curved edges of the hero and footer are cut out of the sections.

**This branch (`main`) is connected to the live theme. Every push goes live.**

## Pages

| Page | File | What is on it |
| --- | --- | --- |
| Home | `templates/index.json` | Hero, three category tiles, “À la carte” grid (first 12 products) |
| All products | `templates/collection.json` | Category buttons and every product |
| Categories | `templates/collection.kleding.json`, `.a-table.json`, `.snuisterijen.json` | Same page with that category button filled in |
| Product | `templates/product.json` | Photos, size or colour, quantity, “In mandje”, delivery lines |
| Header, footer | `sections/header-group.json`, `sections/footer-group.json` | Logo, Shop, language, cart; both restaurant addresses on red paper |

## Brand settings

| Brand element | Where |
| --- | --- |
| Bordeaux `#5C0018`, white, soft pink `#EBDDE1` for thin lines | Theme settings › Colours |
| Wide lettering | Anybody 400 / 600 / 700, the closest font Shopify offers to the restaurant’s Transducer |
| Curved edges | no picture: cut out of the hero and footer with Custom CSS |
| Red paper gradient | `bda-bordeaux-paper.jpg` with the theme’s gradient overlay |
| Rounding | Photos 14, product photo 18, buttons 12, size buttons 10, category buttons fully round |

## Category pictures

`bda-categorie-kleding.jpg`, `bda-categorie-a-table.jpg` and `bda-categorie-snuisterijen.jpg` are one series: one product on a clean white table with the thin bordeaux line of the restaurant’s own table paper. The line sits at the same height in all three, so it runs through the row. Keep new ones 3:2 (1800 × 1200), product in the middle, line 98 px from the bottom.

## Needed in Shopify admin

- **Content › Files**: all `bda-*` images under exactly these names.
- **Collections**: `all` (À la carte, sorted by hand), `kleding`, `a-table`, `snuisterijen`. The last three use the theme template with the same name.
- **Colour bubbles**: the option “Kleur” of a product must be linked to Shopify’s “Color” (product page in the admin, link icon beside the option). The bubble takes its colour from there: Bordeaux `#5C0018`, Noir `#1D1B1B`, Beige `#DED0BB`.
- **Menu** `main-menu`: Shop (`/collections/all`), Kleding, À table, Snuisterijen. Desktop shows only the first item (Shop); phones show the whole menu, with the language flag, in the drawer.
- **Languages**: Dutch is the default. English is published too (Shopify’s free app Translate & Adapt); visitors switch with the flag in the header, or in the menu on phones. Texts in the JSON files are Dutch; English versions are stored in Shopify’s translations, not in this repo.
- **Customer accounts**: “Show sign-in links” is off, so there is no login in the header.
- **Policies**: the footer links to the privacy policy. The “Voorwaarden” link is in the footer but hidden, because the terms of service are still empty (Settings › Policies). Fill them in, then switch the text block “terms” back on in the theme editor.

When the number of products in a category changes, update “Bekijk 6 →” on the home page tiles by hand.
