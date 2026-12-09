# Osysharp.Shop.Looks.Drop

**A look for shops: draws `Osysharp.Site.Looks` and `Osysharp.Shop.Looks`.** Its own design of all seven parts of a store (the frame and the pages) and of the hero, the footer's words and the product row; the other block types fall back to the shop kit's plain designs, in this look's theme. Its own block: “Every piece”.

A **look** for a shop — "the drop". Black, white type, Anton set at poster size in capitals, Geist for everything a customer reads and Geist Mono for labels and prices, a ticker across the top, and one accent — signal orange. The catalogue is the front page.

Install it in a store beside other looks, and the people who run the store pick it per version of the site at the page
desk (`/staff/pages`): drafted, previewed as a whole site, switched on a date. Orders, stock, customers and everything
staff arranged stay put — Drop redraws the same words and photographs in its own design.

![The Vall store's front page in Drop, wide](docs/front-wide.jpg)
![A piece's page in Drop, on a phone](docs/piece-phone.jpg)

- **The frame:** the kit's MarqueeShell — a ticker, the name and the shelves at poster size; the menu (`SiteMenu("menu", …)`), the strip across the top (`Region("announcement")`)
  and the footer's words (`Region("footer")`), each staff's to arrange, under the names every look uses — so what staff
  arranged comes along whichever look the store wears.
- **The pages:** the front page (a region of blocks), a listing, the grid, a piece's page, and a "not here".
- **Its designs of the block types:** the hero (the title and a count of the pieces), the product row, and the footer's words. A type it has no design of is drawn in the shop kit's plain design.
- **Its own block:** Every piece — the whole catalogue as one grid — drawn only while a version wears Drop; the desk lists it before a switch to another look.
- **Its theme and fonts:** the palette, type scale, radii and motion, served only while the store wears Drop
  (`:root[data-look="drop"]`); Anton, Geist, Geist Mono, registered in this kit's `osyrin.lock` and shipped with the store that installs it.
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
| `DropFrame` | the `ShopFrame` contract |
| `DropFront` | the `FrontPage` contract |
| `DropListing` | the `ListingPage` contract |
| `DropGrid` | the `ProductGrid` contract |
| `DropProductPage` | the `ProductPage` contract |
| `DropNotFound` | the `NotFound` contract |
| `DropSection` | the `ShopSection` contract |
| `DropHero` | the `Hero` contract |
| `DropProductRow` | the `ProductRow` contract |
| `DropFooterWords` | the `FooterWords` contract |
| `DropEveryPiece` | its own block, “Every piece” |

## Examples

Taken from this package's own tests, which compile and run on every release, and from its reference page, whose examples are compiled when the site is built.

```osy
[Test]
void the_looks_bag_button_opens_the_stores_bag_page() {
  Ui.Visit("/");
  Assert.Visible("Decks, pressed in small runs");
  Ui.Click("Bag");
  Assert.OnPage("/bag");
  Assert.Visible("Your bag — decks, pressed in small runs");
}
```

From [`tests/bag.test.osy`](tests/bag.test.osy).

```osy
app Linen {
  use Osysharp.Ui;
  use Osysharp.Storage;
  use Osysharp.Blocks;
  use Osysharp.Shop@2 { egress "api.resend.com"; secret "ResendApiKey"; }
  use Osysharp.Resend@1 { egress "api.resend.com"; }
  use Osysharp.PageBuilder@2;
  use Osysharp.Site.Looks@0;
  model "model/**/*.osy";
}

using Osysharp.Shop;
using Osysharp.Shop.Looks;

app.Look = Linen;

[Layout]
[AllowAnonymous]
component Shop() { render { ShopFrame { Outlet(retain: 8); } } }

[Route("/")]
[Layout(Shop)]
[AllowAnonymous]
component Home() { render { FrontPage(); } }

[Route("/shop")]
[Layout(Shop)]
[AllowAnonymous]
component Catalogue() { render { ShopSearchPage(); } }

[Route("/p/{slug}")]
[Layout(Shop)]
[AllowAnonymous]
component Piece(string slug) {
  live var product = Product.Include(p => p.Images).Include(p => p.Variants).SingleOrDefault(p => p.Slug == slug);
  render { ProductPage(product, note: "Free returns within 30 days."); }
}

[Route("/account")]
[Layout(Shop)]
component AccountPage() { render { ShopSection { ShopAccountPanel(); } } }
```

From [the reference page](https://osysharp.com/reference/ui/building-a-look/).

```osy
namespace MyStore.Looks.Linen;

/// Undyed linen, ink-blue words, one rust accent for the thing to press.
look Linen {
  Label = "Linen";
  Theme = LinenTheme;
}

theme LinenTheme {
  Colors {
    Bg            = "#F6F2EA";
    OnBg          = "#1D2A3A";
    Surface       = "#EDE6DA";
    OnSurface     = "#1D2A3A";
    Border        = "#D9D0C1";
    TextMuted     = "#6B6A66";
    TextSecondary = "#3E4652";
    Primary       = Palette.From("#A2472B");
    OnPrimary     = "#FFFFFF";
    OnImage       = "#FFFFFF";
  }
  Font {
    Display = "\"Fraunces\", Georgia, serif";
    Sans    = "\"Hanken Grotesk\", system-ui, sans-serif";
  }
  FontSize { Mega = "clamp(48px, 7vw, 112px)"; Title = "26px"; Body = "15px"; }
  Radius { Card = "6px"; Md = "6px"; }
}
```

From [the reference page](https://osysharp.com/reference/ui/building-a-look/).

## Learn more

- [The Osysharp.Shop.Looks.Drop reference](https://osysharp.com/reference/ui/building-a-look/)
- [Osysharp.Shop.Looks.Drop in the package catalogue](https://osysharp.com/packages/#osysharp-shop-looks-drop)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE). Third-party components keep their own terms: see [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
