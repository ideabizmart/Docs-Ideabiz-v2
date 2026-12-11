# HE Platform Documentation

This site is for developers who integrate their web apps with the HE platform, for the business teams who run their journeys in the manager portal, and for customers who manage their own consents. It covers two products, each usable on its own, and two user guides.

## 1. MSISDN Detect

Identify a subscriber's mobile number when they visit your site over mobile data. You send the browser to the `/web/v1/authorize` entry point. The service detects the number and returns the result to your site, as a plain or tokenized MSISDN.

- [Overview](msisdn-detect/index.md)
- [How detection works](msisdn-detect/how-it-works.md)
- [Entry point and request parameters](msisdn-detect/authorize.md)
- [Response and MSISDN formats](msisdn-detect/response-formats.md)
- [Customization](msisdn-detect/customization-number-format.md)
- [Error codes](msisdn-detect/error-codes.md)

## 2. Consent v2

A configurable consent journey for your app. Send users to the entry URL, they complete the steps you configured (verification, forms, subscription or payment), and they return to your site with the outcome. You are also notified server to server.

- [Overview](consent-v2/index.md)
- [How it works](consent-v2/how-it-works.md)
- [Entry URL](consent-v2/entry-url.md)
- [Notifications](consent-v2/notifications.md)
- [Lookup API](consent-v2/lookup-api.md)
- [Customization](consent-v2/customization/index.md)
- [Error codes](consent-v2/error-codes.md)

## 3. TM Forum (TMF)

Both products have **TMF-ready** APIs next to the native format: TMF681 format with the TMF632 `IndividualIdentification` resource, and Consent v2 payments mapped to TMF676. See the [TMF reference](tmf.md) for which API follows which specification.

## 4. Manager portal user guide

For business teams. Build, launch and run your Consent v2 journeys in the Consent Manager at `https://consent.ideamart.io/v2/manage/`: forms, links and QR codes, branding, results, reports, billing and your team.

- [Overview and sign-in](manager-portal/index.md)
- [Create and launch a journey](manager-portal/create-and-launch.md)
- [Journey settings, stage by stage](manager-portal/journey-settings.md)
- [Forms and fields](manager-portal/forms-and-fields.md)
- [Document uploads manual](manager-portal/document-uploads.md)
- [Results and where the data goes](manager-portal/results-and-data.md)
- [Billing](manager-portal/billing.md)
- [Troubleshooting and help](manager-portal/troubleshooting.md)

## 5. Self-care portal user guide

For customers. See every consent and subscription on your numbers at `https://consent.ideamart.io/v2/selfcare/`, and withdraw or unsubscribe at any time.

- [Overview](selfcare/index.md)
- [Sign in](selfcare/sign-in.md)
- [Your consents and subscriptions](selfcare/consents.md)
- [Your profile, numbers and emails](selfcare/profile.md)
- [Messages and help](selfcare/troubleshooting.md)

## For AI assistants

The whole site is also published as plain text for AI assistants and support bots, following the [llms.txt](https://llmstxt.org) convention: `llms.txt` (an index of every page) and `llms-full.txt` (every page in full), at the root of this site.

## Where to start

- Need only the subscriber's number? Start with [MSISDN Detect](msisdn-detect/index.md).
- Need user consent, forms or subscription? Start with [Consent v2](consent-v2/index.md), then the [onboarding checklist](consent-v2/onboarding-checklist.md).
- Setting up journeys in the portal? Start with the [manager portal user guide](manager-portal/index.md).
- A customer who wants to stop a subscription? See the [self-care portal user guide](selfcare/index.md).
