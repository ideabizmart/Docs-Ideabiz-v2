# Journey settings, stage by stage

The **Journey setup** menu and the setup wizard list a journey's settings in the order a customer meets them. This page goes through each stage. Forms have their own page: [Forms and fields](forms-and-fields.md).

Choose the journey in the **app bar** first. Every page below works on that journey.

## 1. Initiate: how a customer arrives

### Basics & link

| Setting | What it does |
|---|---|
| **Journey name** | The name in the portal and in reports |
| **What it is for** | A short description of the journey. It helps your team and the AI suggestions |
| **Journey link** | Built from the link name, for example `https://consent.ideamart.io/v2/offer/summer-promo`. Nothing to set up |
| **Language** | The default language of the customer pages |
| **Application** | The IdeaBiz identity that codes, subscriptions and charges run under |

**The word in your link.** Every journey opens at `/v2/offer/<link name>`. In **Advanced config → Link word** you can choose another word: `consent`, `accept`, `start`, `join`, `form`, `qrform` or `register`, so the link reads, for example, `/v2/join/<link name>`. It changes only the address. The old `/v2/offer/...` link keeps working, so QR codes and messages already sent still open.

### Landing page

- **Theme**: the colours, layout and images of every page of the journey. Fine-tune it in [Branding & Themes](branding-and-wording.md).
- **Search & sharing text**: the page title and description that search engines and shared links show. The full set, with the share image, is on **SEO & sharing** ([Branding, wording and languages](branding-and-wording.md#seo-and-sharing)).
- **Intro screen**: an image or a video before the journey starts. See [Forms and fields](forms-and-fields.md#intro-screen).

**Pre-filled links** belong to this stage too: see [Links, QR codes and pre-filled links](links-and-qr.md).

## 2. Identify: who the customer is

### Mobile number and sign-in

A journey can identify a customer by their **mobile number** (found automatically on Dialog mobile data, or typed and confirmed with a code) and by **sign-in** with an account. In the wizard's **Authentication** step, or **Advanced config → Authentication**, set each one to **Required**, **Optional** or **Off**. When both are Required, also choose **Number AND sign-in** or **Number OR sign-in**.

- The default is number **Required** and sign-in **Optional**.
- A journey that **subscribes or charges** the customer needs the number **Required**.
- Your business's **tier** decides whether codes by SMS and number detection are available at all. On the Entry tier the number stays **Off**. See [Tiers](billing.md#tiers-what-your-business-may-use).

What each choice means for the customer, common set-ups, and the checks before launch: [Authentication](../consent-v2/customization/authentication.md).

### Showing the detected number

On mobile data the customer's number is found automatically. By default they never see it and the journey goes on. In **The number page** (Authentication) you choose:

- **When a number is detected**: *Go straight on* (default), *Show the number and let the customer continue*, or *Show the number, and let the customer change it*. A changed number is typed and confirmed with a code, like any typed number.
- **When no number is detected**: *Ask the customer to type their number* (default), or *Go straight on without a number*. The second needs the number set to **Optional**.

The transaction keeps what the network detected and how the final number came about: used as is, confirmed, changed, typed, or skipped. Only a masked number is shown in the portal.

### Contact details only (no verification)

For a journey that works as a simple form, set the number and sign-in to **Off** or **Optional**, then under **Contact details (not verified)** choose what to ask: email, mobile number, either one, or both, and tick **Pre-fill the mobile number with MSISDN Detect** if you like. Nothing is verified and there is no code, so:

- don't rely on SMS or WhatsApp to a typed number, because it may belong to someone else (email is fine);
- the journey **must have a captcha** before it can go live;
- contact details can't be used to subscribe or charge.

Details: [Contact details without verification](../consent-v2/customization/authentication.md#contact-details-without-verification).

### How the code is sent: SMS or WhatsApp

Open **WhatsApp OTP & countries** (Identify stage).

**WhatsApp senders.** Your business can bring its own WhatsApp sender: **Meta (WhatsApp Cloud API)** or **Twilio**. Choose **Who can use it**: every journey of the business, or only this journey. Use an approved WhatsApp template whose variable `{{1}}` is the code. **Test** sends a code to a number you type. Every sender waits for an admin's approval; until then codes go by SMS.

**How the code is sent** (per journey): **SMS only**, **WhatsApp, SMS if WhatsApp fails**, or **WhatsApp only**. Then tick which **Sri Lankan operators** get the code on WhatsApp (none ticked means all), and list **other countries whose numbers are accepted** as two-letter codes such as `IN`, `GB`, `AE`. What each choice does, and why a WhatsApp-confirmed number can't be charged to the mobile bill: [Sending the PIN by WhatsApp](../consent-v2/customization/authentication.md#sending-the-pin-by-whatsapp).

### Sign-in providers (SSO)

Open **Sign-in (SSO)**. When sign-in is on, the customer sees a sign-in step and also gives their name.

1. Pick a provider: **Google**, **Microsoft**, or add your own (**OpenID Connect** or plain **OAuth 2.0**) with a button name and an icon you upload.
2. Use a **shared** client an admin set up, or enter your **own** client ID and secret.
3. Copy the **redirect address** shown on the page into the provider's console: `https://consent.ideamart.io/v2/sso/callback`.
4. Save. Every provider waits for an admin's approval before customers see it.

- **Skip the choice**: add `?sso=google` (or `microsoft`, or your custom provider's code) to the journey link, and the customer goes straight to that provider.
- **Customers**: each journey has its own customer list, shown on the sign-in page. A returning customer is recognised by their provider account.
- A custom provider's addresses must be `https` on the normal port and on the public internet. Icons must be uploaded to the portal; a web address for an icon is not accepted.

More detail for developers: [Authentication](../consent-v2/customization/authentication.md) and [Sign-in providers](../consent-v2/customization/sign-in-providers.md).

## 3. Form: what you ask for

See [Forms and fields](forms-and-fields.md): form pages, form codes, every field type, files and photos, AI checks, capture guides, and what is kept of each answer. Wording is on [Branding, wording and languages](branding-and-wording.md#wording).

## 4. Confirm / Subscribe: consent, subscription, payment

### Consent

The **Consent** step holds what the customer reads and agrees to: your consent text in each language, with links to your terms. The customer agrees with an explicit tick, and the consent is recorded with the journey. The kind of consent follows what the journey does: an **agreement** only, a **subscription**, or a **one-time charge**.

Customers can later see and withdraw their consents on the [self-care portal](../selfcare/index.md). A withdrawn subscription is unsubscribed on the platform.

### Subscribe or pay

| The journey | What you set |
|---|---|
| **Agreement only** | Nothing to sell. The step shows *Nothing to sell* |
| **Subscription** | The IdeaBiz or IdeaMart subscription, its default pack and optional packs (code, name, price, period) |
| **One-time charge** | The **charge amount**: a default, a minimum and a maximum. The amount is checked on our servers, so a changed link can't raise it |

Subscriptions and charges to the mobile bill are not available on every tier; the step says so when yours doesn't include them.

### Payment methods

Open **Payment methods** (App payment config). You can:

- enter **your own merchant details** for a payment gateway, or
- ask to use a **shared config** an admin made.

Both wait for approval. Secrets are encrypted and never shown again after saving. The app page card shows how many configs you have and how many are waiting. More in [Payments and AI](payments-and-ai.md#payments).

The methods (mobile bill, card or bank, LankaQR) and which ones a customer sees on mobile data or Wi-Fi: [Payment methods](../consent-v2/customization/subscription-payment.md#payment-methods).

### Add-ons and packs

Open **Add-ons & packs**.

- Add an **add-on** (its own IdeaBiz subscription, recurring or one-time) and choose whether it is offered with every subscription or only some. For now an add-on is **recorded only**: nothing is subscribed or charged for it.
- Add a **pack** with its code, what it picks, an expiry date and how many completed journeys may use it.
- Turn on **accept pack codes**, and the subscription step shows **Have a pack code?**

How add-ons and packs behave, and what you receive: [Add-ons and packs](../consent-v2/customization/add-ons-packs.md).

## 5. Security (optional): who may get in

Open **Captcha, bots, geo, open times, eligibility token** (Advanced config).

### Captcha

Tick **Enabled**, then choose:

- **Turnstile keys**: **Shared platform keys**, or **This journey's own keys** (your Cloudflare Turnstile site key and secret; the widget must allow `consent.ideamart.io`);
- **Mode**: **HIDDEN** (invisible, recommended) or **MANAGED** (the customer sees the box);
- **If Cloudflare can't be reached** and **If the check fails**: block the customer, or continue.

What each failure choice does and the error codes: [Captcha](../consent-v2/customization/authentication.md#captcha). A journey that verifies nobody needs a captcha before it can go live; only an admin can waive this.

### Fraud protection

Attach the fraud-prevention check and choose what happens when a check can't be confirmed: continue or block. A clear failure always blocks.

### Countries and regions

On **WhatsApp OTP & countries**, **Countries and regions** limits who may open the journey:

- **Allowed countries**: two-letter codes, for example `LK, IN`.
- **Allowed regions** (optional): one per line as `country:region`. A country with regions listed allows only those regions; other countries allow the whole country.
- **Check visitor countries** shows what a visitor would get.

### Open times

In **Journey settings**, **Open from** and **Close at** (Sri Lanka time; empty means no limit). Before the open time, the link and QR show *Not open yet* (`E1012`). After the close time they show *This has closed* (`E1013`). A customer already in the journey can finish.

### Eligibility token (one link, one journey)

Require a one-time token to start the journey: your system asks for a token, then sends the customer to the link with `?token=`, and the token is used up by one journey. Choose what the customer sees when the token is missing, not valid, already used or expired: an **error page**, or a **redirect to your https address**. The key for direct calls is shown once when you make it. How your system gets a token, and the codes: [Eligibility token](../consent-v2/entry-token.md).

## 6. Delivery (optional): where the result goes

### Result page and return

In **Result & delivery**, or **Advanced config → Journey settings**:

- **Where the customer returns**: your return URL. Leave it empty on a self-serve journey to show a thank-you page.
- **Auto-redirect** with a countdown, and switches for the **Continue**, **Print** and **Download receipt** buttons.
- With no redirect and no Continue button, the customer stays on the result page. Results are still sent.

### Where the data goes

Destinations, files and the live results screen: see [Results and where the data goes](results-and-data.md).

### Measure visits

**Analytics** (optional) adds your measurement tags, such as Google Analytics, to the journey pages.

## 7. Review & launch

See [Review & launch](create-and-launch.md#review-launch).
