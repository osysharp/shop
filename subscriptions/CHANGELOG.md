# Osysharp.Shop.Subscriptions — changes

## 1.0.0
- What works on one subscription is a member of it: `sub.Pause()`, `sub.Resume()`, `sub.Cancel(atPeriodEnd)`, `sub.Keep()`,
  `sub.ChangePlan(…)`, `sub.AskAbout(…)`, `sub.Notify(…)`, `sub.Standing()`. Starting one is `Subscription.Subscribe(…)`, and
  what a customer holds is `Subscription.EntitlementsOf(customer)` / `Subscription.IsEntitled(customer, key)`. A plan's prices
  are its own (`plan.Amount(…)`, `plan.AmountIn(…)`), scheduling a price is `PlanPrice.Schedule(…)`, and the sign-up at
  the checkout is `SubscriptionSignUp.ChooseSubscription(…)`. `Subscription` is in three files: the root
  (`Subscription.osy`), `Subscription.Reading.osy` and `Subscription.Billing.osy`. Entities, enums and pages keep their names.
- Grouped into classes (`osy restructure`). Calls move:
  - `AddAddOn(sub, …)` → `sub.TakeAddOn(…)`
  - `AskAboutSubscription(sub, …)` → `sub.AskAbout(…)`
  - `BindTheSignUps(…)` → `SubscriptionSignUp.BindTheSignUps(…)`
  - `CancelSubscription(sub, …)` → `sub.Cancel(…)`
  - `ChangePlan(sub, …)` → `sub.ChangePlan(…)`
  - `ChooseSubscription(…)` → `SubscriptionSignUp.ChooseSubscription(…)`
  - `CurrencyMoveText(sub)` → `sub.CurrencyMoveText()`
  - `Entitlement` → `Subscription.Entitlement` (a class)
  - `EntitlementsOf(…)` → `Subscription.EntitlementsOf(…)`
  - `IsEntitled(…)` → `Subscription.IsEntitled(…)`
  - `KeepSubscription(sub)` → `sub.Keep()`
  - `LetTheSignUpsGo(…)` → `SubscriptionSignUp.LetTheSignUpsGo(…)`
  - `NoticeBody` → `Subscription.NoticeBody` (a class)
  - `NoticeEntitlement` → `Subscription.NoticeEntitlement` (a class)
  - `PauseSubscription(sub)` → `sub.Pause()`
  - `PayWithSaved(sub, …)` → `sub.PayWithSaved(…)`
  - `PlanAmount(plan, …)` → `plan.Amount(…)`
  - `PlanAmountIn(plan, …)` → `plan.AmountIn(…)`
  - `PlanGrant` → `SubscriptionPlan.Grant` (a class)
  - `PlanInput` → `SubscriptionPlan.Input` (a class)
  - `PlanStartingPrice` → `SubscriptionPlan.StartingPrice` (a class)
  - `PriceChange` → `PlanPrice.Change` (a class)
  - `RemoveAddOn(sub, …)` → `sub.DropAddOn(…)`
  - `ResumeSubscription(sub)` → `sub.Resume()`
  - `SchedulePrice(…)` → `PlanPrice.Schedule(…)`
  - `SchedulePriceIn(…)` → `PlanPrice.ScheduleIn(…)`
  - `StartWhatWasPaidFor(…)` → `SubscriptionSignUp.StartWhatWasPaidFor(…)`
  - `Subscribe(…)` → `Subscription.Subscribe(…)`
  - `SubscriptionStanding(sub)` → `sub.Standing()`
  - `UpsertPlan(…)` → `SubscriptionPlan.Define(…)`
- No longer public, the package's own: `AddItem(…)`, `ApplyCurrencyMove(…)`, `ApplyRequest(…)`, `Clip(…)`, `CurrencyWait(…)`, `Deliver(…)`, `KeptCardFor(…)`, `MoveSubscriptionsOutOf(…)`, `Notify(…)`, `OwnIn(…)`, `OwnOrNull(…)`, `PeriodAfter(…)`, `PeriodLeft(…)`, `PeriodTotal(…)`, `PlaceAsOrder(…)`, `PlaceLines(…)`, `PlanAmountAt(…)`, `PlanSoldEvery(…)`, `PriceBeforeMove(…)`, `PriceInForce(…)`, `Prorate(…)`, `PutPlanInBag(…)`, `RemoveLine(…)`, `RenewIfDue(…)`, `RenewalPrice(…)`, `RepriceSignUp(…)`, `RetryDays(…)`, `SettleIfOwed(…)`, `StartFromOrder(…)`, `SubscriberName(…)`, `SubscriptionMoveText(…)`, `SubscriptionPriceText(…)`. Renamed without a query verb: `AddAddOn` → `sub.TakeAddOn(…)`, `RemoveAddOn` → `sub.DropAddOn(…)`, `UpsertPlan` → `SubscriptionPlan.Define(…)`, `SchedulePrice` → `PlanPrice.Schedule(…)`, `SchedulePriceIn` → `PlanPrice.ScheduleIn(…)`; the published endpoints keep their names (`UpsertPlan`, `SchedulePrice`), `SubscriptionPriceChanger` and `SubscriptionCurrencyMoveMail` (components only the kit draws and sends).
- No longer public, so a project cannot name them: the classes `ChargeLine` and `PriceReach`. They are `Subscription`'s and `PlanPrice`'s own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Shop.Subscriptions@1;`, then the calls above.
