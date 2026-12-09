# Osysharp.Shop.Discounts

Discount codes for [Osysharp.Shop](https://osyrin.com/templates/kits/shop/): percent off, an amount off, or free delivery, with a minimum spend, an end
date, a limit in all and a limit per customer. An add-on — list it, put the code field in your checkout and the list on
your desk, and the shop prices every code with the basket.

- **A field at the checkout** — `CheckoutCode(onChange)`. Typed codes are normalised (case and spaces do not
  matter); a code that is unknown, ended, not yet valid, used up or under its minimum spend says which. Shown only
  while the shop has a code running.
- **Priced with the basket, every time** — a code is checked again whenever the checkout or the order is priced, so a
  code that ran out between the bag and the order takes nothing off rather than something it no longer may.
- **Limits** — in all (`MaxUses`) and per customer (`MaxPerCustomer`). A guest's email is known only when the order is
  placed, so a guest who has had their uses is told then, BEFORE anything is priced: an order is never placed at a total
  the customer has not seen.
- **Counted once used** — the order keeps the code as one of its adjustments, the code's `Uses` goes up, and a
  reservation called off gives its use back.
- **Codes nobody can list** — a code is looked up by its keyed fingerprint (`Security.Fingerprint`); the code itself is
  readable by staff alone, and who used it is counted by a fingerprint of their email.
- **In a currency the shop sells in besides its own** — an amount off is a promise in ONE currency ("100 kr off" on a
  flyer is 100 kr, not a figure converted at each day's rate), so an amount-off code applies in a sold currency only
  once staff give it an amount there (`DiscountCode.SetAmountIn`, the desk's "Other currencies…"); until then a shopper buying
  in it is told which currencies it is for. A percent and a free delivery apply in any currency; their minimum spend is
  the one set for the currency, else the shop's converted at the day's rate — a threshold, so to the cent.
- **The desk** — `DeskDiscountCodes()`: every code with what it gives and how often it was used, start and stop, and a
  form for a new one.

## Use it

```osy
// app.osy
use Osysharp.Shop@4 { egress "api.resend.com"; secret "ResendApiKey"; }
use Osysharp.Resend@1 { egress "api.resend.com"; }
use Osysharp.Shop.Discounts@1;
```

That `use` line is all: the shop finds the add-on (`DiscountCodes`) and prices every basket with it.

```osy
// the checkout: re-price when a code is applied or removed
CheckoutCode(Offer);
```

Staff make codes on the kit's own page, `/staff/codes` (`DiscountCodesPage`), which stands in the store's staff frame
(`WorkspaceShell`) and its navigation (`[Nav]`); the desk's "Issue a gift card" points to it too (the shop's
`GiftCardGoodwill` slot). The panel itself is `DeskDiscountCodes()`, for a page of your own.

From code: `DiscountCode.Issue(code, label, kind, value, minSpend, startsOn, endsOn, maxUses, maxPerCustomer)` (staff),
`DiscountCode.Apply(code)`, `BagCode.OnMyBag()`, `applied.TakeOff()`, `DiscountCode.AnyRunning()`.

A card payment through Stripe carries the discount as a coupon on Stripe's page, so the customer sees the same total
there. The discount is kept on the order and the invoice as an adjustment, and the VAT inside the price is worked out
on what was actually paid.

## How it is built

It is an ordinary `IShopAddOn`: `Adjust(basket)` gives what comes off and `Refuses(basket)` refuses a basket that may not
be ordered as it is. The uses are counted by two `[On]` handlers of the shop's events — `OrderPlaced` counts them,
`OrderCancelled` gives them back. Loyalty points, gift cards or a bundle price are
built the same way, in a kit of their own.

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.Identity;
using Osysharp.Shop.Discounts;
using Osysharp.Shop;
using Osysharp.Workflow;

[Test(Shop)]
void a_code_takes_its_share_off_and_is_counted_once_used() {
  runas (new Visitor { Id = "v-1" }) {
    runas (Desk) { DiscountCode.Issue("summer10", "Summer sale", DiscountKind.Percent, 10m, 0m, null, null, null, null); }
    Beans("v-1", 2);
    Assert.Equal("Summer sale", DiscountCode.Apply(" Summer10 "));          // case and spaces do not matter
    var quote = ShopCheckout.Quote("flat", "SE");
    Assert.Equal(40m, quote.Discount);
    Assert.Equal(400m - 40m + 49m, quote.Total);
    var reference = Order("v-1");
    runas (Desk) {
      var d = DiscountCode.Single();
      Assert.Equal(1, d.Uses);
      Assert.Equal(reference, DiscountUse.Single().Order.Reference);
      Assert.Equal("Summer sale", Order.Single(o => o.Reference == reference).Adjustments.Single().Label);
    }
  }
}
```

From [`tests/codes.test.osy`](tests/codes.test.osy).

```osy
using Osysharp.Shop.Discounts;
using Osysharp.Shop;
using Osysharp.Workflow;

[Test(Shop)]
void an_amount_off_applies_in_euros_only_once_it_has_a_euro_amount() {
  TwoBagsInEuros("v-eur-amount");
  runas (Desk) { DiscountCode.Issue("TENOFF", "Ten off", DiscountKind.Amount, 100m, 0m, null, null, null, null); }
  runas (new Visitor { Id = "v-eur-amount" }) {
    Assert.Equal(35.90m, ShopCheckout.Quote("collect", "").Goods);
    Assert.Equal("That code is for orders in SEK.", Assert.Throws<Exception>(() => DiscountCode.Apply("tenoff")).Message);
  }
  runas (Desk) { DiscountCode.Single().SetAmountIn("EUR", 10m, 0m); }
  runas (new Visitor { Id = "v-eur-amount" }) {
    Assert.Equal("Ten off", DiscountCode.Apply("tenoff"));
    var quote = ShopCheckout.Quote("collect", "");
    Assert.Equal("EUR", quote.Currency);
    Assert.Equal(10m, quote.Discount);                      // €10 — never 100 converted
    Assert.Equal(25.90m, quote.Total);
  }
}
```

From [`tests/currencies.test.osy`](tests/currencies.test.osy).

```osy
using Osysharp.Identity;
using Osysharp.Shop.Discounts;
using Osysharp.Shop;
using Osysharp.Workflow;

[Test(Shop)]
void a_code_nobody_made_or_out_of_its_rules_is_refused_with_why() {
  runas (new Visitor { Id = "v-2" }) {
    runas (Desk) {
      DiscountCode.Issue("BIG50", "Big spenders", DiscountKind.Amount, 50m, 1000m, null, null, null, null);
      var ended = DiscountCode.Issue("GONE", "Old sale", DiscountKind.Percent, 20m, 0m, null, DateOnly.FromDateTime(DateTime.UtcNow).AddDays(-2), null, null);
    }
    Beans("v-2", 1);
    Assert.Contains("not one of ours", Assert.Throws<Exception>(() => DiscountCode.Apply("NOPE")).Message);
    Assert.Contains("spend of", Assert.Throws<Exception>(() => DiscountCode.Apply("big50")).Message);
    Assert.Contains("ended", Assert.Throws<Exception>(() => DiscountCode.Apply("gone")).Message);
  }
}
```

From [`tests/codes.test.osy`](tests/codes.test.osy).

## Learn more

- [Osysharp.Shop.Discounts in the package catalogue](https://osysharp.com/packages/#osysharp-shop-discounts)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
