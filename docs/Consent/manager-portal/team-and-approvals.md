# Team, roles and approvals

## Businesses and users

Open **Businesses & Users** (Subscriptions & billing) to share apps with your team.

- Every user has a **default business**, which holds the apps they create.
- The business **owner** adds people by email, gives each a role, and moves apps in or out of the business.
- A person can belong to several businesses, with a different role in each.
- Each business page also has its **link pages** ([Link pages](links-and-qr.md#link-pages)) and **company sign-in** (below).

## Roles

| Role | Can do |
|---|---|
| **Owner** | Everything for the business's apps, plus its users, its link pages and its company sign-in |
| **Manager** | Set up and run every app in the business |
| **Form filler** | Pre-filled links only: create, list, share and disable them, and read the form fields they fill |
| **Finance** | Transactions, payments, statistics, results and billing, read only. Not customers' uploaded files |

A role applies to that business only. A page or button your role doesn't allow is not shown, or answers with "not allowed".

### What a Form filler or Finance user sees

After sign-in, a Form filler or Finance user lands on their own work. The menu has a **My work** group:

- **Pre-filled Links** for a Form filler;
- **Results** for Finance. Finance also uses **Transactions**, **Payment Transactions** and **Billing**.

A page their role doesn't allow refuses with "not allowed". The menu search finds no journey settings for them, only pages and the guide.

## Company sign-in (Microsoft or Google)

Your staff can sign in with their **Microsoft Entra ID** or **Google Workspace** account instead of an IdeaBiz account. Their directory **groups** decide their role, checked every time they sign in. Only the business owner sets this up.

1. In **Businesses & Users**, open your business and go to **Company sign-in**.
2. Pick **Microsoft** or **Google** and enter your directory: the Entra **Directory (tenant) ID**, or your **Workspace domain**.
3. Map each group to a role, for example `finance@example.com` → Finance. For Microsoft, use the group's **Object ID**, so a renamed group keeps working. Someone in several mapped groups gets the strongest role, in the order Owner, Manager, Finance, Form filler.
4. Optionally limit sign-in to some **email domains**.
5. Give the **What your IT team must allow** section to your IT team. It lists our application ID, the redirect address and the permissions:
    - **Microsoft**: delegated `openid`, `profile`, `email`, `User.Read` and `GroupMember.Read.All`. A Global Administrator (or Cloud Application Administrator) opens the **admin consent link** shown there and accepts. Recommended: set **Assignment required** on the app and assign only the mapped groups. Include the app in your Conditional Access (MFA) policies as for any SaaS app.
    - **Google**: in the Admin console, **Security → Access and data control → API controls → Manage third-party app access**, choose **Configure new app**, paste the client ID shown on the page, and set access to **Trusted**. Groups used for roles must let members see their membership.
6. Under **Check it works**, press **Check connection**. Nobody needs to sign in. It tells you whether your directory is found and, for Microsoft, whether admin consent was given.
7. Press **Test sign-in** and sign in with a company account. You see each step, the groups your directory returned, which of your mapped groups the account is in, and the role it would get. Nothing is saved and you stay signed in. Try an account that should **not** have access too. **Map** next to a returned group adds it to the mapping.
8. Turn **Company sign-in** on, and share the **sign-in link** with your staff.

- Someone taken out of the mapped groups loses access at their next sign-in.
- **Turn off** a person on the same page to end their access and their sessions at once.
- An account in no mapped group is refused.
- Company sign-in is for the manager portal only.

## Approvals

Some changes are checked before customers see them. Until then the page shows **Waiting for approval**, and customers see the previous version, or nothing.

| What waits | Who decides |
|---|---|
| A new application | IdeaBiz admin |
| Payment configs, and requests to use a shared config | IdeaBiz admin |
| Sign-in providers | IdeaBiz admin |
| Branding images and some wording | IdeaBiz admin |
| Capture guides | IdeaBiz admin |
| WhatsApp senders and SMS sender names | IdeaBiz admin |
| New cloud storage, SFTP or HTTPS push destinations, and changes to their address or keys | IdeaBiz admin |
| Pack changes and tier upgrades | IdeaBiz admin |
| Some requests inside your business | The business owner |

Open **Inbox** (Activity & approvals), then the **Approvals** tab:

- **My requests** lists what you asked for and the answers, with the reason when something was turned down.
- **Waiting for you** (owners) lists requests from your business that the owner decides. Nobody can approve their own request.

An approval applies once: an approved image can be reused freely afterwards. If something is turned down, fix it as the reason says and save again.

## Requests to and from the IdeaBiz team

Open **Inbox** (Activity & approvals), then the **Requests** tab. Only the **owners** of a business see its requests and answer them.

- **Ask the team:** press **New request**, choose the business or one of its journeys, write a title and the message, and press **Send**.
- **When the team asks you:** the request shows on your home page under **Requests for you**, and every message from the team comes by email to the business's owners.
- **Answer:** open the request, write your answer and press **Send**. Then it waits on the team again.
- **Documents:** when the team asks for documents (for example business registration, trademark or diplomatic clearance), each one shows under **Documents** with an **Upload** button. Send a PDF, PNG, JPEG or WebP file of up to 10 MB. **Add another document** appears only when the team allows extra documents.
- **Reply by:** the team may give a date to answer by. Answer before then.
- **Sensitive documents:** some documents are kept only by the IdeaBiz team once they have looked at them. After that you see the document's name and size, marked **Kept by the IdeaBiz team**, but you can no longer open it.
- **Files from the team:** the team may attach a file to a request for you, for example an agreement to sign. Open it under **Documents**.
- A closed request can't be answered. Send a new one if you need anything else.

## Company browser

Open **Company browser** (Subscriptions & billing) to see one of your businesses in one place: its journeys, users, transactions, requests and files (your branding images, the files customers sent, and the documents on your requests).

- **Browse** on a journey, or **N files** on a transaction, narrows the view to it. The business name at the top goes back.
- **Open** or **Download** a file. A document the IdeaBiz team keeps shows as *Kept by the IdeaBiz team* and can't be opened.
- The same view is on your business's page, on each journey's page and on each transaction report, narrowed to that business, journey or transaction.
