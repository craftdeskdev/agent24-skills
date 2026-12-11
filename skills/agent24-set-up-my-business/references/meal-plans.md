# Tiffin services and meal plans (the Meal plans app, the "kitchen")

1. `set_module` `meals` on.
2. **Plans**: `add_meal_plan`: name, meals (breakfast / lunch / dinner), the price for a month of N serving days (e.g. 26), days off and an optional week price. A trial is **its own short plan** ("3-day Veg Lunch trial", `days: 3`, `trial: true`): `trial` makes the whole plan once per customer, so never set it on the monthly plan.
3. **Menu**: `set_weekly_menu` (what each meal is on each weekday), `set_meal_dish_info`, `set_meal_dish_cost` (cost per plate, for food cost per plan).
4. **Kitchen rules**: `set_meal_settings` (meal times, cut-off to skip a meal, delivery areas and riders per area), `set_meal_skip_rules`, `set_meal_serving_days`, `close_kitchen_date` for holidays.
5. **Subscribers**: `add_meal_subscriber`, or customers join through the bot; their address per meal with `set_meal_addresses`.
6. Riders get their own logins in the browser (`get_web_link` task `riders`).
7. Test: "I want lunch Monday to Friday", "skip tomorrow's dinner", "pause for a week".

Day to day: `get_meal_day` (plates to cook), `get_meal_shopping_list`, `list_meal_deliveries`, `list_meal_complaints`.
