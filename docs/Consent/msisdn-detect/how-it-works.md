# How detection works

## Header enrichment in one paragraph

When a customer browses over mobile data, the mobile network adds their subscriber number to the HTTP request as an encrypted header. We read that header, decrypt it on our side and tie the result to the session you started. Your application never sees the header, and never sees the raw number unless your agreement says otherwise.

## The flow

```
Your page
   │ 1. redirect the customer's browser
   ▼
/web/v1/authorize?client_id=…&ref=…
   │ 2. we validate your app and start a session
   ▼
detection hop (network adds the header; we read it)
   │ 3. detection result recorded
   ▼
finish
   │ 4. redirect back to your registered callback URL
   ▼
your callback?ref=…&unique_ref=HE-…&status=…
   │ 5. your backend calls the status API with unique_ref
   ▼
JSON result: tokenized number, masked number, format
```

| Step | What happens | What you do |
|------|--------------|-------------|
| 1 | Customer is sent to the authorize URL. | Redirect their browser. Send your `client_id` and a `ref`. |
| 2 | We check the `client_id` and, if configured, the referring site. A session is created. | Nothing. |
| 3 | The customer is passed through the detection hop. Depending on your configuration, we may also try fallback methods (see below). | Nothing. |
| 4 | The customer is redirected to your callback URL with `ref`, `unique_ref` and `status`. | Read `status` and keep `unique_ref`. |
| 5 | Your server requests the result. | Call the status API with the `unique_ref`. |

For the default configuration, the customer sees no page of ours at any point. Every step is an HTTP redirect.

## Outcomes

| `status` on the redirect | Meaning |
|--------------------------|---------|
| `DETECTED` | A number was found. Fetch it with the status API. |
| `NOT_DETECTED` | No number could be found, for example the customer is on WiFi or the network did not add the header. |
| `INVALID_STATE` | The link was opened out of order or replayed. See [Error codes](error-codes.md). |

## Fallbacks for customers not on mobile data

Network header detection only works on mobile data. Your application can be configured with additional methods so that returning customers on WiFi, or customers whose first attempt did not carry a header, can still be recognized. These add a short page to the flow (a brief "Detecting…" screen you can brand). The options are described in [Detection methods](customization-detection-methods.md).

## Link previews and crawlers

If a non-browser agent opens your authorize URL, for example a chat app generating a link preview or a web crawler, the redirect chain is meaningless for it. By default these requests receive a simple preview page instead of entering the flow. See [Other configurable behavior](customization-other.md).

## Single-use references

The `unique_ref` is meant for a one-time lookup of one detection. Treat it as short-lived: look it up as soon as the callback arrives, and do not expose it in client-side code or logs shared outside your team.

## If your app is also set up for Consent v2

Applications that also use the Consent v2 journeys are handed on to that journey after detection, and the result is delivered at the end of that journey instead. If this applies to you, your account manager will have told you. The Consent v2 section of this site describes what you receive in that case.
