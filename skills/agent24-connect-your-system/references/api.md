# Agent24 REST API for your own system

Base URL `https://agent24.in/api/v1`. Send `Authorization: Bearer a24k_…` (an API key from Settings → Integrations → API keys). The business comes from the key, never from the request. A key acts as the owner or admin who made it; it stops when revoked or when that person leaves the team.

Answers: success `{ "data": …, "meta"?: … }`; errors `{ "error": { "code", "message", "details"? } }`. Amounts in answers are in minor units (paise / cents) unless the field says otherwise; request bodies take major units where the endpoint says so.

## Endpoints that take an API key

| Method + path | Scope | What |
|---|---|---|
| `POST /messages` `{ contact_id \| phone, text }` | send | A WhatsApp text inside the 24-hour window → 201 `{ contact_id, message_id, status: "sent" }`. Outside it (or a number that never wrote): `409 needs_template` with `details.templates` (`id`, `label`, `fields`). |
| `POST /messages/template` `{ contact_id \| phone, template_id, values }` | send | An approved template, e.g. `a24:order_update`; `values` fill its blanks in order. A new number gets a contact. |
| `GET /contacts?q&stage&tag&added&page&pageSize` | read | Customers, newest activity first. |
| `GET /contacts/{id}` | read | Details, stage, tags, the bot's summary, recent activity and messages. |
| `PUT /contacts` `{ external_id?, phone?, name?, email?, stage?, tags?, fields? }` | send | Upsert: matched by `external_id`, then phone; 201 when new. Nobody is messaged. |
| `PUT /contacts/{id}/fields` `{ fields: { key: value \| null } }` | send | Save details from your system (order status, tracking). `null` removes one. 1–30 fields. |
| `GET /contacts/{id}/messages?page` | read | The chat, page 1 = newest. |
| `GET /contacts/{id}/files` | read | The customer's photos and documents with signed 7-day links. |
| `POST /contacts/{id}/takeover` | send | Pause the bot for this chat (a person answers). |
| `POST /contacts/{id}/handback` | send | Give the chat back to the bot. |
| `GET /flows`, `GET /flows/{id}/runs?status=done` | read | Flows and their customers' answers (backfill). |
| `GET /orders`, `POST /orders`, `PUT /orders/{id}/status` | read / send | The business's orders (`?due=YYYY-MM-DD`, `?fulfilment=pickup\|delivery`); lines take `optionId` and `note`, orders `fulfilment`, `date`, `time`, `address`, `mapPin`, `deliveryFee`; a status with a message tells the customer on WhatsApp. Out of stock / a full day = 409, too soon / too far / an option needed = 422, with `details.reason`. |
| `POST /orders/quote` | read | What an order would cost and whether it can be placed (`ok`, `problem`, `total`), nothing saved. |
| `PUT /orders/{id}` | send | Change an unpaid, open order (only what you send; `lines` replace the old ones). 409 `not_editable` once paid or finished. |
| `GET /payments?status&ref` | read | Payment links: `created` / `paid` / `expired` / `cancelled`, `ref`, `paid_at`. |
| `GET /events?after&types&limit` | read | Catch-up, 30 days (references/webhooks.md). |
| `GET /webhooks/deliveries?webhookId&eventId&status&limit` | read | Every webhook try with your server's HTTP status and answer, 30 days. |
| `GET /api-keys`, `DELETE /api-keys/{id}` | read / send | List keys (never the key itself) and revoke one. |

Other endpoints answer 403 to API keys.

## The 24-hour window

WhatsApp lets a business send free-form text only within 24 hours of the customer's last message. Outside it, only an approved template. Always handle `409 needs_template`:

1. Read `error.details.templates`: each has an `id` (`a24:…` for Agent24's own templates, `lib:…` for ones the business added from the library), a `label` and the `fields` it needs.
2. Pick the one that fits and call `POST /messages/template` with `values` in the order of `fields`.
3. If none fits, tell the owner (they add templates in Settings → WhatsApp → Message templates).

## Retries without double sends

Send `Idempotency-Key: <unique string>` (e.g. `order-42-shipped`) on `POST /messages`, `POST /messages/template`, `PUT /contacts` and `POST /orders`. A retry with the same key within 24 hours returns the first answer with `Idempotent-Replayed: true` and sends nothing. The same key with a different body is `422`.

## Errors

| Status / code | Meaning | Do |
|---|---|---|
| 400 `validation_error` | A field is wrong (`details` names each one) | Fix the body |
| 401 `unauthorized` | No key, wrong key, revoked, or its maker left | Ask the owner for a new key |
| 403 `forbidden` | The key lacks the scope, or this endpoint doesn't take keys | Use a key with `read` / `send`, or a supported endpoint |
| 404 `not_found` | Not this business's contact / order | Check the id |
| 409 `needs_template` | Outside the 24-hour window | Send a template (above) |
| 410 `gone` | `/events` cursor older than 30 days | Resync |
| 409 `conflict` | A request with this Idempotency-Key is still running | Wait a moment, retry |
| 422 `unprocessable` | Idempotency-Key reused with another body | Use a new key |
| 429 `rate_limited` | Over 120 requests a minute per key | Wait a minute, then retry |
| 5xx | Our side | Retry with backoff and the same Idempotency-Key |

## Who owns what

Agent24 owns the WhatsApp chat, the bot's state (paused / handed over) and the 24-hour window. Your system owns its order and customer data: what you write wins for the fields you send. The bot may still save details customers tell it in the chat. Messages sent with a key appear in the chat as the key maker's message marked "From API".
