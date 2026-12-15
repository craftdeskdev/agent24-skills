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

Recipes (all with `save_sequence`, approval):

- **Quiet customer**: trigger `no_reply`, `triggerHours: 3` (we wrote last, they went quiet). Step 1: `smart: true` with a fallback `text` ("Hi {name}, just checking in. Do you have any other questions?"), sent with no template while the window is open. Step 2 after 20 h: `smart: true` plus a `templateKey` for when the window has closed.
- **Open lead**: trigger `not_won`, `triggerHours: 48` (a lead not Won / Lost after 2 days).
- **One gentle reminder**: trigger `no_reply`, `triggerHours: 5`, one `smart` step and no template: it only ever goes inside the window, so there is no template charge.
- **After a form**: `save_flow` with `finish.tag` (e.g. "wants-quote"), then a sequence with trigger `tag` on that tag.
- **New WhatsApp customer** (`new_contact`) or **ad lead** (`ad_lead`): a welcome series.

**`smart: true`** = the business's own agent writes the message from that customer's chat: what they asked about, in their language, and nothing the chat doesn't already say (a number or link that isn't in the chat is refused and the step's own `text` goes instead). When the customer already ordered, said no or is upset, it sends nothing and the follow-up stops for them. It needs AI replies on the plan (`get_growth` → `aiNudges`); without it the step's `text` is sent. Prefer it for the first step: a message about what they asked gets answered more often than "just checking in".

1–5 steps, `delayHours` between them, `{name}` and `{business}` in your own text. A follow-up stops when the customer replies or sends STOP, when they order or pay (`no_reply` and `not_won`), when the team writes to them after it started (also from the phone), while a chat handed to the team is still waiting for its answer, or when the contact is Won / Lost. It only starts for customers who meet the trigger after it is switched on. Switch it on with `set_sequence_enabled` (approval).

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
