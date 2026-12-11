# Consent v2

Consent v2 runs a whole customer journey from one link, on the Dialog network in Sri Lanka: number detection, a one-time PIN, forms, consent, a subscription or a one-time charge, and payment. The customer then returns to your site with a reference, and your server gets the result.

It is the new version of the IdeaBiz Web Widget: it does what the Web Widget does, and the rest of the journey too.

**Full documentation:** [Consent v2 Documentation](https://docs.ideabiz.lk/Consent/consent-v2/)

## What it does

| Function | What you get | Details |
|---|---|---|
| Number detection | The customer's number is found over Dialog mobile data, with no typing and no SMS. If that is not possible, they type it | [Authentication](https://docs.ideabiz.lk/Consent/msisdn-detect/authorize/) |
| One-time PIN | A typed number is confirmed by SMS or WhatsApp | [Authentication](https://docs.ideabiz.lk/Consent/msisdn-detect/authorize/) |
| Sign-in | Google, Microsoft or your own OpenID provider, as well as or instead of the number | [Sign-in providers](https://docs.ideabiz.lk/Consent/consent-v2/oauth2/) |
| Forms | 19 field types, including photo, PDF, live camera, signature, voice, QR and barcode scan and location. AI can read documents into the form | [Custom fields](https://docs.ideabiz.lk/Consent/manager-portal/forms-and-fields/) |
| Consent | An explicit, recorded agreement. Customers see and withdraw their consents on the self-care portal | [How it works](https://docs.ideabiz.lk/Consent/consent-v2/how-it-works/) |
| Subscribe or charge | IdeaBiz and IdeaMart subscriptions, packs and add-ons, or a one-time charge | [Subscription and payment options](https://docs.ideabiz.lk/Consent/manager-portal/payments-and-ai/) |
| Payments | Operator billing, card or bank payment, LankaQR | [Payment methods](https://docs.ideabiz.lk/Consent/consent-v2/billing/) |
| Results | A redirect to your site, a server notification (native or TM Forum format) and a lookup API. Also Google Sheets, Excel on OneDrive, Dropbox, email, SMS, cloud storage, SFTP and HTTPS push | [Notifications](https://docs.ideabiz.lk/Consent/consent-v2/notifications/) |
| Links and QR codes | A link and QR for every journey, pre-filled links for one customer, and link pages that offer several journeys | [Variants and pre-filled links](https://docs.ideabiz.lk/Consent/manager-portal/links-and-qr/) |
| Your own look | Theme, logo, banners, wording and languages (English, Sinhala, Tamil) | [Branding and theming](https://docs.ideabiz.lk/Consent/manager-portal/branding-and-wording/) |
| Self-service | Build, launch and follow every journey yourself in the manager portal | [Manager portal user guide](https://docs.ideabiz.lk/Consent/manager-portal/) |

## How to get access

**1. IdeaBiz account → 2. Manager portal → 3. Build and launch → 4. Send customers → 5. Confirm the result**

| Step | What to do | Guide |
|---|---|---|
| 1 | Create your IdeaBiz account and application | [Creating Applications](https://docs.ideabiz.lk/) |
| 2 | Sign in to the manager portal at https://consent.ideamart.io/v2/manage/ with your IdeaBiz or Ideamart account. A new business starts on the Entry tier; press **Request an upgrade** there for the PIN, number detection and subscriptions | [Overview and sign-in](https://docs.ideabiz.lk/Consent/manager-portal/) |
| 3 | Press **New journey**, set it up in the wizard, and launch it | [Create and launch a journey](https://docs.ideabiz.lk/Consent/manager-portal/create-and-launch/) |
| 4 | Send customers to `https://consent.ideamart.io/v2/offer/{slug}`, from a button, an ad, an SMS or a QR code. Add `?ref=` with your own reference | [Entry URL](https://docs.ideabiz.lk/Consent/consent-v2/entry-url/) |
| 5 | Subscribe to the Consent v2 lookup API (`consent-ext`) in the IdeaBiz store, get an access token, and confirm each result from your server before you deliver anything | [Lookup API](https://docs.ideabiz.lk/Consent/consent-v2/lookup-api/) |

Before you go live, work through the [Onboarding Checklist](https://docs.ideabiz.lk/Consent/consent-v2/onboarding-checklist/).

## Quick reference

| What | Address |
|---|---|
| Customer link | `https://consent.ideamart.io/v2/offer/{slug}` |
| OAuth 2.0 / OpenID Connect | `https://consent.ideamart.io/v2/.well-known/openid-configuration` |
| Lookup API, native | `GET https://ideabiz.lk/apicall/consent-ext/v1/status?ref={ext_ref}` |
| Lookup API, TMF | `GET https://ideabiz.lk/apicall/consent-ext-tmf/v1/status?ref={ext_ref}` |
| Manager portal (your team) | https://consent.ideamart.io/v2/manage/ |
| Self-care portal (your customers) | https://consent.ideamart.io/v2/selfcare/ |

**Important:** The redirect back to your site is a hint and the notification is a convenience. The lookup API is the truth: confirm with it before you grant anything.

## Full documentation

### Consent v2

- [Overview](https://docs.ideabiz.lk/Consent/consent-v2/)
- [How it works](https://docs.ideabiz.lk/Consent/consent-v2/how-it-works/)
- [Entry URL](https://docs.ideabiz.lk/Consent/consent-v2/entry-url/)
- [Request parameters](https://docs.ideabiz.lk/Consent/consent-v2/request-parameters/)
- [OAuth2 integration](https://docs.ideabiz.lk/Consent/consent-v2/oauth2/)
- [Return to your site](https://docs.ideabiz.lk/Consent/consent-v2/return-to-your-site/)
- [Notifications](https://docs.ideabiz.lk/Consent/consent-v2/notifications/)
- [Lookup API](https://docs.ideabiz.lk/Consent/consent-v2/lookup-api/)
- [Code examples](https://docs.ideabiz.lk/Consent/consent-v2/code-examples/)
- [Error codes](https://docs.ideabiz.lk/Consent/consent-v2/error-codes/)
- [Troubleshooting](https://docs.ideabiz.lk/Consent/consent-v2/troubleshooting/)
- [Customization](https://docs.ideabiz.lk/Consent/consent-v2/customization/)

### Additional documentation

- [MSISDN Detect](https://docs.ideabiz.lk/Consent/msisdn-detect/)
- [TM Forum (TMF) Reference](https://docs.ideabiz.lk/Consent/tmf/)
- [Manager Portal User Guide](https://docs.ideabiz.lk/Consent/manager-portal/)
- [Self-care Portal User Guide](https://docs.ideabiz.lk/Consent/selfcare/)

### For AI assistants

- [llms.txt](https://docs.ideabiz.lk/Consent/llms.txt)
- [llms-full.txt](https://docs.ideabiz.lk/Consent/llms-full.txt)

## Support

**Phone:** +94 767 222 161  
Monday to Friday, 8:30 AM to 5:00 PM Sri Lanka time

**Email:** support@ideabiz.lk
