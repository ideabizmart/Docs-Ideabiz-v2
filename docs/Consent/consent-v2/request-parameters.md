# Request parameters

Add these to your [offer URL](entry-url.md). Anything not listed here is passed through (see the last row).

| Parameter | Required | Description |
|-----------|----------|-------------|
| `ref` | Recommended | Your own campaign or session reference. Returned unchanged, and queryable later. |
| `lang` | No | Language tag, for example `si`. **Overrides the app default.** Must be a language enabled for your app. Unknown values are ignored. |
| `theme_id` | No | Selects one of your assigned themes. Ignored unless the theme allows URL override. |
| `banner_id` | No | Selects one of your **approved** banners. Ignored if unknown or unapproved. |
| `amount` | Conditional | One-time charge amount. Only honoured when your app allows a vendor-supplied amount, and always limited to the minimum and maximum configured for your app. |
| `pack` | No | Comma-separated subscription pack codes to pre-select, for example `pack=SPORTS,MUSIC`. Only packs marked as selectable by URL are applied. |
| `sso` | No | Send the customer straight to a sign-in provider: `google`, `microsoft`, or a third-party provider's code such as `x12`. Ignored unless that provider is approved for your app. The customer can still continue without signing in. See [Sign-in providers](customization/sign-in-providers.md). |
| `security_ref` | Conditional | Reference from your anti-fraud vendor, when your app is configured to require one. |
| `security_vendor` | Conditional | Vendor name, for example `evina`. |
| *(any other)* | No | Extra parameters are echoed back to you (see below). |

Example:

```
https://consent.ideamart.io/v2/offer/summer-promo
  ?ref=camp-778
  &lang=si
  &pack=SPORTS
  &amount=50.00
```

## Extra parameters

Any other query parameters on your entry URL, such as `utm_source`, are carried through the journey. You get them back on the return redirect and in the `passthrough` object of the [native notification](notifications.md).

## Language behaviour

Your `lang` tag overrides the app default. It does **not** override a choice the customer makes on the page. If they use the language switcher, their choice wins for the rest of the journey.

When a customer explicitly picks a language, we remember it against their number for future journeys. Whether your `lang` tag or that remembered preference takes precedence is a per-app setting, because the right answer differs between campaign traffic and service portals. Ask during onboarding which you want. Your `lang` tag never overwrites a customer's remembered preference.

More detail is in [Languages](customization/languages.md).

## Parameters are checked on our side

Values you pass are only ever applied within what your app permits. An out-of-range `amount`, a pack that is not selectable by URL, an unapproved banner or an unassigned language does not break the journey. It is ignored, or limited, and the next source applies.
