# Osysharp.Shop.BankIdAgeCheck — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `BirthDateOfPersonalNumber(…)` → `BankIdAgeCheck.BirthDateOfPersonalNumber(…)`
- No longer public, so a project cannot call them: `BankIdFailed(…)`, `BankIdWaiting(…)`, `LuhnHolds(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Shop.BankIdAgeCheck@1;`, then the calls above.
