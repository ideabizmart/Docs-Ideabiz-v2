# Onboarding checklist

Work through this list with your onboarding contact. Items marked "if" apply only when you use that feature.

- [ ] Core app registered and `client_id` issued.
- [ ] Consent v2 enabled and your **slug** agreed. This becomes your public URL.
- [ ] Running several campaigns or brands under one `client_id`? Each journey gets its own slug. Say which one (if any) should receive the automatic `/web/v1/authorize` handoff. See [Shared core app and multiple journeys](customization/shared-core-journeys.md).
- [ ] Callback / return URL registered.
- [ ] Journey agreed: OTP mode, consent type, subscription or charge, payment methods.
- [ ] Authentication agreed: mobile number and sign-in each Required, Optional or Off, and number AND / OR sign-in when both are required. Subscription and charge need the number Required. See [Authentication](customization/authentication.md).
- [ ] If the journey verifies nobody (a contact-only form): captcha on, with the shared platform keys or your own Turnstile keys.
- [ ] If you want the PIN on WhatsApp: your WhatsApp sender set up and approved, and the operators / countries that get it.
- [ ] If the journey is limited by country: the countries and regions agreed, and checked against real visitor countries first.
- [ ] Notification endpoint registered, and format chosen (**native** or **TMF**, or both).
- [ ] If you send email or SMS: fixed recipients and / or confirmations to the customer, with your text or HTML template.
- [ ] Notification authentication chosen. HMAC secret exchanged if applicable.
- [ ] Custom fields defined, with value-format patterns tried in the pattern editor in your account portal.
- [ ] If you collect photos, PDFs or codes: field limits and capture guides agreed, and optional AI checks and an AI budget set for the app.
- [ ] If you use several forms: the show rules written down and tested with each answer.
- [ ] If you use pre-filled links: lock, expiry and submit limit decided, and code entry (needs captcha) agreed.
- [ ] If you offer add-ons or pack codes: IdeaBiz subscription ids for each add-on, and which subscriptions they go with.
- [ ] If you want sign-in: provider(s) chosen, redirect URI `https://consent.ideamart.io/v2/sso/callback` registered with each OAuth client, and approval requested.
- [ ] Trackable links (such as terms) supplied, and whether a click is mandatory.
- [ ] Languages enabled, and language priority decided (your `lang` tag or the customer's remembered choice).
- [ ] Theme and banner artwork supplied, with alt text.
- [ ] Page title, description and sharing image supplied.
- [ ] Analytics IDs supplied, if you want secondary tags.
- [ ] Gateway subscription created for the lookup APIs.
- [ ] Tested end to end on mobile data **and** on desktop (desktop may show the QR handoff).

## Before you go live

1. Run a complete journey for each slug and each variant you plan to publish.
2. Test failure paths too: abandon halfway, enter a wrong OTP, and cancel a payment.
3. Confirm your endpoint handles a repeated notification safely.
4. Confirm that your backend checks the [lookup API](lookup-api.md) before granting anything.
