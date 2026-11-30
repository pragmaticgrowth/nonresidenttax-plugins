---
description: List your Nonresident Tax orders, their status, and your active plans (needs sign-in)
---

Use the `my-account` skill to show the signed-in customer's orders and active plans.

Rules for this command:

- This command only reads; change nothing from it. Call `list_my_orders`, then `get_services_summary`, then `list_my_next_actions`.
- If the connector is not signed in, give the sign-in steps from the skill and stop.
- Answer in this shape: one line per order ("<order type>, <package if any>: <status>, ordered <date>"), most recently updated first as the tool returns them, then "Active plans:" with each plan and its renewal date. Say if the list is truncated.
- Then "Waiting on you:" with each step's `title` and its `url`, word for word, or "Nothing is waiting on you right now." when the list is empty.
- Finish with: uploads and payments happen in the dashboard at https://app.nonresident.tax.
