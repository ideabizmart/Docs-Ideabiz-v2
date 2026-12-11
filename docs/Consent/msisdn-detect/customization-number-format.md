# Number format choice

The format of the number you receive is set per application. You choose it when you onboard, and it applies to every response, both status API formats, and any notification.

## Options

| Format | Stable per customer? | Scope | Typical use |
|--------|----------------------|-------|-------------|
| `ATEL` | Yes | Your application | Default recommendation. A durable customer key inside your app. |
| `STEL` | Yes | One service | Several services under one vendor that must not be linkable to each other. |
| `ETEL` | Not usable as a key | Platform only | You will hand the value back to the platform later and do not need to read it. |

Examples and semantics are in [Response and MSISDN formats](response-formats.md).

## Choosing

- Need to recognize the same customer next time, inside one app? **ATEL**.
- Run multiple services and want strict isolation between them? **STEL**.
- Only passing the value through to a platform call? **ETEL**.

## The plain number

Some platform configuration includes a `PLAIN` option that returns the unmasked number. It is not part of the standard vendor offer, since the service is designed so vendors do not receive raw numbers. If your use case requires it, discuss it with your account manager. It is approved case by case, and this guide does not cover it further.

## Changing your format

You cannot change the format per request. To change it, contact your account manager.

!!! warning "Changing format changes your identifiers"
    Tokens in a different format are different values. Before switching, plan how you will map existing stored values. If you store ATEL tokens today and move to STEL, the same customer will have a new identifier.

## What the format does not affect

- The `mask` value is always returned in the same masked form.
- The redirect to your callback URL never contains the number in any format, only `unique_ref`.
