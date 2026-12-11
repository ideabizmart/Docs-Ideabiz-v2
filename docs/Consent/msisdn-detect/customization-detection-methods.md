# Detection methods

Your application is configured with an ordered list of detection methods. The order is the priority: we try the first, and move to the next only if a number was not found. You choose the combination at onboarding, and can ask your account manager to change it later.

## Methods

| Method | How the number is found | Works when | Notes |
|--------|------------------------|------------|-------|
| `HE` | The mobile network adds an encrypted subscriber header. | Customer is on mobile data. | The default. No page is shown. |
| `STRICT_HE` | Same as `HE`, with nothing else. | Customer is on mobile data. | Exclusive: cannot be combined with other methods. No intermediate page. |
| `COOKIE` | A previous successful detection is remembered in the customer's browser and recovered on the next visit. | Return visits, including on WiFi. | Needs the short "Detecting…" page. |
| `LOCALSTORAGE` | Same idea as `COOKIE`, using browser storage. | Return visits, including on WiFi. | Needs the short "Detecting…" page. |

Two further methods exist for network-based resolution, including for customers whose connection uses IPv6. They depend on operator-side infrastructure and are enabled per application on request. If HE alone gives you a low detection rate, ask your account manager whether they are available for your traffic.

## Common combinations

| Configuration | Behavior |
|---------------|----------|
| `HE` | Network header only. If it is not on mobile data, `NOT_DETECTED`. |
| `HE,COOKIE` | Network header, else recover a previous detection from the cookie. Pure redirects, no page shown. |
| `HE,COOKIE,LOCALSTORAGE` | As above, with browser storage as a further fallback. Shows the brief detecting page. |
| `STRICT_HE` | Network header only. Never shows a page. |

## How the browser methods behave

- **First visit on mobile data:** the number is found by header, and remembered for next time.
- **Later visit on WiFi:** the header is absent, so the remembered detection is used.
- **Security:** the remembered key is rotated every time it is used, so a copied key stops working after the next legitimate use. This is handled by the platform; you do nothing.
- Recognition is tied to the customer's device and browser. A different device or a cleared browser starts again from `HE`.
- The `msisdn.detectionMethod` in the status response shows which method succeeded (`BROWSER` for cookie or storage).

## Rules for the list

- Method names are case-insensitive. Duplicates are ignored.
- `STRICT_HE` cannot be combined with anything else.
- An empty list means `HE`.
- If an unrecognized name ever appears, it is ignored and the valid ones are used. If none are valid, `HE` is used.

## Choosing

| Goal | Suggested configuration |
|------|-------------------------|
| Fastest, no extra page; mobile data only | `HE` or `STRICT_HE` |
| Recognize returning customers on WiFi without showing a page | `HE,COOKIE` |
| Maximum coverage for returning customers | `HE,COOKIE,LOCALSTORAGE` |

If you enable `COOKIE` or `LOCALSTORAGE`, the "Detecting…" page appears in the flow. You can brand it. See [Other configurable behavior](customization-other.md).

!!! note "Privacy"
    Remembering a detection in the browser is your decision to enable. Consider whether your own privacy notice covers it.
