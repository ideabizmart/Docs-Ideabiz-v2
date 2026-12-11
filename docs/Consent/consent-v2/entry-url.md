# Entry URL

There are five ways in. Pick whichever suits your stack. The journey is identical once started.

| # | Entry | When to use |
|---|-------|-------------|
| 1 | `GET /v2/offer/{slug}` | Simplest. One link, SEO-friendly. |
| 2 | `GET /v2/offer/{slug}/{variant}` | One link **per package**, with the pack or amount already fixed. |
| 3 | `GET /v2/authorize?...` | You already have an OAuth2 / OIDC client. |
| 4 | `GET /web/v1/authorize?client_id=…` | You already integrate with MSISDN Detect. |
| 5 | `GET /v2/offer/{slug}/{link_code}` (short form `/s/{link_code}`) | A **pre-filled link** you create for one customer: their details already filled in, optionally a subscription, add-ons or a pack code preselected. |

All paths use the `/v2/` version prefix on `https://consent.ideamart.io`, so a future breaking change can ship as `/v3/` without moving your existing links.

## 1. Offer URL

```
GET https://consent.ideamart.io/v2/offer/{slug}
```

`{slug}` is assigned during onboarding, for example `summer-promo`. The page carries your configured title, description and sharing image, so it can be shared or indexed. No server-side authentication is needed. Your app is identified by the slug.

### The word in the link

`offer` is the default. Your app can be given another word (`consent`, `accept`, `start`, `join`, `form`, `qrform` or `register`), so the same journey opens at `https://consent.ideamart.io/v2/consent/{slug}`. It only changes the address. The page behaves as the app's settings say, variants and link codes work the same way (`/v2/consent/{slug}/{variant}`), and `/v2/offer/{slug}` keeps working. Any other word in place of `offer` returns "not found". The links the platform gives you (the token API, the pre-filled link API, short links) use the app's word.
## 2. Variant sub-URLs

A variant is a second path segment that arrives with choices already made, for example `https://consent.ideamart.io/v2/offer/summer-promo/sports-pack` with the SPORTS pack preselected. What a variant can preset, and when to use one instead of `?pack=` or `?amount=`: [Variants](customization/variants-prefilled-links.md#variants).

## 3. OAuth2

See [OAuth2 integration](oauth2.md).

## 4. Existing MSISDN Detect link

If you already integrate MSISDN Detect and Consent v2 is switched on for your app, your existing `/web/v1/authorize?client_id=…` link keeps working: it redirects into the Consent v2 journey automatically. With several journeys on one `client_id`, read [The automatic MSISDN Detect handoff](customization/shared-core-journeys.md#the-automatic-msisdn-detect-handoff) first.

## 5. Pre-filled links

Create one link per customer from your own system. A link carries the customer's details, whether they may edit them, an expiry, how many times it may be submitted, and optionally what to offer. The URL itself holds only an opaque code. See [Variants and pre-filled links](customization/variants-prefilled-links.md) for the request, the response and the 8-digit access code.
