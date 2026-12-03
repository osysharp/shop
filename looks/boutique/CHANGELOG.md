# Osysharp.Shop.Looks.Boutique — changes

## 1.0.0
- Grouped by code (`osy restructure`): every component is in a file of its own, named after it, and the layout is
  locked (`layout "Osysharp.Shop.Looks.Boutique" members;`). `model/look.osy` is `model/Boutique.osy`, after the look it declares.
- The parts only the look itself draws are `internal`: `BoutiqueBag`, `BoutiqueCard`, `BoutiqueGallery`, `BoutiqueGalleryPhoto`, `BoutiquePill`, `BoutiqueRounded`, `BoutiqueSecondPhoto`, `BoutiqueSectionHead`, `BoutiqueShelfTile`, `BoutiqueSizeChip`, `BoutiqueSpecLine`, `BoutiqueTag`.
  A store never wrote them — it draws the contracts (`ShopFrame`, `FrontPage`, `Hero`, …) and the look answers.
  Every contract design keeps its name.
- `BoutiqueShelfPhoto(…)` is `BoutiqueShelfCover(…)`: it picks the cover a shelf shows, as rail's `RailShelfCover` does. It is `internal` and in a file of its own:
  only the look's shelves read it.
