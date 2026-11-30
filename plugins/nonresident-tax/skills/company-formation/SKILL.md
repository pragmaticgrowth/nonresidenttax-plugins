---
name: company-formation
description: "Use when a Nonresident Tax customer is signing up to form a new US company or to bring an existing one, and wants help with that sign-up (onboarding): where it stands, whether a company name is free, or filling in the company and member answers. Uses the signed-in Nonresident Tax connector; the customer pays, submits and enters tax ID numbers in the app."
---

# Company formation sign-up

A customer's sign-up (onboarding) is a draft in their Nonresident Tax app.
These tools read it and save answers to it. The customer reviews the answers,
pays and submits in the app.

## Steps

1. Call `get_onboarding_draft`. It says whether the sign-up is for a new
   company or an existing one, the step reached, the company answers so far
   and each member with an id. A tax ID shows only as whether one is entered.
2. For a name, call `check_company_name` with the name and the two-letter
   state code. It checks the name with us only, not the state's own search.
3. To save answers, call `save_onboarding_draft` with `flow` (`new` or
   `existing`), the company answers to change, and members by the `memberId`
   that `get_onboarding_draft` returned. Answers left out stay as they are.
   - Give the company name without its designator. The designator (LLC,
     Inc. and so on) is its own answer.
   - Use English (Latin) letters only.
   - Members are added or removed in the app, not here.
   - If it says the draft changed in the app, call `get_onboarding_draft`
     again before you save.
4. The save waits for the customer's approval (below). Once it is approved,
   the customer reviews the answers, pays and submits in the app: call
   `get_app_link` with the onboarding screen.
5. Members' tax ID numbers and the EIN are entered in the app, never in the
   chat.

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
