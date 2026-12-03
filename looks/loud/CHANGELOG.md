# Osysharp.Shop.Looks.Loud — changes

## 1.0.0
- Grouped by code (`osy restructure`): every component is in a file of its own, named after it, and the layout is
  locked (`layout "Osysharp.Shop.Looks.Loud" members;`). `model/look.osy` is `model/Loud.osy`, after the look it declares.
- The parts only the look itself draws are `internal`: `LoudCard`, `LoudGallery`, `LoudGalleryPhoto`, `LoudSecondPhoto`, `LoudSectionHead`, `LoudSizeChip`, `LoudSpecLine`, `LoudTag`.
  A store never wrote them — it draws the contracts (`ShopFrame`, `FrontPage`, `Hero`, …) and the look answers.
  Nothing else changes: every contract design and the look's own block keep their names.
