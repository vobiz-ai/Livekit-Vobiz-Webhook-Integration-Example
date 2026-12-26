# Reference: LiveKit agent with CRM lookups and webhooks

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

```
Job dispatched with {"phone_number": "+15550003333"} in metadata
         ↓
crm_lookup_contact()
  POST {CRM_BASE_URL}/contacts/search   {"filter": {"phone": "+15550003333"}}
  → results[0] → CRMContact(id, name, email, company, open_tickets)
         ↓
AgentSession[CallRecord] starts with CRMAgent
         ↓
Outbound call placed (wait_until_answered=True)
         ↓
CRMAgent.on_enter()
  → POST webhook: call.started   (phone, room, contact_id, contact_name)
  → greeting built from contact.name / contact.company / contact.open_tickets
         ↓
During the call:
  record_intent()     → POST webhook: call.intent
  lookup_crm()        → POST {CRM_BASE_URL}/contacts/search
  update_crm_note()   → POST {CRM_BASE_URL}/contacts/{id}/notes
  transfer_call()     → POST webhook: call.transferred, then SIP REFER
         ↓
Room disconnects
  → on_call_ended() builds the summary string, then in parallel:
      POST webhook: call.ended  (summary, contact_id, events)
      POST {CRM_BASE_URL}/contacts/{id}/activities
```

The session is typed `AgentSession[CallRecord]`, so every tool reaches the same record through `context.userdata`: the phone number, the room name, the start timestamp, the CRM contact, an append-only `events` list, the transfer destination, and the final summary. Nothing is stored anywhere else — the record exists for the lifetime of the job.

The teardown path deserves a note. `@ctx.room.on("disconnected")` is a synchronous callback, so it schedules the async work with `asyncio.ensure_future(on_call_ended(record))` rather than awaiting it. That means the final webhook and CRM write race the worker's own shutdown: they usually complete, but they are not guaranteed to, and nothing retries them if they do not. The handler is also unguarded, so if the event were ever delivered twice, `call.ended` would be posted twice. Both are reasons to make your receiver idempotent, which the contract below explains how to do.

## Architecture

| Component | Responsibility |
|-----------|----------------|
| `agent.py` | The whole worker — state, HTTP helpers, the agent and its tools, teardown, and registration under `agent_name="webhook-crm-agent"`. |
| `CRMContact` (dataclass) | The contact as the agent knows it: `id`, `name`, `email`, `company`, `last_intent`, `open_tickets`. Returned empty when the CRM is unconfigured or the lookup fails. |
| `CallRecord` (dataclass) | Session state — `phone_number`, `room_name`, `started_at`, `contact`, `events`, `transfer_destination`, `call_summary`. Typed into the session and reached via `context.userdata`. |
| `_crm_headers()` | Builds `Authorization: Bearer {CRM_API_KEY}` and the JSON content type for every CRM request. |
| `_sign_payload()` | HMAC-SHA256 over the exact request body. Returns an empty string when `WEBHOOK_SECRET` is unset, in which case no signature header is sent. |
| `crm_lookup_contact()` | Pre-call lookup. `POST /contacts/search` with `{"filter": {"phone": …}}`, reads `results[0]`. Five-second timeout; any failure returns an empty `CRMContact`. |
| `crm_update_contact()` | Post-call write. `POST /contacts/{id}/activities` with type, phone, duration, intent, summary and transfer destination. Silently skipped when there is no contact ID. |
| `post_webhook()` | The single webhook exit. Serializes the payload, signs it, POSTs to `WEBHOOK_URL` with a five-second timeout, logs the status, and swallows any exception. |
| `CRMAgent` | The conversational agent. Posts `call.started` from `on_enter()`, builds a personalized or generic greeting, and exposes the four tools. |
| `on_call_ended()` | Teardown. Builds `call_summary` and runs the `call.ended` post and the CRM activity write concurrently with `asyncio.gather`. |
| `entrypoint()` | Reads job metadata, performs the CRM lookup, builds the record and session, registers the disconnect hook, then dials out — or falls through to the inbound path. |
| `make_call.py` | Dispatch script. Validates E.164, builds a room name, and creates the dispatch with `{"phone_number": …}` as metadata. |
| `.env.example` | Credential, CRM, webhook and transfer-destination template. Copy to `.env`. |
| `requirements.txt` | LiveKit agents and plugins, `python-dotenv`, and `aiohttp>=3.9.0` for the HTTP calls. |

## Running it

Two terminals, both with the virtual environment activated and both in the repository directory.

**Terminal 1 — start the worker.**

```bash
python agent.py start
```

```
INFO  registered worker  agent_name=webhook-crm-agent
```

**Point `WEBHOOK_URL` somewhere you can watch.** For a first run, open a [webhook.site](https://webhook.site) URL and put it in `.env` before starting the worker:

```bash
WEBHOOK_URL=https://webhook.site/your-unique-id
```

**Terminal 2 — place a call.**

```bash
python make_call.py --to +15550003333
```

```
Agent  : webhook-crm-agent
Calling: +15550003333
Room   : webhook-crm-agent-15550003333-4821
--------------------------------------------------
Dispatched — ID: AD_xxxxxxxxxxxx
Agent is dialing. Watch the agent terminal for logs.
```

The number must be E.164 and start with `+`; `make_call.py` rejects anything else before contacting LiveKit. There is no `--agent` flag — the name is fixed to `webhook-crm-agent` in the script and must match the `agent_name` in `WorkerOptions`.

What you should observe, in order: a CRM lookup line in the worker log, the dial, `Webhook call.started → 200` on your receiver, a greeting that uses the CRM name if one was found, an intent event when you state your reason, and — once you hang up — `call.ended` followed by a CRM activity write.

**Inbound.** Nothing extra to run. Point a Vobiz number at your LiveKit inbound trunk with a dispatch rule targeting `webhook-crm-agent`. With no `phone_number` in metadata there is nothing to look up, so the greeting is the generic one:

```
INFO  Inbound call — on_enter() will greet the caller.
```

### Expected logs

```
INFO  Room: webhook-crm-agent-15550003333-4821
INFO  CRM lookup for +15550003333…
INFO  CRM result: Alex Doe / Acme Corp
INFO  Dialing +15550003333 …
INFO  Call answered.
INFO  Webhook call.started → 200
INFO  Intent recorded: billing_inquiry
INFO  Webhook call.intent → 200
INFO  Call ended — posting final webhook and updating CRM.
INFO  Webhook call.ended → 200
INFO  CRM update: https://api.example-crm.com/contacts/c_12345/activities → 201
```

## Webhook contract

### Transport

Every event is a single `POST` to `WEBHOOK_URL` with `Content-Type: application/json`, sent by `post_webhook()` through a fresh `aiohttp` client session with a five-second total timeout. Nothing is batched; one event is one request.

### Envelope

Two keys are present on every payload, and the event-specific fields are merged in at the top level rather than nested:

| Field | Type | Description |
|-------|------|-------------|
| `event` | string | One of `call.started`, `call.intent`, `call.transferred`, `call.ended`. |
| `timestamp` | float | Unix epoch seconds, from `time.time()` at the moment the payload was built. |

### Events

| Event | Fired from | Fields merged into the envelope |
|-------|-----------|--------------------------------|
| `call.started` | `CRMAgent.on_enter()` — after the session starts, before the greeting is generated | `phone`, `room`, `contact_id`, `contact_name` |
| `call.intent` | `record_intent()` tool, when the model captures a reason for the call | `phone`, `intent`, `contact_id` |
| `call.transferred` | `transfer_call()` tool, immediately *before* the REFER is attempted | `phone`, `destination` (the resolved SIP or tel URI), `contact_id` |
| `call.ended` | `on_call_ended()`, from the room `disconnected` handler | `phone`, `summary`, `contact_id`, `events` |

Two details are easy to get wrong when writing a receiver. `call.transferred` is posted before `transfer_sip_participant()` is called, so it records the *attempt*, not a confirmed transfer — a subsequent failure is logged locally but produces no webhook. And `contact_id` is `null` whenever the CRM is unconfigured or the lookup found nothing, which is the normal state on inbound calls.

**Sample `call.ended` body:**

```json
{
  "event": "call.ended",
  "timestamp": 1771286400.482,
  "phone": "+15550003333",
  "summary": "Intent: billing_inquiry. Duration: 96s. Transfer: none.",
  "contact_id": "c_12345",
  "events": [
    { "type": "intent", "value": "billing_inquiry", "at": 1771286352.117 }
  ]
}
```

`summary` is assembled by `on_call_ended()` as a fixed three-part string — captured intent, duration in seconds, and transfer destination or `none`. It is not model-generated. The `events` array is the append-only list from `CallRecord`; `record_intent()` appends `{"type": "intent", …}` entries, and `update_crm_note()` appends `{"type": "note", …}` entries when there is no CRM contact ID to write the note to.

### Signing and verification

When `WEBHOOK_SECRET` is set, `_sign_payload()` computes HMAC-SHA256 over the exact serialized body and the request carries the hex digest in `X-Webhook-Signature`. When it is unset the header is omitted entirely — so treat a missing signature as a rejection rather than as "unsigned but fine".

Verify against the raw body, before any JSON parsing or re-serialization, and compare in constant time:

```python
import hmac, hashlib

def verify_webhook(body: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(secret.encode(), body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)
```

The signature covers the body only — there is no timestamp in the signed material and no replay window, so a captured request stays valid indefinitely. If replay matters for your endpoint, reject payloads whose `timestamp` field is older than a few minutes as well as checking the digest.

### Delivery, retries and idempotency

This is the part to design your receiver around, because the sender is intentionally simple:

- **At most once.** `post_webhook()` awaits a single POST inside a `try`/`except` that logs failures and returns. There is no retry, no backoff and no dead-letter queue, so a five-second timeout or a 500 from your endpoint loses that event permanently.
- **Any non-2xx is treated as delivered.** The status is logged (`Webhook call.started → 502`) but never acted on. Watch the worker logs, or your own receiver metrics, to notice failures.
- **No delivery identifier.** Payloads carry no `id` or `delivery_id`, so there is no key the sender expects you to deduplicate on. Build your own from the fields that are present — `(event, phone, timestamp)` is unique in practice, and `room` is available on `call.started` if you need to group a whole call.
- **Duplicates are possible at teardown.** The `disconnected` handler is not guarded against firing more than once, so make the handling of `call.ended` idempotent — upsert on your own key rather than inserting.
- **Ordering is not guaranteed.** Requests are independent and `on_call_ended()` runs the final webhook concurrently with the CRM write. Order your records by the `timestamp` field, not by arrival.
- **Respond quickly.** The sender gives you five seconds in total. Acknowledge with a 2xx and do the real work asynchronously; slow processing shows up as a lost event, not a delayed one.

## CRM reference

### Endpoints called

| Purpose | Method and path | Body | Called from |
|---------|-----------------|------|-------------|
| Pre-call lookup | `POST {CRM_BASE_URL}/contacts/search` | `{"filter": {"phone": "<E.164>"}}` | `crm_lookup_contact()` |
| Mid-call search | `POST {CRM_BASE_URL}/contacts/search` | `{"query": "<phone or name>"}` | `lookup_crm()` tool |
| Add a note | `POST {CRM_BASE_URL}/contacts/{id}/notes` | `{"text": "…", "source": "ai-agent"}` | `update_crm_note()` tool |
| Log the call | `POST {CRM_BASE_URL}/contacts/{id}/activities` | `{"type": "call", "phone", "duration_seconds", "intent", "summary", "transfer_to"}` | `crm_update_contact()` |

All four send `Authorization: Bearer {CRM_API_KEY}` and use a five-second timeout. Both search calls read `data["results"][0]`, mapping `id`, `name` (falling back to `full_name`), `email`, `company` and `open_tickets`.

### Agent tools

| Tool | Arguments | Effect |
|------|-----------|--------|
| `record_intent` | `intent: str` | Sets `contact.last_intent`, appends an `intent` entry to `events`, posts `call.intent`, and replies to the caller. |
| `lookup_crm` | `phone_or_name: str` | Searches the CRM mid-call and returns a one-line summary of the first result, or `"CRM is not configured."` when the credentials are absent. |
| `update_crm_note` | `note: str` | Writes the note to the contact. With no contact ID it stores the note in `events` instead and says so. |
| `transfer_call` | `destination: str = "support"` | Resolves `sales` / `billing` / `support` through the `TRANSFER_*` variables — or takes a raw E.164 number — builds the URI, posts `call.transferred`, then issues the SIP REFER with `play_dialtone=False`. |

`lookup_crm` is the one worth seeing in context, because it fires mid-conversation when the caller mentions somebody other than themselves:

```
Caller: "Can you look up the account for Acme Corp?"
Agent calls: lookup_crm("Acme Corp")
Returns:     "Found: John Smith at Acme Corp (john@example.com). Open tickets: 3."
```

### Adapting to your CRM

Nothing is vendor-specific beyond the four URL patterns and the response parsing, all of which live in `crm_lookup_contact()`, `crm_update_contact()`, `lookup_crm()` and `update_crm_note()`.

| CRM | Change needed |
|-----|---------------|
| **HubSpot** | `CRM_BASE_URL=https://api.hubapi.com`; search via `/crm/v3/objects/contacts/search`, and read results from `results[].properties`. |
| **Salesforce** | Put an OAuth2 access token in `CRM_API_KEY` and query `/services/data/v57.0/query`; map `records[]` instead of `results[]`. |
| **Pipedrive** | `CRM_BASE_URL=https://api.pipedrive.com/v1`; search via `/persons/search`, and read `data.items[].item`. |
| **Your own API** | Any REST service works — rewrite the paths and the field mapping, and keep the `CRMContact` shape so the greeting logic is unchanged. |

### Running without a CRM

Leave `CRM_API_KEY` empty. Every CRM helper checks the credentials first and returns early:

```
WARNING  CRM not configured — skipping lookup.
```

The call proceeds normally with a generic greeting, and all four webhook events still fire — with `contact_id` set to `null`.
