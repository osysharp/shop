# Osysharp.Shop.Looks.Fitting — changes

## 1.0.0
- Grouped by code (`osy restructure`): every component is in a file of its own, named after it, and the layout is
  locked (`layout "Osysharp.Shop.Looks.Fitting" members;`). `model/look.osy` is `model/Fitting.osy`, after the look it declares.
- The parts only the look itself draws are `internal`: `FittingCard`, `FittingGallery`, `FittingGalleryPhoto`, `FittingPill`, `FittingSecondPhoto`, `FittingSectionHead`, `FittingSizeChip`, `FittingSpecLine`, `FittingTag`, `FittingTwoAcross`.
  A store never wrote them — it draws the contracts (`ShopFrame`, `FrontPage`, `Hero`, …) and the look answers.
  Every contract design keeps its name. The look has no block of its own.
- One public name moves: `FittingArtSlug(path)` → `FittingFrame.ArtSlug(path)`, a member of the one part that reads it.
