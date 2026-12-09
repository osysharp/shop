# Osysharp.Shop.Looks.Boutique

**A look for shops: draws `Osysharp.Site.Looks` and `Osysharp.Shop.Looks`.** Its own design of all seven parts of a store (the frame and the pages) and of the hero, the product row and the shelves; the other block types fall back to the shop kit's plain designs, in this look's theme.

A **look** for a shop — "the boutique". A powder-blue ground, navy type, Fraunces — a soft serif with a little wobble — for display, round corners, and one accent, tomato red. The front page says hello beside two staggered photographs; the bag slides in from the side, always one tap away.

Install it in a store beside other looks, and the people who run the store pick it per version of the site at the page
desk (`/staff/pages`): drafted, previewed as a whole site, switched on a date. Orders, stock, customers and everything
staff arranged stay put — Boutique redraws the same words and photographs in its own design.

![The Vall store's front page in Boutique, wide](docs/front-wide.jpg)
![A piece's page in Boutique, on a phone](docs/piece-phone.jpg)

- **The frame:** the kit's StorefrontShell — the shelves across the top with their sub-shelves in a panel, and the sliding bag; the menu (`SiteMenu("menu", …)`), the strip across the top (`Region("announcement")`)
  and the footer's words (`Region("footer")`), each staff's to arrange, under the names every look uses — so what staff
  arranged comes along whichever look the store wears.
- **The pages:** the front page (a region of blocks), a listing, the grid, a piece's page, and a "not here".
- **Its designs of the block types:** the hero (with its second photograph), the product row and the shelves as rounded tiles. A type it has no design of is drawn in the shop kit's plain design.
- **Its theme and fonts:** the palette, type scale, radii and motion, served only while the store wears Boutique
  (`:root[data-look="boutique"]`); Fraunces, Hanken Grotesk, registered in this kit's `osyrin.lock` and shipped with the store that installs it.
- **Whatever the visitor's system is set to:** every colour the shop kit and its add-ons paint with is the look's own —
  raised panels and wells (`Elevated`, `Sunken`) and the four statuses included — so a visitor in dark mode sees the
  look as it was designed, not the platform's dark menus inside it. `osy kit tokens --app` lists nothing left at the floor.
- **The store's name** in the wordmark and the footer's sign-off is the shop's own (`ShopSettings.Name`, set at the desk).

It draws the general site contract (`Osysharp.Site.Looks`) and the shop's (`Osysharp.Shop.Looks`), with exactly their
parameters — the compiler checks each design like a class against an interface. It carries **no data and no logic** and
needs no egress and no secret: it reads what a store's page reads, as the visitor. Its default front page names the
Vall fashion catalogue's photographs (`/_osy/files/public/products/…`); staff replace them at the desk.

- Worn by the Vall fashion store, whose tests walk the store in every look at a phone's width and a wide screen's (`osy test --pixels`).
- `osy docs ui-looks` — looks, contracts, and switching a version's look.
- `osy docs ui-building-a-look` — building a look of your own, from an empty kit.

## Its parts, by name

A store never writes these: it draws the contracts, and the look in force answers with its design. They are
public so the compiler can check each against its contract; every other part (the card, the gallery, the size chips…)
is internal to the look.

| Part | Draws |
|---|---|
| `BoutiqueFrame` | the `ShopFrame` contract |
| `BoutiqueFront` | the `FrontPage` contract |
| `BoutiqueListing` | the `ListingPage` contract |
| `BoutiqueGrid` | the `ProductGrid` contract |
| `BoutiqueProductPage` | the `ProductPage` contract |
| `BoutiqueNotFound` | the `NotFound` contract |
| `BoutiqueSection` | the `ShopSection` contract |
| `BoutiqueHero` | the `Hero` contract |
| `BoutiqueProductRow` | the `ProductRow` contract |
| `BoutiqueShelves` | the `CategoryTiles` contract |

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.Shop;

[Test(Window)]
void the_looks_check_out_opens_the_stores_checkout_page() {
  runas (new Visitor { Id = "v-boutique" }) {
    Assert.Equal("", MyBag.Put(Variant.Single(), 1));
    Ui.Visit("/");
    Ui.Click("Bag, 1 item(s)");                       // the shell's bag button: its words, and how many
    Ui.Click("Check out");
    Assert.OnPage("/checkout");
    Assert.Visible("Checkout — shoes made to last");
  }
}
```

From [`tests/checkout.test.osy`](tests/checkout.test.osy).

## Learn more

- [Osysharp.Shop.Looks.Boutique in the package catalogue](https://osysharp.com/packages/#osysharp-shop-looks-boutique)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE). Third-party components keep their own terms: see [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
