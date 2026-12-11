# Results and where the data goes

When a customer finishes a journey, the result can be sent to the places you choose, and you can watch the answers come in on a results screen.

## Where the data goes (destinations)

Open **Where the data goes** (Delivery stage). The page has two sections, each with its own **Add** button:

- **Data push**: the journey's answers and result.
- **File push**: the photos, PDFs, camera shots, signatures and recordings customers send.

Each journey is sent once to each destination, and sending is retried a few times if the other side is down. Phone numbers are masked.

**Data push**

| Destination | What arrives |
|---|---|
| **Callback URL** | A JSON message to your server, in the native format |
| **Callback URL (TMF format)** | The same, in the TM Forum format |
| **Google Sheet** | One row per journey |
| **Excel on OneDrive** | One row per journey |
| **Dropbox CSV** | One line per journey |
| **Email** | A summary to an address, or a confirmation to the customer. It can attach the files |
| **SMS** | A text to a number you choose, or a confirmation to the customer |
| **Cloud storage**, **SFTP server**, **HTTPS push** set to *Data only* | The data as a file: `result.json` or `result.csv` |

**File push**

| Destination | What arrives |
|---|---|
| **Google Drive folder**, **OneDrive folder**, **Dropbox folder** | The customer's files, and the data file if you want it, in a folder in your own account |
| **Cloud storage** (Amazon S3, Tencent COS, Huawei OBS, other S3-compatible) | The same, in your bucket |
| **SFTP server** | The same, in a folder on your server |
| **HTTPS push** | The same, posted to your address |

A sheet, an Excel table or a CSV holds the data only. When the form takes files, the page tells you so and offers to add a folder for them. Until a file push destination sends them, the files stay here.

### What to send

Folder, cloud storage, SFTP and HTTPS push destinations ask **What to send**:

| Choice | What arrives |
|---|---|
| **Data only** | The data file |
| **Files and data** | The files and the data file |
| **Files only** | The files |

The data file is **JSON** (`result.json`, every detail) or **CSV** (`result.csv`: a header row and one row with the main columns and each form answer). For files, tick the file fields to send; none ticked sends all. Each journey gets its own folder: `journey/yyyy/mm/dd/reference/`.

### Google Drive, OneDrive and Dropbox folders

1. Press **Add file push** and choose **Google Drive folder**, **OneDrive folder** or **Dropbox folder**.
2. Choose the connected account, or press **Connect** to sign in.
3. Press **Browse** to pick the folder in the provider's own window, or **Make a new folder**. For Google Drive you can also paste a folder link that this app made or was given before. For Dropbox you can type a path, for example `/HE/uploads`.
4. Choose **What to send**.
5. Press **Send test**: we write a small test file into the folder and remove it again.
6. Press **Save**. These are your own accounts, so no admin approval is needed.

### Callback URL

1. Add a destination of type **Callback URL** (or **Callback URL (TMF format)**).
2. Enter your `https` address. It must be reachable from the internet; private and internal addresses are refused.
3. Choose how we sign in to your server: nothing, a bearer token, basic user and password, or a signed body (HMAC). Secrets are saved once and never shown again.
4. Press **Send test** to see whether your server answers.

The message format: [Notifications](../consent-v2/notifications.md). Always confirm a result with the [lookup API](../consent-v2/lookup-api.md) before you give the customer anything of value.

**Native or TMF format.** Pick **Callback URL** for the native format (flat, every field), or **Callback URL (TMF format)** for systems that already use TM Forum Open APIs. You can add both while you move over; each gets its own copy. For the lookup API in TMF format, your developers subscribe to it on the IdeaBiz store. Which TMF specification covers what: [TM Forum (TMF) reference](../tmf.md).

### Google Sheet

1. Press **Connect Google** and sign in in the new tab, then press **Refresh** here.
2. Under **Connected accounts**, enter the spreadsheet ID (the long code in the sheet address between `/d/` and `/edit`) and the tab name.
3. Add a destination of type **Google Sheet** and choose the account.

Each journey adds one row: reference, your reference, status, action status, status code, amount, currency, payment method, masked number, time.

Press **Send test** to add a sample row and check that the account, spreadsheet and tab work. The row stays in the sheet, so delete it afterwards. **Send test** does the same for Excel on OneDrive and Dropbox CSV.

### Excel on OneDrive

The same steps, with **Connect Microsoft** and the item ID of the workbook.

### Dropbox CSV

1. Press **Connect Dropbox**.
2. Enter the file path, for example `/HE/leads.csv`. It must start with `/` and end in `.csv`. A missing file is created with a header row.
3. Add a destination of type **Dropbox CSV**.

Each journey adds one line. A file is limited to 5 MB; then start a new one.

If an account's sign-in expires or is revoked, the destination shows as not connected and nothing is sent until you connect again. A greyed-out **Connect** button means the connection is not set up on the platform yet; ask IdeaBiz support.

### Email

1. Add a destination of type **Email** and enter the recipient's address.
2. Optionally write your own HTML body with `{{token}}` placeholders such as `{{ref}}`, `{{status}}` or `{{transaction.amount}}`. A preview with sample data appears as you type.
3. Leave the HTML box blank to send a plain-text summary.
4. Press **Send test** to email yourself a sample.

The HTML box only fills in placeholders. It never runs code you paste in, and text inserted into a placeholder is shown safely even if it contains `<` or `&`.

### SMS

1. Add a destination of type **SMS**.
2. Choose who gets it: **a number I choose** (for example your team's phone), or **the customer**, as a confirmation.
3. Optionally write the text, up to 480 characters, with the same placeholders, for example `Thank you {{field.name}}, your reference is {{ref}}`. Leave it blank for a default text.
4. Optionally set a **sender name** (up to 11 letters or digits). A new name waits for an admin's approval; until then the SMS comes from 87720.
5. Press **Send test**. For a customer SMS you are asked which number to send the test to.

SMS goes through the IdeaBiz SMS gateway, so only Sri Lankan numbers receive it.

### Email or SMS to the customer

An Email or SMS destination can go to **the customer** instead of a fixed address:

- the email goes to the address the customer typed, or the email of the account they signed in with;
- the SMS goes to the number they typed, or their verified or detected number;
- nothing is sent when the customer gave none;
- a customer email carries only your subject and text, never the full journey data.

If the number was not verified, the page warns that SMS is not recommended: it may belong to someone else.

### Cloud storage, SFTP and HTTPS file push

These send the **data file** (`result.json` or `result.csv`), the **files** customers uploaded or captured, or both, to a place you control. They are offered under both **Data push** and **File push**.

1. Add a destination of type **Cloud storage**, **SFTP server** or **HTTPS push**.
2. Fill in the address and the keys, password or private key. Keys are write-only: after saving they show as *saved*.
3. Under **What to send**, choose **Data only**, **Files and data** or **Files only**, and the data format. For files, tick the file fields to send (none ticked sends all).
4. Press **Check connection**, which tests that our servers can reach the address. Then press **Validate sign-in**, which signs in, writes a small test file and removes it. For SFTP this also remembers the server's key, so a changed key stops sending until an admin clears it.
5. If a check fails you see the reason. When our servers time out or are refused, a firewall opening may be needed: contact IdeaBiz support.
6. Press **Save**. A new destination, or a change to its address, bucket, folder or keys, **waits for an admin's approval**. Nothing is sent until it is approved.

Each file's delivery is recorded, and a retry sends only what failed. The folder layout and the format your server receives: [Files and results to your storage](../consent-v2/notifications.md#files-and-results-to-your-storage).

### Keeping the files here or not

In **Advanced config → Journey settings → Customer files after they are sent**:

| Choice | What happens |
|---|---|
| **Keep them here** (default) | Files stay on our servers, encrypted, and a destination gets a copy |
| **Keep them only if sending fails** | A file every destination received is deleted here. A file that did not arrive is kept |
| **Do not keep them (strict)** | A file is deleted once it is sent, or when sending has stopped. A file that never arrived is lost |

The second and third need a file push destination that sends files (a Drive, OneDrive or Dropbox folder, cloud storage, SFTP or HTTPS push). While the customer is in the journey, the file is held here encrypted, and for up to 24 hours more while sending is retried. If a journey has no such destination, nothing is deleted. The record of each file's delivery is always kept.

For answers to questions, see [What we keep of an answer](forms-and-fields.md#what-we-keep-of-an-answer).

### Good to know

- Text that starts with `=`, `+`, `-` or `@` gets a leading quote in sheets and CSV files, so a spreadsheet can't run it as a formula.

## Results and live view

Open **Results & live view** (Delivery stage, or from the journey card). Finance users find it under **My work**. It works on a phone, a laptop, a TV or a projector.

At the top: the journey's link and QR, **View settings**, **Present**, the **Individual / Summary / Live** tabs, a saved view, and the form (all forms, or one). Under that: responses, finished journeys, completion and the last answer.

| Tab | Shows |
|---|---|
| **Individual** | One entry per journey, newest first: cards on a phone, a table on a screen. Click one for all its answers, its reference and a link to the full journey report. Filter, and show 25, 50 or 100 at a time |
| **Summary** | One card per question with the number of answers and a chart: bars or pie for choices and numbers, latest answers or a word cloud for text. Files, links and locations are counted only |
| **Live** | A full-screen style board with the response count, the QR code and the charts, updated every few seconds. New answers show as "+1". For one form, the QR opens that form |

**Present** opens full screen. It shows every question at once, or one at a time:

| Key | Does |
|---|---|
| ← → | Previous / next question |
| Space | Start or stop auto-advance |
| G | Switch between all questions and one at a time |
| Esc | Close |

It has a dark or light background, and the controls fade when the mouse is still.

**View settings**: the questions to include, **Finished journeys only**, **Show personal details**, how often the live screen refreshes (2 to 60 seconds), the background, all questions or one at a time, auto-advance, the title and the QR. Save them as a **view**, so each form or the whole journey can have its own.

!!! warning "Personal details"
    Names, emails, phone numbers, IDs, addresses and locations are hidden by default. Each time someone shows them, it is written to the audit log. Don't show them on a screen others can see.
