# How it works

You send the customer to one URL. We run whatever journey your app is configured for, and return the customer to you with a reference.

```
your site
   │  link
   ▼
https://consent.ideamart.io/v2/offer/{slug}
   │
   │  we handle: authentication (MSISDN detection, OTP,
   │  sign-in), consent, custom fields,
   │  subscription or charge, payment
   │
   ▼
your callback?ref=…&ext_ref=…&status=…
   │
   ├── we POST a notification to your endpoint   ← push
   └── you call the lookup API with either ref   ← pull (authoritative)
```

Three things to hold onto:

1. **The redirect parameters are a hint.** They tell you the journey finished and how, but they arrive through the browser.
2. **The notification is a convenience.** Delivery is at-least-once, so make your endpoint idempotent.
3. **The lookup API is the truth.** Confirm server-side before you deliver value.

## The journey is a list of steps

When a customer starts, we build the list of steps for that journey from your app's configuration. The list is fixed for that customer's session, so a configuration change you make later never disrupts a journey already in progress.

| Step | Included when |
|------|---------------|
| Security check | A fraud-prevention vendor is assigned to your app. |
| Number detection | The mobile number is Required for your app ([Authentication](customization/authentication.md)), or Optional with the number pre-filled or "go straight on without a number", and you did not supply a verified one. |
| Manual number entry | Detection failed, or your app always asks for the number plus an OTP. Has "Continue without a number" when the number is optional. |
| OTP | A typed number (a detected number needs no PIN). |
| Phone handoff (QR) | Your app requires mobile data and the customer opened the link on a desktop. |
| Forms and custom fields | Your app collects fields. |
| Sign-in | Sign-in is Required, or Optional and your app offers at least one approved provider. |
| Consent | Your app has consent configured. |
| Subscription or charge | Your app is configured for one. |
| Payment | The action needs a payment method beyond operator billing. |
| Outcome | Always. |

Steps cannot be skipped or replayed by editing the page. If a customer reaches a step out of order, the journey ends safely (see [Error codes](error-codes.md), `E1005` and `E1006`).

## Features are switched on per app

Each capability is a setting on your app, and everything that could expose a journey to a customer starts switched off. Your journey is only reachable once it has been configured, checked and activated. Until then, your entry URL returns `E1002`.

## Setting precedence

Where a setting can come from more than one place, the most specific one wins:

```
URL parameter (only where your app allows it)
   ↓ falls back to
your app's own setting
   ↓ falls back to
the platform default
```

This is why you can pass `theme_id` or `banner_id` in a link, yet cannot select a banner that has not been approved for your app.

## Journeys, slugs and your core app

A **journey** has its own slug, its own look (theme and banner), and its own consent configuration. One vendor account can run several journeys that share the same underlying registration. See [Shared core app and multiple journeys](customization/shared-core-journeys.md).

## Languages

The page language is chosen from, in order of priority: the customer's choice on the page's language switcher, then your `lang` parameter or the customer's remembered preference, then your app default, then English. See [Languages](customization/languages.md).
