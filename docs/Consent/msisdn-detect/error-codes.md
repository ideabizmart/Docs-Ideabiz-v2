# Error codes

Errors appear in three places: the browser (while the customer is in the flow), the redirect to your callback, and the status API.

## Browser errors on the authorize URL

| HTTP | Cause | What the customer sees | What to do |
|------|-------|------------------------|------------|
| 400 | `client_id` is missing | "The client_id parameter is required." | Add `client_id` to the URL. |
| 403 | `client_id` is not valid, not registered or inactive | "The provided client_id is not valid or not registered." | Check the value. Contact your account manager if the app should be active. |
| 500 | Internal error | "Unable to continue the detection flow." | Retry. If it persists, report it with the time and your `ref`. |

If your app has a referral allowlist, a request from an unlisted site is also rejected. See [Referral URL allowlisting](customization-referral-allowlist.md).

## Errors later in the flow

| HTTP | Cause | Customer sees |
|------|-------|---------------|
| 400 | The link is not valid (unknown or expired session). | "This link is not valid." |
| 400 | The link was already used or opened out of order (apps set to show errors). | "This link has already been used or accessed out of order." |
| 403 | The session check failed, for example the browser or network changed mid-flow. | "Session validation failed." |
| 500 | Internal error. | "An internal error occurred." |

For apps set to silent handling (the default), an out-of-order or replayed link does not show an error. The customer is redirected to your callback with `status=INVALID_STATE`. Start a new authorize request to retry.

## Redirect `status` values

| `status` | Meaning |
|----------|---------|
| `DETECTED` | A number was found. |
| `NOT_DETECTED` | No number was found. |
| `INVALID_STATE` | Out-of-order access or replay (apps set to silent handling). |

## Redirect `code` values

Present only when security validation is enabled for your app.

| `code` | `status` | Meaning |
|--------|----------|---------|
| `S1000` | `DETECTED` | Detected, no security event. |
| `S1001` | `NOT_DETECTED` | Not detected, no security event. |
| `S1002` | `NOT_DETECTED` | The anti-fraud provider judged the request invalid. Always blocked. |
| `S1003` | `DETECTED` or `NOT_DETECTED` | The provider was unavailable. The real result is returned and flagged. |
| `E1005` | `NOT_DETECTED` | The provider was unavailable and your app is set to block. |

## Status API: IdeaBiz format

Success responses:

| `statusCode` | HTTP | Meaning |
|--------------|------|---------|
| `S1000` | 200 | Detected. `msisdn` is present. |
| `S1001` | 200 | Not detected. |
| `S1002` | 200 | Security validation failed. Treat as not detected. `securityFlag: true`. |
| `S1003` | 200 | Detected, but the security provider was unavailable. `securityFlag: true`. |
| `E1005` | 200 | Security validation unavailable and your app is set to block. `status` is `FAILED`. |

Error responses (`status` is `FAILED`):

| `statusCode` | HTTP | Meaning | What to do |
|--------------|------|---------|------------|
| `E4001` | 400 | `ref` parameter missing. | Send `?ref={unique_ref}`. |
| `E4010` | 401 | Bearer token missing. | Add the `Authorization` header. |
| `E4011` | 401 | Token invalid or expired. | Obtain a new token. |
| `E4030` | 403 | Your application is not registered for this service. | Contact your account manager. |
| `E4040` | 404 | No transaction found for that reference. | Check the reference. It may not belong to your app. |
| `E5002` | 500 | The number could not be converted to your format. | Retry once. If it persists, report it. |

Example:

```json
{
  "status": "FAILED",
  "statusCode": "E4040",
  "message": "transaction not found"
}
```

## Status API: TMF681 format

| Code | HTTP | Meaning |
|------|------|---------|
| `ERR-0001` | 400 | Required parameter missing (`ref`). |
| `ERR-0004` | 404 | Resource not found. |
| `ERR-0005` | 500 | Internal error. |

Security results in TMF appear as `verificationResult` plus a `code` and a `securityStatus` of `INVALID`, `ERROR_CONTINUE` or `ERROR_BLOCK`.

## Handling guidance

- Treat `S1001` and `NOT_DETECTED` as a normal outcome, not an error. Offer your fallback, such as OTP or login.
- Retry `5xx` with a short back-off. Do not retry `4xx` unchanged.
- When contacting support, include the `unique_ref`, the time (with timezone) and your `client_id`. Do not send tokens.
