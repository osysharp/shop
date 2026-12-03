# Osysharp.Shop.Looks.Studio — changes

## 1.0.0
- Grouped by code (`osy restructure`): every component is in a file of its own, named after it, and the layout is
  locked (`layout "Osysharp.Shop.Looks.Studio" members;`). `model/look.osy` is `model/Studio.osy`, after the look it declares.
- The parts only the look itself draws are `internal`: `StudioCard`, `StudioGallery`, `StudioGalleryPhoto`, `StudioPill`, `StudioSecondPhoto`, `StudioSectionHead`, `StudioSizeChip`, `StudioSpecLine`, `StudioTag`, `StudioTwoAcross`.
  A store never wrote them — it draws the contracts (`ShopFrame`, `FrontPage`, `Hero`, …) and the look answers.
  Every contract design keeps its name.
- `StudioArtSlug(path)` is a member of `StudioFrame`, the one part that reads it.
