---
name: federal-tax-filing
description: "Use when a Nonresident Tax customer asks about their own US federal tax filing: which filings they have, where one stands and what it waits on, whether we can prepare their company's return for a year, filling in the filing's answers, or starting a filing their plan already includes. Uses the signed-in Nonresident Tax connector; the customer submits, signs, pays and uploads in the app."
---

# Federal tax filing

These tools read the customer's federal tax filings and save answers to
them. The customer submits, signs, pays and uploads in their app.

## Where a filing stands

1. Call `list_federal_tax_filings`. For each company it gives last tax
   year's filing and the other years, each with its status.
2. Call `get_federal_tax_filing` with the filing's `orderId` for one filing
   in full: its status, the customer's next step, each form's status, any
   extension and any change the team asked for.
3. Say what the filing waits on in plain words: the customer (answers,
   documents, a signature, the submit) or the Nonresident Tax team.
   `list_my_next_actions` lists the steps waiting on the customer.

## Can we prepare the return

Call `check_federal_tax_qualification` with the company, the tax year and
the customer's answers to the qualification questions. It answers whether
the company is `eligible`, the `scenario` and the `reasons` for a refusal.
Ask the questions in plain words and pass only what the customer said. When
the owner has an ITIN, the customer answers that question in the app. A
partnership's representative notice is accepted in the app too.

## Filling in the filing

- Call `save_federal_tax_answers` with the filing's `orderId`, one
  `section` and its answers, as the app's questions save them. A refusal
  names the answer to fix: tell the customer, and do not guess a new value.
- It never takes a tax ID number, an EIN or passport details: the customer
  enters those in the app.

## Starting a filing the plan includes

Call `start_included_federal_tax_filing` with the company and the tax year,
after `check_federal_tax_qualification` found it eligible. It never charges.
When the plan does not include the filing, nothing is created: the customer
buys it in the app.

## Submitting, signing, paying and uploading

These happen only in the app. Call `get_app_link` with submit_federal_tax,
pay_federal_tax or upload_federal_tax_documents and the filing's id, or
sign_document with the signature request id.

## Changes wait for the customer's approval

- Every change waits for the customer's approval in their Nonresident Tax
  app. Only three changes run at once: switching the company the app shows,
  turning emails off and joining the tax year waitlist.
- A change that waits answers `waitingForApproval` with an `approvalUrl`.
  Tell the customer in plain words: nothing has changed yet, they approve it
  in their app, we emailed them a link, and when it expires. Give the
  `approvalUrl` exactly as returned.
- Never say a change is done until `list_pending_approvals` shows it
  `approved`. If it shows `rejected`, `expired` or `failed`, say so and give
  its outcome message as it is.
- You cannot approve a change for the customer. Never ask them to paste
  anything from the approval page into the chat.

## Rules

- Never ask for a full tax ID number (SSN, ITIN, EIN, foreign tax ID or
  passport number), a password or bank details. Tax IDs show their last four
  digits only.
- Paying, signing, submitting and uploading happen only in the customer's
  app. Call `get_app_link` with the screen for the step and give the `url` it
  returns, word for word. Never build or change a link yourself.
- Give dates only as a tool returns them. Never state a due date from
  memory.
- No prices here: for a price, use the `services-and-pricing` skill.
- Write any company name as its business name plus its designator, for
  example "Acme Labs LLC".
- Nothing here is legal or tax advice. Never promise an approval, a date or
  a tax outcome.
