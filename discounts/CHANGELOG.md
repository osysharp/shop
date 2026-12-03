# Osysharp.Shop.Discounts — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ApplyCode(…)` → `DiscountCode.Apply(…)`
  - `BagCodes()` → `BagCode.OnMyBag()`
  - `CodeDates(d)` → `d.Dates()`
  - `CodeGives(d, …)` → `d.Gives(…)`
  - `CodesRunning()` → `DiscountCode.AnyRunning()`
  - `CreateCode(…)` → `DiscountCode.Issue(…)`
  - `GiveCode(…)` → `DiscountCode.GiveTo(…)`
  - `RemoveCode(applied)` → `applied.TakeOff()`
  - `SetCodeAmountIn(d, …)` → `d.SetAmountIn(…)`
  - `UnusableAt(d, …)` → `d.UnusableAt(…)`
  - `UnusableIn(d, …)` → `d.UnusableIn(…)`
- No longer public, so a project cannot call them: `AmountIn(…)`, `ApplyCodeOn(…)`, `CodeCurrencies(…)`, `CountTheCodes(…)`, `GiveTheCodesBack(…)`, `GivenToAnother(…)`, `Normal(…)`, `Unusable(…)`, `UsedUp(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Shop.Discounts@1;`, then the calls above.
