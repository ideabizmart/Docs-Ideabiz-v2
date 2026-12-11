# Notifications (Native and TMF)

When the journey reaches a terminal state, we POST the collected data to the endpoint(s) configured for your app. Two formats are available, **native** and **TMF**. You can register both if you want to migrate between them.

| Property | Behaviour |
|----------|-----------|
| Method | `POST` (or `PUT` if you prefer). |
| Auth | None, Bearer, Basic, or HMAC signature. Your choice at onboarding. |
| Timeout | 10 s default. |
| Retries | 3 by default, with exponential backoff. |
| Delivery | **At-least-once.** Be idempotent on `ext_ref`. |
| Expected response | Any `2xx`. Anything else is retried. |
| Target URL | Must be HTTPS. |

If delivery fails after all retries, nothing is lost. The journey stays retrievable through the [lookup API](lookup-api.md), which is the authoritative interface.

## HMAC verification

If you choose HMAC, we send a hex-encoded SHA-256 HMAC of the **raw request body** in the header you nominate (default `X-Signature`):

```
X-Signature: 4f8a2c...  = HMAC_SHA256(shared_secret, raw_body)
```

Compute it over the raw bytes before any JSON parsing, and compare using a constant-time comparison. See [Code examples](code-examples.md).

## Native notification format

Flat and explicit. Recommended unless you have a reason to want TMF.

```json
{
  "ext_ref": "EXT-3f9a1c4e-7b21-4d0e-9c33-5a1f2b8e4d70",
  "merchant_ref": "camp-778",
  "core_unique_ref": "HE-cc487c73-e628-40c5-88b5-8ff26e93f840",
  "slug": "summer-promo",
  "status": "COMPLETED",
  "action_status": "SUBSCRIBED",
  "status_code": "S1000",
  "occurred_at": "2026-09-03T14:02:59+05:30",

  "subscriber": {
    "msisdn": "IB-A-000A-6a537144-e3be-4728-a136-b94d11083bf3",
    "msisdn_mask": "9477*****61",
    "msisdn_format": "ATEL",
    "verified": true,
    "verification_method": "OTP",
    "source": "DETECTED",
    "detected_msisdn_mask": "9477*****61",
    "confirmation": "CONFIRMED",
    "operator": "Dialog"
  },

  "session": {
    "device_type": "MOBILE_DATA",
    "language": "si",
    "language_source": "USER_SELECTED",
    "duration_ms": 48200,
    "security_result": "VALID",
    "security_flag": false,
    "captcha_result": "OK"
  },

  "transaction": {
    "txn_ref": "EXTTXN-9f1c8b02-4a55-4c19-b2f8-7d3e6a1c9b44",
    "type": "SUBSCRIPTION",
    "status": "SUCCESS",
    "amount": 30.00,
    "currency": "LKR",
    "payment_method": "DCB",
    "payment_provider": "DCB",
    "provider_txn_ref": "DCB-556677",
    "subscription_ref": "SUB-88213",
    "packs": [
      { "pack_code": "BASE_MONTHLY", "name": "Premium News Alerts", "price": 30.00, "billing_period": "MONTHLY", "optional": false },
      { "pack_code": "SPORTS", "name": "Weekly sports digest", "price": 0.00, "billing_period": "MONTHLY", "optional": true }
    ]
  },

  "consent": {
    "type": "SUBSCRIPTION",
    "accepted": true,
    "accepted_at": "2026-09-03T14:02:44+05:30",
    "message_shown": "Subscribe to Premium News Alerts for LKR 30.00 / month. You can cancel any time.",
    "parameters": [
      { "key": "service_name", "label": "Service", "value": "Premium News Alerts", "mandatory": true, "accepted": true },
      { "key": "price", "label": "Price", "value": "LKR 30.00 / month", "mandatory": true, "accepted": true },
      { "key": "sports", "label": "Weekly sports digest", "value": "", "mandatory": false, "accepted": false }
    ]
  },

  "authentication": {
    "msisdn": "REQUIRED",
    "oauth": "OPTIONAL",
    "rule": "ALL",
    "completed": ["MSISDN", "OAUTH"],
    "satisfied": true
  },

  "customer": {
    "id": 41,
    "name": "Nimal Perera",
    "email": "nimal@example.com",
    "email_verified": true,
    "provider": "google"
  },
  "addons": [
    { "code": "MUSIC", "name": "Music", "kind": "RECURRING", "billing_period": "MONTHLY", "price": 50.0, "currency": "LKR", "ideabiz_service_id": "h1" }
  ],
  "pack_code": "JUNE50",
  "custom_fields": [
    { "key": "nic", "label": "NIC number", "type": "TEXT", "value": "199012345678" },
    { "key": "district", "label": "District", "type": "DROPDOWN", "value": "COLOMBO" },
    { "key": "interests", "label": "Interests", "type": "CHECKBOX", "values": ["SPORTS", "MUSIC"] }
  ],

  "link_events": [
    { "key": "tnc", "url": "https://vendor.com/terms", "clicked_at": "2026-09-03T14:02:31+05:30" }
  ],

  "passthrough": { "utm_source": "facebook", "utm_campaign": "summer" }
}
```

Notes:

- `subscriber.msisdn` is a **tokenised or formatted** value according to the number format chosen for your app, not a raw number. `msisdn_mask` is safe to display. `detected_msisdn_mask` is the number the network detected, and `confirmation` says how the final number came about: `AUTO` (detected, used without asking), `CONFIRMED` (the customer saw it and continued), `CHANGED` (they replaced it, so `msisdn_mask` differs), `TYPED` (nothing was detected), `SKIPPED` (they went on without a number) or `NONE`.
- Single-value custom fields use `value`. Multi-value fields use `values` as an array.
- `custom_fields` and `link_events` are omitted if you turn them off in your configuration.
- `customer` is present only when the customer **signed in** with Google, Microsoft or a third-party provider. `name` is always filled (the customer is asked for it if the provider did not return one). `email_verified` is `true` only when the provider said so. `provider` is `google`, `microsoft`, or the third-party provider's code. See [Sign-in providers](customization/sign-in-providers.md).
- `addons` lists the add-ons the customer ticked, and `pack_code` the pack code they used. **Add-ons are recorded only**: nothing has been subscribed or charged for them. Each carries its own `ideabiz_service_id`. See [Add-ons and packs](customization/add-ons-packs.md).
- A **location** field's `value` is a JSON string `{"address","lat","lng"}`. A **barcode** field's `value` is the text inside the code. **Photo, PDF and camera** fields appear as `1 file` or `2 files`. The files themselves are **never** sent in a notification. They stay encrypted on the platform and are available to your app's owners in your account portal.
- `authentication` is always present: your number and sign-in settings, which methods the customer completed, and whether your settings were met. See [Authentication](customization/authentication.md).
- `customer`, `addons`, `pack_code` and `authentication` are in the **native** format only. The TMF format does not carry them yet.
- `passthrough` carries any extra query parameters from your entry URL.
- `contact` is present when the customer typed contact details (a journey with **contact details without verification**). Nothing in it is verified unless `phone_source` is `DETECTED`. In the TMF format the same details are extra `contactMedium` entries (`email` with `emailAddress`, `phone` with `phoneNumber`). See [Authentication](customization/authentication.md#contact-details-without-verification).

## Email and SMS

Besides your server, a journey's result can be sent by **email** or **SMS**:

- **To a fixed recipient**, such as your team: a summary, or your own HTML email / SMS text with `{{token}}` placeholders (for example `{{ref}}`, `{{status}}`, `{{field.full_name}}`, `{{contact.email}}`).
- **To the customer, as a confirmation** ("thank you, your reference is …"): to the email or number they gave on the contact step or in a form field (`email`, `contact`), the email of the account they signed in with, or their verified or detected number. Nothing is sent when they gave none. A customer email carries only your text, never the full result.
- SMS goes through the IdeaBiz SMS gateway (Sri Lankan numbers only), from the platform sender or an admin-approved sender name.

They are set up in the manager portal ([Where the data goes](../manager-portal/results-and-data.md#where-the-data-goes-destinations)). They don't replace the [lookup API](lookup-api.md): confirm with it before you grant anything.

## Files and results to your storage

A journey's result and its uploaded files can also be pushed to **S3-compatible storage** (Amazon S3, Tencent COS, Huawei OBS, others), an **SFTP server** or an **HTTPS endpoint**. They are set up in the manager portal ([Cloud storage, SFTP and HTTPS file push](../manager-portal/results-and-data.md#cloud-storage-sftp-and-https-file-push)), checked from our servers before they are used, and approved by an admin before anything is sent.

- **Layout**: `folder/journey/yyyy/mm/dd/reference/field-side-number.ext`, plus `result.json` with the journey result.
- **Credentials** are encrypted and write-only. An SFTP server's key is pinned the first time we sign in; a changed key stops sending.
- **HTTPS push** sends one `multipart/form-data` POST per item: a `file` part and a JSON `metadata` part. With HMAC sign-in the signature header covers the exact request body. Test requests carry `X-Consent-Test: 1`.
- **Retries** send only the items that failed. Each item's delivery is recorded.
- **File policy**: a journey can keep files here (default), keep a file only if pushing it failed, or keep none (strict). A file every destination received is deleted from here; with strict, a file that never arrived is deleted too, once retries stop or after 24 hours. With no file destination nothing is ever deleted. Each file's delivery stays on record either way.
- **Firewall**: when our servers cannot reach your host (timeout, refused, reset), the check says a firewall request may be needed. Allow our servers to reach your host and port.

## TMF notification format

!!! success "TMF-ready"
    **TMF681** format with the **TMF632** `IndividualIdentification` resource. See the [TMF reference](../tmf.md).

TMF681-flavoured, consistent with the TMF lookup of MSISDN Detect. Journey data that has no natural TMF home is carried in `characteristic` arrays rather than invented top-level fields.

```json
{
  "id": "EXT-3f9a1c4e-7b21-4d0e-9c33-5a1f2b8e4d70",
  "href": "/v2/api/tmf/status?ref=EXT-3f9a1c4e-7b21-4d0e-9c33-5a1f2b8e4d70",
  "@type": "IndividualIdentification",
  "identificationId": "8a395ff9-c181-4c7a-a786-557ab74dd846",
  "lifecycleStatus": "Completed",
  "validFor": { "startDateTime": "2026-09-03T14:02:11+05:30" },
  "verificationResult": true,
  "externalIdentifier": [
    { "@type": "ExternalIdentifier", "owner": "merchant", "externalIdentifierType": "merchantRef", "id": "camp-778" },
    { "@type": "ExternalIdentifier", "owner": "ideamart", "externalIdentifierType": "coreRef", "id": "HE-cc487c73-e628-40c5-88b5-8ff26e93f840" }
  ],

  "identifiedPerson": {
    "@type": "Individual",
    "contactMedium": [
      {
        "mediumType": "mobile",
        "preferred": true,
        "characteristic": {
          "phoneNumber": "IB-A-000A-6a537144-e3be-4728-a136-b94d11083bf3",
          "phoneNumberMask": "9477*****61",
          "phoneNumberFormat": "ATEL",
          "operator": "Dialog"
        }
      }
    ]
  },

  "characteristic": [
    { "name": "status",           "valueType": "string",  "value": "COMPLETED" },
    { "name": "actionStatus",     "valueType": "string",  "value": "SUBSCRIBED" },
    { "name": "statusCode",       "valueType": "string",  "value": "S1000" },
    { "name": "msisdnVerified",   "valueType": "boolean", "value": true },
    { "name": "verificationMethod","valueType": "string", "value": "OTP" },
    { "name": "deviceType",       "valueType": "string",  "value": "MOBILE_DATA" },
    { "name": "language",         "valueType": "string",  "value": "si" },
    { "name": "securityResult",   "valueType": "string",  "value": "VALID" },
    { "name": "transactionRef",   "valueType": "string",  "value": "EXTTXN-9f1c8b02-4a55-4c19-b2f8-7d3e6a1c9b44" },
    { "name": "transactionType",  "valueType": "string",  "value": "SUBSCRIPTION" },
    { "name": "amount",           "valueType": "number",  "value": 30.00 },
    { "name": "currency",         "valueType": "string",  "value": "LKR" },
    { "name": "paymentMethod",    "valueType": "string",  "value": "DCB" },
    { "name": "subscriptionRef",  "valueType": "string",  "value": "SUB-88213" }
  ],

  "consent": {
    "@type": "Consent",
    "status": "Accepted",
    "acceptedDate": "2026-09-03T14:02:44+05:30",
    "description": "Subscribe to Premium News Alerts for LKR 30.00 / month. You can cancel any time.",
    "characteristic": [
      { "name": "service_name", "value": "Premium News Alerts", "mandatory": true,  "accepted": true },
      { "name": "price",        "value": "LKR 30.00 / month",   "mandatory": true,  "accepted": true },
      { "name": "sports",       "value": "",                     "mandatory": false, "accepted": false }
    ]
  },

  "relatedParty": [
    { "@type": "RelatedParty", "role": "subscriptionPack", "id": "BASE_MONTHLY", "name": "Premium News Alerts" },
    { "@type": "RelatedParty", "role": "subscriptionPack", "id": "SPORTS",       "name": "Weekly sports digest" }
  ],

  "attachment": [
    {
      "@type": "Attachment",
      "name": "customFields",
      "mimeType": "application/json",
      "content": "{\"nic\":\"199012345678\",\"district\":\"COLOMBO\",\"interests\":[\"SPORTS\",\"MUSIC\"]}"
    },
    {
      "@type": "Attachment",
      "name": "linkEvents",
      "mimeType": "application/json",
      "content": "[{\"key\":\"tnc\",\"clickedAt\":\"2026-09-03T14:02:31+05:30\"}]"
    }
  ]
}
```

Custom fields and link events sit in `attachment` with JSON-encoded `content`, because TMF has no native shape for arbitrary merchant-defined key/value capture. If you find that awkward, use the native format. It is the better fit for this data.
