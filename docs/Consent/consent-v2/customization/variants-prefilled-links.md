# Variants and pre-filled links

Two ways to give a customer a link that already carries choices.

| | Variant | Pre-filled link |
|---|---------|-----------------|
| Made for | A campaign or package, shared by many customers. | One specific customer. |
| URL | `/v2/offer/{slug}/{variant}` | `/v2/offer/{slug}/{link_code}` or `/s/{link_code}` |
| Holds | Subscription packs, charge amount, theme, banner, language, custom-field defaults. | That customer's details, an expiry, a submit limit, and optionally an offer. |
| Created | During onboarding. | By you, whenever you need one. |

## Variants

A variant is a second path segment under your slug:

```
https://consent.ideamart.io/v2/offer/summer-promo/sports-pack        SPORTS preselected
https://consent.ideamart.io/v2/offer/summer-promo/premium-bundle     BASE + SPORTS + MUSIC
https://consent.ideamart.io/v2/offer/summer-promo/topup-100          one-time charge, LKR 100
```

A variant can preset the subscription packs, the charge amount, the theme, the banner, the language and custom-field defaults. Any of these can be **locked**, so the customer cannot change what your link chose. For OAuth2 journeys, pass `variant={variant_slug}` to apply the presets.

Use a variant rather than `?pack=` or `?amount=` whenever the value is fixed for a campaign:

| | Query string | Variant path |
|---|--------------|--------------|
| Customer edits the URL | Can change the pack or amount | Cannot. The preset is held on our side. |
| Sharing and SEO | Parameters are treated inconsistently | Clean, indexable, own metadata |
| Reporting | Needs parsing to attribute | Attributed directly to the variant |

Query parameters remain the right choice for genuinely dynamic values such as `ref`, `lang`, and `amount` when your app permits a vendor-supplied amount. Ask for variants to be created during onboarding: they are configured, not passed.

## Pre-filled links

A pre-filled link opens the normal journey with the form already filled in.

```
https://consent.ideamart.io/v2/offer/{slug}/{link_code}      full link
https://consent.ideamart.io/s/{link_code}                    short link
https://consent.ideamart.io/v2/offer/{slug}?pf={link_code}   also accepted
```

- The URL carries **only an opaque code**. The values, the lock setting and anything uploaded are held on our side, never in the query string, because a customer can edit a query string.
- A link code is 7 readable characters (no 0, O, 1, I or L).
- Each link also has an **8-digit access code**, unique within your app.
- Extra query parameters on the link (`ref`, `lang`, campaign values) are passed through as usual.

### Settings that apply

| Setting | Meaning |
|---------|---------|
| Allow pre-filled links (app) | When off, links cannot be created and existing ones open an empty form. |
| Lock pre-filled fields by default (app) | The customer cannot edit the values. Anything posted for a locked field is ignored and the stored value is used. |
| Lock (per link) | Overrides the app default. |
| Expiry (per link) | After this date the link opens a normal journey. |
| Can be submitted (per link) | Once, a set number of times, or unlimited. A use is a **completed** journey from the link. |
| Bound mobile (per link) | The 8-digit code then works only for that number. |
| Offer (per link) | A subscription, add-ons or a pack code to preselect. See [Add-ons and packs](add-ons-packs.md). |
| Disabled | The link stops working at once. |

A link that has reached its limit shows "This link has already been used" (`E1011`).

Some fields are **never** pre-filled, because the customer must do them: opened links, photos, PDFs, camera captures and device-only locations.

When values were filled in for the customer, the form says "This form was filled in for you", and the customer must tick **"I have checked these details"** before continuing (`E6016`).

### Entering a code by hand

A customer who has a code but not the link has three places to type it:

| Code | Where |
|------|-------|
| Link code (7 or 8 characters) | The landing page, **Have a link code?**. Or open `/v2/offer/{slug}?code=1` to go straight to the box. |
| 8-digit access code | The form step, **Have an 8-digit code?** |
| Pack code | The consent step, **Have a pack code?**, only when your app accepts pack codes. |

Because an 8-digit code can be guessed by a script, code entry is only offered when the customer's number is verified, captcha is enabled and passes, fewer than 5 wrong codes were tried in the journey, and (for a bound link) the same verified number is used. Code entry cannot be switched on without captcha.

### Creating links from your own system

```
POST https://consent.ideamart.io/v2/api/prefill-links
Authorization: Bearer {gateway token}
Content-Type: application/json
```

```json
{
  "slug": "summer-promo",
  "batchName": "June offer",
  "lock": true,
  "expiresAt": "2026-12-31",
  "maxUses": 1,
  "offer": { "packCode": "GOLD", "addonCodes": ["MUSIC"] },
  "links": [
    { "externalId": "APP-1001", "ref": "ORD-77", "msisdn": "0771234567",
      "values": { "full_name": "Nimal Perera", "district": "COLOMBO" },
      "offer": { "bundleCode": "JUNE50" } }
  ]
}
```

| Field | Notes |
|-------|-------|
| `slug` | Your journey. It must belong to the calling application. |
| `links` | 1 to 1000 per call. Each may carry its own `values`, `externalId`, `ref`, `msisdn` and `offer`. |
| `lock`, `expiresAt`, `maxUses`, `batchName` | Apply to every link in the call. `lock` defaults to your app setting. `expiresAt` is `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`. `maxUses` is 1 to 100000, or omit for unlimited. |
| `offer` | `packCode` (a subscription), `addonCodes`, `bundleCode` (a pack code). A per-link `offer` overrides the call's. |

A successful call returns `201`:

```json
{ "status": "SUCCESS", "batchId": 12, "locked": true, "maxUses": 1, "codeEntry": true,
  "links": [ { "externalId": "APP-1001", "ref": "ORD-77", "msisdn": "9477***33",
               "linkCode": "K7M3QXR", "accessCode": "48210937",
               "url": "https://consent.ideamart.io/s/K7M3QXR",
               "fullUrl": "https://consent.ideamart.io/v2/offer/summer-promo/K7M3QXR" } ] }
```

The `ref` you give on a link comes back to you as `merchant_ref`. Errors use the `E9xxx` family. See [Error codes](../error-codes.md#lookup-api-errors).

### Creating links in the manager portal

You can also create, list, share and disable links by hand, one at a time or from a CSV or Excel list. See [Pre-filled links](../../manager-portal/links-and-qr.md#pre-filled-links) in the manager portal user guide.
