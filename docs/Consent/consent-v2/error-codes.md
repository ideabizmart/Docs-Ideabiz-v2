# Error codes

The status and error codes you or your customers can see in the redirect, the notification, the lookup API and the journey pages. Each family maps to one area, so a code alone tells you where to look.

| Family | Area | Seen by |
|--------|------|---------|
| `S1xxx` | Success and terminal outcomes | You (redirect, notification, lookup) |
| `E1xxx` | Entry and session lifecycle | Customer (page), you (redirect) |
| `E2xxx` | Security vendor and captcha | Customer, you |
| `E3xxx` | OTP | Customer |
| `E4xxx` | Consent | Customer |
| `E5xxx` | Subscription, charge and payment | Customer, you |
| `E6xxx` | Custom fields and trackable links | Customer |
| OAuth2 identifiers | OAuth2 entry (`invalid_grant`, `access_denied`, ...) | Your OAuth client |
| `E9xxx` | Lookup API and pre-filled link API | Your backend |

## Success and terminal status

### `status` values

| `status` | Meaning |
|----------|---------|
| `COMPLETED` | Journey finished. Check `action_status` for what was done. |
| `ABANDONED` | The customer left, or the session expired before a terminal step. |
| `FAILED` | An action or payment was attempted and failed. |
| `BLOCKED` | Stopped by security or captcha. |

### `action_status` values

| Value | Meaning |
|-------|---------|
| `CONSENT_RECORDED` | Consent captured, nothing else required. |
| `SUBSCRIBED` | New subscription created. |
| `ALREADY_ACTIVE` | The subscriber was already subscribed. No new request was made. |
| `CHARGED` | One-time charge succeeded. |
| `NONE` | No action configured, or the journey ended before the action. |

### Success codes

| Code | HTTP | `status` | Meaning |
|------|------|----------|---------|
| `S1000` | 200 | `COMPLETED` | Journey completed successfully. |
| `S1001` | 200 | `COMPLETED` | Completed with nothing to do, already subscribed. |
| `S1002` | 200 | `ABANDONED` | The customer did not finish. Recorded, no action taken. |
| `S1003` | 200 | `COMPLETED` | Completed but **flagged**. A security validation error was allowed through by your app's policy. |

`S1003` is a genuine success for the customer and a signal for you. The journey completed, but the anti-fraud check could not be confirmed. Treat it as lower confidence than `S1000` if your risk model cares.

## E1xxx: entry and session

| Code | HTTP | Condition | Customer sees |
|------|------|-----------|---------------|
| `E1001` | 404 | Slug not found. | Branded not-found page. |
| `E1002` | 403 | Journey inactive or not enabled. | "This offer is not available". |
| `E1003` | 400 | Session not found. | "This link is not valid". |
| `E1004` | 410 | Session expired. | Expired page with a restart link. |
| `E1005` | 400 | Step accessed out of order, or replayed. | "This link has already been used". |
| `E1006` | 302 | Same as `E1005`, handled silently. | Redirected to you with `status=ABANDONED`, session flagged. |
| `E1007` | 409 | A desktop tab tried to advance after the phone took over. | "Continue on your phone". |
| `E1008` | 400 | A required parameter is missing or malformed on entry. | Branded error page. |
| `E1011` | 409 / 410 | A pre-filled link with a submit limit has been used that many times. 410 on entry, 409 if a journey already open on it is submitted. | "This link has already been used". |
| `E1012` | 403 | The journey has an open time that has not come yet (Sri Lanka time). | "Not open yet", with the open time. |
| `E1013` | 410 | The journey's close time has passed. | "This has closed". |
| `E1020` | 403 | The journey needs an [eligibility token](entry-token.md) and the link has none. | "This link needs a ticket", or a redirect to your address with `error=E1020`. |
| `E1021` | 403 | The token is not valid (unknown, or made for another journey). | "This link is not valid", or a redirect with `error=E1021`. |
| `E1022` | 410 | The token was already used to start a journey. | "This link has already been used", or a redirect with `error=E1022`. |
| `E1023` | 403 | The token has expired. | "This link has expired", or a redirect with `error=E1023`. |
| `E1030` | 429 | The app's pack has reached its daily or monthly [journey limit](billing.md). | "This is at its limit for now". |

Reloading the current step, or reloading the outcome page after completion, is allowed and is not an error. Going back to a completed step gives `E1005` or `E1006`.

## E2xxx: security and captcha

| Code | HTTP | Condition | Result |
|------|------|-----------|--------|
| `E2001` | 403 | The security vendor returned a **clear failure**. | **Always blocked.** |
| `E2002` | 403 | The vendor errored, timed out or was ambiguous, and your policy is to block. | Blocked, flagged. |
| `E2003` | 403 | Captcha verification failed and your policy is to block. | Blocked, flagged. |
| `E2004` | 403 | Cloudflare could not be reached and your policy is to block. | Blocked, flagged. |
| `E2005` | 400 | A `security_ref` was required but not supplied. | Treated as a failure, blocked. |
| `E2010` | 410 | QR pairing token expired. | Expired page, new QR offered. |
| `E2011` | 409 | QR pairing token already used by another device. | Blocked. |
| `E2020` | 403 | The journey is limited to some countries or regions, and the visitor is elsewhere or their country is unknown. | "Not available in your area". |

### How your error policy applies

Your app has a policy for security checks that cannot be confirmed (`CONTINUE` or `BLOCK`). It governs **only** the ambiguous case. An explicit vendor rejection always blocks.

| Vendor outcome | Policy `CONTINUE` | Policy `BLOCK` |
|----------------|-------------------|----------------|
| Clear success | Proceed. | Proceed. |
| **Clear failure** | **Blocked, `E2001`.** | **Blocked, `E2001`.** |
| Error / timeout / ambiguous | Proceed, flagged, `S1003`. | Blocked, `E2002`. |

## E3xxx: OTP

| Code | HTTP | Condition | Customer sees |
|------|------|-----------|---------------|
| `E3001` | 400 | Invalid number format or unsupported operator prefix. | Inline field message. |
| `E3002` | 200 | The OTP could not be sent. | "Please try again later" with a Resend button. |
| `E3003` | 410 | Code expired. | "That code has expired" and a request for a new one. |
| `E3004` | 429 | Verify attempts exhausted. | "Too many attempts". The journey ends. |
| `E3005` | 429 | Resend requested too soon. | Countdown shown, button disabled. |
| `E3006` | 429 | Resend limit reached. | Resend hidden. |
| `E3007` | 400 | Wrong code, attempts remaining. | Inline message and attempt counter. |
| `E3008` | 403 | The customer tried to change the number, which your app does not allow. | Change option not offered. |

`E3004` is terminal for the session. The customer must start a new journey. This is deliberate, since a lockout that could be reset by reloading is not a lockout.

## E4xxx: consent

| Code | HTTP | Condition | Customer sees |
|------|------|-----------|---------------|
| `E4001` | 400 | Consent not accepted but required to continue. | "You need to accept before continuing". |
| `E4002` | 400 | A mandatory item was submitted as unticked. | Mandatory items render locked, so this indicates tampering. |
| `E4003` | 400 | Unknown consent item submitted. | Rejected, not stored. |

Mandatory items are enforced on our servers, and unknown items are rejected rather than passed into your notification. The record of what a customer agreed to is immutable. Later configuration edits never rewrite it.

## E5xxx: subscription, charge and payment

### Subscription

| Code | HTTP | Condition |
|------|------|-----------|
| `E5001` | 502 | The subscription platform rejected the request or was unreachable. |
| `E5002` | 400 | The requested pack code is unknown, inactive, or not selectable by URL. |
| `E5003` | 409 | No default pack configured for this journey. |
| `E5004` | 502 | The subscription status check failed and could not be assumed safe. |

An already-active subscriber is not an error. It returns `S1001` with `action_status=ALREADY_ACTIVE`.

### Charge

| Code | HTTP | Condition |
|------|------|-----------|
| `E5010` | 400 | Amount outside the minimum and maximum configured for your app. |
| `E5011` | 403 | You supplied an amount, but vendor-supplied amounts are not allowed. |
| `E5012` | 400 | No amount available: none supplied and no default configured. |
| `E5013` | 502 | The charging service rejected the request or was unreachable. |

Limits are enforced server-side even when you supply the amount, so a tampered URL cannot raise the charge.

### Payment

| Code | HTTP | Condition |
|------|------|-----------|
| `E5020` | 400 | No payment method available for this device and configuration. |
| `E5021` | 402 | The provider declined the payment. |
| `E5022` | 499 | The customer cancelled at the provider. |
| `E5023` | 410 | The payment or QR session expired at the provider. |
| `E5024` | 502 | The provider was unreachable, or the response could not be verified. |
| `E5025` | 400 | The provider's callback signature was invalid. The response is not trusted. |
| `E5026` | 409 | A recurring subscription needed a stored card token and none was returned. |
| `E5027` | 403 | The selected saved card is not eligible for reuse. |
| `E5028` | 400 | The selected payment provider is not enabled for this journey. |
| `E5030` | 403 | Add to bill (operator billing or subscription) needs a number confirmed by MSISDN Detect or SMS; this one was verified on WhatsApp. |

A saved card is only offered when the current session is OTP-verified **and** the card was itself stored under OTP verification. The browser return from a provider is never trusted on its own. We confirm the outcome with the provider server-side.

## E6xxx: custom fields and links

| Code | HTTP | Condition | Customer sees |
|------|------|-----------|---------------|
| `E6001` | 400 | Required field missing. | Inline "this is required". |
| `E6002` | 400 | Value did not match the field's pattern. | The field's own message. |
| `E6003` | 400 | Value outside the minimum or maximum length. | Inline length message. |
| `E6004` | 400 | Submitted option is not one of the configured options. | Rejected, not stored. |
| `E6005` | 400 | A required link was never opened. | Continue stays disabled with an explanation. |
| `E6006` | 400 | Multiple values submitted for a single-value field. | Rejected. |
| `E6007` | 400 | Unknown field submitted. | Rejected, not stored. |
| `E6008` | 400 | Number outside the allowed range. | Inline range message. |
| `E6010` | 400 | File larger than the field's size limit (hard cap 10 MB). | "The file is too large". |
| `E6011` | 400 | Not a readable image, or a PDF with unsafe content. | Type-specific message. |
| `E6012` | 400 | Image too small (shortest side under 320 px). | "Too small or blurry". |
| `E6013` | 400 | A capture guide needs two photos and only one was sent. | "Please add every photo: Front, Back". |
| `E6014` | 400 | File format not allowed for the field. | Allowed formats listed. |
| `E6015` | 400 | The file could not be stored. | "Please try again". |
| `E6016` | 400 | A pre-filled form was submitted without the "I have checked these details" tick. | "Please confirm the details". |
| `E6017` | 400 | An optional AI check said the file is not the requested document, on a field set to reject mismatches. | "This doesn't look like the document we asked for". |
| `E6018` | 400 | A location that must come from the device got a searched or typed place, or the device position was not precise enough. | A message asking the customer to share their device position, or use their phone. |
| `E6021` | 400 | The customer did not tick that the details the AI read from their document are correct (a photo field set to require it). | "Please confirm the details before you continue". |
| `E6019` | 400 | A scanned code limited to retail types (EAN / UPC) is not a valid code of those types. | "This isn't a valid barcode". |

Validation is enforced **server-side**. The browser-side check is a convenience only. Because unknown fields and options are rejected, the notification you receive can only contain fields and option values you defined.

## OAuth2 errors

The OAuth2 entry uses standard RFC 6749 and RFC 6750 error identifiers, so an off-the-shelf client library recognises them.

### Returned on the redirect from `/v2/authorize`

```
https://vendor.com/callback?error=invalid_scope&error_description=...&state=...
```

| `error` | Condition |
|---------|-----------|
| `invalid_request` | Missing or malformed `response_type`, `client_id` or `redirect_uri`. |
| `unauthorized_client` | `client_id` unknown or inactive, or OAuth is not enabled for the app. |
| `unsupported_response_type` | Anything other than `code`. |
| `invalid_scope` | Requested scope is not allowed for your app. |
| `access_denied` | The customer abandoned, or the journey was blocked by security or captcha. |
| `server_error` | Internal failure. |
| `temporarily_unavailable` | A dependency is unavailable. |

!!! note
    If `redirect_uri` fails validation, the error is **not** redirected. An unvalidated redirect target would be an open redirector, so the customer sees a branded error page instead.

### Returned from `POST /v2/token`

```json
{ "error": "invalid_grant", "error_description": "authorization code already used" }
```

| `error` | HTTP | Condition |
|---------|------|-----------|
| `invalid_request` | 400 | Missing `grant_type`, `code`, `redirect_uri`, or `code_verifier` when PKCE is required. |
| `invalid_grant` | 400 | Code unknown, expired, already used, or issued to a different `redirect_uri`. |
| `invalid_client` | 401 | `client_id` unknown or mismatched. |
| `unsupported_grant_type` | 400 | Anything other than `authorization_code`. |
| `invalid_scope` | 400 | Scope escalation attempted at exchange. |

`invalid_grant` deliberately covers several distinct failures with one identifier, so it does not tell an attacker which one they hit.

### Returned from `GET /v2/userinfo`

Per RFC 6750, in the `WWW-Authenticate` header:

| `error` | HTTP | Condition |
|---------|------|-----------|
| `invalid_token` | 401 | Token unknown, expired or revoked. |
| `insufficient_scope` | 403 | Token lacks the scope for the requested data. |

## Lookup API errors

| Code | HTTP | Condition |
|------|------|-----------|
| `E9001` | 400 | No reference supplied (or, for the pre-filled link API, `links` is empty or not an array). |
| `E9002` | 400 | More than one selector supplied, or (pre-filled link API) a malformed link, value, number, date, `maxUses` or `offer`, or more than 1000 links. The message names which. |
| `E9003` | 400 | *(Pre-filled link API)* The body is not a JSON object. |
| `E9010` | 401 | Missing Bearer token. |
| `E9011` | 401 | Invalid or expired token. |
| `E9012` | 403 | *(Pre-filled link API)* The gateway token cannot be tied to one app, so it cannot create links. |
| `E9030` | 403 | Application not registered, or the journey belongs to another app. |
| `E9050` | 409 | A token was asked for a journey that does not use an eligibility token. |
| `E9040` | 404 | No journey found for the given reference. (Pre-filled link API: the `slug` is not an app of the calling application.) |
| `E9041` | 409 | *(Pre-filled link API)* Pre-filled links are not enabled for the app. |
| `E9050` | 500 | Internal error. |

Body shape: `{ "status": "SUCCESS|FAILED", "statusCode": "<code>", "message": "..." }`.

Results are scoped to the calling application. One merchant cannot read another's journeys.

### TMF endpoints

The TMF-format endpoints use TMF-style codes past authentication.

| Code | HTTP | Condition |
|------|------|-----------|
| `ERR-0001` | 400 | Missing or invalid required parameter. |
| `ERR-0004` | 404 | Resource not found. |
| `ERR-0005` | 500 | Internal error. |

```json
{
  "code": "ERR-0004",
  "reason": "Resource not found",
  "message": "No journey found for the given reference",
  "status": "404"
}
```

Authentication failures happen before the TMF handler runs, so those responses use the `E90xx` shape rather than TMF codes.

## Sign-in has no customer-facing code

A failed or cancelled sign-in returns the customer to the sign-in page with a general message and does not say why. A stale or already-used sign-in link shows a plain "This sign-in link has expired" page (`E1003`).
