# Customization overview

Consent v2 is configured, not coded. You describe the journey you want, and we run it. You apply the settings yourself in the manager portal (see the [manager portal user guide](../../manager-portal/index.md)), or your onboarding contact does. Everything on this page is **opt-in**. An app that turns none of it on runs the basic journey.

These pages describe what each option does for the customer and for your integration. Where to click in the portal is in the manager portal user guide.

## What you can customize

| Area | What you can change | Page |
|------|---------------------|------|
| What you collect | Text, choices, locations, files, scanned codes and links, with validation. | [Custom fields](custom-fields.md) |
| How you link | Variants with fixed choices, and per-customer pre-filled links. | [Variants and pre-filled links](variants-prefilled-links.md) |
| How it looks | Colors, logo and banners. | [Branding and theming](branding-theming.md) |
| Form layout | Several forms in a row, with rules for when each shows. | [Multiple forms and show-rules](forms-show-rules.md) |
| Language | Which languages, and which source wins. | [Languages](languages.md) |
| What you sell | Subscription, one-time charge, payment methods. | [Subscription and payment options](subscription-payment.md) |
| Extras | Add-ons and pack codes. | [Add-ons and packs](add-ons-packs.md) |
| Who the customer is | Mobile number and sign-in as authentication methods: required, optional or off. | [Authentication](authentication.md) |
| Identity | Google, Microsoft or third-party sign-in. | [Sign-in providers](sign-in-providers.md) |
| Several brands | Multiple journeys on one registration. | [Shared core app and multiple journeys](shared-core-journeys.md) |
| Posters and events | Journey QR, open and close times, result page buttons, number pre-fill, thank-you email or SMS. | [Open times, result page and QR](open-times-result-page.md) |

## How settings are applied

A URL parameter wins over your journey's setting, which wins over the platform default, but a link can never select something your app is not approved to use. See [Setting precedence](../how-it-works.md#setting-precedence).

## Safe by default

- Everything that could expose a journey to a customer starts switched off ([Features are switched on per app](../how-it-works.md#features-are-switched-on-per-app)). A journey is checked before it goes live.
- Validation always runs on our servers. A customer cannot skip a rule by editing the page.
- Changing your configuration never affects journeys already in progress, and never rewrites what a customer already agreed to.

## The onboarding checklist

The [onboarding checklist](../onboarding-checklist.md) lists what to decide and supply for each of these areas.
