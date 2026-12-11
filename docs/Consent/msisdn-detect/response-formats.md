# Response and MSISDN formats (ATEL/STEL/ETEL)

## Status API responses

Call the status API with the `unique_ref` from your callback (see [Entry point and request parameters](authorize.md)). Two response formats are published. Both carry the same information.

### IdeaBiz format

Detected:

```json
{
  "status": "SUCCESS",
  "statusCode": "S1000",
  "msisdn": {
    "value": "IB-A-000A-c1068ff9-4472-4153-8a8a-44b5deda814b",
    "mask": "9477*****61",
    "connectionType": "UNKNOWN",
    "platform": "IB",
    "format": "ATEL",
    "detectionMethod": "HE",
    "sessionId": "d66328ee-2d45-4801-90bf-f2d30979c31d",
    "identityRef": "e3b0c442-98fc-1c14-9afb-4c8996fb9242"
  }
}
```

Not detected:

```json
{
  "status": "SUCCESS",
  "statusCode": "S1001",
  "message": "MSISDN not detected"
}
```

| Field | Description |
|-------|-------------|
| `statusCode` | `S1000` detected, `S1001` not detected. Security-validation codes (`S1002`, `S1003`, `E1005`) are covered in [Error codes](error-codes.md). |
| `msisdn.value` | The tokenized number, in the format chosen for your app. Store and compare this value. |
| `msisdn.mask` | A masked form of the number, safe to show to the customer, for example `9477*****61`. |
| `msisdn.format` | The format of `value`: `ATEL`, `STEL` or `ETEL`. |
| `msisdn.detectionMethod` | How the number was found: `HE` (network header), `AAA` or `AAA-C6` (network-based resolution), or `BROWSER` (recognized from an earlier detection on the same browser). |
| `msisdn.connectionType` | Reserved for prepaid or postpaid. Currently always `UNKNOWN`. Do not depend on it. |
| `msisdn.platform` | Platform identifier. Informational. |
| `msisdn.sessionId`, `msisdn.identityRef` | Opaque identifiers for the detection. Quote them when you contact support. |

The response may also include the subscriber's mobile operator name. Treat any field not listed above as optional and ignore fields you do not recognize.

### TMF681 format

!!! success "TMF-ready"
    **TMF681** format. The body is the `IndividualIdentification` resource of **TMF632** Party Management. See the [TMF reference](../tmf.md).

Detected:

```json
{
  "id": "HE-a1b2c3d4-12345",
  "href": "/tmf/v1/status?ref=HE-a1b2c3d4-12345",
  "@type": "IndividualIdentification",
  "identificationId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "lifecycleStatus": "Completed",
  "validFor": { "startDateTime": "2025-01-15T10:30:45Z" },
  "verificationResult": true,
  "identifiedPerson": {
    "@type": "Individual",
    "contactMedium": [{
      "mediumType": "mobile",
      "preferred": true,
      "characteristic": {
        "phoneNumber": "IB-A-000A-c1068ff9-4472-4153-8a8a-44b5deda814b",
        "phoneNumberMask": "9477*****61",
        "phoneNumberFormat": "ATEL"
      }
    }]
  }
}
```

Not detected: the same envelope with `"verificationResult": false` and no `identifiedPerson`.

| TMF field | Equivalent IdeaBiz field |
|-----------|--------------------------|
| `verificationResult` | `statusCode` `S1000` (`true`) or `S1001` (`false`) |
| `phoneNumber` | `msisdn.value` |
| `phoneNumberMask` | `msisdn.mask` |
| `phoneNumberFormat` | `msisdn.format` |

## MSISDN formats

Your application receives the number in **one** format, chosen at onboarding. The service does not hand out the plain number by default, and tokens are different for every application, so numbers cannot be matched across vendors.

| Format | Example | What it is | What it means for you |
|--------|---------|-----------|-----------------------|
| `ATEL` | `IB-A-000A-c1068ff9-…` | Application-level token. | The same customer always produces the same token **for your application**. Different applications get different tokens for the same customer. This is the recommended choice. |
| `STEL` | `IB-S-0064-d2f8a1b3-…` | Service-level token. | Like ATEL but scoped to a single service, so it is isolated even between services of the same vendor. Use it if you run several services and do not want them to be linkable. |
| `ETEL` | `9477-eG4dpvKt46HB` | Encrypted value. | Not a stable identifier you can read. It can only be reversed by the platform. Use it when you will pass the value back to the platform in a later call. |

### Working with tokens

- Treat the value as **opaque**. Do not parse it, truncate it or infer the operator or number from it.
- Use the same value as a stable customer key within your application. For ATEL and STEL, equal tokens mean the same customer.
- Do not compare tokens across different applications or services. They will not match, by design.
- Show the customer the `mask` value if you need to confirm "your number is 9477*****61".
- Store tokens with the same care as any customer identifier.

To change format, see [Number format choice](customization-number-format.md).

## Optional extra data

The platform has settings that can add precheck or subscription status to the response, or withhold the number unless a precheck or subscription check passes. Availability for your application, and the exact response fields, must be confirmed with your account manager. Do not build against these until they are confirmed for your app.
