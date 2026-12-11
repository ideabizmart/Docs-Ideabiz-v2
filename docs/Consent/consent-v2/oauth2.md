# OAuth2 integration

`/v2/authorize` is a standard authorization-code endpoint. You can use an off-the-shelf OAuth2 or OIDC client library instead of hand-rolling the redirect handling.

## Discovery

```
GET https://consent.ideamart.io/v2/.well-known/openid-configuration
```

## Step 1: authorize

```
GET https://consent.ideamart.io/v2/authorize
      ?response_type=code
      &client_id={your client_id}
      &redirect_uri=https://vendor.com/callback
      &scope=msisdn%20consent%20subscription
      &state={your CSRF token}
      &nonce={your replay guard}
      &code_challenge={BASE64URL(SHA256(verifier))}
      &code_challenge_method=S256
      &ref={your reference}
      &variant={variant_slug}
```

| Parameter | Required | Notes |
|-----------|----------|-------|
| `response_type` | Yes | `code` only. |
| `client_id` | Yes | The same `client_id` as MSISDN Detect. |
| `redirect_uri` | Yes | Must **exactly** match one of your registered redirect URLs. |
| `scope` | Yes | Space separated, from `msisdn consent subscription charge fields`. |
| `state` | Recommended | Returned verbatim. We never interpret it. |
| `nonce` | Recommended | Echoed into `id_token`. |
| `code_challenge` | Usually | **PKCE is required by default.** Send `S256`. |
| `code_challenge_method` | Usually | `S256`. `plain` is rejected unless explicitly enabled for your app. |
| `ref` | No | Your own reference, as on the offer URL. |
| `variant` | No | Apply a variant's presets to an OAuth journey. |

The customer completes the journey, then you receive:

```
https://vendor.com/callback?code={authorization_code}&state={your state}
```

On failure you get standard OAuth2 error parameters instead:

```
https://vendor.com/callback?error=access_denied&error_description=...&state=...
```

## Step 2: exchange the code

```http
POST https://consent.ideamart.io/v2/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code={authorization_code}
&redirect_uri=https://vendor.com/callback
&client_id={your client_id}
&code_verifier={your PKCE verifier}
```

```json
{
  "access_token": "eyJ...",
  "token_type": "Bearer",
  "expires_in": 900,
  "id_token": "eyJ...",
  "scope": "msisdn consent subscription",
  "ext_ref": "EXT-3f9a1c4e-7b21-4d0e-9c33-5a1f2b8e4d70"
}
```

Codes are **single use** with a 120-second lifetime. A second presentation is refused and logged.

## Step 3: read the result

```http
GET https://consent.ideamart.io/v2/userinfo
Authorization: Bearer {access_token}
```

This returns the same body as the [native notification](notifications.md#native-notification-format), so one parser serves the notification, `userinfo` and the [lookup API](lookup-api.md).

## Two things to be clear about

!!! warning "This is not a login system"
    The access token is scoped to **one journey**, not to a user. It expires in 15 minutes and grants read access to that journey's result only. Do not treat `id_token` as a durable subscriber identity or build a session on it. Use your own session keyed by the MSISDN value we return.

!!! note "PKCE is on by default"
    Your client is typically a browser redirect with no secret to protect. Without PKCE, a stolen authorization code is enough to read the journey. If your library does not support PKCE, ask during onboarding rather than assuming `plain` will be accepted.

## OAuth2 errors

Every error identifier is listed in [Error codes](error-codes.md#oauth2-errors).
