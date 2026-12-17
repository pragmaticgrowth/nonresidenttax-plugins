# Nonresident Tax plugin for Claude

Nonresident Tax helps founders who live outside the United States form and
run a US company: LLC or C-Corp formation in Wyoming or Delaware, EIN,
registered agent, a US business address with mail scanning, federal tax
filing (Form 5472 with pro-forma Form 1120 and related returns), state annual
filings, bookkeeping and dissolution.

This plugin lets Claude answer questions about those services from the
company's own published pages, find the right guide, and, after you sign in,
tell you where your own orders stand. With your permission, Claude can also
read the rest of your account and ask to save details you could change in
the app yourself, such as a mailing address. Switching companies, turning off
emails and joining the tax year waitlist take effect immediately. You approve
other changes in the Nonresident Tax app. The plugin works in claude.ai, the Claude
desktop and mobile apps, Cowork and Claude Code.

## What it does

| Part                         | What you can ask                                                                                                  |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `services-and-pricing` skill | "What does Nonresident Tax offer?", "How much is Form 5472 filing?", "What is in the formation plan?"             |
| `guides` skill               | "Do I need an SSN to get an EIN?", "Wyoming or Delaware for a non-resident?", "What is Form 5472?"                |
| `my-account` skill           | "Where is my order?", "What is due next?", "Show my profit and loss", "Change my mailing address" (needs sign-in) |
| `company-formation` skill    | "Where is my sign-up?", "Is this company name free?", "Fill in my company's description" (needs sign-in)          |
| `federal-tax-filing` skill   | "Where is my Form 5472?", "Can you prepare my return this year?", "Save my filing answers" (needs sign-in)        |
| `bookkeeping` skill          | "Show my transactions", "Answer the bookkeeping question", "Ask my contractor for a W-8" (needs sign-in)          |
| `company-details` skill      | "Who are my company's members?", "Add a mailing address", "Save my Form 8832 details" (needs sign-in)             |
| `/pricing <service>` command | The published page and price for one service, with its source link                                                |
| `/my-orders` command         | Your orders, their status, and your active services (needs sign-in; it only reads)                                |

Every answer about a price comes from the live service page on
nonresident.tax and links to it. The plugin itself stores no prices, so it
never drifts from the website.

## The connector it uses

The plugin declares one remote MCP server, `nonresident-tax`, at
`https://nonresident.tax/mcp`. It is operated by Nonresident Tax.

Its tools come in four groups. Each group needs a little more from you:

- **Public tools** read the website. They need no account.
- **Signed-in tools** read your orders, next steps and plans. They need you to
  sign in.
- **Account tools** read the rest of your account. They need the "See your
  account" permission (`account:read`).
- **Change tools** save details you could also change in the app yourself.
  They need the "Make changes" permission (`account:write`) as well.

The account tools and change tools are available when you allow them. If
your connector does not list them, they are not switched on for you yet, and
Claude uses the signed-in tools only.

| Tool                                | Needs            | What it does                                                                                    |
| ----------------------------------- | ---------------- | ----------------------------------------------------------------------------------------------- |
| `list_services`                     | Nothing          | Lists the services published on nonresident.tax                                                 |
| `get_service_info`                  | Nothing          | Reads one service page as markdown, including the price it states                               |
| `search_guides`                     | Nothing          | Finds guide titles and links that match a keyword                                               |
| `list_my_orders`                    | Sign-in          | Reads your own orders: type, status, package and date                                           |
| `list_my_next_actions`              | Sign-in          | Reads what you still have to do, each step with a link to the dashboard screen for it           |
| `get_services_summary`              | Sign-in          | Reads your active plans, renewal dates, bookkeeping questions and bank connections to fix       |
| `list_my_companies`                 | See your account | Reads your companies, with the EIN's last four digits only                                      |
| `get_company`                       | See your account | Reads one company's members and addresses; tax ID numbers show their last four digits only      |
| `get_account_overview`              | See your account | Reads what your dashboard shows, and your plans with renewal dates                              |
| `list_my_deadlines`                 | See your account | Reads your compliance calendar, each item with its due date and status                          |
| `list_my_documents`                 | See your account | Reads the names, categories and dates of a company's documents (not the files)                  |
| `list_federal_tax_filings`          | See your account | Reads your federal tax filings, year by year                                                    |
| `get_federal_tax_filing`            | See your account | Reads one federal tax filing in full: status, next step, forms and extension                    |
| `get_state_filings`                 | See your account | Reads this year's state filing, the years still owed, and your state filing orders              |
| `get_bookkeeping_overview`          | See your account | Reads your bookkeeping dashboard and bank connections                                           |
| `list_bookkeeping_transactions`     | See your account | Reads your bank and card transactions                                                           |
| `get_bookkeeping_report`            | See your account | Reads a profit and loss, balance sheet, cash flow or general ledger report                      |
| `list_bookkeeping_questions`        | See your account | Reads the open questions the bookkeeping team asked you                                         |
| `list_contractors`                  | See your account | Reads your contractors, what you paid them this year and their tax form status                  |
| `list_my_mail`                      | See your account | Reads the mail received for your companies (the scans open in the app)                          |
| `list_signature_requests`           | See your account | Reads the documents waiting for your signature                                                  |
| `get_company_requests`              | See your account | Reads where your other requests stand: EIN, name correction, Form 8832, closing, extension      |
| `get_onboarding_draft`              | See your account | Reads where your sign-up for a new or existing company stands                                   |
| `get_email_preferences`             | See your account | Reads whether you get offers and the newsletter                                                 |
| `check_company_name`                | See your account | Checks whether a company name is free with us for a new company in a state                      |
| `list_pending_approvals`            | See your account | Reads the changes waiting for your approval in the app, and the ones decided lately             |
| `get_app_link`                      | See your account | Gives the exact app screen for a step only you can do, such as paying or signing                |
| `set_active_company`                | Make changes     | Switches the company your app shows                                                             |
| `save_company_address`              | Make changes     | Adds a mailing address to your account, or changes one                                          |
| `update_company_member`             | Make changes     | Changes a member's name, email, phone or home address (never a tax ID number)                   |
| `set_email_preferences`             | Make changes     | Turns offers or the newsletter off (it never turns them on)                                     |
| `join_tax_year_waitlist`            | Make changes     | Puts your email on the list for a federal tax year we do not file yet                           |
| `answer_bookkeeping_question`       | Make changes     | Answers one open bookkeeping question with one of the options it offers                         |
| `add_contractor`                    | Make changes     | Adds a contractor to your books (it sends them nothing)                                         |
| `save_state_filing_details`         | Make changes     | Saves the shares, assets, directors and officers a Delaware corporation's state filing waits on |
| `save_entity_election_details`      | Make changes     | Saves the answers a Form 8832 election waits on                                                 |
| `request_contractor_tax_form`       | Make changes     | Emails a contractor a link to fill in their W-9 or W-8                                          |
| `create_bookkeeping_books`          | Make changes     | Sets up the books for a company whose plan includes bookkeeping                                 |
| `check_federal_tax_qualification`   | Make changes     | Checks whether we can prepare a company's federal return for a year, and saves the answer       |
| `save_federal_tax_answers`          | Make changes     | Saves answers in your federal tax filing, as the app's questions do (never a tax ID number)     |
| `start_included_federal_tax_filing` | Make changes     | Starts a federal tax filing your plan already includes (it never charges)                       |
| `save_onboarding_draft`             | Make changes     | Saves answers to your sign-up draft; you review, pay and submit it in the app                   |

No tool pays, signs, submits a filing, uploads a file or takes a full tax ID
number (SSN, ITIN, foreign tax ID or passport number). For those steps,
Claude gives you a link to the right screen in your dashboard.

For changes that require approval, we email you a link. You approve or
reject it in your app, signed in, under **Settings › Connected apps**. A
change you do not approve expires after 24 hours. Claude cannot approve a
change for you, and it can check whether one went through with
`list_pending_approvals`.

To sign in, open the plugin's **Connectors** tab, choose **Nonresident Tax**,
then sign in to Nonresident Tax. If you see **Continue with Claude**, you
can use your Claude account to sign in or create a customer account. If asked
to verify your email, sign in with the same address you use for Claude.
You can also use your usual Nonresident Tax login.

Before allowing access, check your account, the requesting app and the
destination on `https://app.nonresident.tax`. The consent screen lists
each permission Claude asks for, and you can approve
"See your account" without "Make changes". You can disconnect Claude at any
time in your dashboard under **Settings › Connected apps**, or by
disconnecting the connector.

## Data and privacy

- The plugin contains no code, hooks or scripts. It is Markdown instructions
  for Claude, the connector address above, and the listing icon.
- Claude sends tool calls only to `https://nonresident.tax/mcp`. Sign-in uses
  OAuth with PKCE on `https://app.nonresident.tax`. If you choose **Continue
  with Claude**, Claude confirms your identity and shares your email address
  with Nonresident Tax. You still choose which account permissions to grant.
- What Claude sees: only your own records, and only what the permissions you
  approved allow. Tax ID numbers show their last four digits only. Claude
  sees the names and dates of your documents and mail, never the files.
- Every change a change tool makes is recorded with the name of the app that
  made it. **Settings › Connected apps** shows each app's recent changes, and
  our support team can see the same record.
- The plugin stores nothing and keeps no history of its own. The MCP server
  keeps routine request logs (time, path, status, errors) for
  troubleshooting, for under 30 days; it does not store tool results.
- For each tool call the MCP server sends one usage event to our product
  analytics (Mixpanel), with the tool name, its group, whether it succeeded,
  whether you were signed in, how long it took and, for a change tool,
  whether it waits for your approval. It carries no tool arguments, IP address or tool
  results, and it is tied to your account id when you are signed in.
- Claude never asks you for a password, a full SSN or ITIN, or bank details.
  Payments, document uploads and signatures happen only in your dashboard at
  `https://app.nonresident.tax`.
- Read our privacy policy: [https://nonresident.tax/privacy-policy/](https://nonresident.tax/privacy-policy/)

## Important

Nonresident Tax is not a law firm and not a CPA firm, and nothing Claude says
through this plugin is legal or tax advice. Questions about tax in your own
country of residence need a licensed professional there. Formation does not
guarantee a bank account, and no timeline or government approval is
guaranteed.

## Support

- Email: support@nonresident.tax
- Contact form: https://nonresident.tax/contact-us/
- Customer dashboard: https://app.nonresident.tax

## License

Proprietary. See [LICENSE](LICENSE).
