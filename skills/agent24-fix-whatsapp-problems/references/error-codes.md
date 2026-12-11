# WhatsApp error codes

What Meta's error code on a failed message means, and the fix. The same text Agent24 shows under "Not delivered" in Chats and in `list_message_failures`.

| Code | What it is | Fix |
|---|---|---|
| 4 | Rate limited | Too many calls to WhatsApp in a short time. Wait a few minutes and try again. |
| 10 | Permission missing | The WhatsApp account no longer gives Agent24 permission to send. Reconnect WhatsApp in Settings → WhatsApp. |
| 190 | Access expired | Meta no longer accepts the saved access to this WhatsApp account. Reconnect WhatsApp in Settings → WhatsApp. |
| 200 | Permission missing | The WhatsApp account no longer gives Agent24 permission to send. Reconnect WhatsApp in Settings → WhatsApp. |
| 368 | Account restricted | Meta temporarily blocked this account for policy violations. Check Account quality in WhatsApp Manager. |
| 80007 | Rate limited | This WhatsApp account reached its API rate limit. Wait a few minutes and try again. |
| 130429 | Rate limited | WhatsApp is limiting how many messages this number sends per second. Wait a minute and try again. |
| 131000 | WhatsApp error | Something went wrong on WhatsApp’s side. Try again in a few minutes. |
| 131005 | Permission missing | The WhatsApp account no longer allows sending from this number. Reconnect WhatsApp in Settings → WhatsApp. |
| 131008 | Message was incomplete | WhatsApp said a required part of the message was missing. If it keeps happening, tell us. |
| 131009 | Message had a bad value | WhatsApp refused a value in the message (a link, button or picture). If it keeps happening, tell us. |
| 131016 | WhatsApp is down | WhatsApp’s service is temporarily unavailable. Messages will go through once it is back. |
| 131021 | Sent to its own number | The customer’s number is the business’s own WhatsApp number; WhatsApp can’t message itself. |
| 131026 | Message undeliverable | The customer can’t receive it: the number may not be on WhatsApp, may have blocked you, or uses an old WhatsApp version. |
| 131030 | Number not on the test list | This is a Meta test number: it only delivers to numbers added to its allowed list. Add the customer’s number in Meta’s WhatsApp API Setup, or connect your real number. |
| 131031 | Account restricted | Meta locked or restricted this WhatsApp Business account (policy or verification). Check Account quality in WhatsApp Manager. |
| 131037 | Display name not approved | Meta hasn’t approved this number’s display name yet, so WhatsApp won’t send from it. Check the name in WhatsApp Manager → Phone numbers (it must match your business), wait for Meta’s review, or connect another number. |
| 131042 | Payment problem on the WhatsApp account | Meta can’t charge the WhatsApp Business account. Add or fix the payment method in Meta Business Manager. |
| 131045 | Number not registered | The phone number’s certificate or registration is missing. Reconnect WhatsApp in Settings → WhatsApp. |
| 131047 | 24-hour window closed | The customer last wrote more than 24 hours ago, so WhatsApp only allows an approved template. Send a template to reopen the chat. |
| 131049 | Held back by Meta | Meta held this marketing message back to protect the customer’s experience. Try again later or send something they asked for. |
| 131050 | Customer stopped marketing messages | The customer turned off marketing messages from this business. |
| 131051 | Message type not supported | WhatsApp doesn’t support this kind of message. Send it as text. |
| 131052 | Media download failed | WhatsApp couldn’t download the file you sent. Try a smaller JPEG / PNG or a different file. |
| 131053 | Media upload failed | WhatsApp couldn’t use the file. Use a JPEG / PNG picture or a supported file type. |
| 131056 | Too many messages to this customer | WhatsApp limits how fast one number can message the same customer. Wait a minute; later messages will go through. |
| 132000 | Template values don’t match | The template’s blanks didn’t match what was sent. Check the template in Settings → WhatsApp → Message templates. |
| 132001 | Template not found | The template doesn’t exist in this language or isn’t approved yet. Sync templates in Settings → WhatsApp. |
| 132015 | Template paused | Meta paused this template for low quality. Edit it or use another. |
| 132016 | Template disabled | Meta disabled this template for low quality. Use another template. |
| 133010 | Number not registered | The phone number isn’t registered with the WhatsApp Cloud API. Reconnect WhatsApp in Settings → WhatsApp. |

## Reading them together

- **One customer, any code**: usually their side (131026 not on WhatsApp / blocked you, 131050 stopped marketing, 131047 window closed). Reply when they write again, or send a template.
- **Many customers, same code**: the account. 190 / 200 / 131005 / 131045 / 133010 = reconnect WhatsApp; 131042 = Meta payment method; 131031 / 368 = account restricted (WhatsApp Manager → Account quality); 131037 = display name not approved.
- **Bursts of 130429 / 131056 / 80007**: rate limits, they clear by themselves; don't resend in a loop.
- **131049**: Meta held back a marketing message to protect the customer; send less marketing, more of what customers asked for.
- **Unknown code**: quote Meta's title and details as they are, and check `get_whatsapp_health` → `problems`.
