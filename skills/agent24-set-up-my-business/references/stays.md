# Homestays, resorts and hotels (the Stays app)

1. `set_module` `stays` on.
2. **Rooms**: `add_room_type` per kind of room: name, how many units, sleeps, nightly rate, guests included and the extra-guest charge, Fri / Sat price, child price and age, kind (room, dorm bed priced per bed, women-only / men-only, whole place), photos (upload with `upload_photo` first). `list_room_types` to check.
3. **Prices over the year**: `add_season_rate` (± % for dates, one room type or all), 7+ / 28+ night discounts in `set_stay_rules`.
4. **Extras**: `add_stay_extra` (breakfast, airport pickup; per stay / night / guest / guest-night).
5. **Rules** with `set_stay_rules` (only the fields that change): the bot books or the team confirms, check-in / check-out times, minimum / maximum nights, tax (name + %, included or added, a higher rate above a nightly price for India's GST slabs, tourist tax), house policies (couples, ID, pets, cancellation days).
6. **Closed dates**: `close_dates` / `reopen_dates`.
7. **Airbnb / Booking.com calendars**: `add_stay_calendar` (approval) with each room type's iCal link so their bookings block rooms here; `sync_stay_calendars`. Each room type also has its own export link for those sites.
8. **Check the maths**: `check_room_availability` and `get_stay_quote` for a real weekend and a long stay; the bot quotes only from this tool, so wrong prices here are wrong prices to guests.
9. Payment links for stays need Razorpay or Stripe connected (`get_web_link` task `payments`).

Test in `test_my_agent`: "room for 2 adults and a 6 year old this Saturday", "is it couple friendly", "cancel my booking".
