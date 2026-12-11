# Code examples

Each example covers the same three parts: send the customer, receive the notification, and confirm server-side. Replace the placeholder helper functions (`alreadyProcessed`, `grantAccess` and so on) with your own logic.

## PHP

Send the customer:

```php
<?php
// 1. Send the customer
$slug = 'summer-promo';
$ref  = session_id();
header('Location: https://consent.ideamart.io/v2/offer/' . $slug . '?' . http_build_query([
    'ref'  => $ref,
    'lang' => 'si',
]));
exit;
```

Receive the notification:

```php
<?php
// 2. Receive the notification
$raw  = file_get_contents('php://input');
$sig  = $_SERVER['HTTP_X_SIGNATURE'] ?? '';
$mine = hash_hmac('sha256', $raw, getenv('EXT_HMAC_SECRET'));

if (!hash_equals($mine, $sig)) {
    http_response_code(401);
    exit;
}

$n = json_decode($raw, true);

// At-least-once delivery: be idempotent
if (alreadyProcessed($n['ext_ref'])) {
    http_response_code(200);
    exit;
}

if ($n['status'] === 'COMPLETED' && $n['action_status'] === 'SUBSCRIBED') {
    grantAccess($n['subscriber']['msisdn'], $n['transaction']['subscription_ref']);
}
markProcessed($n['ext_ref']);
http_response_code(200);
```

Confirm server-side (authoritative):

```php
<?php
// 3. Confirm server-side
$ch = curl_init('https://ideabiz.lk/apicall/consent-ext/v1/status?ref=' . urlencode($extRef));
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HTTPHEADER     => ['Authorization: Bearer ' . $token],
]);
$res = json_decode(curl_exec($ch), true);
curl_close($ch);

if (($res['status'] ?? '') === 'COMPLETED') {
    // safe to deliver value
}
```

## Node.js

```javascript
import express from 'express';
import crypto from 'crypto';

const app = express();

// Raw body is required for HMAC verification
app.post('/api/he-notify',
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    const expected = crypto
      .createHmac('sha256', process.env.EXT_HMAC_SECRET)
      .update(req.body)
      .digest('hex');
    const received = req.get('X-Signature') || '';

    const a = Buffer.from(expected);
    const b = Buffer.from(received);
    if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
      return res.sendStatus(401);
    }

    const n = JSON.parse(req.body.toString());

    if (await alreadyProcessed(n.ext_ref)) return res.sendStatus(200);

    if (n.status === 'COMPLETED') {
      switch (n.action_status) {
        case 'SUBSCRIBED':
        case 'ALREADY_ACTIVE':
          await grantAccess(n.subscriber.msisdn);
          break;
        case 'CHARGED':
          await recordPayment(n.transaction.txn_ref, n.transaction.amount);
          break;
        case 'CONSENT_RECORDED':
          await recordConsent(n.consent);
          break;
      }
    }

    await markProcessed(n.ext_ref);
    res.sendStatus(200);
  });
```

## Python

```python
import hmac, hashlib, requests

def verify(raw: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(secret.encode(), raw, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature or "")

def confirm(ext_ref: str, token: str) -> dict:
    r = requests.get(
        "https://ideabiz.lk/apicall/consent-ext/v1/status",
        params={"ref": ext_ref},
        headers={"Authorization": f"Bearer {token}"},
        timeout=15,
    )
    return r.json()
```

## Tips

- Verify the signature over the **raw** body, before parsing.
- Make the handler idempotent on `ext_ref`.
- Return a `2xx` quickly and do heavy work afterwards, to avoid timeouts and retries.
- Never deliver value on the redirect alone. Confirm with the [lookup API](lookup-api.md).
