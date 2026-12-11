# Forms and fields

Forms collect what you need from a customer: text, choices, photos, documents, signatures, voice, scanned codes, locations and more. Open **Consent & fields** from the app page, or **Forms & fields** in the Form stage of the wizard.

## Form pages

Fields can be split over several pages. Customers move with **Continue** and **Back**. A page can have a **show rule**, for example *only show page 2 when an earlier answer is "Yes"*. Answers on a page that gets hidden are dropped.

### Form codes

Give a form a **form code** (letters, numbers, `-` and `_`), and `?form=CODE` on the journey link opens the journey at that form. Each form also has **In the normal flow** (*Yes, by its show rule* or *No, only when the link has its code*) and **After this form** (*Go to the next form that is shown* or *End the forms here*).

For a separate form on the same journey, for example one campaign's own questions: give it a code, take it out of the normal flow, and end the forms after it. How show rules and form codes behave, with common set-ups: [Multiple forms and show-rules](../consent-v2/customization/forms-show-rules.md).

### Show the customer's details and earlier answers

- **Show the customer's mobile number and email at the top of this form.** It shows what the journey knows: the mobile number (masked), the phone and email they typed, and the name and email from sign-in. Only what exists is shown.
- **Show earlier answers as a table** (forms 2 and up). Tick answers from earlier forms to show above this form's fields, and give the table a heading. For example: form 1 asks for details, form 2 shows them and asks for a signature. Photos, documents, signatures and links can't be shown in the table.

## Field types

Pick the type from the grouped list when you add a field. Not sure which one? **View field samples** under the **Type** list previews every type as the customer sees it. Nothing is saved.

| Kind | Types |
|---|---|
| **Text** | Text, long text, e-mail, web address, phone number, number, date |
| **Choice** | Dropdown, radio buttons (single choice), checkboxes, multi-select |
| **Files** | Photo, document (PDF), live camera |
| **QR code & barcode** | Scan a QR code or barcode with the camera |
| **Special** | Location, link click, signature, voice recording |

Every field can be **required**, have a **pattern** check, be **translated**, and be **shown by rules**.

### Signature

A box the customer signs in with a finger or a mouse. It has a "Sign here" line; **Clear** starts again. An empty box is refused. The signature is saved as an image, stored encrypted like a photo, and shown in the journey's report.

**Where can the customer sign?** (also on a **Camera** selfie field):

| Choice | On a computer | On a phone |
|---|---|---|
| **Computer or phone** (default) | Signs there, and also sees a QR code to do it on their phone | Signs there |
| **Computer only** | Signs there; no QR code | Signs there |
| **Phone only** (signatures only) | The pad is replaced by a QR code; they sign on the phone | Signs there |

### Voice recording

The customer records their voice in the browser, and the recording can be played in the journey's report. Choose who writes the text (nobody, the browser, or the AI, which uses the journey's AI budget), the languages (English, Sinhala, Tamil) and the longest recording (5 to 300 seconds, 60 by default). What each choice does and what the answer looks like: [Voice recording](../consent-v2/customization/custom-fields.md#voice-recording).

### Fill a field from the link

Tick **Fill this field from the link** and choose a parameter name, for example `ref_code`. Then `https://consent.ideamart.io/v2/offer/your-app?ref_code=AB12` fills that field with `AB12`.

- Tick **Customer can't change a value that came from the link** to lock it.
- The value is read when the journey starts and kept on the server. Editing the address later does nothing.
- If the link has no value, the field works as normal.
- Photo, signature, location, QR and link fields can't be filled this way.

For many customers at once, use [pre-filled links](links-and-qr.md#pre-filled-links) instead.

### Photos, documents and camera

Photo, PDF and live camera fields, capture guides, AI checks, reading details from a document, **Use your phone**, and where the files go: see the [Document uploads manual](document-uploads.md).

### Location

The customer shares their position, searches for an address, or taps the map. Every location answer keeps whether the position was **detected by the device** (with its accuracy), **set by the customer**, or **from the link**. It shows on the result page and in the transaction report.

### QR code and barcode scan

The customer points the camera at a code, or picks a photo of one. Choose which code types are accepted, for example QR code only, or retail barcodes (EAN-13, UPC). Leave all unticked to accept any. You can add a pattern the scanned text must match.

### Pattern checks

Text, long text, e-mail, web address, phone number and QR / barcode fields can have a pattern (a regular expression). The pattern box has presets, a **Try it** box where you type a sample and see pass or fail, and a plain-language explanation of the pattern. Keep patterns simple: very complex ones are refused, so they can't slow the page down.

## What we keep of an answer

Under each text, number, date, email, web address or choice field, **What we keep of the answer** decides what stays on our servers after the journey:

| Choice | What is kept |
|---|---|
| **Keep the answer as typed** (default) | The answer |
| **Mask it, then keep it** | Part of it is hidden: the first and last few characters of the whole answer (`0777****77`) or of each word (`Ma***** Pe****`). At least one character is always hidden |
| **Encode it, then keep it** | Base64. Only an encoding, not encryption: anyone with the stored value can read it. At most 700 characters |
| **Hash it, then keep it** | A keyed hash. Two equal answers can be matched, but nobody can read it back |
| **Keep it only if sending fails** | Removed once every destination has it; kept if it could not be sent |
| **Do not keep it** | Only the answer's length. Needs a destination that sends the result, so the answer is never lost |

Your destinations still receive the **real** answer. Only the copy kept here changes, once sending has finished, or after 24 hours if a destination is down. A rule applies from the moment an answer is given: changing it later never changes answers already captured. Results and reports show the kept form; a removed answer shows as empty, with its length.

Photos and files have their own setting: see [Keeping the files here or not](results-and-data.md#keeping-the-files-here-or-not).

## Intro screen

The **Intro screen** card (in Consent & fields) shows an image, a YouTube video, a video file (`https`, `.mp4` or `.webm`) or a Google Drive video on the first page, before the journey starts.

- **Timer**: Continue opens after a number of seconds.
- **Wait for the video to finish**: Continue opens when the video ends. With both set, it opens at whichever comes first.
- **Go on by itself**: the journey continues as soon as Continue opens.
- **Start the video by itself (muted)**: a YouTube video or video file plays when the page opens. Browsers allow this only without sound, so the customer turns the sound on. Some phones (for example in low-power mode) still need a tap on play.

A **Google Drive** video must be shared with *Anyone with the link*, or customers see a Drive sign-in page. Drive can't tell the page when the video ends, so use the timer.

## Cropping images

When you upload an image (share image, intro image, example photos, logos), a crop window opens. Drag the box, drag a corner to resize, or pick a shape such as 1.91 : 1 for a share image. **Use original** skips cropping. GIF and SVG files are uploaded as they are.

## Developer reference

How answers arrive in notifications and the lookup API: [Custom fields](../consent-v2/customization/custom-fields.md) and [Multiple forms and show-rules](../consent-v2/customization/forms-show-rules.md).
