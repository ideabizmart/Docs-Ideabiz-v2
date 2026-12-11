# Authentication: number and sign-in

Your journey can identify the customer in two ways. Both are **authentication methods**, and you choose how strict each one is.

| Method | What happens |
|--------|--------------|
| **Mobile number** | We detect the number automatically through the network (HE-Go). If we can't, the customer types it and confirms it with a PIN (OTP). A detected number never needs a PIN. |
| **Sign-in** | The customer signs in with Google, Microsoft, IdeaMart or a third-party provider your app offers. See [Sign-in providers](sign-in-providers.md). |

## Settings

Each method is **Required**, **Optional** or **Off**:

| Setting | Mobile number | Sign-in |
|---------|---------------|---------|
| Required | The customer must give a number. | The customer must sign in. |
| Optional | The customer may continue without a number. MSISDN Detect only works on Sri Lankan mobile data, so an optional number is not detected: the customer is asked for it and may skip. It is still detected when the journey pre-fills the number or goes straight on when none is detected. | The customer may continue without signing in. |
| Off | No number step. | No sign-in step. |

When **both are Required**, one more choice:

- **Number AND sign-in**: the customer must do both.
- **Number OR sign-in**: either one is enough.

The default is **number Required, sign-in Optional**. Journeys created before these settings existed keep that behaviour.

## Common set-ups

| You want | Mobile number | Sign-in | When both required |
|----------|---------------|---------|--------------------|
| The default | Required | Optional | — |
| Number is optional | Optional | Optional or Off | — |
| Authentication is optional | Optional | Optional | — |
| No authentication | Off | Off | — |
| Number and an account | Required | Required | Number AND sign-in |
| Number or an account | Required | Required | Number OR sign-in |
| Account only | Off | Required | — |

## What the customer sees

- **Required**: there is no skip button. Trying to skip anyway is refused.
- **Optional**: the page has **Continue without a number** or **Continue without signing in**.
- **Number OR sign-in**: the number page comes first, with **Sign in with an account instead**. The sign-in page offers **Use my mobile number instead** until the customer has given a number.
- After the authentication steps we check your settings again. If a required method is still missing, the customer is taken back to it.

All of this runs on our servers, so a customer cannot get round a Required method by editing the page.

## Sending the PIN by WhatsApp

A typed number gets its PIN by SMS. Your app can also send it on **WhatsApp**, through your own WhatsApp Business account (Meta Cloud API, or a reseller such as Twilio). The sender is set up and approved once, then each journey chooses:

- **SMS only** (default), **WhatsApp only**, or **WhatsApp, with SMS if WhatsApp fails** (Sri Lankan numbers).
- Which Sri Lankan operators get WhatsApp (the rest get SMS), and which other countries' numbers are accepted. Numbers from other countries always get WhatsApp and are typed with the country code.
- A number verified on WhatsApp can consent, fill the form and pay by card or QR, but **cannot be billed to the mobile account** (Add to bill or an operator subscription): that needs a number confirmed by MSISDN Detect or by SMS (error `E5030`).

## Contact details without verification

For a journey that works as a form, the customer can give an **email address and/or a mobile number without any verification**: no detection required, no PIN. You choose email, mobile number, either one (the customer picks) or both, and whether it is required.

- **Pre-fill with MSISDN Detect** (optional): on mobile data the detected number is filled in. The customer can keep it or type another. The detected number stays recorded on the session either way. This also fills a phone field of your form, without asking for contact details; see [Open times, result page and QR](open-times-result-page.md#filling-the-number-in-with-msisdn-detect).
- A typed number is **not verified**. Don't send it SMS or WhatsApp you rely on; email is fine.
- Contact details cannot be used to subscribe or charge the mobile bill. Those still need the number Required.

The result carries a `contact` block (see [What you receive](#what-you-receive)).

## Captcha

A journey can use a **Cloudflare Turnstile** captcha on its landing page. It is checked on our servers before the first step, so a widget that is not checked does nothing.

- **Shared or your own keys.** The platform has a shared Turnstile widget. A journey uses it by default when its captcha is on, or uses its own site key and secret instead. Each journey still sets its own mode (invisible or visible).
- **Two failure settings, each block or continue:**
    - *Cloudflare can't be reached*: a timeout or a Cloudflare API error.
    - *The check fails*: Cloudflare answered and rejected the token, which usually means a bot. With continue, the journey goes on and the session keeps captcha result `FAIL`, so you can filter it later.
- **Required when nobody is verified.** A journey where neither the number nor sign-in is Required (for example a contact-only form) must have a captcha before it can go live. Only a platform admin can waive this, and it then shows as a warning.
- When set to block, a failed check stops the journey with `E2003`, and an unreachable Cloudflare with `E2004`. See [Error codes](../error-codes.md#e2xxx-security-and-captcha).

## Country and region limits

A journey can be limited to some countries, and to regions within a country. The visitor's location comes from the CDN in front of the platform. Visitors from elsewhere, and visitors whose country is unknown, see "Not available in your area" (`E2020`). An OAuth2 entry is returned to your `redirect_uri` with `error=access_denied`.

## Rules we check before you go live

| Combination | Result |
|-------------|--------|
| Sign-in Required, but no approved sign-in provider | Blocks go-live |
| Subscription or charge, with the number Optional or Off | Blocks go-live: these act on the customer's number |
| Subscription or charge, with Number OR sign-in | Warning: customers who sign in instead can't complete it |
| Sign-in Optional, but no approved provider | Warning: sign-in isn't offered yet |
| Number Off and sign-in Off | Warning: the customer isn't identified |
| Number and sign-in not Required, and no captcha | Blocks go-live (an admin can waive it, then a warning) |
| Contact details ask for a mobile number | Warning: the number is not verified, so SMS or WhatsApp to it is not recommended |
| SMS to the customer on a journey that doesn't verify the number | Warning: not recommended; email is fine |

## What you receive

The native notification carries your settings and what the customer completed:

```json
"authentication": {
  "msisdn": "REQUIRED",
  "oauth": "REQUIRED",
  "rule": "ANY",
  "completed": ["OAUTH"],
  "satisfied": true
}
```

| Field | Meaning |
|-------|---------|
| `msisdn`, `oauth` | `REQUIRED`, `OPTIONAL` or `OFF` |
| `rule` | `ALL` (number and sign-in) or `ANY` (number or sign-in); only used when both are `REQUIRED` |
| `completed` | `MSISDN` and/or `OAUTH`, the methods the customer actually completed |
| `satisfied` | Whether your settings were met |

The number itself is still in `subscriber`, and the signed-in account in `customer`. Contact details the customer typed are in `contact`:

```json
"contact": {
  "email": "owner@acme.lk",
  "phone": "94771234567",
  "phone_source": "TYPED",
  "phone_verified": false,
  "email_verified": false
}
```

`phone_source` is `TYPED`, `DETECTED` (the customer kept the detected number, so it is network-confirmed) or `DETECTED_CHANGED` (they typed another number; the detected one is still in `subscriber`). See [Notifications](../notifications.md).

## Setting it up

Set this in the manager portal, in the **Authentication** step of the setup wizard or **Advanced config → Authentication** (see [Journey settings](../../manager-portal/journey-settings.md#2-identify-who-the-customer-is)), or ask your onboarding contact. If you want sign-in, set up and get a provider approved first ([Sign-in providers](sign-in-providers.md)).
