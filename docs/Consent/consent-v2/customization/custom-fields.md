# Custom fields

Beyond the customer's number and consent, a journey can collect extra details. Fields are configured for your app, shown on the page you choose, validated on our servers, and delivered to you in the `custom_fields` part of the [notification](../notifications.md).

## Where a field can appear

| Page | Use for |
|------|---------|
| Form page | The usual place for details. Supports several forms. |
| Consent page | Details tied to accepting the terms. |
| Number page | Details tied to the mobile number. |
| Payment page | Details tied to payment. |

File, camera and barcode fields can only be placed on the form page or the consent page.

## Field types

| Type | What the customer sees | Value you receive |
|------|------------------------|-------------------|
| Text, long text | Text box. | The text. |
| E-mail, URL, phone, date | Typed value with the format checked. | The text. |
| Number | Number with optional minimum and maximum. | The number. |
| Dropdown, radio | One option, from a fixed list or from an API. | The option value. |
| Checkbox, multi-select | Several options. | A list of option values. |
| Location | Map with address search and "detect my location". | `{address, lat, lng}` as a JSON string. |
| Open a link | A card that opens a page, such as Terms. | `AGREED` once opened. |
| Photo | Photo upload (JPG, PNG, WebP). | `1 file` / `2 files`. |
| PDF | PDF upload. | `1 file`. |
| Camera | Live camera capture, with an optional guide. | `1 file` / `2 files`. |
| Barcode | Scan a QR code or barcode. | The text inside the code. |
| Voice recording | The customer records their voice, with optional text. | The text the customer checked, or `Voice recorded`. |

Labels, help text and placeholders can be translated per language. If a translation is empty, the label you typed is used. A help text or placeholder with no translation and no typed text is not shown.

**Option values are checked against your configured set.** A value that is not one of your options is refused, so a notification only contains values you defined.

## Value format (patterns)

Text, long text, e-mail, URL, phone and barcode fields can carry a pattern and a message shown when it does not match.

- The **whole value** must match the pattern.
- A pattern can be at most 255 characters.
- Patterns that can freeze a page on some inputs are refused when you save them.
- Ready-made patterns are offered, for example Sri Lankan NIC, mobile number, passport, vehicle number, postal code, digits, letters, e-mail and https link.
- A **try values** box lets you type sample answers and see which are accepted, using the same rule customers get. Use it before go-live.

The pattern runs again on our servers when the customer submits.

## Open a link (terms and conditions)

A link field shows a card. Opening it is recorded by the server, and then its tick appears. The tick cannot be set by hand.

| Setting | Effect |
|---------|--------|
| Link address | Must start with `https://`. |
| Link text | Text on the card (default "Read Terms and Conditions"). |
| Reference parameter | The name of a query parameter that carries this journey's `ext_ref` to your page. Default `ref`. |
| Require reading | Continue stays disabled until every required link was opened. We also enforce this on the server. |

You receive each click time in `link_events`.

## Location

A location field stores the address and coordinates. It can be set to **device only**, so the customer can share only the device's own position (no search, no tapping the map) with an accuracy of 1000 m or better. On a computer, the page offers to finish this on the phone. A pre-filled link cannot carry a device-only location.

This stops typing in an address. It cannot prove a position against someone who fakes their GPS.

Every location answer carries where the position came from, in the stored JSON: `"source": "device"` (the browser's own GPS reading, with `"accuracy"` in metres), `"user"` (the customer searched or tapped on the map) or `"link"` (given by the link that opened the journey). Answers from before this was kept have no `source`.

## Photos, PDFs and camera

- Files must be within the field's size limit (never above 10 MB).
- The file type is decided from its content, not from its name.
- Images must be readable and not too small (shortest side at least 320 px). They are re-saved on our side, which removes hidden metadata such as GPS and device details.
- PDFs with encryption, scripts, launch actions, attachments or rich media are refused.
- Files are stored encrypted and are **never** sent in a notification. Your app's owners can view them in your account portal.
- A **capture guide** tells the customer how to take the photo: a frame (oval, card, passport, A4 or none), which camera, tips, and one or two sides (for example a NIC front and back). Standard guides are available. Guides you create for your own app are reviewed before use.
- **Use your phone**: on a computer, a camera field, a required photo or a device-only location offers a QR code so the customer can finish that part on their phone, then continue on the computer.

### Optional AI check

A photo or PDF field can ask for an automatic check that the file is the document you described. It can also read listed details (such as a NIC number) into empty fields that the customer then confirms. Each app has a monthly usage budget. If the check errors, has no budget or is unsure, the customer is never blocked. Only an explicit mismatch on a field set to **reject mismatches** refuses a file.

Your account portal has a test box on each file field where you can upload a sample and see each check without saving anything.

**Filling the form from a photo.** The same field can fill the form from a photo of a document or of a filled-in paper form. Choose a document preset (Sri Lankan NIC, passport, driving licence, utility bill, business registration) to set up the details to read, or read every other field of the form (up to 30 details). The customer checks the values and can correct them, unless you make them read-only. You can also require the customer to tick that the details are correct before the form is accepted (the error `E6021` if they don't). The AI reads only what is listed, and everything it reads still goes through each field's normal checks.

## QR codes and barcodes

A barcode field stores the text inside a QR code or barcode.

| Setting | Meaning |
|---------|---------|
| Code types accepted | Any of QR, Data Matrix, PDF417, Aztec, EAN-13, EAN-8, UPC-A, UPC-E, Code 128, Code 39, Code 93, ITF, Codabar. None ticked means any. |
| Customer can also type the value | On by default. |
| Value format | The same pattern tool as above. |

Customers can scan live with their camera (in browsers that support it), scan from a photo (works on every phone), or type the value if you allow it. A scanned photo is read in memory and never stored. When every accepted type is EAN or UPC, the check digit is verified too.

!!! note
    A scan is not proof that a code was physically scanned. The browser only fills the text box, and we validate the value on submit.

## Voice recording

A voice field lets the customer record their voice in the browser. The recording is stored encrypted like a photo (webm, ogg, mp4, wav or mp3; up to 5 MB by default, 60 seconds by default and 300 at most) and can be played in the journey detail.

The **text from the recording** has three settings:

| Setting | What happens |
|---|---|
| Recording only | No text. The answer is `Voice recorded`. |
| The browser writes the text | The browser's speech recognition fills a text box while the customer speaks. It is free, works best in Chrome and Edge, and Sinhala or Tamil depend on the device. |
| The AI writes the text | The recording is sent to the AI gateway when the customer stops. It uses the app's AI budget, the token limits and the credit plan like the document check. |

The customer always sees the text, can fix it, and that text is the answer. An AI text is stored as **AI** (or **AI edited** after a change). Languages offered are English, Sinhala and Tamil.

If the speech to text is switched off, over budget or fails, the customer types the text and the recording is still saved.

## What is kept of an answer

A text, number, date, email, web address or choice field can choose what stays on our servers after the journey: the answer as typed (default), a **masked** form, a **base64-encoded** form, a **keyed hash**, the answer **only if it could not be sent**, or **nothing but its length**.

- Your notification and callback destinations receive the **real** answer. The stored copy, and its copy in the delivery log, change only after sending has settled: every destination sent it or gave up, or 24 hours passed.
- A rule applies to an answer from the moment it is given. Changing a field later does not change answers already captured.
- `mask`: keep the first and last few characters of the whole answer (`0777****77`) or of each word. At least one character is always hidden.
- `encode`: base64, an encoding, not encryption. The field may allow at most 700 characters; a longer answer is kept as a hash.
- `hash`: HMAC-SHA256 with a key per journey and field. Equal answers give equal hashes on our side; nobody else can verify one.
- `none` and `on push fail` need a destination that sends the result. With no destination, or if nothing was sent, the answer is kept.
- In the status API and in a later notification, an answer that was changed carries `"privacy"` (`MASKED`, `ENCODED`, `HASHED` or `REMOVED`) and `"length"` (what was typed). A removed answer has an empty value.
## What the customer sees afterwards

The result page lists what the customer entered, in your form's order and the page's language: option names instead of codes, a location's address, "2 files uploaded", "Opened" for a terms link. Empty answers are skipped, and nothing is shown if the journey failed.
