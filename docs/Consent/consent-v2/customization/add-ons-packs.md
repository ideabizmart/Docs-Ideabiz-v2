# Add-ons and packs

Two ways to extend a subscription offer: **add-ons** the customer can tick, and **pack codes** that preselect a subscription, add-ons, or both.

## Add-ons

An add-on is an extra the customer can take with a subscription.

- Add-ons are available to apps registered on **IdeaBiz**. Ideamart apps do not have add-ons.
- Each add-on is **its own IdeaBiz subscription**. It has its own IdeaBiz service id, a price, and is either **recurring** (daily, weekly or monthly) or **one-time**.
- An add-on is offered with **every subscription** of your app, or **only with selected ones**.
- On the subscription page, the customer ticks add-ons under the subscription they chose. An add-on box hides when the customer picks a subscription it does not go with. Anything that does not apply, or does not exist, is dropped on our side.

!!! warning "Add-ons are recorded only"
    The customer's choice is saved with the journey and reported to you. **Nothing is subscribed or charged for an add-on yet.** Use the `addons` list in the [native notification](../notifications.md#native-notification-format) to fulfil them yourself. Linking add-ons to the subscription and payment step is planned for later.

## Packs and pack codes

A **pack** is a code that selects a subscription, add-ons, or both.

!!! note
    Not to be confused with a *subscription pack*, which is the thing the customer subscribes to and what the `?pack=` parameter selects. Here, a **subscription** is that, and a **pack** is the code that points at one.

| Setting | Notes |
|---------|-------|
| Code | 2 to 32 letters or digits (also `_` and `-`), upper-case, unique within your app. |
| Subscription | One of your subscriptions, or "keep the customer's choice". |
| Add-ons | Any of your add-ons. |
| Expiry | Optional date. The code stops working at the end of that day. |
| Usable count | Optional. The number of **completed** journeys that used the code. |

### How a pack reaches a journey

1. **The customer types it.** With **Customers can enter a pack code** switched on for your app, the subscription page shows "Have a pack code?". A good code selects its subscription and add-ons. A wrong, expired or used-up code shows an error. A journey gets 10 tries per hour.
2. **A pre-filled link carries it.** Use `offer.bundleCode` when you [create the link](variants-prefilled-links.md#creating-links-from-your-own-system). It is applied once, only while the journey has no choice of its own, with the same checks.
3. **A link preselects directly.** A link can also preselect a subscription or add-ons without a pack code.

A pack's subscription is honoured even when the customer is not allowed to change subscription. If the customer then picks a different subscription, the code is dropped. The customer can always change what was preselected.

## What you receive

In the native notification:

```json
"addons": [ { "code": "MUSIC", "name": "Music", "kind": "RECURRING", "billing_period": "MONTHLY",
              "price": 50.0, "currency": "LKR", "ideabiz_service_id": "h1" } ],
"pack_code": "JUNE50"
```

The reference on a pre-filled link comes back as `merchant_ref`.

## Set up

- Create your add-ons and packs in your account portal (or supply them during onboarding), with the IdeaBiz subscription id for each add-on and which subscriptions they go with.
- Decide whether customers may enter pack codes themselves.
