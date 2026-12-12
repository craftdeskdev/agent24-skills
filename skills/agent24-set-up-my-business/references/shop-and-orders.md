# Shops, bakeries and home kitchens taking orders

Two ways, pick one with the owner:

**A. The catalogue + orders (no app, simplest).** For a short list of items and orders the team handles.
1. `add_catalogue_item` per item (price null = "price on request"), photos with `upload_photo`.
2. `get_orders_setup` / `save_orders_setup`: statuses (with a WhatsApp message each, e.g. "Ready for pickup"), a number prefix, which status means paid.
3. A flow for exact ordering questions (size, flavour, date, address): `save_flow` → `test_flow` → `set_flow_enabled` (approval). Use branches where answers differ: Pickup skips the address (`askIf` on the delivery step, or the Pickup option's `next`), "How many?" is a number step with `times` on the item step, `repeat` lets one order hold several items, a `date` step takes the day. Orders then land in `list_orders`.

**B. The Products app.** For stock, sizes and colours, a Google Sheet or CSV, or a bakery's pre-orders with dates.
1. `set_module` `products` on.
2. Items: `add_product` (variants with their own price, sizes and colours), or bulk `import_products_csv` / `connect_product_sheet` (approval, synced every 30 minutes). Give each size its **opening stock in `add_product`**: changing stock later is `set_stock`, which the owner approves (a restock messages waiting customers). A fixed offer price (a cover + glass combo for ₹699) is **its own product** at that price: orders add up items, so the agent can't charge a combo price on two separate items.
3. `set_product_knowledge`: track stock or not ("Available" for everything when off), what the bot may say about stock.
4. Ordering: read `get_order_settings`, then `set_order_settings` with only what changes: the bot takes orders, pickup / delivery, delivery fee or by distance (the shop's pin, free within km, per km or ranges), notice hours, days ahead, daily limit, tax and packaging, confirm by the team or automatically, ask for a rating after an order.
5. Payment links need Razorpay or Stripe (`get_web_link` task `payments`). Don't set payment collection on before one is connected: the agent would promise links that can't be sent.
6. Two things orders can't do yet, so set the owner's expectations: an offer on the order total ("10% off above ₹2,000") isn't taken off automatically (say how the team applies it, or skip it), and a same-day cut-off clock time ("order by 5 pm") isn't a setting: notice is in hours or days, so write the cut-off as a rule.
7. Delivery only (no pickup): set fulfilment to delivery; the agent then never offers pickup.

Test: "do you have this in size M", "cake for Saturday with 'Happy birthday Anu' on it", "deliver to Kakkanad" (it should ask for the location).

A kit may already fit: `list_kits` (home bakery cakes, PVC card printing, repair service) installs a flow, order statuses and rules in one go; adjust them after.
