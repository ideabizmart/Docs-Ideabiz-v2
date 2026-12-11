# Notifications and callbacks

You can learn the outcome of a detection through three channels. Use more than one.

| Channel | Direction | Reliability | Use it for |
|---------|-----------|-------------|-----------|
| Redirect to your callback URL | Browser to you | Hint only | Continuing the customer's journey. |
| Server notification | Us to your server | Best effort | Learning the outcome even if the customer never returns. |
| Status API | Your server to us | Authoritative | Reading the number and confirming the outcome. |

## Redirect callback

See [Entry point and request parameters](authorize.md#what-comes-back) for the parameters. The redirect can be lost if the customer closes the tab, so do not depend on it alone.

## Server notification

If you register a notification URL, we send a `POST` with a JSON body when detection completes.

```
POST https://yoursite.com/api/notify
Content-Type: application/json
```

```json
{
  "unique_ref": "HE-57785731-51017",
  "campaign_ref": "campaign123",
  "status": "DETECTED",
  "session_id": "8a395ff9-c181-4c7a-a786-557ab74dd846",
  "timestamp": "2026-06-11T12:00:00Z"
}
```

| Field | Description |
|-------|-------------|
| `unique_ref` | The reference to use with the status API. |
| `campaign_ref` | Your campaign reference. This corresponds to the `ref` you sent on the authorize URL. |
| `status` | `DETECTED` or `NOT_DETECTED`. |
| `session_id` | Identifier of the detection session. |
| `timestamp` | When the notification was created (UTC). |
| `service_code`, `service_name`, `params` | Included when you sent `service_code`, `service_name` or `p_<key>` parameters. |

The notification **does not contain the number**. Call the status API with `unique_ref` to read it.

### Delivery behavior

- Delivery is attempted once, with a short timeout of about 2 seconds, and the response body is not read.
- A retry schedule is not documented. Assume a notification can be missed.
- Your endpoint should answer quickly with any `2xx` and do real work asynchronously.
- Make the handler idempotent. Key on `unique_ref`.
- Use HTTPS for your endpoint.

### Securing your endpoint

The notification format described here has no documented signature or authentication header. Treat the body as untrusted: **never act on the notification alone**. Use `unique_ref` to call the status API, and only trust that result. If you need to restrict inbound traffic to our servers, ask your account manager for the source addresses to allow.

## Result lookup by campaign reference

The IdeaBiz API also offers a lookup by your own `ref`, which returns the matching transactions. Use this when you have lost the `unique_ref`:

```
GET https://ideabiz.lk/apicall/msisdndetect/v1/api/ideabiz/v1/lookup?ref={your_ref}
```

It uses the same `Authorization: Bearer` header as the status API. A `404` with `E4040` means no transaction matched.

## When Consent v2 is in the journey

If your application is also configured for the Consent v2 journey, the detection result is handed on to that journey. In that case, the final redirect and notification come from Consent v2 at the end of the journey, not from MSISDN Detect. See the Consent v2 section for the formats.
