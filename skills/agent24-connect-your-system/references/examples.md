# Examples

Keys and secrets come from environment variables. Never hard-code them, print them or commit them.

## Receive a webhook (Node, Express)

```js
import crypto from 'node:crypto'
import express from 'express'

const app = express()
const SECRET = process.env.AGENT24_WEBHOOK_SECRET

// Raw body: the signature is over the exact bytes received.
app.post('/agent24', express.raw({ type: 'application/json' }), async (req, res) => {
  const sig = req.get('X-Agent24-Signature') ?? ''
  const parts = Object.fromEntries(sig.split(',').map((p) => p.split('=')))
  const expected = crypto.createHmac('sha256', SECRET).update(`${parts.t}.${req.body}`).digest('hex')
  const fresh = Math.abs(Date.now() / 1000 - Number(parts.t)) < 300
  const same = parts.v1?.length === expected.length && crypto.timingSafeEqual(Buffer.from(parts.v1), Buffer.from(expected))
  if (!fresh || !same) return res.status(401).send('bad signature')

  const event = JSON.parse(req.body)
  if (await alreadySeen(event.id)) return res.sendStatus(200) // same id on every try
  res.sendStatus(200) // answer first (10 s limit) …
  await handle(event) // … then work (or put it on your own queue)
})
```

## Receive a webhook (Python, Flask)

```python
import hashlib, hmac, json, os, time
from flask import Flask, request

app = Flask(__name__)
SECRET = os.environ["AGENT24_WEBHOOK_SECRET"].encode()

@app.post("/agent24")
def agent24():
    raw = request.get_data()  # raw bytes
    parts = dict(p.split("=", 1) for p in request.headers.get("X-Agent24-Signature", "").split(","))
    expected = hmac.new(SECRET, f"{parts.get('t')}.".encode() + raw, hashlib.sha256).hexdigest()
    if abs(time.time() - int(parts.get("t", 0))) > 300 or not hmac.compare_digest(parts.get("v1", ""), expected):
        return "bad signature", 401
    event = json.loads(raw)
    queue_for_later(event)  # dedupe on event["id"]
    return "", 200
```

## Google Sheet (Apps Script web app)

Apps Script can't read request headers, so it can't check the signature: use a long secret path in the URL instead and don't put private data in that sheet's sharing. Deploy as a web app ("Anyone"), paste the URL as the webhook.

```js
function doPost(e) {
  const event = JSON.parse(e.postData.contents)
  if (event.event !== 'flow.finished') return ContentService.createTextOutput('skip')
  const sheet = SpreadsheetApp.getActive().getSheetByName('Orders')
  const a = event.data.answers
  sheet.appendRow([event.id, event.createdAt, event.contact?.name, event.contact?.whatsapp, JSON.stringify(a), event.data.total])
  return ContentService.createTextOutput('ok')
}
```

Apps Script answers with a redirect (302) to `script.googleusercontent.com`, which Agent24 counts as a failure. Put a relay that answers 200 in front of it (Zapier / Make catch hook), or check Recent deliveries: `HTTP 302 (a redirect: use the final address)`.

## Catch up on start (Node)

```js
const BASE = 'https://agent24.in/api/v1'
const headers = { Authorization: `Bearer ${process.env.AGENT24_API_KEY}` }

async function catchUp(lastId) {
  let after = lastId
  for (;;) {
    const url = new URL(`${BASE}/events`)
    if (after) url.searchParams.set('after', after)
    url.searchParams.set('limit', '100')
    const res = await fetch(url, { headers })
    if (res.status === 410) return resyncEverything() // cursor older than 30 days
    if (!res.ok) throw new Error(`events ${res.status}`)
    const { data, meta } = await res.json()
    for (const event of data) await handleOnce(event) // same handler as the webhook, dedupe on event.id
    after = meta.next_after
    await saveCursor(after)
    if (!meta.has_more) return
  }
}
```

## Send a WhatsApp message, falling back to a template (Node)

```js
async function tell(phone, text, { templateId, values, key }) {
  const post = (path, body) =>
    fetch(`${BASE}${path}`, {
      method: 'POST',
      headers: { ...headers, 'Content-Type': 'application/json', 'Idempotency-Key': key },
      body: JSON.stringify(body),
    })
  let res = await post('/messages', { phone, text })
  if (res.status === 409) {
    const { error } = await res.json()
    if (error.code !== 'needs_template') throw new Error(error.message)
    // error.details.templates lists what this business can send: pick yours.
    res = await post('/messages/template', { phone, template_id: templateId, values })
  }
  if (!res.ok) throw new Error(`send ${res.status}`)
  return (await res.json()).data
}

await tell('+919847012345', 'Shipped! Tracking ABC123', {
  templateId: 'a24:order_update',
  values: ['Rahul', 'Card Point', '#42', 'Shipped, tracking ABC123'],
  key: 'order-42-shipped',
})
```

## curl

```bash
# Upsert a customer from your CRM (nobody is messaged)
curl -X PUT https://agent24.in/api/v1/contacts \
  -H "Authorization: Bearer $AGENT24_API_KEY" -H "Content-Type: application/json" -H "Idempotency-Key: crm-1042" \
  -d '{"external_id":"crm-1042","phone":"+919847012345","name":"Rahul","tags":["wholesale"],"fields":{"city":"Kochi"}}'

# Save your order status on the contact
curl -X PUT https://agent24.in/api/v1/contacts/$CONTACT_ID/fields \
  -H "Authorization: Bearer $AGENT24_API_KEY" -H "Content-Type: application/json" \
  -d '{"fields":{"order_status":"shipped","tracking":"ABC123"}}'

# Why didn't my server get events? Failed tries with my server's answer
curl "https://agent24.in/api/v1/webhooks/deliveries?status=failed&limit=20" -H "Authorization: Bearer $AGENT24_API_KEY"

# Every try of one event (the X-Agent24-Delivery id)
curl "https://agent24.in/api/v1/webhooks/deliveries?eventId=$EVENT_ID" -H "Authorization: Bearer $AGENT24_API_KEY"
```
