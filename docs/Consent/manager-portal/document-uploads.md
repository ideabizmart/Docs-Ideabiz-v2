# Document uploads manual

How to collect photos, ID cards, PDFs and other documents in a journey, check them, read details from them with AI, and get them to where you need them. This page covers the whole path, from setting up the field to finding the file afterwards.

Typical uses: KYC with a National Identity Card (NIC) front and back, a passport or driving licence, a utility bill as proof of address, business registration papers, a photo of a filled-in paper form, or a selfie.

**Quick start:** on **New journey**, pick the **Document collection (KYC)** template. It sets up the form fields and the consent text; then follow the steps below to check them.

## 1. Choose the field type

Add the field in **Consent & fields** (or the wizard's **Forms & fields** step).

| Field type | The customer | Use it for |
|---|---|---|
| **Photo** | Takes a photo or picks one from their gallery | A document photo where a gallery picture is fine |
| **Document (PDF)** | Picks a PDF file | Statements, certificates, registration papers |
| **Live camera** | Takes a photo with the camera only (no gallery) | ID cards and selfies, where the picture must be taken now |
| **Signature** | Signs with a finger or a mouse | Signing for what they gave |

On each file field you set:

| Setting | What it does |
|---|---|
| **Label** and help text | What the customer reads, in each language |
| **Required** | The customer can't continue without it |
| **Size limit** | The largest file accepted, up to 10 MB |
| **Capture guide** (photo and camera) | The frame, tips and sides the camera shows (step 2) |
| **AI check** | Off, *Check*, or *Check and read details* (step 3) |
| **Camera** (camera fields) | The front (selfie) or back camera |
| **Where can the customer take it?** (camera and signature) | *Computer or phone*, *Computer only*, or *Phone only* (signatures). See step 4 |

## 2. Show the customer how: capture guides

A **capture guide** tells the customer how to take the photo:

- a **frame** on the camera: oval (face), card (ID card), passport, A4 page, or none;
- which **camera** to use;
- short **tips**, for example *"Lay the card on a dark table, all four corners in view"*;
- one or **two sides**, for example a NIC **front** and **back**. With two sides the customer must add both;
- an **example photo**, shown as **See an example**, which the AI check can also compare against.

Seven standard guides are ready to use. To make your own, open **Capture guides** (Form stage), create one, and pick it on the field. Your own guides **wait for an admin's approval**, and so does an edit to one.

!!! warning "Example photos"
    Use a specimen or sample document for an example photo. Never a real customer's document.

## 3. Check the document with AI (optional)

On a photo, PDF or camera field, choose the **AI check**:

| Mode | What happens |
|---|---|
| **Off** | No AI. The file is still checked for type, size and safety (step 5) |
| **Check** | The AI says whether the file is the document you described |
| **Check and read details** | The same, and it reads the details you list into other fields of the form |

**Instructions.** Describe what the file must show, for example *"A Sri Lankan NIC, front side, all corners visible, not a photocopy"*. A field can also take the capture guide's own AI rule.

**Reject mismatches.** With this on, a file the AI clearly says is the wrong document is refused, and the customer sees *This doesn't look like the document we asked for*. With it off, the result is only recorded for you.

**The customer is never blocked by the AI itself.** If the AI is off, out of budget, fails or is unsure, the file is accepted unchecked. Only a clear mismatch on a field set to reject mismatches refuses it.

### Reading details from the document

With **Check and read details**:

1. Pick **Start from a document**: Sri Lankan NIC, passport, driving licence, utility bill or business registration. It fills in the instructions and the details to read (for example NIC number, name, date of birth), and matches each one to a field on your form by name.
2. For a photo of a **paper form**, press **Read every other field on this form** instead: one detail for each text field, up to 30.
3. Remove the details you don't need. Each detail adds to the AI cost.
4. Choose how the customer confirms them:
    - by default they see the values, marked as read from their document, and may correct them;
    - **Customer can't change the details the AI read** makes them read-only: if something is wrong, the customer retakes the photo;
    - **The customer must tick that the details are correct** makes them confirm before the form is accepted.

The AI fills only empty fields, and every value still goes through that field's own checks, such as its pattern.

### Budget

AI checks run only when AI is on for the journey and it has a monthly budget, which IdeaBiz sets. Use, cost and recent checks are on **AI usage**. See [Payments and AI](payments-and-ai.md#ai).

## 4. Let the customer use their phone

Customers on a computer often have their ID card and camera on their phone. When a form on a computer asks for a photo, a PDF, a camera shot, a signature or a device-only location, the page offers **Use your phone for the ...** with a QR code. The words follow what was asked, for example *photos and signature*.

1. The customer scans the QR code. The computer shows *Phone connected*.
2. The phone page lists only what was asked for. The customer takes the photos there and sends them.
3. The computer marks them *Received from your phone*, and carries on by itself if nothing else is on the page.

- **Continue on this computer instead** ends the phone session.
- The phone link works for that one journey only, expires after 15 minutes, and stops when the computer moves on.
- **Where can the customer take it?** on a camera or signature field: *Computer or phone* (the default) offers the QR code; *Computer only* never shows it; *Phone only* (signatures) shows only the QR code on a computer.

## 5. What we check on every file

Every upload is checked on our servers, whatever the AI setting:

| Check | Rule |
|---|---|
| Size | Within the field's limit, never above 10 MB |
| Type | Read from the file itself, never from its name |
| Images | JPEG, PNG or WebP; must open fully; not too small (shortest side at least 320 px). Re-saved on our side, which removes hidden data such as GPS position and device details |
| PDFs | Must be a real PDF. Encrypted PDFs, and PDFs with scripts, launch actions, attached files or rich media, are refused |
| Live camera | Taken with the camera, not picked from the gallery; every side the capture guide asks for |

**Test a file** on the field editor runs a sample through the same checks, and the AI check if it is on, without saving anything. Use it before you launch.

## 6. What the customer sees when a file is refused

| The customer sees | Why | What they do |
|---|---|---|
| *The file is too large* | Over the field's size limit | Take the photo again at a lower size, or pick a smaller file |
| A message about the file type | Not an image or PDF the field accepts, or a PDF with unsafe content | Use a JPEG, PNG or WebP photo, or a plain PDF |
| *Too small or blurry* | The image is under 320 px on its shortest side | Take the photo closer, in good light |
| *Please add every photo: Front, Back* | The capture guide asks for two sides | Add the missing side |
| *This doesn't look like the document we asked for* | The AI says it is the wrong document, and the field rejects mismatches | Upload the right document |
| *Please confirm the details before you continue* | The details read from the document must be confirmed | Tick that they are correct |
| *We couldn't save your file* | A problem on our side | Try again a little later |

The codes behind these (`E6010` to `E6021`) are in [Error codes](../consent-v2/error-codes.md).

## 7. Where the files are kept

- Files are stored **encrypted**, in a folder for your journey only, under random names. The customer's own file name is kept only as a label.
- Files are **never** sent inside a notification or callback. A notification says how many files a field has, for example `2 files`.
- To send the files themselves somewhere, add a **File push** destination: a **Google Drive**, **OneDrive** or **Dropbox folder**, **Cloud storage**, an **SFTP server** or **HTTPS push**. Tick the file fields to send. A new cloud storage, SFTP or HTTPS push destination waits for an admin's approval. A Google Sheet, Excel table or CSV gets the data only. See [Google Drive, OneDrive and Dropbox folders](results-and-data.md#google-drive-onedrive-and-dropbox-folders) and [Cloud storage, SFTP and HTTPS file push](results-and-data.md#cloud-storage-sftp-and-https-file-push).
- Choose whether we keep a copy after sending: **Keep them here** (default), **Keep them only if sending fails**, or **Do not keep them (strict)**. See [Keeping the files here or not](results-and-data.md#keeping-the-files-here-or-not).

## 8. Finding the files afterwards

- **Transactions** → open the journey → **Files**: every photo, PDF and signature of that journey, which you can open or download. A PDF is only ever offered as a download.
- **Results & live view** counts the files per field; it doesn't show them.
- Who can see files: Owners and Managers of the business. **Finance** users see transactions and results but **not** customers' files.
- Files are not deleted automatically unless your journey's file setting removes them after sending.

## Checklist before you launch

- [ ] Each document has the right field type: **Live camera** for ID cards and selfies.
- [ ] Two-sided documents use a capture guide with both sides.
- [ ] Your own capture guides are approved.
- [ ] AI checks have instructions and, if you read details, only the details you need.
- [ ] AI is on for the journey and it has a budget (the wizard warns if not).
- [ ] You ran **Test a file** with a good and a bad sample.
- [ ] Files go to your storage, if you need them outside the portal, and that destination is approved.
- [ ] The consent text tells customers what you collect and why.
- [ ] You went through the journey on a phone, and on a computer with **Use your phone**.

## Related

- [Forms and fields](forms-and-fields.md): every other field type, and what is kept of each answer.
- [Custom fields](../consent-v2/customization/custom-fields.md#photos-pdfs-and-camera): the same rules, for developers, with what arrives in the notification.
