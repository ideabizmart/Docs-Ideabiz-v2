# Multiple forms and show-rules

The form page can hold more than one form, shown one after another like a wizard. Later forms can appear only when earlier answers say so.

## How forms are arranged

- **Form 1** always shows. Its title and description are your normal form title and description.
- **Forms 2 to 10** each have a title (also their step name), a description and a **show rule**.
- A form with **no rule** always shows. So "form 2 is not related to form 1" is simply a form with no rule.
- You place each field on a form with the field's **Form** setting. This applies to form-page fields.

## Show rules

A rule combines up to 10 conditions on answers from **earlier forms**. It matches when **all** of them are true, or when **any** of them is, as you choose.

| Operator | Meaning |
|----------|---------|
| `EQ` / `NEQ` | Is / is not. Case-insensitive, and matches any value of a multi-value answer. |
| `IN` / `NOT_IN` | Is one of / none of a list. |
| `CONTAINS` | The text contains a value. |
| `FILLED` / `EMPTY` | Has / has no answer. |
| `GT` / `LT` | More than / less than. Numbers only. A missing number never matches. |

Example: show "Business details" only when the answer to "Account type" is `BUSINESS`, or "Parent details" when "Age" is less than 18.

## Showing the customer's details and earlier answers

To help the customer check what they have given, a form can show a small box with what the journey knows about the customer (masked number, typed phone and email, sign-in name and email), and forms 2 and up can show chosen earlier answers as a table. Photos, documents, signatures and links are never shown in it. Both are portal settings with no effect on what you receive: see [Show the customer's details and earlier answers](../../manager-portal/forms-and-fields.md#show-the-customers-details-and-earlier-answers).

## Behaviour

- **Rules run on our servers** against the answers already stored (and any pre-filled values). A customer cannot reach a hidden form by editing the page, because the form to show is always recomputed.
- Each form is validated and saved when the customer presses Continue. **Back** returns to the previous shown form without checking or uploading anything, and keeps the answers.
- The page shows "Form 2 of 3" and a progress bar. With the step bar on, each shown form is one entry named by its title.
- Required links are checked on the **last** shown form. The 8-digit code box shows only on form 1.
- If a customer goes back and changes an answer so that a form becomes hidden, the answers and uploaded files on that hidden form are removed. They never reach you.
- If you have no extra forms, everything is one form.

## Opening a journey at a form (form codes)

Any form, form 1 included, can have a **form code**: up to 32 letters, numbers, `-` and `_`, different for each form of the journey. Add it to the journey link:

```
https://consent.ideamart.io/v2/offer/{slug}?form=feedback
```

- The journey **starts at that form**. Forms before it are skipped. The start form always shows, whatever its rule.
- The forms **after** it follow as usual, each by its own show rule.
- **No code, or an unknown one,** runs the default flow from form 1. An unknown code is logged on the journey as `FORM_CODE_IGNORED`.
- `?form_code=` works the same as `?form=`, and both work on the OAuth entry (`/v2/authorize`) too.
- Rules that use answers from skipped forms see those answers as empty.

Two settings per form decide where it sits:

| Setting | Options |
|---------|---------|
| In the normal flow (forms 2 to 10) | **Yes**: shown by its show rule. **No**: shown only when the link has its code. |
| After this form | **Next**: go on to the next form that is shown. **End**: the forms end here. |

Common set-ups:

| You want | Set up |
|----------|--------|
| A wizard of forms | No codes, every form in the flow. |
| One link per audience, sharing later forms | A code on each audience's first form. |
| A separate (isolated) form on the same journey | Give it a code, take it out of the normal flow, and set it to end the forms. |

The Portal's journey QR and the Results live screen can carry a form code, so a printed QR opens that form.

## Before go-live

Write the rules down and try every combination of answers that decides whether a form shows.
