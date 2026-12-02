# Osysharp.Shop.Agents — changes

## 3.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ProductToDescribe` → `WriteDescription.ProductToDescribe` (a class)
  - `WrittenDescription` → `WriteDescription.WrittenDescription` (a class)
- `WriterName()`, `Listed()` and `ProductFacts(…)` are private members of `AgentDescriptionWriter` (`AgentName()`, `Listed()`,
  `ProductFacts(…)`): only the writer uses them.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Shop.Agents@3;`, then the calls above.
