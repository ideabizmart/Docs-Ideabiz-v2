# Shared core app and multiple journeys

One vendor account can run **several branded consent journeys** that share one underlying registration. You register once, keep a single `client_id`, and publish as many journeys as you need.

## What this gives you

Each journey has its own:

- **Slug** and public URL: `https://consent.ideamart.io/v2/offer/{slug}`
- **Look**: theme, banner, logo and page wording
- **Consent configuration**: consent text, fields, forms, subscription or charge, and payment options

All journeys share:

- Your registered app and `client_id`
- Your registered redirect URLs
- Your lookup API access. Results from every journey are scoped to your application.

Typical uses are separate campaigns, separate brands, or separate services under one company.

## Reaching each journey

| Entry | Goes to |
|-------|---------|
| `https://consent.ideamart.io/v2/offer/{slug}` | That journey. Use this for every journey. |
| `https://consent.ideamart.io/v2/offer/{slug}/{variant}` | That journey, with the variant's choices. |
| `/v2/authorize?client_id=…&variant=…` | Your OAuth2 client's journey. See [OAuth2 integration](../oauth2.md). |
| `/web/v1/authorize?client_id=…` | **The first journey set up** for the `client_id`. |

## The automatic MSISDN Detect handoff

If you already integrate MSISDN Detect and Consent v2 is switched on for your app, your existing `/web/v1/authorize?client_id=…` link redirects into a Consent v2 journey automatically.

With **more than one** journey on a `client_id`, that automatic handoff cannot know which one you mean. It goes to whichever journey was set up **first**. Every other journey is reached only by its own `/v2/offer/{slug}` link.

If it matters to you which journey should receive the automatic handoff, say so during onboarding.

## Telling journeys apart in results

- The `slug` field in the [native notification](../notifications.md#native-notification-format) names the journey.
- Use your own `ref` value to group journeys by campaign. It is returned unchanged on the redirect, in the notification, and in the [lookup API](../lookup-api.md).
- Lookup results are scoped to your application, so you can look up a journey with your reference whichever of your slugs it ran on.

## Setting it up

1. Register your app once and get your `client_id`.
2. For each journey, agree a slug during onboarding, and decide its look, fields, consent and action.
3. Say which journey, if any, should own the automatic `/web/v1/authorize` handoff.
4. Test each slug end to end, on mobile data and on desktop.

See the [onboarding checklist](../onboarding-checklist.md).
