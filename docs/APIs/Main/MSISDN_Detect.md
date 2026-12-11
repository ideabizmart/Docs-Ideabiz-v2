# MSISDN Detect

MSISDN Detect identifies a Dialog subscriber's mobile number when they open your web page over mobile data. The customer does not type anything, receive an SMS or approve a prompt. You send them to one link, the number is detected, and they return to your site with a reference you use to fetch the result.

**Full documentation:** [MSISDN Detect](https://docs.ideabiz.lk/Consent/msisdn-detect/)

## What it does

| Function | What you get | Details |
|---|---|---|
| Seamless detection | The customer's number, usually in under a second, with no typing and no SMS | [How detection works](https://docs.ideabiz.lk/Consent/msisdn-detect/how-it-works/) |
| Privacy by default | A token for your application instead of the raw number: ATEL (per application), STEL (per service) or ETEL (encrypted, for platform APIs) | [Response and MSISDN formats](https://docs.ideabiz.lk/Consent/msisdn-detect/response-formats/) |
| Detection methods | An ordered list of methods, including return-visit methods for customers who come back on Wi-Fi | [Detection methods](https://docs.ideabiz.lk/Consent/msisdn-detect/customization-detection-methods/) |
| Status API | The confirmed result for a reference, in IdeaBiz or TM Forum (TMF681) format | [Response and MSISDN formats](https://docs.ideabiz.lk/Consent/msisdn-detect/response-formats/) |
| Notifications | A redirect to your callback, an optional server notification, and a lookup by your own campaign reference | [Notifications and callbacks](https://docs.ideabiz.lk/Consent/msisdn-detect/notifications/) |
| Protection | Referral URL allowlisting and optional anti-fraud validation | [Referral URL allowlisting](https://docs.ideabiz.lk/Consent/msisdn-detect/customization-referral-allowlist/) |
| Consent v2 | Switch Consent v2 on, and the same link runs a whole journey: PIN, forms, consent, subscription or payment | [Consent v2](https://docs.ideabiz.lk/Consent/consent-v2/) |

Detection by the network works on **Dialog mobile data only**, not on Wi-Fi or fixed broadband. Always handle both `DETECTED` and `NOT_DETECTED`.

## How to get access

**1. IdeaBiz account → 2. Onboarding → 3. Redirect the customer's browser → 4. Confirm the result**

| Step | What to do | Guide |
|---|---|---|
| 1 | Create your IdeaBiz account and application | Creating Applications (existing API guide link to be restored) |
| 2 | Contact IdeaBiz to onboard MSISDN Detect. You give your redirect (callback) URLs and, if you like, the referral domains allowed to start a detection, and choose a number format. You get your `client_id`. | [Overview](https://docs.ideabiz.lk/Consent/msisdn-detect/) |
| 3 | Redirect the customer's own browser (not your server) to `https://consent.ideamart.io/web/v1/authorize?client_id={client_id}&ref={your_ref}` | [Entry point and request parameters](https://docs.ideabiz.lk/Consent/msisdn-detect/authorize/) |
| 4 | Subscribe to the MSISDN Detect API in the IdeaBiz store, get an access token, and call the status API with the `unique_ref` from the redirect before you act on a number. | [Response and MSISDN formats](https://docs.ideabiz.lk/Consent/msisdn-detect/response-formats/) (Token Management link to be restored) |

## Quick reference

| What | Address |
|---|---|
| Authorize (customer's browser) | `https://consent.ideamart.io/web/v1/authorize?client_id={client_id}&ref={your_ref}` |
| Redirect back to you | `{your_callback}?ref=...&unique_ref=HE-...&status=DETECTED` or `NOT_DETECTED` |
| Status API, IdeaBiz format | `GET https://ideabiz.lk/apicall/msisdndetect/v1/api/ideabiz/v1/status?ref={unique_ref}` |
| Status API, TMF681 format | `GET https://ideabiz.lk/apicall/msisdndetect/v1/api/tmf/v1/status?ref={unique_ref}` |

**Important:** The redirect is a hint. The status API is the truth: confirm with it before you act on a number.

## Full documentation

### Getting Started

- [Overview](https://docs.ideabiz.lk/Consent/msisdn-detect/)
- [How detection works](https://docs.ideabiz.lk/Consent/msisdn-detect/how-it-works/)
- [Entry point and request parameters](https://docs.ideabiz.lk/Consent/msisdn-detect/authorize/)

### API Integration

- [Response and MSISDN formats](https://docs.ideabiz.lk/Consent/msisdn-detect/response-formats/)
- [Notifications and callbacks](https://docs.ideabiz.lk/Consent/msisdn-detect/notifications/)
- [Error codes](https://docs.ideabiz.lk/Consent/msisdn-detect/error-codes/)

### Customization

- [Number format](https://docs.ideabiz.lk/Consent/msisdn-detect/customization-number-format/)
- [Detection methods](https://docs.ideabiz.lk/Consent/msisdn-detect/customization-detection-methods/)
- [Referral allowlist](https://docs.ideabiz.lk/Consent/msisdn-detect/customization-referral-allowlist/)
- [Other behavior](https://docs.ideabiz.lk/Consent/msisdn-detect/customization-other/)

### Additional Documentation

- [TM Forum (TMF) reference](https://docs.ideabiz.lk/Consent/tmf/)
- [Consent v2](https://docs.ideabiz.lk/Consent/consent-v2/)
- [Manager Portal](https://docs.ideabiz.lk/Consent/manager-portal/)
- [Selfcare](https://docs.ideabiz.lk/Consent/selfcare/)

## Support

**Phone:** +94 767 222 161  
Monday to Friday, 8:30 AM to 5:00 PM Sri Lanka time

**Email:** support@ideabiz.lk
