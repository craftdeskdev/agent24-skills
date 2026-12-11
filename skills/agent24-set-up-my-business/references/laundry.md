# Laundries and dry cleaners (the Laundry app)

1. `set_module` `laundry` on.
2. **Services**: `add_laundry_service` (per kg, per item with a rate card via `set_laundry_rate_card`, or flat), express. Things priced per piece (sarees, suits, blankets) are `per_item` with a rate card: `flat` is one price for the whole order, so the agent can't price "2 sarees" from it.
3. **Pickups**: read the current settings in `list_laundry_services`, then `set_laundry_settings` with only what changes: pickup windows with a capacity, areas and fees, the bot books pickups or the team confirms, reminders, the "ready and waiting" nudge.
4. Riders: rider logins are made in the browser (`get_web_link` task `riders`; passwords never go through an AI app).
5. Test: "pick up 5 kg tomorrow morning", "how much for a saree dry clean", "where is my order".

Day to day: `list_laundry_orders`, `count_laundry_order` (the count sheet), `set_laundry_status` (approval: each step messages the customer), `report_laundry_problem` / `resolve_laundry_problem`.
