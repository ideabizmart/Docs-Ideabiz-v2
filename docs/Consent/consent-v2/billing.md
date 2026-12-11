# Billing, limits and usage reports

Each Consent v2 app is on a **pack**, billed by month. A **transaction** is a completed journey: that is what billing counts. Packs, invoices, usage reports, trials and tiers are explained for business teams in the manager portal's [Billing](../manager-portal/billing.md) page. This page covers what billing changes for your integration.

## What happens at a journey limit

A pack can limit how many journeys an app completes a day and a month. When the app reaches its limit, its journey link shows "This is at its limit for now" (error [`E1030`](error-codes.md), HTTP 429) until the next day or month. A journey already under way is never cut off. Only completed journeys count, so several customers starting at the same moment can take the count slightly over the limit. If the limit cannot be checked, journeys are let in.

## When AI checks stop

An app's AI checks (document checks, document reading, voice to text) stop when the app's or the platform's AI token limit for the day or month is used up. The journey goes on without the AI check, and the customer's files are still accepted. Your result shows no AI check for those files.

## What a tier holds back

Every business has a **tier**. On the **Entry** tier, journeys run with no authentication or with sign-in only: there is no number step, no MSISDN Detect, and no IdeaBiz or IdeaMart subscription. A subscription on a platform the business's tier does not include fails with `E5031`. See [Tiers](../manager-portal/billing.md#tiers-what-your-business-may-use).

A **self-serve** journey (made with no MSISDN Detect application) starts with no authentication, on a public pack.
