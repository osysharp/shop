# Osysharp.Shop.Looks.Rail — changes

## 1.0.0
- Grouped by code (`osy restructure`): every component is in a file of its own, named after it, and the layout is
  locked (`layout "Osysharp.Shop.Looks.Rail" members;`). `model/look.osy` is `model/Rail.osy`, after the look it declares.
- The parts only the look itself draws are `internal`: `RailBag`, `RailCard`, `RailGallery`, `RailGalleryPhoto`, `RailPill`, `RailPinned`, `RailPriceTag`, `RailSecondPhoto`, `RailSectionHead`, `RailShelfTile`, `RailSizeChip`, `RailSpecLine`, `RailStep`, `RailTag`.
  A store never wrote them — it draws the contracts (`ShopFrame`, `FrontPage`, `Hero`, …) and the look answers.
  Every contract design keeps its name, and so does the look's own block.
- `RailShelfCover(…)`, which picks a shelf's photograph for the shelves, is `internal` and in a file of its own: only the look reads it.
