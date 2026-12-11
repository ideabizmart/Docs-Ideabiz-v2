# Return to your site

When the journey ends, the customer is redirected to your registered callback URL:

```
{your_callback_url}
  ?ref={your_ref}
  &ext_ref={our_reference}
  &status={COMPLETED|ABANDONED|FAILED|BLOCKED}
  &action_status={CONSENT_RECORDED|SUBSCRIBED|ALREADY_ACTIVE|CHARGED|NONE}
  &code={status_code}
```

| Parameter | Description |
|-----------|-------------|
| `ref` | Your original reference, unchanged. |
| `ext_ref` | Our journey reference, `EXT-{uuid}`. Use this for lookup. |
| `status` | Overall outcome. |
| `action_status` | What actually happened. |
| `code` | Status code. See [Error codes](error-codes.md). |

Any extra parameters you sent on the entry URL are echoed back as well.

Every [`status` value](error-codes.md#status-values) and [`action_status` value](error-codes.md#action_status-values) is listed on the Error codes page. The redirect always happens, whatever the outcome. Check `status` before acting.

## What to do for each code

| `code` | `status` | `action_status` | Your action |
|--------|----------|-----------------|-------------|
| `S1000` | `COMPLETED` | any | Confirm via lookup, then deliver value. |
| `S1001` | `COMPLETED` | `ALREADY_ACTIVE` | Already a subscriber. Grant access, do not bill again. |
| `S1002` | `ABANDONED` | `NONE` | The customer did not finish. Nothing to grant. |
| `S1003` | `COMPLETED` | any | Completed, but the anti-fraud check could not be confirmed. Apply your own risk rules. |
| `E1004` | `ABANDONED` | `NONE` | Session expired. Offer the journey again. |
| `E1006` | `ABANDONED` | `NONE` | Out-of-order or replayed access, handled silently. |
| `E2001` | `BLOCKED` | `NONE` | Security vendor refused. Do not grant. |
| `E2002` | `BLOCKED` | `NONE` | The security check could not complete and your policy is to block. |
| `E2003` | `BLOCKED` | `NONE` | Captcha refused. |
| `E3004` | `ABANDONED` | `NONE` | OTP attempts exhausted. |
| `E5013` | `FAILED` | `NONE` | Charge failed. |
| `E5021` | `FAILED` | `NONE` | Payment declined. |
| `E5022` | `ABANDONED` | `NONE` | The customer cancelled at the payment provider. |
| `E5023` | `FAILED` | `NONE` | Payment or QR session expired. |

!!! warning
    The redirect is a hint. Confirm with the [lookup API](lookup-api.md) before delivering anything of value.

For OAuth2 entries the redirect carries `code` and `state` instead, and failures arrive as standard OAuth2 `error` parameters. See [OAuth2 integration](oauth2.md).
