---
name: agent24-grow-with-whatsapp
description: Grow a small business with WhatsApp marketing on Agent24 - automatic follow-ups for quiet customers and open leads (written by the agent from each chat, also for a business that answers by hand), broadcasts to tagged or past customers with a cost estimate, marketing templates, click-to-WhatsApp ad results, and sharing new chats across the team. Use when the owner asks to follow up, re-engage old customers, announce an offer, send a broadcast, or see which ads bring buyers.
---

# Grow with WhatsApp on Agent24

Growth marketing is a Pro feature (`get_growth` says when it is off and why). WhatsApp marketing costs the business money per message and can hurt the number's quality rating, so: estimate first, start small, message only customers who agreed, and stop on STOP.

## Before anything is sent

1. **Consent, once**: the owner confirms on the Growth page that they only message customers who agreed. It is a person's own confirmation, browser only: `get_web_link` task `growth`. Until then nothing sends.
2. **Templates**: outside WhatsApp's 24-hour window only an approved template can go. `get_growth` → `templates` (with Meta's category). Need a new one: `list_template_library` → adopt a preset or write one → `submit_whatsapp_template` (approval; Meta reviews it, usually minutes to hours; 5 submissions a day). Marketing templates carry a STOP line.
3. **The daily limit**: `set_chat_assignment` `dailyLimit` (marketing messages a day). Keep it at or under the number's WhatsApp messaging limit (250 for a new number; `get_whatsapp_health` → `messagingLimitTier`).

## Follow-ups (sequences): the best first step

Automatic, polite nudges that stop by themselves. They work whether the agent or the team answers the chats: a business that answers every chat by hand (in the app, or from the WhatsApp Business app on the phone) can use only this.

**Look first**: `list_quiet_customers` (or `get_growth` → `quiet`) shows who asked, got an answer and stopped replying, and how many can still get any message because WhatsApp's 24-hour window is open. `get_growth` → `results` says what follow-ups brought back in the last 30 days: sent, wrote back, ordered or paid, Won, and answers by kind of message.

**How to build one**: the owner says what they want → `draft_sequence` (the business's own AI drafts it from their words; or write the object yourself) → show the owner its `summary` → `preview_sequence` (who would start it now from the last 7 days, how many messages go free, how many are paid templates and their list price) and, for a customer they name, `simulate_sequence` (each step's time and what would go) → only after their yes, `save_sequence` (approval; its text carries the same summary and numbers). Say plainly when a step needs a template: WhatsApp lets any message go only within 24 hours of the customer's last message.

Recipes (all with `save_sequence`, approval):

- **Quiet customer**: trigger `no_reply`, `triggerHours: 3` (we wrote last, they went quiet). Step 1: `smart: true` with a fallback `text` ("Hi {name}, just checking in. Do you have any other questions?"), sent with no template while the window is open. Step 2 after 20 h: `smart: true` plus a `templateKey` for when the window has closed.
- **Open lead**: trigger `not_won`, `triggerHours: 48` (a lead not Won / Lost after 2 days).
- **One gentle reminder**: trigger `no_reply`, `triggerHours: 5`, one `smart` step and no template: it only ever goes inside the window, so there is no template charge.
- **After a form**: `save_flow` with `finish.tag` (e.g. "wants-quote"), then a sequence with trigger `tag` on that tag.
- **New WhatsApp customer** (`new_contact`) or **ad lead** (`ad_lead`): a welcome series.
- **Unpaid payment link**: trigger `payment_unpaid`, `triggerHours: 3`; it stops by itself once the link is paid.
- **Left an order unfinished**: trigger `order_unfinished`, `triggerHours: 2`.
- **Time to order again**: trigger `bought_ago`, `triggerConfig: { days: 30 }`; it starts again after the next order.
- **A date on the customer**: trigger `date_field`, `triggerConfig: { field: "event_date", offsetDays: -2 }` (two days before; `yearly: true` for birthdays and renewals).
- **"Ask me on the 5th"**: trigger `follow_up_date`: it starts on the customer's follow-up date, which the agent's own tool sets when a customer says when to come back.
- **A way out, then the team**: step 1 with `buttons: [{ label: "Later", then: "snooze", days: 7 }, { label: "Not interested", then: "stop", lost: true }]`, and a last step `{ delayHours: 24, action: { do: "notify", text: "No answer after the follow-up" } }`.
- **A first message that got no answer** (the customer never wrote): the team sends a template from the chat (`send_template_to_customer`), and a `no_reply` follow-up with `includeCold: true` chases it with templates. Such customers can never get free text or a voice note until they reply.

**Who gets it**: `onlyTagIds` / `exceptTagIds` on the follow-up, `conditions` (stage, a saved detail, source, last order total, the window), `once: true` on `no_reply` so a customer goes through it one time and the team takes over after their reply. One customer is left out of everything with `set_contact_follow_ups` (`on: false`); `get_contact_follow_ups` shows the switch and what they are in.

**More on a step**: `audio: { id }` (a voice note from `upload_follow_up_voice_note`, sent after the text, inside the window only: a template can't carry audio), `buttons` (continue, snooze, stop, no_follow_ups, goto a later step), `onlyIf` (conditions for that step, also the button tapped on an earlier one) and `action` (tag, untag, stage, assign, notify, follow_up_date, flow, stop).

**Limits every follow-up keeps** (`get_growth` → `limits`, `set_follow_up_limits`): sending hours (09:00–20:00 to start with) and at most 3 follow-ups per customer a week. A step that comes due outside them waits; tell the owner so they aren't surprised when a night-time step goes in the morning.

**`smart: true`** = the business's own agent writes the message from that customer's chat: what they asked about, in their language, and nothing the chat doesn't already say (a number or link that isn't in the chat is refused and the step's own `text` goes instead). When the customer already ordered, said no or is upset, it sends nothing and the follow-up stops for them. It needs AI replies on the plan (`get_growth` → `aiNudges`); without it the step's `text` is sent. Prefer it for the first step: a message about what they asked gets answered more often than "just checking in".

1–8 steps, `delayHours` between them, `{name}` and `{business}` in your own text. A follow-up stops when the customer replies or sends STOP (a tapped follow-up button is not a reply), when they order or pay (the ones that chase a sale), when the team writes to them after it started (also from the phone), while a chat handed to the team is still waiting for its answer, when follow-ups are switched off for them, or when the contact is Won / Lost. It only starts for customers who meet the trigger after it is switched on. Switch it on with `set_sequence_enabled` (approval).

**One customer by hand**: `draft_follow_up` (the agent's draft from their chat; `skip` says why it wouldn't follow up) → show the owner the text → `send_follow_up` (approval; only while `windowOpen`). After the window: `list_chat_templates` → `send_template_to_customer`.

## Broadcasts

1. **Audience**: by `tagIds`, `stages` (new / qualified / quoted / won / lost), `sources`, `activeWithinDays`, `inactiveForDays`, `adIds`, or `retarget` an earlier broadcast's people who didn't reply / didn't buy.
2. `estimate_broadcast` → how many it reaches and the estimated cost in US cents by country. **Tell the owner the number and the cost before asking to send.**
3. `send_broadcast` (approval) with one approved marketing template and its `params`; `scheduledAt` for later. It goes in batches within the daily limit and pauses itself if 20 % fail or 3 % say STOP.
4. Watch it: `get_broadcast` (delivered, read, replied, STOP). `pause_broadcast` / `cancel_broadcast` any time; `resume_broadcast` is an approval.

Good first broadcast: past buyers (`stages: ["won"]`), active in the last 90 days, a real offer, a send time when they're usually online.

## Ads

Click-to-WhatsApp ad leads show in `get_growth` (leads and Won per ad). Telling Meta who bought (Conversions API) needs a Meta dataset token, browser only: `get_web_link` task `growth`. `get_growth` → `adConversions` shows whether it's on and what was sent.

## Team

`set_chat_assignment` mode `round_robin` with `memberIds` (from `list_team`) shares new customers out; `assign_chat` gives one chat to a person.

## Don't

- Don't broadcast to everyone "just to try": start with one tag or one stage.
- Don't resend to people who didn't reply in a loop; use one retarget, then stop.
- Don't put prices or offers in a template that the business can't honour for everyone who reads it.
