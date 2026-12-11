# Manager portal user guide

The **Consent Manager** is the portal where a business builds and runs its Consent v2 journeys. You set up the pages your customers see, decide what each journey asks for and charges, choose where the results go, follow every transaction, and look after your team and your billing.

Address: **<https://consent.ideamart.io/v2/manage/>**

Other pages on this site call it "your account portal". It is the same portal.

## Who this guide is for

| You are | Start with |
|---|---|
| New to the portal | This page, then [Create and launch a journey](create-and-launch.md) |
| Setting up what customers are asked | [Journey settings](journey-settings.md) and [Forms and fields](forms-and-fields.md) |
| Collecting ID cards, photos or PDFs | The [Document uploads manual](document-uploads.md) |
| Sharing links and QR codes | [Links, QR codes and pre-filled links](links-and-qr.md) |
| Looking after results | [Results and where the data goes](results-and-data.md) and [Activity and reports](activity-and-reports.md) |
| On your phone | [Mobile view](mobile-view.md) |
| The business owner | [Team, roles and approvals](team-and-approvals.md) and [Billing](billing.md) |
| A Form filler or Finance user | [What a Form filler or Finance user sees](team-and-approvals.md#what-a-form-filler-or-finance-user-sees) |
| A developer | The [Consent v2 developer documentation](../consent-v2/index.md) |

## Sign in

1. Open <https://consent.ideamart.io/v2/manage/>.
2. Press **Sign in with Ideamart SSO** and sign in with your IdeaBiz or Ideamart account.
3. The first time, the portal opens on **Applications**. If you have no journey yet, the page shows how to create your first one.

**Company sign-in.** If your business has turned on company sign-in, your owner gives you a sign-in link of its own. It opens the same page with your company's Microsoft or Google button. Your directory groups decide your role, and they are checked every time you sign in. See [Company sign-in](team-and-approvals.md#company-sign-in-microsoft-or-google).

**Sign-in did not complete.** The message under the button says why, for example a cancelled sign-in or an account without access. Try again. If your company sign-in refuses you, ask your business owner to check which groups are mapped to a role.

!!! note "Access during the pilot"
    While the platform is in its pilot phase, the portal may be available from Sri Lanka only, and your browser may ask for an extra access password before the sign-in page. If you see a page called **This service isn't available here** or **Please sign in to continue**, see [Troubleshooting](troubleshooting.md#pages-you-may-see-instead-of-the-portal).

## The screen

The portal has three parts: the app bar at the top, the menu on the left, and the page in the middle.

**The app bar** (under the top of the page). Choose the app (journey) you are working on here. It stays with you on every page that is about one app, such as the setup wizard, journey map, SEO, wording, payments and links, so you choose once. Change it and the page you are on reloads for the other app. The bar also shows whether the app is live, how many setup steps are done, and has shortcuts to the setup wizard, the journey map and the customer link.

**The menu** (left). From the top:

| Group | What is in it |
|---|---|
| **Journeys** | **Applications** (all your journeys), **Journey map**, **Link pages** |
| **Journey setup** | Appears once an app is chosen. The journey's settings in the order a customer meets them, from 1 to 7 (see below) |
| **Activity & approvals** | **Transactions**, **OTP Txns**, **Payment Transactions**, **Inbox** (requests and approvals) |
| **Subscriptions & billing** | **Subscriptions**, **Billing**, **Businesses & Users**, **Company browser** |
| **Shared config** | **Branding & Themes**, **Media**, **Footers** |
| **System** | **User Guide** (the short guide built into the portal) |

Fold a group with its heading. The portal remembers which groups you folded. On a small screen the menu opens from the menu button. On a large screen you can collapse it to a rail of icons.

**Journey setup** follows the customer's path:

1. **Initiate**: how a customer arrives. Basics and link, landing page, SEO and sharing, pre-filled links.
2. **Identify**: who the customer is. Mobile number and code, sign-in, email or phone, WhatsApp codes and countries.
3. **Form**: what you ask for. Forms and fields, capture guides, AI checks and budget, wording.
4. **Confirm / Subscribe**: consent, subscription or charge, payment methods, add-ons and packs.
5. **Security** (optional): captcha, bot and country rules, open times, the eligibility token.
6. **Delivery** (optional): the result page and return, where the data goes, results and the live view.
7. **Review & launch**: the checklist, a live test, and switching the journey on.

Each stage shows a mark:

| Mark | Means |
|---|---|
| ✓ **Done** | Set up |
| **!** **Needs attention** | A warning. You can still launch |
| ✕ **Blocker** | Must be fixed before the journey can launch |
| ○ **Not used** | An optional step this journey does not use |
| ▶ **Ready to launch** | Everything needed is in place |
| ● **Live** | Customers can use the link now |

## Search the menu

Type in the **search box** at the top of the menu, or press **Ctrl K** (**⌘K** on a Mac) on any page. It finds:

- **Pages**: every page in your menu, the Journey setup pages and the journey's own pages.
- **Settings**: every journey setting, by its name, what it does or its values. Try *captcha*, *eligibility token*, *mask* or *PAYG*. Each result shows its stage and the page that holds it.
- **User guide** topics.

Use the arrow keys and **Enter**, or click. A setting opens its page for the journey you have open, and the setting is outlined for a moment. With no journey open, choose one first. **Esc** clears the search.

## Words used in this guide

| Word | Meaning |
|---|---|
| **Journey** | What a customer goes through after opening your link: identify, forms, consent, subscribe or pay, result |
| **Application** | Your IdeaBiz application. Codes by SMS, subscriptions and charges run under its identity. One application can have several journeys |
| **Link name** | The last part of the journey link, for example `summer-promo` in `/v2/offer/summer-promo` |
| **Business** | Your company in the portal. It holds your apps, your team and your billing |
| **Transaction** | One customer's run through a journey. A *completed* transaction is what billing counts |
| **Destination** | A place a journey's result is sent: your API, a sheet, an email, cloud storage and others |
| **Pack** | Either the billing plan your app is on ([Billing](billing.md)), or a bundle a customer picks with a pack code ([Add-ons and packs](journey-settings.md#add-ons-and-packs)) |
| **Approval** | Some changes wait for an IdeaBiz admin, or your business owner, before customers see them |

## In this guide

1. [Create and launch a journey](create-and-launch.md)
2. [Journey settings, stage by stage](journey-settings.md)
3. [Forms and fields](forms-and-fields.md)
4. [Document uploads manual](document-uploads.md)
5. [Links, QR codes and pre-filled links](links-and-qr.md)
6. [Branding, wording and languages](branding-and-wording.md)
7. [Results and where the data goes](results-and-data.md)
8. [Activity and reports](activity-and-reports.md)
9. [Payments and AI](payments-and-ai.md)
10. [Billing](billing.md)
11. [Team, roles and approvals](team-and-approvals.md)
12. [Troubleshooting and help](troubleshooting.md)

## Getting help

**User Guide** in the portal menu has this guide too. For support, see [Getting help](troubleshooting.md#getting-help). Your customers manage their own consents on the [self-care portal](../selfcare/index.md).
