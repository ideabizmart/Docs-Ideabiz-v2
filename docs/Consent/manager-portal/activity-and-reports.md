# Activity and reports

What your customers did: every journey, every code sent, every payment and every subscription. The pages are under **Activity & approvals** and **Subscriptions & billing**. Managers see only their own business's apps.

## Transactions

**Transactions** lists every journey a customer started, newest first. Each row shows the reference, the app, the campaign, the status, the number of answers, how the customer came in, the device, the masked number, the source and the time. Search by the journey reference, your own reference or a masked number, and filter by campaign.

Open one (it opens in a new tab) for its **journey report**:

| Part | Shows |
|---|---|
| **Step timeline** | Each step the customer reached, with its time and result, and where the journey stopped if it did not finish |
| **Form answers** | The answers, in the form you chose to keep them (masked, hashed and so on) |
| **Files** | Photos, documents, signatures and voice recordings, opened in the portal. Finance users can't open customers' files |
| **Code attempts** | Codes sent, resent and checked |
| **Events** | Captcha, fraud check, payment and delivery results |

**Print** and **Download** keep a copy of the report.

Each transaction has a reference (`EXT-...`). Your own `ref` from the link is shown next to it. Use either when you ask IdeaBiz support about a journey.

## OTP Txns

**OTP Txns** lists every code sent, resent and checked: when, the journey, the type, the method (SMS or WhatsApp), the result, the error when a send failed, and how long it took. Numbers are masked. Search by journey reference, error or masked number. Use it to find customers who say they never received a code.

## Payment Transactions

**Payment Transactions** lists every journey payment and its result. Filter by provider, method, status and dates, or search by the payment, the provider's reference, the journey reference or the number. Each row links to its journey on **Transactions**.

## Subscriptions

**Subscriptions** (Subscriptions & billing) lists every subscribe attempt made through a journey. Search by the customer's number, a reference, status, app or date. Only the masked number is shown: the full number is never stored, and the search matches it without storing it.

## Results and live view

Answers as cards, tables, charts and a live presenter screen: see [Results and live view](results-and-data.md#results-and-live-view).

## Printable summary

**Summary / Print** on the app page ([The app page](create-and-launch.md#the-app-page)) puts every setting on one page. Use it to review a journey with someone who has no portal access.

## Privacy in reports

- Mobile numbers are always masked, for example `9477*****67`.
- Answers follow your [What we keep of an answer](forms-and-fields.md#what-we-keep-of-an-answer) choice.
- Showing personal details on the results screen is recorded in the audit log.
- A Finance user sees transactions, payments, statistics and results, read only, and not customers' uploaded files.

## Questions customers ask

| The customer says | Look at |
|---|---|
| "I never got the code" | **OTP Txns**: was it sent, did it fail, did they ask too often? |
| "I paid but nothing happened" | **Payment Transactions**, then the journey report's events |
| "I want to stop my subscription" | Point them to the [self-care portal](../selfcare/index.md), where they can unsubscribe themselves |
| "The link doesn't open" | Is the journey live? Its open times? See [Troubleshooting](troubleshooting.md) |

## Subscribers

**Subscribers** (in the menu under Transactions) lists the customers who gave consent on a journey. Pick a journey, filter by state, or find one number. Click a row to see the pack, dates and history. An Owner or Manager can unsubscribe a customer by typing their full number. You only see journeys of your business, and every search and unsubscribe is recorded in the audit log. The [Mobile view](mobile-view.md) has the same feature for phones.
