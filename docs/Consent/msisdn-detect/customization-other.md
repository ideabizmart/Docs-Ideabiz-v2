# Other configurable behavior

Besides [number format](customization-number-format.md), [detection methods](customization-detection-methods.md) and the [referral allowlist](customization-referral-allowlist.md), these settings are available per application. All of them are set by us during onboarding or on request. Contact your account manager to change any of them.

## Callback URLs

One or more URLs the customer is returned to after detection. Register every URL you will use, including test and staging hosts.

## Parameter passthrough

Off by default. When on, any extra query parameters on the authorize URL are appended to your callback URL. Without it, only the parameters listed in [Entry point and request parameters](authorize.md) are returned.

## Custom parameters and service identity

You can send `service_code`, `service_name` and up to five `p_<key>` parameters on any request, with no setup. They are returned on the redirect, the result and the notification. Use them to carry campaign, region or tier information through the flow without keeping server state.

## Server notification URL

An endpoint of yours that receives a server-to-server POST when detection completes. See [Notifications and callbacks](notifications.md).

## Detection page branding

When your detection methods include `COOKIE` or `LOCALSTORAGE`, a short "Detecting…" page is shown. You can customize it.

| Setting | What it changes |
|---------|-----------------|
| `title` | Browser tab title. |
| `loadingText` | Main heading, for example "Please wait…". |
| `subText` | Message under the heading. |
| `bgColor`, `textColor` | Page and text colors (any CSS color). |
| `spinnerColor`, `spinnerTrack` | Progress bar color and its track. |
| `fontFamily` | Font stack. |
| `loadingIcon` | URL of an image, GIF or SVG shown instead of the default animation. |
| `gaId` | A Google Analytics measurement ID to load on the page. |

Any setting you do not provide uses the platform default.

!!! note "Custom loading icon"
    The page only loads images from approved sources. Send the icon file to your account manager to be hosted for you, rather than linking to your own server. An icon from another host will not display.

Example of what you would send us:

```json
{
  "title": "Verifying",
  "loadingText": "Please wait…",
  "subText": "Checking your connection",
  "bgColor": "#0b1020",
  "textColor": "#ffffff",
  "spinnerColor": "#ff6600"
}
```

## Link previews and crawlers

When a non-browser agent opens your authorize URL (chat apps, social previews, crawlers, scripts), the detection chain cannot work for it. Your app is set to one of:

| Policy | What happens |
|--------|--------------|
| `BLOCK` (default) | The agent receives a preview page. No detection flow is started and nothing is recorded. |
| `BLOCK_NOTIFY` | The same preview page, and the hit is recorded as not detected so you can see the traffic. Repeated identical hits are counted together. |
| `ALLOW` | The flow proceeds as normal. |

The preview page is built for link unfurling, so your link looks right when shared in chat apps. You can customize its title prefix, description, logo URL and site name.

```json
{
  "titlePrefix": "Verify your number",
  "logoUrl": "https://static.ideamart.io/static/app/box.png"
}
```

As with the loading icon, logos must be hosted on an approved source. Send the file to your account manager.

## Detection protocol

The detection hop needs plain HTTP for the network to add its header. Your app uses one of these modes:

| Mode | Behavior |
|------|----------|
| `ANY` (default) | Accepts HTTP or HTTPS. An HTTPS request proceeds without the network header and reports `NOT_DETECTED`. |
| `HTTP` | Always uses the HTTP hop. Best detection rate, but may fail in browsers that have remembered a strict-HTTPS rule for the domain. |
| `OVERRIDE` | You choose per request with `protocol=http` or `protocol=https` on the authorize URL. |

## Out-of-order and replay handling

When a customer reopens or bookmarks an intermediate link, the platform treats it as out of order. Your app is set to one of:

| Setting | Behavior |
|---------|----------|
| `SILENT` (default) | The customer is redirected to your callback with `status=INVALID_STATE`. |
| `ERROR` | The customer sees an error page instead. |

## Security validation

Optional integration with an anti-fraud provider. Available providers, and what each requires, are confirmed during onboarding. Request parameters and results are in [Entry point and request parameters](authorize.md) and [Error codes](error-codes.md).

## Flow type

The default `HE_ONLY` flow has no visible steps. A `MULTI` flow, which shows the customer a page with verification options, also exists. The options it presents are not described in this guide. If you need it, ask your account manager.

## Precheck and subscription data

Settings exist to add precheck or subscription status to responses, or to withhold the number unless a check passes. These are not generally available. Ask your account manager.

## Test mode

For development, your app can be set to return the result as a JSON page instead of redirecting. Ask your account manager to switch your app to test mode and back.
