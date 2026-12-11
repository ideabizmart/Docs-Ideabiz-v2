# Open times, result page and QR

These journey settings suit a form you share on a poster, a stand or a printed QR, such as an event registration.

## Journey QR code

Every journey has a QR code of its link, `https://consent.ideamart.io/v2/offer/{slug}`. Your account portal shows it under **Integrations**, with a PNG download for printing. Pre-filled links have their own QR codes; see [Variants and pre-filled links](variants-prefilled-links.md).

## Open and close times

A journey can have an **open from** time, a **close at** time, or both. Times are Sri Lanka time. Leave both empty for no limit.

| When | The customer sees | Code |
|------|-------------------|------|
| Before the open time | "Not open yet", with the open time | `E1012` (403) |
| After the close time | "This has closed" | `E1013` (410) |

The rule applies to the link, its QR code and pre-filled links. An OAuth2 entry outside the window goes back to your `redirect_uri` with `error=temporarily_unavailable`. A customer who started before the close time can finish.

The close time must be after the open time. The go-live checklist warns while the journey is not open yet, or has closed.

## The result page

| Setting | Effect |
|---------|--------|
| Auto-redirect, with a countdown | Sends the customer back to your return URL after the countdown. |
| Continue button | Off hides the button that returns the customer to you. |
| Print button | Off hides Print. |
| Download receipt button | Shows a button to download the receipt. |

With auto-redirect off and the Continue button off, the customer stays on the result page. Use this when there is no site to return to. Your server notification and email or SMS are sent either way.

## Filling the number in with MSISDN Detect

With **Pre-fill the mobile number with MSISDN Detect** on, a customer on mobile data has their number detected silently, without a PIN, before the form. The number is filled into the contact step, or into a phone field of your form. A phone field is a field of type Phone, or one with the key `phone`, `mobile`, `contact`, `contact_number`, `mobile_number` or `phone_number`.

- The page shows the number masked. The full number is stored when the form is submitted.
- The customer can type another number. A number they typed is kept.
- When no number is found, the field stays empty and the journey carries on.

This works without asking for contact details, and with the number set to Off. The detected number is not a verified sign-in: the customer can still change it.

## Thank-you email and SMS

An Email or SMS destination with the recipient set to **the customer** sends a confirmation when the journey completes. The address comes from:

- **Email:** the contact step, else the signed-in email, else a form field of type Email (or key `email`, `email_address`, `e_mail`).
- **SMS:** the contact step, else the detected or verified number, else a phone field. SMS goes to Sri Lankan numbers only.

See [Notifications](../notifications.md) for templates.
