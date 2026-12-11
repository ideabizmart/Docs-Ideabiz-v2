# Troubleshooting

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Landing page shows a QR code on desktop | Your app requires mobile data. | Expected. The customer continues on their phone so the number cannot be swapped. |
| `status=NOT_DETECTED` then a number entry screen | WiFi, or no header enrichment. | Expected. Detection needs mobile data. The journey falls back to manual entry plus OTP. |
| `lang` parameter ignored | Language not enabled for your app. | Ask for it to be added. Unknown values are ignored by design. |
| `banner_id` ignored | Banner not approved for your app. | Approval is required before a banner can be selected by URL. |
| `amount` ignored or rejected | Vendor amounts disabled, or outside the minimum and maximum. | Amounts are always limited server-side. |
| Saved card not offered | OTP disabled, or the card was stored without OTP verification. | Both the session **and** the card must be OTP-verified. |
| Notification never arrives | Endpoint unreachable, non-2xx response, or retries exhausted. | Ask support to check the delivery log, and use the lookup API meanwhile. |
| Notification arrives twice | At-least-once delivery. | Make your handler idempotent on `ext_ref`. |
| HMAC check fails | Signature computed over parsed JSON. | Compute it over the **raw** body bytes before parsing. |
| `status=BLOCKED` | Security vendor or captcha refused. | A genuine refusal. Support can see the flags on the session. |
| Journey completed but nothing granted | You acted on the redirect only. | Confirm with the lookup API before delivering value. |
| A pre-filled link says "already been used" | The link's submit limit was reached (`E1011`). | Create a new link, or ask for the limit to be raised. |
| A pack code is refused | Wrong, expired, used up, not accepted by the app, or more than 10 tries in an hour. | Check the code, its expiry and its usable count in your account portal. |
| A sign-in button is missing | The provider is not yet approved, is switched off, or its client has no secret. | Ask your onboarding contact to approve it. |
| Sign-in "didn't complete" | The customer cancelled, opened the sign-in in another browser, or the provider refused. | Expected. The customer can try again or continue without signing in. |
| A scanned code is refused | Wrong code type, fails the value format, or (EAN / UPC) a bad check digit (`E6019`). | Check the accepted types and the pattern on the field. |
| Lookup returns nothing for your ref | Wrong reference, or the journey belongs to a different app. | `merchant_ref` must match exactly, and results are scoped to your app. |
| Entry URL says "This offer is not available" | The journey is not active yet (`E1002`). | Confirm with your onboarding contact that it has been activated. |
| Customer sees "This link is not valid" or an expired page | The session is unknown or has expired (`E1003`, `E1004`). | Start a new journey from your entry URL. |

If you still need help, send your onboarding contact the `ext_ref`, your `ref`, the time of the attempt and the `code` you received. See [Error codes](error-codes.md) for what each code means.
