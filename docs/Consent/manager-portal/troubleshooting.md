# Troubleshooting and help

## Pages you may see instead of the portal

These pages come from the platform itself, before the portal loads. Your customers can see the same pages on a journey link.

| Page title | Why | What to do |
|---|---|---|
| **Please sign in to continue** (401) | During the pilot, the browser asks for an extra access password first. You cancelled it, or the password was wrong | Press **Try again** and enter the access details you were given. Ask IdeaBiz support if you don't have them |
| **This service isn't available here** (403) | During the pilot, the service is available in Sri Lanka only | Turn off any VPN or proxy and open the link again. On a work or hotel network, try mobile data |
| **We can't find that page** (404) | The address is mistyped, or the page has moved or ended | Check the address. Open the portal from <https://consent.ideamart.io/v2/manage/> |
| **We couldn't accept that request** (400) | Something in the request was too large or not in the expected form, for example a very large upload | Open the link again. Upload a smaller file |
| **We're having trouble right now** (500 to 504) | The service is busy or under maintenance | Wait a minute, then **Try again** |

## Signing in

| Problem | What to do |
|---|---|
| *Sign-in did not complete* | Try again. Allow cookies for `consent.ideamart.io`. Use a current browser |
| Company sign-in refuses me | Your account is in none of the groups your owner mapped to a role. Ask your owner, who can use **Test sign-in** to see why |
| I see only Pre-filled Links or Results | Your role is Form filler or Finance in this business. Ask the owner for another role |
| I can't see an app my colleague made | It is in another business, or in their default business. The owner moves it on **Businesses & Users** |

## Setting up a journey

| Problem | What to do |
|---|---|
| **Launch** is greyed out | Fix every blocker on **Review & launch**. Each one has a **Fix** link |
| The number step is missing | Your tier may not include codes by SMS or MSISDN Detect. See [Tiers](billing.md#tiers-what-your-business-may-use) |
| A setting says **Waiting for approval** | An admin, or your business owner, must approve it. See [Approvals](team-and-approvals.md#approvals) |
| A Connect button is greyed out | The Google, Microsoft or Dropbox connection is not set up on the platform yet. Ask IdeaBiz support |
| The preview doesn't show my change | Save, then **Reload** the preview |
| A captcha is demanded | A journey that verifies nobody needs a captcha before it can go live |

## A customer can't use the journey

| The customer sees | Why | Fix |
|---|---|---|
| The journey is not available | The journey is off or paused | Launch it on **Review & launch** |
| *Not open yet* (`E1012`) | Before the journey's open time | Check **Open from** in Journey settings |
| *This has closed* (`E1013`) | After the close time | Check **Close at** |
| *Limit reached* (`E1030`) | The app reached its pack's daily or monthly journey limit | Wait for the next day or month, or [ask for a pack change](billing.md#asking-for-a-pack-change) |
| *This link has already been used* (`E1011`) | A pre-filled link reached its number of uses | Make a new link, or raise its uses |
| *This service isn't available here* | Outside the countries the journey or the platform allows | See [Countries and regions](journey-settings.md#countries-and-regions) |
| The number is not found automatically | Detection works only on Sri Lankan mobile data, not on Wi-Fi | The customer types the number and gets a code |
| No code arrives | See **OTP Txns** for the send result. Codes have resend limits and cooldowns | Check the number, wait, then resend |

Every journey error code: [Consent v2 error codes](../consent-v2/error-codes.md).

## Results

| Problem | What to do |
|---|---|
| Nothing arrives at my destination | Is it approved, connected and switched on? Press **Send test**. For cloud storage or SFTP, run **Check connection** and **Validate sign-in** |
| My server says the message is invalid | Check the format you picked (native or TMF) and your sign-in method. See [Notifications](../consent-v2/notifications.md) |
| An answer is empty in reports | The field keeps a masked, hashed or no copy of the answer. Your destinations still got the real one. See [What we keep of an answer](forms-and-fields.md#what-we-keep-of-an-answer) |
| AI checks don't run | AI is off for the journey, or its budget is used up. Files are still accepted. See [AI usage and budget](payments-and-ai.md#ai-usage-and-budget) |

## Getting help

When you contact support, give:

- the journey's link name or the app name;
- the transaction reference (`EXT-...`) or your `ref`, and the time;
- what the customer saw, with the error code if there was one.

Never send a customer's full mobile number, an ID document or a password by email.

**IdeaBiz support:** support@ideabiz.lk, +94 767 222 161, Monday to Friday 08:30 to 17:00 Sri Lanka time.
