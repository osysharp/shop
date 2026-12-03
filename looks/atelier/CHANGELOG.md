# Osysharp.Shop.Looks.Atelier — changes

## 1.0.0
- Grouped by code (`osy restructure`): every component is in a file of its own, named after it, and the layout is
  locked (`layout "Osysharp.Shop.Looks.Atelier" members;`). `model/look.osy` is `model/Atelier.osy`, after the look it declares.
- The parts only the look itself draws are `internal`: `AtelierCard`, `AtelierGallery`, `AtelierGalleryPhoto`, `AtelierHeroLink`, `AtelierSecondPhoto`, `AtelierSectionHead`, `AtelierShelfPhoto`, `AtelierShelfTile`, `AtelierSizeChip`, `AtelierSpecLine`, `AtelierTag`.
  A store never wrote them — it draws the contracts (`ShopFrame`, `FrontPage`, `Hero`, …) and the look answers.
  Every contract design keeps its name.
- `ShelfPhoto(…)` is `AtelierShelfCover(…)`: it picks the cover a shelf shows, as rail's `RailShelfCover` does. It is `internal` and in a file of its own:
  only the look's shelves read it.
