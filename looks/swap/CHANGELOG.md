# Osysharp.Shop.Looks.Swap — changes

## 1.0.0
- Grouped by code (`osy restructure`): every component is in a file of its own, named after it, and the layout is
  locked (`layout "Osysharp.Shop.Looks.Swap" members;`). `model/look.osy` is `model/Swap.osy`, after the look it declares.
- The parts only the look itself draws are `internal`: `SwapCard`, `SwapGallery`, `SwapGalleryPhoto`, `SwapSecondPhoto`, `SwapSectionHead`, `SwapSizeChip`, `SwapSpecLine`, `SwapTag`.
  A store never wrote them — it draws the contracts (`ShopFrame`, `FrontPage`, `Hero`, …) and the look answers.
  Nothing else changes: every contract design and the look's own block keep their names.
