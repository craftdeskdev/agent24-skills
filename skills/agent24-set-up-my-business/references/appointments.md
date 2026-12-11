# Salons, clinics, tuition, studios (the Appointments app, tab "Bookings")

1. `set_module` `appointments` on.
2. **Services**: `add_service` with duration, price, photos, and for classes a capacity and fixed start times (group sessions). `list_services`. Something only the team prices or books (bridal makeup): `price: null`, `botBookable: false`. To retire a service, `update_service` with `active: false`.
3. **Staff**: `add_staff` with the services each one does and their weekly hours; `add_time_off` for leave.
4. **Rules**: read `get_booking_rules`, then `set_booking_rules` with only the fields that change, e.g. how far ahead, notice before a booking, the bot books or the team confirms, reminders ~24 h before (Confirm / Cancel buttons), payment up front or not.
5. **Memberships** (gyms, tuition, packages): `add_membership_plan` (sessions, validity, price); bookings use an active membership while sessions last.
6. Already on **Cal.com**? `get_calcom_connection`; connecting it is in the browser (`get_web_link` task `calcom`), then `set_calcom_event_types` picks which event types are services.
7. Check: `find_free_slots` for tomorrow; book one in `test_my_agent` and cancel it again.

Clinics: add a rule like "never give medical advice; offer an appointment instead". Women-only salons: say so in the policies (`answer_policy_questions`).
