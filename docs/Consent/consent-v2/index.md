# Consent v2 — Overview

Consent v2 is a configurable journey service for your app. You send the customer to one URL. We run the steps your app is set up for, which can include number detection, OTP verification, forms, consent, a subscription or a one-time charge, and payment. Then we return the customer to your site with a reference.

This section is for developers, merchants and vendors who integrate with the service. It covers how to call it, what comes back, and what you can customize.

## What a journey can include

| Step | What happens |
|------|--------------|
| Number detection | We detect the customer's mobile number on mobile data. If that is not possible, the customer types it. |
| OTP | The customer confirms the number with a one-time PIN. |
| Forms and custom fields | You collect the details you need: text, choices, locations, files, scanned codes and more. |
| Sign-in (optional) | The customer can identify themselves with Google, Microsoft or a third-party provider. |
| Consent | The customer reads and accepts the terms you configured. |
| Subscription or charge | A new subscription, or a one-time payment. |
| Payment | Operator billing or another payment method, depending on your setup. |
| Outcome | The customer sees a receipt and returns to your site. |

Steps that your app does not need are skipped. You choose the combination during onboarding.

## The integration in three steps

1. **Send** the customer to your entry URL (or start an OAuth2 authorization).
2. **Receive** the redirect back to your site, and the server-to-server notification we POST to your endpoint.
3. **Confirm** the result from your backend with the lookup API before you deliver value.

## What you need before you start

| Item | Where it comes from |
|------|---------------------|
| A registered application and `client_id` | Issued during onboarding. |
| A **slug** | Agreed during onboarding. It becomes part of your public URL, for example `summer-promo`. |
| A callback (return) URL | You register it during onboarding. We only redirect to registered URLs. |
| A notification endpoint | Optional but recommended. You choose the format and the authentication. |
| An application on the IdeaBiz API Gateway | Used to get the Bearer token for the lookup API. |

The full list is in the [onboarding checklist](onboarding-checklist.md).

## Where to go next

- [How it works](how-it-works.md): the model behind a journey.
- [Entry URL](entry-url.md) and [Request parameters](request-parameters.md): how to start a journey.
- [OAuth2 integration](oauth2.md): use a standard OAuth2 client library.
- [Return to your site](return-to-your-site.md), [Notifications](notifications.md) and [Lookup API](lookup-api.md): how you learn the result.
- [Code examples](code-examples.md): PHP, Node.js and Python.
- [Customization](customization/index.md): change the flow to fit your service.
- [Troubleshooting](troubleshooting.md) and [Error codes](error-codes.md).
