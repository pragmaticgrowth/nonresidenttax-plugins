---
name: company-details
description: "Use when a Nonresident Tax customer asks about or wants to change their company's details: their companies, members and owners, mailing addresses, which company the app shows, state filings such as the Delaware franchise tax and annual report details, a Form 8832 tax classification election, or where an EIN, name correction or other request stands. Uses the signed-in Nonresident Tax connector."
---

# Company details

These tools read the customer's companies and save details the customer
could change in the app themselves.

## Reading

- `list_my_companies`: every company, with the EIN's last four digits only
  and which one the app shows now. Other tools take the `id` it returns.
- `get_company`: one company's members (tax IDs as their last four digits
  only) and addresses, and the mailing addresses saved on the account.
- `get_state_filings`: this year's state filing, the years still owed and
  the state filing orders.
- `get_company_requests`: where the EIN, a name correction, a Form 8832
  election, closing the company and other requests stand.

## Changes

- `set_active_company`: switches the company the app shows. It runs at once:
  tell the customer their dashboard, documents and uploads move to it.
- `save_company_address`: adds a mailing address (street, city, zipcode and
  country, and the state for a US address), or with its `addressId` changes
  only the parts given.
- `update_company_member`: changes a member's name, email, phone or home
  address. It never takes a tax ID number: the customer enters that in the
  app (`get_app_link`, enter_member_tax_id).
- `save_state_filing_details`: saves the issued shares, gross assets,
  directors and officers a Delaware corporation's state filing waits on. The
  team then checks the amount, and the customer pays in the app.
- `save_entity_election_details`: saves the answers a Form 8832 election
  waits on: an effective date the page offers, a contact phone, the signing
  member and whether the company made an election before. Paying and
  signing happen in the app.
- Use English (Latin) letters only. Change only what the customer asked for.

## In the app

Call `get_app_link` for pay_state_filing (with the order id),
pay_tax_classification, sign_document (with the signature request id),
upload_company_documents or enter_member_tax_id.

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
