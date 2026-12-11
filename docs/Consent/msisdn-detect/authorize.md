# Entry point and request parameters

## Authorize URL

Redirect the customer's browser (a normal top-level navigation, not an XHR or server-side fetch) to:

```
GET https://consent.ideamart.io/web/v1/authorize?client_id={clientId}&ref={campaignRef}
```

No access token is needed on this endpoint. Your app is identified by `client_id`.

!!! note "Use the customer's own browser"
    Detection depends on the customer's mobile connection. Calling the authorize URL from your server will not work. It must be opened by the customer's device.

## Request parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `client_id` | Yes | The identifier issued to you at onboarding. |
| `ref` | Yes | Your own campaign or session reference. Returned unchanged on the redirect back to you. |
| `protocol` | No | `http` or `https`. Overrides the protocol of the detection hop. Only honored if your app is set up to allow it; otherwise ignored. See [Other configurable behavior](customization-other.md). |
| `service_code` | No | A code identifying the service on your platform. Maximum 64 characters. Returned on the redirect, the result and the notification. |
| `service_name` | No | A name for the service on your platform. Maximum 64 characters. Returned like `service_code`. |
| `p_<key>` | No | Custom parameters. Up to **5** query parameters whose names start with `p_`, for example `p_region=LK&p_tier=gold`. Each value is limited to 100 characters; longer values are truncated. Returned on the redirect (as `p_<key>`), the result and the notification. |
| `security_vendor` | No | Name of an anti-fraud provider, for example `evina`. Only for apps onboarded with security validation. See below. |
| `security_ref` | Conditional | The reference issued by that provider. Required if your app is set up to require security validation. |

Any other parameter is ignored, unless your app has **parameter passthrough** enabled, in which case all additional parameters are appended to the final redirect to your callback URL.

!!! tip "Encode your values"
    URL-encode `ref` and every other value you send.

## Example

```
https://consent.ideamart.io/web/v1/authorize
  ?client_id=a1b2c3d4-e5f6-7890-abcd-ef1234567890
  &ref=order-48213
  &service_code=premium-news
  &p_region=LK
```

## What comes back

Whatever the outcome, the customer is redirected to the callback URL registered for your app:

```
https://yoursite.com/callback?ref={campaignRef}&unique_ref={uniqueRef}&status={status}
```

| Parameter | Description |
|-----------|-------------|
| `ref` | The `ref` you sent. |
| `unique_ref` | Our transaction reference, in the form `HE-` followed by a UUID. Use it to call the status API. |
| `status` | `DETECTED`, `NOT_DETECTED`, or `INVALID_STATE`. |
| `code` | Only present when security validation is enabled for your app. See below. |
| `service_code`, `service_name` | Echoed if you sent them. |
| `p_<key>` | Echoed for each custom parameter you sent. |

!!! warning "The redirect always happens"
    Even when nothing is detected, the customer is sent back to you. Always check `status`. Do not assume that arriving at your callback means success.

If your app was configured for API-only testing, the result is returned as a JSON page instead of a redirect. This is arranged during onboarding; contact your account manager if you want a test setup.

## Fetching the result (status API)

From your backend, call the IdeaBiz API Gateway with the `unique_ref`. Two formats are published; use whichever suits your stack.

```
# IdeaBiz format
GET https://ideabiz.lk/apicall/msisdndetect/v1/api/ideabiz/v1/status?ref={unique_ref}

# TMF681 format
GET https://ideabiz.lk/apicall/msisdndetect/v1/api/tmf/v1/status?ref={unique_ref}
```

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | `Bearer {access_token}`, obtained for your application from IdeaBiz API Manager. |

Your token identifies your application, and you can only look up transactions that belong to it. Response bodies are described in [Response and MSISDN formats](response-formats.md).

## Security validation (optional)

If your app is onboarded with an anti-fraud provider, send `security_vendor` and `security_ref` on the authorize URL. We validate the reference with the provider as the flow finishes.

| Provider outcome | Result you receive |
|------------------|--------------------|
| Valid | Normal result. |
| Invalid | Always `NOT_DETECTED` with `code=S1002`. |
| Provider unavailable | Depends on your app setting: the real result with `code=S1003`, or `NOT_DETECTED` with `code=E1005`. |

A missing `security_ref` on an app that requires one is treated as invalid (`S1002`).

## Code examples

### Node.js

```javascript
const CLIENT_ID = 'a1b2c3d4-e5f6-7890-abcd-ef1234567890';

// Step 1: send the customer to the authorize URL
app.get('/detect', (req, res) => {
  const ref = encodeURIComponent(req.sessionID);
  res.redirect(`https://consent.ideamart.io/web/v1/authorize?client_id=${CLIENT_ID}&ref=${ref}`);
});

// Step 2: handle the callback, then confirm server-side
app.get('/callback', async (req, res) => {
  const { status, unique_ref } = req.query;
  if (status !== 'DETECTED') return res.redirect('/fallback-login');

  const resp = await fetch(
    `https://ideabiz.lk/apicall/msisdndetect/v1/api/ideabiz/v1/status?ref=${encodeURIComponent(unique_ref)}`,
    { headers: { Authorization: `Bearer ${accessToken}` } }
  );
  const data = await resp.json();
  if (data.statusCode === 'S1000') {
    // data.msisdn.value is your tokenized identifier for this customer
  }
});
```

### PHP

```php
// Step 1: redirect
$clientId = 'a1b2c3d4-e5f6-7890-abcd-ef1234567890';
header('Location: https://consent.ideamart.io/web/v1/authorize?client_id=' . $clientId
     . '&ref=' . urlencode(session_id()));
exit;

// Step 2: callback
$status = $_GET['status'] ?? '';
$uniqueRef = $_GET['unique_ref'] ?? '';
if ($status === 'DETECTED') {
    $ch = curl_init('https://ideabiz.lk/apicall/msisdndetect/v1/api/ideabiz/v1/status?ref=' . urlencode($uniqueRef));
    curl_setopt($ch, CURLOPT_HTTPHEADER, ['Authorization: Bearer ' . $accessToken]);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = json_decode(curl_exec($ch), true);
    curl_close($ch);
    if (($response['statusCode'] ?? '') === 'S1000') {
        $value = $response['msisdn']['value'];
    }
}
```

## Onboarding checklist

- [ ] Receive your `client_id`.
- [ ] Register your application on IdeaBiz API Manager and confirm how to obtain access tokens.
- [ ] Provide your callback URL(s).
- [ ] Provide your referral domain(s), if you want referrer checking.
- [ ] Choose your number format.
- [ ] Choose your API format (IdeaBiz or TMF681).
- [ ] Decide which detection methods you need.
- [ ] Handle both `DETECTED` and `NOT_DETECTED` on your callback.
- [ ] Call the status API server-side before acting on a number.
