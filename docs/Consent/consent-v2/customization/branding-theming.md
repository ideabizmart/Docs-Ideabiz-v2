# Branding and theming

Each journey has its own look. You customize colors and logo in the manager portal ([Branding, wording and languages](../../manager-portal/branding-and-wording.md)), or supply the artwork during onboarding.

## What you can brand

| Element | Notes |
|---------|-------|
| Theme | The set of colors and styles for your pages. You can have more than one theme assigned to a journey. |
| Logo and banner | Separate artwork for mobile and desktop. A journey can have several banners. |
| Page title, description and sharing image | Used when your offer URL is shared or indexed. |
| Wording | Text on the pages can be reworded per language. |
| Analytics | Optional analytics IDs for secondary tags. |

## Choosing a theme or banner from a link

Pass `theme_id` or `banner_id` on the entry URL (see [Request parameters](../request-parameters.md)). Without them, your default theme and banner show. A [variant](variants-prefilled-links.md#variants) can also fix a theme or banner for a campaign, and lock it.

## Rules to know

- **Banners need approval** before they can be selected by URL.
- **Colors must be readable.** Text and background pairs must meet a 4.5:1 contrast ratio before a theme is accepted. This is an automated accessibility check, not a conformance guarantee. Full accessibility validation needs manual testing with assistive technology and expert review.
- **Alt text** is needed for your artwork.
- **Wording changes** apply per app and per language together. You can reword a string in Sinhala and leave English as it is. Customer-facing text can only use the placeholders that string allows.
- Pages work on small screens. They are designed mobile first, down to 320 px wide.

## What to send during onboarding

- Logo and banner artwork for mobile and desktop, with alt text.
- Your brand colors, or the theme you want to start from.
- Page title, description and sharing image.
- Any wording changes, per language.
- Analytics IDs, if you want them.
