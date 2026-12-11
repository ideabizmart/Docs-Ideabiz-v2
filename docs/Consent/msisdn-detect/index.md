# MSISDN Detect — Overview

MSISDN Detect identifies a mobile subscriber's phone number (MSISDN) when they open your web page over their mobile data connection. The customer does not type anything, receive an SMS or approve a prompt. You send them to one URL, we detect the number, and we return them to your site with a reference you can use to fetch the result.

This section is for developers and vendors integrating with the service. It covers how to call it, what comes back, and what you can customize for your application.

## The integration in two steps

1. **Redirect** the customer's browser to the authorize URL. We detect the number and redirect back to your site with a reference.
2. **Look up** the result from your backend, using that reference, through the IdeaBiz API Gateway.

```
your page
   │  redirect
   ▼
https://consent.ideamart.io/web/v1/authorize?client_id=…&ref=…
   │
   │  we handle: session, detection, fallbacks
   │
   ▼
your callback?ref=…&unique_ref=HE-…&status=DETECTED|NOT_DETECTED
   │
   ├── we POST a notification to your endpoint   ← push (optional)
   └── your backend calls the status API         ← pull (authoritative)
```

Three things to hold onto:

1. **The redirect is a hint.** It tells you the outcome, but it travels through the browser. Do not deliver value based on it alone.
2. **The status API is the truth.** Confirm server-side with the `unique_ref` before you act on a number.
3. **You never receive the raw number by default.** The value you get back is a token specific to your application (see [Response and MSISDN formats](response-formats.md)).

## What you need before you start

| Item | Where it comes from |
|------|---------------------|
| `client_id` | Issued to you during onboarding. Identifies your app on the web endpoints. |
| An application on IdeaBiz API Manager | Used to obtain the Bearer access token for the status API. |
| One or more redirect (callback) URLs | You provide these during onboarding. We only redirect to registered URLs. |
| Referral domain(s) | Optional. See [Referral URL allowlisting](customization-referral-allowlist.md). |
| Number format | Chosen during onboarding. See [Number format choice](customization-number-format.md). |

## Good to know

- Detection by network header works on **mobile data only**. A customer on WiFi is usually reported as `NOT_DETECTED` unless a return-visit method is enabled for your app. See [Detection methods](customization-detection-methods.md).
- The whole redirect chain normally completes in well under a second. The customer sees your page load, nothing in between.
- The `ref` you send is for your own tracking. We return it unchanged.
- Always handle both `DETECTED` and `NOT_DETECTED`. The redirect happens either way.

## Public domains

| Domain | Used for |
|--------|----------|
| `consent.ideamart.io` | Web entry point (HTTPS). This is the only URL you send customers to. |
| `msisdndetect.ideamart.io` | Part of the detection hop. The customer's browser is redirected through it automatically; you do not link to it. |
| `ideabiz.lk/apicall` | IdeaBiz API Gateway. Your backend calls the status API here. |

## Where to go next

- [How detection works](how-it-works.md)
- [Entry point and request parameters](authorize.md)
- [Response and MSISDN formats (ATEL/STEL/ETEL)](response-formats.md)
- [Notifications and callbacks](notifications.md)
- [Error codes](error-codes.md)
- Customization: [number format](customization-number-format.md), [detection methods](customization-detection-methods.md), [referral allowlist](customization-referral-allowlist.md), [other behavior](customization-other.md)
