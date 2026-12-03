# Osysharp.Shop.Looks.Drop — changes

## 1.0.0
- Grouped by code (`osy restructure`): every component is in a file of its own, named after it, and the layout is
  locked (`layout "Osysharp.Shop.Looks.Drop" members;`). `model/look.osy` is `model/Drop.osy`, after the look it declares.
- The parts only the look itself draws are `internal`: `DropCard`, `DropGallery`, `DropGalleryPhoto`, `DropSecondPhoto`, `DropSectionHead`, `DropSizeChip`, `DropSpecLine`, `DropTag`.
  A store never wrote them — it draws the contracts (`ShopFrame`, `FrontPage`, `Hero`, …) and the look answers.
  Nothing else changes: every contract design and the look's own block keep their names.
