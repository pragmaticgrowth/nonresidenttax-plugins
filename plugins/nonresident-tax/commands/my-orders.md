---
description: List your Nonresident Tax orders, their status, and your active plans (needs sign-in)
---

Use the `my-account` skill to show the signed-in customer's orders and active plans.

Rules for this command:

- This command only reads. Change nothing. Call `list_my_orders` first. Once it succeeds, call `get_services_summary`, then `list_my_next_actions`.
- If disconnected or any call requires sign-in, stop immediately and give the sign-in steps from the skill. Wait for the customer to reconnect before making another account call.
- Answer in this shape: one line per order ("<order type>, <package if any>: <status>, ordered <date>"), most recently updated first as the tool returns them, then "Active plans:" with each plan and its renewal date. Say if the list is truncated.
- Then "Waiting on you:" with each step's `title` and its `url`, word for word, or "Nothing is waiting on you right now." when the list is empty.
- Remind the customer that uploads and payments happen in their Nonresident Tax dashboard.
