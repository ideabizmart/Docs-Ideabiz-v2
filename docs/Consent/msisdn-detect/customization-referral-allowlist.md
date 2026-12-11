# Referral URL allowlisting

You can restrict which websites are allowed to start a detection for your application. This stops another site from copying your `client_id` and using it to start detections that count against your app.

## How it works

At the authorize step, we compare the referring site of the customer's request against the list of domains registered for your app. If the request comes from a domain that is not on your list, it is rejected before a session is created.

| Setting | Behavior |
|---------|----------|
| No referral domains registered | No referrer check is applied. |
| One or more domains registered | Only requests referred from those domains are accepted. |

## What to give us

Provide a comma-separated list of the domains that host the page which sends customers to the authorize URL, for example:

```
vendor.com,app.vendor.com
```

Give us domains, not full URLs or paths. Whether subdomains are covered automatically is not defined in the material available for this guide, so list every host you use (for example both `vendor.com` and `www.vendor.com`) and confirm the matching rules with your account manager.

## Things to watch for

- The check uses the browser's referrer information. If your page sends a referrer policy that removes it (for example `no-referrer`), the request may be rejected once the allowlist is on. Use a policy that sends at least the origin, such as `strict-origin-when-cross-origin`, on the page that links to the authorize URL.
- If you redirect through an intermediate page or short-link service, the referrer is that intermediate site. Register it, or avoid the hop.
- Mobile apps opening the URL in an in-app browser may not send a referrer. Test this on real devices before you turn the allowlist on.
- The exact response a rejected request receives (page or redirect) is not specified in this guide. Contact your account manager if you need it for your error handling.

## Callback URLs are separate

The referral allowlist controls who may **start** a detection. Your callback (redirect) URLs control where customers are **sent afterwards**. Both are registered at onboarding. The result is returned to the callback URL registered for your app. It is not taken from the request.

## Changing the list

Contact your account manager to add or remove domains. Do this before launching a new site or campaign domain.
