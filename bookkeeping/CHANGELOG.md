# Osysharp.Shop.Bookkeeping — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `Accounts()` → `BookkeepingAccounts.Current()`
  - `CsvLink(…)` → `Books.CsvLink(…)`
  - `CsvText(…)` → `Books.CsvText(…)`
  - `PayoutVerifications(…)` → `Books.PayoutVerifications(…)`
  - `Pc8(…)` → `Books.Pc8(…)`
  - `Reconciliation(…)` → `Books.Reconciliation(…)`
  - `SieLink(…)` → `Books.SieLink(…)`
  - `SieText(…)` → `Books.SieText(…)`
  - `VatReport(…)` → `Books.VatReport(…)`
  - `Verifications(…)` → `Books.Verifications(…)`
- No longer public, so a project cannot call them: `Amount(…)`, `Balance(…)`, `CardOwes(…)`, `CardRateOf(…)`, `CardShopMoney(…)`, `Csv(…)`, `ForeignCredit(…)`, `ForeignSale(…)`, `InOtherCurrency(…)`, `InvoicePaid(…)`, `MoneyAccount(…)`, `Post(…)`, `Quoted(…)`, `RateOf(…)`, `RateText(…)`, `ReissuedCard(…)`, `SalesAccount(…)`, `SinglePurposeSales(…)`, `VatAccount(…)`, `VatLineFor(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Shop.Bookkeeping@1;`, then the calls above.
