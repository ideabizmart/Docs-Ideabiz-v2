# Eligibility token

A journey can be set to start only with a **one-time token**. Your system asks for a token for each customer, then sends the customer to the journey link with the token. One token starts one journey. This lets you control who may enter, and how many.

It is off by default. Turn it on for a journey in the account portal (Advanced configuration, **Eligibility token**).

## The flow

1. Your system calls the token API and gets a token and a ready link.
2. The customer opens `https://consent.ideamart.io/v2/offer/<slug>?token=<token>`.
3. The token is checked and **used up when the journey starts**. A second visit with the same link is refused.

A link previewer (for example a chat app showing a preview) only checks the token and does not use it up.

## Asking for a token

`POST /v2/api/token` (TMF-shaped errors: `POST /v2/api/tmf/token`)

```json
{ "slug": "ideabiz-sub-demo", "ref": "ORDER-1001", "ttl_seconds": 600 }
```

| Field | Meaning |
|-------|---------|
| `slug` | The journey. Required. |
| `ref` | Your reference. It becomes the journey's `merchant_ref`, so it comes back in the status API and in notifications. A `?ref=` on the link wins. |
| `ttl_seconds` | Optional. How long this token lasts. It can only be shorter than the journey's setting (default 15 minutes), never longer. Minimum 60. |

Answer:

```json
{ "status": "SUCCESS", "statusCode": "S1000", "token": "...", "expires_in": 900,
  "url": "https://consent.ideamart.io/v2/offer/ideabiz-sub-demo?token=..." }
```

The token is shown once. We keep only a hash of it.

## Who may ask

The same application check as the [status API](lookup-api.md). Two ways:

| Way | How the call is checked |
|-----|--------------------------|
| **Through MIFE or IdeaBiz API Manager** | The gateway adds the JWT. Its application id must be the journey's own app. A gateway token with no application id is not accepted. |
| **Direct, with the journey's key** | Send the journey's own key in the `X-App-Token` header. The key is made in the portal and shown once. A wrong key is refused even when a JWT is also present. |

Errors: `E9001` no slug, `E9010` / `E9011` not authenticated, `E9030` the JWT is from another app, `E9040` no such journey, `E9050` the journey does not use a token.

## When the token is not good

The customer cannot start. The journey setting decides what they see:

- **Error page and stop.** A branded page with the reason and the code. Nothing else happens.
- **Redirect to your address.** The customer is sent to your https address with `error` and `error_description` added, for example `https://vendor.example/start?error=E1022&error_description=...`. Use it to show your own message or to ask for a new token.

| Code | Meaning |
|------|---------|
| `E1020` | The link has no token. |
| `E1021` | The token is not valid. |
| `E1022` | The token was already used. |
| `E1023` | The token has expired. |

Every refusal is also written to the server log with the journey and the code.

!!! note
    A token starts one journey. If the customer reloads the very first page after it was used, they get `E1022`. Ask for a new token to let them try again.
