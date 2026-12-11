# Payments and AI

## Payments

Open **Payment methods** (Confirm / Subscribe stage), also called **App payment config**.

1. Choose how the journey takes card or bank payments:
    - **Your own gateway**: enter your merchant details.
    - **A shared config**: ask to use one an IdeaBiz admin made.
    - **Ask us to set one up**: contact IdeaBiz support.
2. Save. Your own configs and requests to use a shared one **wait for approval**.
3. Secrets are encrypted and never shown again after saving. To change one, enter it again.

The app page card shows how many payment configs the journey has and how many are waiting.

Operator billing (charging the customer's mobile bill) and subscriptions run under your IdeaBiz application and are set in the **Subscribe or pay** step. Which methods a customer sees depends on their connection and on what is on for your journey: see [Payment methods](journey-settings.md#payment-methods).

Every payment result is confirmed with the provider on our servers. The customer's browser coming back is never trusted on its own. See **Payment Transactions** in [Activity and reports](activity-and-reports.md#payment-transactions).

## AI

AI helps in several places. Each one is optional.

| Where | What the AI does |
|---|---|
| Photo, PDF and camera fields | Checks the file against your rule, and reads details into other fields ([Document uploads manual](document-uploads.md#3-check-the-document-with-ai-optional)) |
| Voice recording fields | Writes the text of the recording |
| New journey | Suggests a form and consent text from your description |
| SEO & sharing | Writes the title, description, keywords and share texts |
| Review & launch | **Ask the AI for suggestions** on your settings |

### AI usage and budget

Open **AI usage** (Form stage: *AI checks & budget*).

- AI checks of customer files run only when AI is on for the journey and it has a monthly budget. IdeaBiz sets both.
- The page shows tokens used, calls, errors and recent checks.
- When the budget is used up, files are still accepted, without the AI check. The journey goes on.
- The wizard warns you when a field asks for an AI check but AI is off for the journey.

### Models and credits

- **Model**: pick the AI model your journey uses from the ones on offer. Each shows what it costs in credits. Leave it on **Platform default** if you don't mind. A model that is switched off later is replaced by the default.
- **Credits**: each model has a **credit weight**, the credits one thousand tokens cost on it. Your journey has a plan:

| Plan | How it works |
|---|---|
| **No credits** | Only the monthly token limit applies |
| **Pay as you go** | Every credit is charged, up to a monthly limit |
| **Fixed credits** | Some credits are included each month. After those, credits are charged as pay as you go, up to a limit (a limit of 0 means checks stop) |

- **What a credit counts**: either the tokens a check really used, or one document (the same file checked again is free).
- The page shows this month's credits: billed, included (free), charged (pay as you go), and actual. When the month's ceiling is reached, new checks stop, and files are still accepted.

Charged AI credits appear on your invoice as their own line. See [Billing](billing.md).

### Bring your own AI account

A business can connect its own AI account, on AWS, Azure, Google, Tencent or a self-hosted model, and choose it per app. Keys are stored encrypted and tested before they are saved, and the portal shows the model and region each app uses. Ask IdeaBiz support to set it up.

### What the AI is sent

- **File checks and document reading**: the file and your instructions.
- **Voice**: the recording.
- **Suggestions on your settings**: your settings, counts and field keys. Never passwords, keys, your consent text, field labels, addresses or customer data.

The AI can be wrong. Customers confirm what it read, and you should check its suggestions before you act on them.
