# Links, QR codes and pre-filled links

Every journey has one public link and a QR code. You can add options to the link, give one customer a link with their answers already filled in, and put several journeys behind one link page.

## Your journey's link

The link is on the journey card of the app page, with **Copy**, and in the wizard's Review & launch step:

```
https://consent.ideamart.io/v2/offer/<link name>
```

The word `offer` can be another word you choose (see [The word in your link](journey-settings.md#basics-link)).

### Options you can add to the link

**Build URL** (journey card) adds options to the link for you: your own reference (`?ref=`), the language (`?lang=si`, `ta` or `en`), a theme, a campaign. Options that come from your own settings:

| Add | Does |
|---|---|
| `?theme_code=CODE` | Opens with one of your custom themes (`?theme=sub` the alternate theme) |
| `?form=CODE` | Starts at the form with that [form code](forms-and-fields.md#form-codes) |
| `?code=1` | Opens straight to the **Have a link code?** box |
| `?<parameter>=value` | Fills a field set to [fill from the link](forms-and-fields.md#fill-a-field-from-the-link) |

Every other parameter, and how values are checked: [Request parameters](../consent-v2/request-parameters.md).

### The Integrations page

**Integrations** (journey card) has, on one page: every link of the journey, the QR code with **Download QR (PNG)** for posters and stands, the return URL, the server notification and the APIs, in native or TMF format. Give it to your developers.

### QR codes

Every journey, form code, pre-filled link and link page has its own QR code. Download it, show it full screen, or print it on a poster.

## Pre-filled links

A pre-filled link opens your journey with some answers already filled in, for one customer. Open **Pre-filled links** (Initiate stage).

You can:

- make **one link**, enter **several** in a form, or make a **batch** from a CSV or Excel file and map its columns to your fields. Use `[XXXX]` in names to number them;
- **lock** the filled answers so the customer can't change them;
- allow **one use**, a set number of uses, or unlimited. A use is a completed journey from the link;
- set an **expiry date**; after it, the link opens a normal, empty journey;
- **bind a mobile number**, so the link's 8-digit code works only for that number;
- carry an **offer**: a subscription, add-ons or a pack code, already chosen;
- **disable** a link: it stops working at once;
- search and filter by state (new, opened, completed, used up, expired, disabled);
- **download** the links as a file, or with their QR codes, and share them. You can set the QR colours, logo and layout.

Each link has a full link (`.../v2/offer/<link name>/K7M3QXR`), a short link (`https://consent.ideamart.io/s/K7M3QXR`), its link code and an 8-digit access code. The link carries only the code: the values, the lock and the offer stay on our side, so editing the link can't change them.

**Form filler** users in your team work only here. See [Roles](team-and-approvals.md#roles).

What the customer sees, which fields are never pre-filled, and the API for creating links from your own system: [Variants and pre-filled links](../consent-v2/customization/variants-prefilled-links.md#pre-filled-links).

### How a customer uses a code

A customer who has a code but not the link can type it: a **link code** on the landing page (**Have a link code?**, or send them `.../v2/offer/<link name>?code=1`), an **8-digit access code** on the form step, or a **pack code** on the subscription step when the journey accepts pack codes. When code entry is offered, and how it is protected against guessing: [Entering a code by hand](../consent-v2/customization/variants-prefilled-links.md#entering-a-code-by-hand).

## Link pages

A **link page** is one link and QR, at `https://consent.ideamart.io/v2/page/<link name>`, that offers one or more of your business's journeys as buttons, in your theme and banner. A shop QR, for example, can offer a newsletter sign-up and a payment side by side.

Open **Link pages** (under Journeys), or your business on **Businesses & Users**.

1. Press **New link page**.
2. Enter the **Page name** and the **Link name**. The link name can't be changed later.
3. Choose a **Theme** and a **Banner**, or leave the defaults.
4. **Add a journey** for each button. Give each an optional **button label** (up to 80 characters), and order them with **Move up** and **Move down**.
5. Save. Copy the link, or **Download QR**.

- Opening a link page records nothing. A journey, and its transaction, starts only when the customer picks one.
- A journey that is switched off is hidden on the page, and marked *Journey off, hidden on the page* in the editor.
- A journey moved to another business shows as *no longer available here*.
- The business **owner** creates, edits and deletes link pages. Other members see the list and the QR.

## Variants

A **variant** is a second part of the link, for example `/v2/offer/summer-promo/sports-pack`, that presets packs, the charge amount, the theme, the banner, the language or field defaults for a campaign. Variants are set up with IdeaBiz during onboarding. See [Variants and pre-filled links](../consent-v2/customization/variants-prefilled-links.md).
