---
description: Show a Nonresident Tax service's published page and price, with its source link
argument-hint: "<service, for example company formation, federal tax, accounting, dissolution>"
---

Use the `services-and-pricing` skill to explain the price and contents of the service named in the command arguments.

Rules for this command:

- If no service is given, call `list_services`, show each service's name and one-line description, ask which one, and stop.
- Otherwise call `list_services`, match the requested service to one `name`, then call `get_service_info` with that exact name.
- Quote prices only as the page states them, with the billing period and what is included. Say state fees are separate and checkout shows the final amount.
- End with the source link the tool returned. For signup, use the customer dashboard link in the skill's reference sheet.
