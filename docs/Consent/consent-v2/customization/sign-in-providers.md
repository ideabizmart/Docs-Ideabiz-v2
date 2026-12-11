# Sign-in providers

A step lets a customer identify themselves with an account, after their mobile number. Sign-in and the number are both authentication methods; you decide whether each is required, optional or off ([Authentication](authentication.md)). You then receive the customer's **name and e-mail** with the result, and your app keeps a customer record.

## What the customer sees

- A **Sign in** page after the number steps, with one button per provider your app offers: "Continue with Google", "Continue with Microsoft", or a third-party provider with its own name and icon.
- By default it is **optional**: "Continue without signing in" skips it, and the step only exists for apps with at least one approved provider. You can make it **required**, or accept **number or sign-in**; see [Authentication](authentication.md).
- **A name is always required.** If the provider returns none, the customer is asked to type it.
- You can skip the choice by adding `?sso=google`, `?sso=microsoft` or a third-party provider's code (for example `?sso=x12`) to the entry URL. The customer goes straight to that provider, once. If they cancel, the normal choice is shown.

## Providers

| Provider | Kind | Notes |
|----------|------|-------|
| Google | OpenID Connect | Shows the account chooser. |
| Microsoft | OpenID Connect | Work, school, personal, a specific tenant, or a domain. A fixed tenant is enforced. |
| Third-party | OpenID Connect or plain OAuth 2.0 | Your own endpoints, scopes and field names. |

Each client can be **shared** (set up once by the platform administrator for any app to use) or **your own** (your own client id and secret for your app).

**Every association needs approval.** Your choice is pending until approved. Customers only see approved, enabled providers. Changing your own client's id, secret, tenant, endpoints or field names sends it back to pending, while switching a provider on or off does not. A rejection comes with a reason. Approval is checked again when the customer returns from the provider, so withdrawing it takes effect immediately.

Client secrets are stored encrypted and are never shown again.

### Third-party providers

You provide:

- A **button name** ("Continue with ...") and an **icon**.
- The **type**: OpenID Connect (the issuer is required) or plain OAuth 2.0 (the profile is read from a userinfo URL).
- The authorize, token and (optional for OIDC) userinfo URLs, scopes, and whether PKCE is used.
- The **claim names** for the account id, e-mail and name. A dotted path reaches inside nested replies, such as `data.user.email`.

Its code is `X` plus an id, for example `X12`. One app can offer several.

All URLs must be plain `https` addresses on the standard port, without a user name, and must resolve to **public** addresses. Internal and private addresses are refused.

## Redirect URI

Register this **authorised redirect URI** with every OAuth client:

```
https://consent.ideamart.io/v2/sso/callback
```

## How a sign-in is made safe

- The customer signs in on the provider's own page. We never see a password.
- Each attempt uses a one-time state, a nonce and PKCE, and is tied to the customer's browser. A sign-in link sent to someone else cannot attach their account to your customer's journey.
- The provider's token is checked for audience, nonce, expiry and issuer.
- An e-mail is treated as verified only when the provider says so.
- Starting is limited to 20 attempts per journey per hour.

If a sign-in fails, the customer returns to the sign-in page with "Sign-in didn't complete. You can try again or continue without signing in." The reason is not shown. A stale link shows "This sign-in link has expired".

## Customers

A **customer** is a person known to **one app**. Apps never see each other's customers. A customer record holds the verified mobile number (hashed and masked), e-mail and whether it is verified, name, and the account ids of the providers they signed in with.

On sign-in, we find the customer by account id first, then by the journey's verified number, then by a verified e-mail, and otherwise create a new one. The same person can arrive by number one day and by Google the next and remain one customer.

## What you receive

The native notification gains a `customer` object, present only when the customer signed in:

```json
"customer": { "id": 41, "name": "Nimal Perera", "email": "nimal@example.com",
              "email_verified": true, "provider": "google" }
```

`provider` is `google`, `microsoft` or the third-party provider's code. The TMF format does not carry `customer` yet.

## Set up

1. Choose the providers, and for each decide between a shared client and your own.
2. If you use your own, register the redirect URI above in the provider's console, and supply the client id and secret.
3. Request approval.
4. Optionally add `?sso=...` to your entry URLs.
5. Choose whether sign-in is optional or required ([Authentication](authentication.md)).
