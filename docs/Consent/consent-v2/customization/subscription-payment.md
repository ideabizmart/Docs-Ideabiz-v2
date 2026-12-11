# Subscription and payment options

A journey can end in a consent record only, a new subscription, or a one-time charge. You agree the combination during onboarding. This page describes the choices.

## The action

| Action | What happens | `action_status` you receive |
|--------|--------------|-----------------------------|
| Consent only | The customer's consent is recorded. | `CONSENT_RECORDED` |
| Subscription | The customer subscribes to a pack. | `SUBSCRIBED`, or `ALREADY_ACTIVE` |
| One-time charge | The customer pays an amount. | `CHARGED` |

An already-active subscriber is not an error. They get `ALREADY_ACTIVE` (code `S1001`), and nothing is billed again.

## Subscription packs

- A subscription journey has one **default pack** and, optionally, additional packs.
- A pack has a code, a name, a price and a billing period (for example daily, weekly or monthly).
- Optional packs can be ticked by the customer on the subscription page.
- To preselect packs from a link, use `?pack=SPORTS,MUSIC`, or a [variant](variants-prefilled-links.md). Only packs marked as selectable by URL are applied. An unknown or non-selectable pack gives `E5002`.
- Packs you can offer on top of a subscription are described in [Add-ons and packs](add-ons-packs.md).

## One-time charge amounts

- The amount comes from your configured default, from a [variant](variants-prefilled-links.md), or (if you enable it) from your `amount` parameter.
- Your app has a minimum and a maximum. An amount outside them is refused or limited. This is enforced on our servers, so a tampered URL cannot raise the charge.
- `amount` is ignored if vendor-supplied amounts are not enabled for your app.

## Payment methods

| Method | How it works |
|--------|--------------|
| Operator billing (DCB) | Charged to the customer's mobile account. Needs mobile data. |
| Card or bank payment | The customer is redirected to the payment provider and returned to the journey. |
| LankaQR | The customer scans a dynamic QR code with their banking app. |

Which methods are offered depends on the device and on what is enabled for your app.

| Situation | Methods offered |
|-----------|-----------------|
| Mobile data, only operator billing enabled | Operator billing, with no chooser shown. |
| Mobile data, operator billing and card enabled | A chooser: operator billing, or card / bank. |
| Not on mobile data | Card / bank and QR only. Operator billing needs the operator connection. |
| Recurring subscription paid by card | Card tokenisation is required. |
| Recurring subscription by operator billing | The operator handles renewal. |

We confirm every payment outcome with the provider on the server. The customer's browser return is never trusted on its own, and provider callbacks are handled safely if repeated or if the customer closes the tab.

## Saved cards

A saved card is offered for one-tap reuse only when **both** hold:

- the current session is OTP-verified, and
- the card was itself stored during an OTP-verified journey.

Being verified now is not enough. This prevents a card added by someone who merely typed a number from appearing for the real subscriber later. Saved cards also require OTP to be enabled for your app.

## OTP options

Your app can detect the number and verify it with OTP, always ask for the number plus OTP, or skip OTP. You can also decide whether a customer may change the number. OTP has limits on attempts, resends and code lifetime. When the attempts are exhausted the journey ends (`E3004`), and the customer starts again.

## Security checks

You can attach a fraud-prevention vendor and a captcha to your journey. For checks that cannot be confirmed, you choose whether to continue (the journey completes with `S1003`) or to block. A clear failure from the vendor always blocks. See [Error codes](../error-codes.md#how-your-error-policy-applies).

## What to send during onboarding

- Which action: consent only, subscription or charge.
- Packs, prices and billing periods, and which pack is the default.
- Charge amount, minimum and maximum, and whether you will supply `amount`.
- Payment methods you want enabled.
- OTP mode, and your security vendor and captcha choices.
