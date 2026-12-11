# Billing

**Billing** (Subscriptions & billing) shows what your apps used, which pack each app is on, your invoices, and what is still owed. A **transaction** is a completed journey: that is what billing counts.

You see a business's billing only where your role allows it: **Owner**, **Manager** or **Finance**. If you belong to several businesses, pick one at the top.

**From** and **To** at the top pick the months. The overview, the invoice list, the totals and the downloads cover every month in between. **Month**, **3**, **6** and **12 months** set them quickly.

## Packs

Each app is on a **pack**. A pack is one of:

| Pack | How it charges |
|---|---|
| **Pay as you go** | Every completed journey is charged a price |
| **Fixed** | A monthly rental that covers a number of journeys. If the pack allows it, journeys beyond them are charged too, up to a limit |

A pack can give some journeys **free** before it charges, in any mix:

- **Free journeys a day**: the first N completed journeys of each day are free. A day with 5 journeys and 2 free is charged for 3.
- **Free journeys a month**: more free journeys each month, after the daily ones.
- **Free setup days**: every journey in the first N days of the pack is free, for a pilot or set-up period.

The invoice line keeps the app's real number of completed journeys and says how many were free and why, for example *95 completed journeys, 55 free (2 a day 55), 40 charged*.

A pack can also have a **one-time charge**, billed once on the invoice for the month the app's pack starts, as its own line.

AI credits charged as pay as you go (see [Payments and AI](payments-and-ai.md#models-and-credits)) can be charged a price each. Rental, journeys and AI credits are separate lines on an invoice.

### Journey limits

A pack can limit how many journeys an app may complete a day or a month. When an app reaches its limit, its link shows a *limit reached* page (`E1030`) until the next day or month. Only completed journeys count, so a few customers starting at the same moment can go slightly over.

### When a pack is charged

A pack is charged for **every month it is active on any day**. Choose it before the month you want it to cover. If an app changes pack during a month, that month is billed once, at the new pack.

## Apps and usage

**Apps and usage** opens with totals for the business: apps, journeys started and completed this month, and pack changes waiting. Then a card for each app:

- the pack it is on and since when, and what the pack charges;
- this month's journeys **started** and **completed**, **files uploaded**, **AI checks**, and AI credits **included** and **charged**;
- bars for a fixed pack's **included journeys** used, and how near the app is to its daily and monthly limits (amber from 80%, red when reached);
- free journeys, in the usage and detail reports.

An app with no pack is not billed.

## Asking for a pack change

1. On the app's card, press **Ask for a pack change** (or **Ask for a pack** when it has none).
2. Pick one of the packs on offer.
3. Choose when it starts: **from the 1st of next month** (recommended), or **as soon as it is approved**.
4. Add a note for the admin if you like, and press **Send request**.

The card then shows **Waiting for approval**. You can **Withdraw** the request while it waits. One request can wait per app.

An admin approves it (the app moves to the new pack, and the old pack stops the day before) or turns it down with a reason, which the card shows. **Pack requests** lists every request and its answer.

Because a pack is charged for every month it is active on any day, a change in the middle of a month bills both packs that month. That is why the 1st of next month is the default.

## Invoices and what is owed

An invoice covers one business for one month: a line for each app's rental, journeys and AI credits, then the subtotal, each tax and the total. You see the invoices IdeaBiz has issued, and the ones marked paid.

- The cards at the top total the months you picked: **invoiced**, **paid**, **owed now** and drafts. Filter the list by status.
- **View** opens the invoice as it is sent: logo, the seller's and your details, the invoice number, date and due date, the lines, the taxes and the total.
- **Print or save as PDF** prints it (choose *Save as PDF* in the print dialog). **Download** saves it as a page that opens anywhere.
- **What is owed** lists issued invoices not yet paid.
- **Settlement report** (CSV) totals the months by settlement type: pay as you go, fixed, or tax.
- **Full detail** (CSV) has every line with the counts behind it, and a row for each tax.

Tax is added as your business's tax profile says. With the default profile, no tax is added. Packs are paid by invoice for now.

## Emailed reports

Under **Emailed reports** you can have a usage report for your business emailed to the addresses you list:

- **Monthly** (the default), on a day you choose, for the month before;
- or **daily**, covering yesterday, with the month's bill so far. It becomes final when the month is invoiced.

Both list each app's journeys started and completed, files, AI checks and credits, what it comes to, and what is still owed. Only the addresses you list get it, and each report is sent once.

## Trial and free periods

There is no automatic trial. IdeaBiz can put an app's pack in a **trial** or **free period** up to a month it chooses. Every month in it is billed at 0, and the invoice lines say so, for example *trial to 2026-12: no charge*. The pack's journey limits still apply. Your business is emailed a week before the last free month ends.

## AI token limits and alerts

Each app, and the platform, can have a daily and a monthly AI token limit. When a limit is used up, AI checks stop and the journey goes on without them. An alert email goes to your business's members once when usage reaches the alert point (80% unless changed) and again when the limit is reached.

## Tiers: what your business may use

Every business has a **tier**. Everyone starts on **Entry**. An Entry business can make journeys with **no authentication** or with **sign-in** (Google, Microsoft or another approved provider), use the public packs, and set up everything else in the wizard. It can't use:

- **codes by SMS** (OTP), which verify a mobile number the customer types, so the journey's number stays **Off**;
- **MSISDN Detect**, which finds the number on the operator's network (Sri Lanka only);
- an **IdeaBiz** or **IdeaMart** subscription.

To use one, press **Request an upgrade** (in Authentication, on New journey, or in **Billing → Your tier**). Say which tier or feature you need and how to reach you. An admin sees it in Approvals, contacts you, and moves your business to a higher tier.

The same limits apply while customers are in a journey, so a lower tier holds the features back at once. Settings saved before then stay as they were, and show as a blocker when you launch.

## Journeys without an application (self-serve)

On **New journey**, choose **Self-serve**: no IdeaBiz application is needed. Pick a business, a name, where customers return to and a **public pack**. The journey is made switched off, with no authentication. You set it up and launch it in the wizard as usual. See [Create and launch a journey](create-and-launch.md#new-journey).

## What IdeaBiz does

Working out and issuing invoices, marking them paid, tax profiles and invoice looks, attaching or ending packs, trials, AI limits and tiers are done by IdeaBiz billing staff and admins. Ask IdeaBiz support about any invoice.

More for developers and finance teams: [Billing, limits and usage reports](../consent-v2/billing.md).
