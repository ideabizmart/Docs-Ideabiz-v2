# Languages

Three parties have a say in the page language, so the order is explicit.

| Priority | Source | Set by |
|----------|--------|--------|
| 1 | The customer picks from the language switcher on the page. | The customer, at any time. |
| 2 | Your `lang` tag on the entry URL, **or** the customer's saved preference for their number. | Your link, or a previous journey. |
| 3 | Your app's default language. | Onboarding. |
| 4 | English. | Platform default. |

## Vendor tag or saved preference

Priority 2 holds two competing sources. A per-app setting, **language priority**, decides which wins when both are present:

- **Your `lang` tag** (the default) suits campaign traffic. A Tamil-language creative should land on a Tamil page, even for a subscriber who once browsed in Sinhala.
- **The customer's saved preference** suits service portals, where the subscriber's own past choice matters more than the link they clicked.

Ask during onboarding which you want.

## Rules

- Only languages **enabled for your app** are accepted. An unknown or unassigned `lang` value is ignored and the next source applies, so a stale link degrades instead of erroring.
- Only an **explicit customer selection** is saved against the customer's number. Your `lang` tag is a campaign instruction, not a personal preference, so it never overwrites a saved choice.
- The number is not known at entry, so a saved preference can only be applied once detection or OTP resolves it. The language is then re-resolved, but **only** if the customer has not already chosen. We do not switch a page the customer just set.
- You receive the language used and which source won in the notification (`session.language`, `session.language_source`).

## Translating your content

Labels, help text and placeholders on your custom fields, and wording on the pages, can be translated per language. If a translation is empty, the text you typed is used. See [Custom fields](custom-fields.md) and [Branding and theming](branding-theming.md).

## What to send during onboarding

- The languages to enable, and your default.
- Language priority: your `lang` tag or the customer's remembered choice.
- Translations for your fields, consent text and any reworded page text.
