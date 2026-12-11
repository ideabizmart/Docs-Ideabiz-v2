# Lookup API

The authoritative check. Query by **your** reference or **ours**, in either the native or the TMF format.

!!! success "TMF-ready"
    The `tmf` endpoints follow **TMF681** format with the **TMF632** `IndividualIdentification` resource. Charges map to **TMF676** `Payment`. See the [TMF reference](../tmf.md).

## Authentication

Use an OAuth2 Bearer token from the IdeaBiz API Gateway.

```bash
curl -X POST "https://ideabiz.lk/apicall/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&client_id=KEY&client_secret=SECRET"
```

Create a gateway subscription for the lookup APIs during onboarding.

## Endpoints

| Method | Path | Query | Format |
|--------|------|-------|--------|
| `GET` | `/v2/api/status` | `ref={ext_ref}` **or** `txnRef={our_txn_ref}` | Native |
| `GET` | `/v2/api/lookup` | `merchant_ref={your_ref}` **or** `providerRef={gateway_ref}` | Native |
| `GET` | `/v2/api/tmf/status` | `ref={ext_ref}` **or** `txnRef={our_txn_ref}` | TMF |
| `GET` | `/v2/api/tmf/lookup` | `merchant_ref={your_ref}` **or** `providerRef={gateway_ref}` | TMF |

A `status` call takes exactly one **unique** selector: `ref` (our `EXT-{uuid}`) or `txnRef` (our `EXTTXN-{uuid}`). A `lookup` call takes one **non-unique** selector: `merchant_ref` (your own ref) or `providerRef` (the payment provider's transaction reference, `provider_txn_ref`). It returns an array. Supplying two selectors at once is rejected with `E9002`.

Published through the gateway as:

```
https://ideabiz.lk/apicall/consent-ext/v1/status?ref={ext_ref}
https://ideabiz.lk/apicall/consent-ext/v1/status?txnRef={our_txn_ref}
https://ideabiz.lk/apicall/consent-ext/v1/lookup?merchant_ref={your_ref}
https://ideabiz.lk/apicall/consent-ext/v1/lookup?providerRef={gateway_ref}
https://ideabiz.lk/apicall/consent-ext-tmf/v1/status?ref={ext_ref}
https://ideabiz.lk/apicall/consent-ext-tmf/v1/lookup?merchant_ref={your_ref}
```

## By our reference

```
GET /v2/api/status?ref=EXT-3f9a1c4e-7b21-4d0e-9c33-5a1f2b8e4d70
Authorization: Bearer {access_token}
```

Returns the same body as the [native notification](notifications.md#native-notification-format), so one parser serves both push and pull.

## By our transaction reference

```
GET /v2/api/status?txnRef=EXTTXN-9f1c8b02-...
```

Same body as `?ref=`. `txnRef` is unique, so this resolves to a single journey.

## By your reference or the provider reference

```
GET /v2/api/lookup?merchant_ref=camp-778
GET /v2/api/lookup?providerRef=PG-55de21aa
```

Returns an array, because neither your reference nor the provider reference is guaranteed unique on our side:

```json
{
  "status": "SUCCESS",
  "statusCode": "S1000",
  "reference": "camp-778",
  "count": 1,
  "items": [
    {
      "ext_ref": "EXT-3f9a1c4e-...",
      "merchant_ref": "camp-778",
      "status": "COMPLETED",
      "action_status": "SUBSCRIBED",
      "created_at": "2026-09-03T14:02:11+05:30",
      "txn_ref": "EXTTXN-9f1c8b02-...",
      "provider_txn_ref": "PG-55de21aa"
    }
  ]
}
```

Use `lookup` when the customer never came back (a closed tab, a lost redirect) and you only have your own reference. Use it too when reconciling against a payment provider's report and you only have the provider's `providerRef`.

Results are scoped to your application. You cannot read another merchant's journeys.

## Errors

Failures return `{ "status": "FAILED", "statusCode": "<code>", "message": "..." }`. The TMF endpoints use `ERR-` codes past authentication. See [Error codes](error-codes.md#lookup-api-errors).
