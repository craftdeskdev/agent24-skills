# Restaurants and cafés (the Menu app, nav "Restaurant")

1. `set_module` `menu` on.
2. **Menu**: `add_menu_category` (with serving times and a kitchen station), `add_dish` (veg mark, spice, sizes, add-on groups via `add_addon_group`, photos), or `import_menu_csv`. `update_menu_prices` for a quick price change; `set_dish_available` for sold out.
3. **Tables** (dine-in): `add_area`, `add_tables`; each table gets a printed QR. Guests order from the table page; a table's first order waits for a waiter.
4. **Settings**: read `get_menu_settings`, then `set_menu_settings` with only what changes: takeaway / delivery / dine-in, service charge, tips, pay first or at the end, restaurant network only.
5. Kitchen and waiter screens are paired in the browser (`get_web_link`), not from an AI app.
6. Test: "what's veg and not spicy", "one chicken biriyani for takeaway at 8".

Day to day: `list_menu_orders`, `act_on_menu_order` (approval), `get_table_bill`.
