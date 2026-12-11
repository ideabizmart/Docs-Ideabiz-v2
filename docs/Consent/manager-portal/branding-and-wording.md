# Branding, wording and languages

How your journey looks, what it says, in which languages, and how it appears when the link is shared.

## Branding and themes

Open **Branding & Themes** (Shared config). It has two tabs:

- **App**: everything for the journey chosen in the app bar. Changes here affect only this journey.
- **Platform theme**: the shared themes. Editing a shared theme changes it for every journey that uses it.

Each journey has **one default theme**, which every customer sees, plus **custom themes** that open with their own link. Which theme a customer gets, in this order:

1. **The link**: `?theme_code=CODE` picks a custom theme; `?theme=sub` the alternate theme; `?theme=primary` the default.
2. **The device**: the alternate theme, if you set it for this kind of device or surface.
3. **The default** theme.

On the **App** tab you can also:

- **Upload images** for each theme: logo, background and banners. Sizes are checked against the layout; a wrong size shows a warning but is not blocked. A crop window opens first (see [Cropping images](forms-and-fields.md#cropping-images)).
- **Override the theme's colours** for this journey only. Leave a colour blank to keep the theme's.
- **Pick the journey's footer.** Footers are kept on the **Footers** page. One footer can be the default for every journey that has none of its own.

The live preview shows the theme on a real journey page. Save, then **Reload** the preview.

New images and some changes wait for an admin's approval before customers see them. Once an image is approved you can reuse it freely.

## Media

**Media** (Shared config) lists the images you uploaded, filtered by app and kind. You can remove an old image. Only an admin can remove a shared image.

## Wording

Open **Wording** (Form stage) to change the text customers see, per language. Leave a line blank to use the default text.

- Legal and security text can't be changed here.
- The default text for every journey is set by IdeaBiz.
- Some wording edits wait for an admin before customers see them. The setup checklist shows how many are waiting.

## Languages

- The journey has a **default language**: English, Sinhala or Tamil.
- Customers can switch language on the page when you allow it in **Advanced config → Journey settings**.
- A link can choose a language with `?lang=si`, `ta` or `en`. A choice the customer makes on the page wins for the rest of the journey.
- Text you write (consent text, fields, options) is translated on the **Wording** page. The checklist shows what is still untranslated.

Developer detail: [Languages](../consent-v2/customization/languages.md).

## SEO and sharing

Open **SEO & sharing** (Initiate stage) for:

- the **page title** and **description** search engines show;
- the **share image** and texts shown when the link is shared on WhatsApp, Facebook, LinkedIn or X;
- keywords.

Variants can have their own title, description and image. The checklist warns when the title, description or share image is missing.

**Generate with AI** writes the title, description, keywords and share texts from your journey's name, form title, consent message and subscriptions, in the language you choose. By default it fills only empty tags. Nothing is saved until you review it and press **Save SEO**.

Journey links can appear in search results, because many businesses want that. If a journey must stay out of search, ask IdeaBiz support.

## Good images

| Image | Tip |
|---|---|
| Logo | A transparent PNG or SVG, readable at small sizes |
| Banner | Keep text away from the edges; phones crop the sides |
| Share image | 1.91 : 1, for example 1200 × 630 pixels |
| Capture guide example | A sample or specimen document, never a real customer's |
