# Create and launch a journey

A journey is created **switched off**. You set it up step by step in the setup wizard, check it, and then launch it. Until you launch, its link tells customers it is not available.

## The Applications list

**Applications** (under Journeys) is the portal's main screen. It lists every journey you can see, with its status and readiness, and counts at the top: journeys, live, ready, and needs fixing. Filter by **Live**, **Off** and **Needs fixing**, or search by name.

| Button | Opens |
|---|---|
| **+ New journey** | The New journey page (below) |
| A journey's name, or **Open** | Its [app page](#the-app-page) |
| **Advanced** | Every setting of the journey on one page |
| **Classic form** | The older step-by-step way to create a journey, and the way to [add another journey to an application](#more-than-one-journey-for-an-application) |

## New journey

Press **+ New journey**. The page has a few sections and a live summary on the right of what will be created.

### 1. Where does it run?

The application whose IdeaBiz identity sends codes by SMS, subscribes and charges. You may see some of these choices:

| Choice | When to pick it |
|---|---|
| **Self-serve** | No application needed. Pick a template and start. The journey starts with no authentication, on a public billing pack |
| **Shared application** | Recommended when offered. Nothing to set up |
| **One of my applications** | An IdeaBiz application that already has header enrichment set up for you |
| **New application** | Ask an admin to set up your IdeaBiz application. The page sends a request instead of creating the journey |

If your business's tier does not include MSISDN Detect, you are offered only self-serve, with a note and a way to ask for an upgrade. See [Tiers](billing.md#tiers-what-your-business-may-use).

### 2. Describe it (optional)

Tell the portal in your own words what customers do on this journey, for example *"Visitors at our stand sign up for a test drive and give their email"*. The AI suggests a form and consent text to go with it. Tick to use the suggestion. It then takes the place of a template. Nothing is saved until you create the journey, and you can change everything later.

### 3. Start from a template (optional)

Ready set-ups: **Simple consent**, **Lead capture form**, **Event registration** and **Document collection (KYC)**, plus any your admin added. Pick one and answer its few questions, such as your company name or the event dates. The journey is made with the template's settings, consent text and form fields already in place. For self-serve this section is called **What do you want to collect?**

If part of a template can't be saved, the journey is still created and a message says which part to finish by hand.

### 4. The journey

| Field | Notes |
|---|---|
| **Journey name** | Required. Shown in the portal, and filled in from the template for self-serve |
| **Link name** | Random by default. Make it readable if you like, for example `summer-promo`. It must be unique. It becomes `https://consent.ideamart.io/v2/offer/<link name>` |
| **Language** | The journey's default language: English, Sinhala or Tamil |
| **Return URL** | Where customers go at the end, an `http(s)` address. Self-serve may leave it empty: the customer then sees a thank-you page |

You can change the look, logo and colours later in the **Landing page** step.

Press **Create & set up**. The setup wizard opens on the new journey.

**A new application** shows **Send for approval** instead. An admin reviews it. Once approved, the journey appears in Applications and you set it up there in the wizard. A request for a new application can't use a template yet.

## The setup wizard

The wizard follows the customer's journey one step at a time.

- **Left:** the steps, each with its state (Done, Needs attention, Blocker, Not used) and its counts of warnings and blockers.
- **Middle:** the settings of the step. Each card saves by itself and shows when it is saved.
- **Right:** a live preview of the real customer page for the step, in phone or larger sizes.

Each step ends with a **Checks** card: what is fine, what needs attention and what blocks launch. Each problem has a **Fix** link to the right place. **More settings** opens extra settings in a side panel; the wizard checks again when you close it.

| Step | What you set |
|---|---|
| **Basics & link** | Journey name, what it is for, the journey link (built from the link name), language, and the application |
| **Landing page** | Theme (colours, layout, images; fine-tune it in Branding), and the search and sharing text |
| **Authentication** | Mobile number and sign-in: each **Required**, **Optional** or **Off**. More settings: sign-in providers, captcha, code and SMS sender, open times and result page, fraud protection |
| **Forms & fields** | Extra questions: text, choices, photos, files, QR and barcode scans, with AI checks if you need them. More settings: form builder, capture guides, AI budget |
| **Consent** | What the customer reads and agrees to |
| **Subscribe or pay** | The subscription or one-time charge, payment gateways, charge amount, add-ons and packs. A journey whose consent is only an agreement shows **Nothing to sell** |
| **Result & delivery** | Where the customer returns, where the results go, and optional visit measurement (analytics) |
| **Review & launch** | The final check, the link and QR, and the **Launch** button |

Each step is explained in [Journey settings](journey-settings.md) and [Forms and fields](forms-and-fields.md).

## Review & launch

The last step shows one of three states:

| State | Means |
|---|---|
| **N blocker(s) to fix** | The journey can't work yet. The **Blockers** card lists them with their steps. **Launch** unlocks when every blocker is fixed |
| **Ready to launch** | Everything needed is in place. Warnings, if any, don't stop a launch |
| **Live** | Customers can use the link now |

It also shows your **link and QR**, ready to share once you launch.

**Settings review** checks that settings that depend on each other fit together, for example files set to be removed after sending but no destination that sends them, an email to the customer when the journey never asks for an email, a destination still waiting for approval, or an AI photo check with no AI budget. Each finding says what is wrong and which setting to change. Findings are advice; only blockers stop a launch.

**Ask the AI for suggestions** adds a few more findings written by an AI from the same settings ([What the AI is sent](payments-and-ai.md#what-the-ai-is-sent)). It can be wrong, so check each suggestion before you act on it. The button is hidden when AI is not available.

**Launch** asks you to confirm: *Customers can use its link straight away.* **Pause** asks too: *Customers on its link see it as unavailable until you launch it again.*

!!! tip "Test before you share"
    Open the link on a phone, on mobile data and on Wi-Fi, and go through the journey as a customer. Check the result arrives where you expect ([Results and where the data goes](results-and-data.md)). Then share it.

## Advanced config

**Advanced config** holds every setting of a journey on one page. Use it when you know which setting you want. The app page marks links to it as *Optional*, and **Advanced** opens it from the Applications list. The settings are the same as in the wizard.

## The app page

Open a journey from Applications. From the top:

- **The journey card**: name, whether it is live, the link with **Copy**, and the QR code with **Download QR**. Buttons open **Integrations**, **Journey settings**, **Consent & fields** and **Build URL**. When the app has more than one journey, tabs above the card switch between them; a green dot means live.
- **Overview cards** for the selected journey: payments, forms and fields, add-ons and packs, sign-in, where data goes, AI, links, and the last 30 days of journeys. Click a card to open that part.
- **Ready to go live?**: only what still needs fixing or checking. **Show all checks** lists the ones that pass too.
- **Extended configuration**: a link to every setting, grouped by what it does (customer journey, money and offers, customers and files, results), then the **Business** card and links to reports.
- **Summary / Print**: every setting on one page you can print or save as PDF. Secrets are left out.

## Journey map

**Journey map** (under Journeys) draws the customer's path as a picture, from the link to the result: the screens a customer sees in order, what can stop them on the way, and what happens behind the screens. Each box opens the page that sets it, for the journey chosen in the app bar. Use it to explain a journey to your team, or to find where a setting lives.

## More than one journey for an application

One application can run several customer links. Each is its own journey, with its own link, branding, forms and payments. They share the application's identity, which codes, subscriptions and charges run under.

1. Open **Applications** and choose **Classic form**.
2. Pick **Add another Extended journey to an existing application**. If your platform has a default shared application, it is already picked.
3. Choose the application and give the new journey its own link name.

Give each journey its own **return (redirect) URL**. Otherwise its customers return to the application's first redirect URL, which may belong to another journey. When you pick an application, the page shows its redirect URLs and warns you if:

- it has none, so the journey can't send the customer back;
- it is API-only, and a journey needs a browser address;
- your journey's URL isn't in its list. Merchant OAuth sign-in only accepts listed URLs.

**Update the app's redirect URLs** fixes the list there and then. It changes the application for every journey on it.

Only the first journey of an application gets the automatic link from your existing integrations; share every other journey with its own link. Why, and how results tell journeys apart: [Shared core app and multiple journeys](../consent-v2/customization/shared-core-journeys.md).

## Changing a live journey

Most changes apply as soon as they are saved. Some wait for approval before customers see them, such as a new sign-in provider, branding images, some wording, payment configs and file destinations. The page shows **Waiting for approval** on those. See [Approvals](team-and-approvals.md#approvals).

To stop new customers while you change something big, **Pause** the journey on Review & launch, then launch it again.

## Checklist

- [ ] Every blocker on Review & launch is fixed.
- [ ] The return URL is yours and works.
- [ ] The consent text and terms links are final, in every language you offer.
- [ ] At least one destination receives the result, and a test result arrived.
- [ ] The look is right on a phone: logo, colours, banner and share image.
- [ ] Approvals you need (sign-in, branding, payments, destinations) are approved.
- [ ] You went through the journey yourself on the live link.
