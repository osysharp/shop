# Osysharp.Shop.Reviews — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ApproveReview(review)` → `review.Approve()`
  - `BoughtIt(…)` → `ProductReview.CallerHasBought(…)`
  - `HideReview(review, …)` → `review.Hide(…)`
  - `HasBought` (a policy) → `ProductReview.HasBought`
  - `MyReview(…)` → `ProductReview.Mine(…)`
  - `PublishedReviews(…)` → `ProductReview.PublishedFor(…)`
  - `ReviewSummary` → `ProductReview.Summary` (a class)
  - `ReviewSummaryOf(…)` → `ProductReview.SummaryOf(…)`
  - `ReviewsGoLiveAtOnce()` → `ReviewSettings.GoLiveAtOnce()`
  - `ReviseReview(review, …)` → `review.Revise(…)`
  - `SetReviewsGoLiveAtOnce(…)` → `ReviewSettings.SetGoLiveAtOnce(…)`
  - `WriteReview(…)` → `ProductReview.Write(…)`
- No longer public, so a project cannot call them: `ReviewProblem(…)`, `Reword(…)`, `SignatureOf(…)`. They are the package's own now.
- No longer public, so a project cannot name it: the class `RatingTotals`. It is `ProductReview`'s own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Shop.Reviews@1;`, then the calls above.
