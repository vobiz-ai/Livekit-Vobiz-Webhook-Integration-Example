# LiveKit agent with CRM lookups and webhooks

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/livekit-vobiz-webhook-integration-example)

Connect a LiveKit AI agent to your CRM: it looks up the contact before the call, writes notes during it, and posts signed webhook events from start to finish.

**Built with:** Python, LiveKit Agents, a Vobiz SIP trunk, OpenAI `gpt-4o-mini` and `tts-1`, Deepgram `nova-3`, any CRM with a REST API

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="The agent looks up the contact in your CRM, places the call through Vobiz, and posts signed webhook events and notes back to your CRM during and after the call.">
</picture>

1. Before dialing, the agent looks up the number in your CRM.
2. The CRM returns the contact's name, company and open tickets, so the greeting can use them.
3. The agent places the call through your Vobiz trunk, and Vobiz sends it to the phone network.
4. The phone network rings the person's phone, and they answer.
5. The person speaks.
6. The phone network carries the audio through Vobiz to the agent. During the call, its tools record the caller's intent, search the CRM, add notes and transfer the call.
7. Each step posts a signed webhook event (`call.started`, `call.intent`, `call.transferred`, `call.ended`), and when the call ends the agent writes a call activity to the contact.

Every event is one JSON POST with `event` and `timestamp` plus the event's own fields. With `WEBHOOK_SECRET` set, the request carries `X-Webhook-Signature`, an HMAC-SHA256 hex digest of the raw body. Verify it against the raw body before parsing.

> [!WARNING]
> Each event is sent once, with a 5-second timeout and no retry. A failed or slow request loses that event, and `call.ended` can arrive twice. Respond with a `2xx` quickly and make your receiver idempotent.

## Before you start

- Python 3.10 or newer.
- A [LiveKit Cloud](https://cloud.livekit.io) project, or a self-hosted LiveKit server.
- A Vobiz outbound SIP trunk, and a LiveKit outbound trunk (`ST_…`) that points at it. See [LiveKit and Vobiz: real-time AI calls on SIP](https://www.vobiz.ai/docs/integrations/livekit).
- An OpenAI API key and a Deepgram API key.
- An HTTPS endpoint that accepts POSTs, to see the webhooks. A [webhook.site](https://webhook.site) URL is enough to start.
- Optional: a CRM with a REST API and a token. Without one, the agent still sends every webhook.

No tunnel or public URL is needed: the worker connects out to LiveKit.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Livekit-Vobiz-Webhook-Integration-Example.git
cd Livekit-Vobiz-Webhook-Integration-Example
```

### 2. Install the dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python agent.py download-files
```

The last command downloads the Silero VAD model, so the first call isn't delayed.

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Set `WEBHOOK_URL` before you start the worker: it's read once at startup. Run every command from the repo folder: the scripts load `.env` from the current directory.

### 4. Start the agent worker

```bash
python agent.py start
```

The worker registers with LiveKit as `webhook-crm-agent`. Leave it running.

### 5. Place a call

In a second terminal, in the same folder:

```bash
python make_call.py --to +91XXXXXXXXXX
```

The number must be in E.164 format, starting with `+`. For inbound calls, route a Vobiz number to a LiveKit inbound trunk with a dispatch rule for `webhook-crm-agent` instead.

### 6. Test it

On your webhook receiver, `call.started` arrives when the call connects. State why you're calling and `call.intent` arrives. Hang up and `call.ended` arrives with a summary. With a CRM set up, the greeting uses the contact's name and the call is logged on their record.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `LIVEKIT_URL` | Yes | None | LiveKit project URL, such as `wss://your-project.livekit.cloud`. |
| `LIVEKIT_API_KEY` | Yes | None | LiveKit API key. |
| `LIVEKIT_API_SECRET` | Yes | None | LiveKit API secret. |
| `OPENAI_API_KEY` | Yes | None | Used for the LLM (`gpt-4o-mini`) and speech (`tts-1`). |
| `DEEPGRAM_API_KEY` | Yes | None | Used for speech-to-text (`nova-3`). |
| `OUTBOUND_TRUNK_ID` | For outbound calls | None | The LiveKit outbound trunk ID (`ST_…`) that points at your Vobiz trunk. |
| `VOBIZ_SIP_DOMAIN` | For transfers | Empty | Your Vobiz SIP domain, such as `xxxx.sip.vobiz.ai`. Transfers go to `sip:<number>@<domain>`; left empty, the agent falls back to a `tel:` URI, which your trunk may not accept. |
| `CRM_BASE_URL` | For CRM features | A placeholder host | Base URL of your CRM's REST API. Set it to empty to turn CRM calls off. |
| `CRM_API_KEY` | For CRM features | Empty | Bearer token for the CRM. Leaving it empty turns CRM features off. |
| `WEBHOOK_URL` | For webhooks | Empty | Where every event is posted. Empty means no events are sent. |
| `WEBHOOK_SECRET` | No | Empty | HMAC-SHA256 key. When set, each request carries `X-Webhook-Signature`. |
| `TRANSFER_SALES` | No | `+15550001111` | Where a sales transfer goes. The default is a placeholder: replace it. |
| `TRANSFER_BILLING` | No | `+15550002222` | Where a billing transfer goes. |
| `TRANSFER_SUPPORT` | No | `+15550003333` | Where a support transfer goes, and the default when no department is named. |

## Key code

Verify the signature on your receiver against the raw request body:

```python
import hmac, hashlib

def verify_webhook(body: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(secret.encode(), body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)
```

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `make_call.py` prints `ERROR: Missing LIVEKIT_URL / LIVEKIT_API_KEY / LIVEKIT_API_SECRET in .env` | `load_dotenv(".env")` resolves relative to the working directory, so the file was not found. | Run from the repository directory and confirm `.env` exists (`cp .env.example .env`). |
| No webhook requests arrive at all, and no webhook lines appear in the log | `WEBHOOK_URL` is empty, so `post_webhook()` returns before doing anything. | Set `WEBHOOK_URL` in `.env` and restart the worker — it is read once at import. |
| `Webhook post failed (call.started): …` in the log | The POST raised or exceeded its five-second timeout — an unreachable host, a TLS failure, or a slow receiver. Nothing is retried. | Check the URL is reachable from the worker, and make your endpoint acknowledge fast and process asynchronously. |
| `Webhook call.ended → 401` or similar on your receiver | The signature check failed, most often because the body was re-serialized before verification or `WEBHOOK_SECRET` differs between the two sides. | Verify against the raw request body, and confirm the secret matches exactly. |
| `call.ended` never arrives, though earlier events did | The teardown work is scheduled with `asyncio.ensure_future` from the `disconnected` handler and can lose the race against worker shutdown. | Keep the receiver fast, and treat a missing `call.ended` as possible — reconcile from `call.started` plus a timeout rather than relying on it. |
| `WARNING CRM not configured — skipping lookup.` when you expected a lookup | `CRM_API_KEY` is empty, or `CRM_BASE_URL` is. Both are checked before any request. | Set both in `.env` and restart the worker. |
| `CRM lookup returned 401` / `403` | The bearer token is wrong, expired, or lacks read scope on contacts. | Re-issue the token and confirm the scope your CRM requires for contact search. |
| `CRM lookup failed: …` with a DNS or connection error | `CRM_BASE_URL` is still the built-in `https://api.example-crm.com` placeholder, which does not resolve. | Set a real base URL, or set `CRM_BASE_URL=` empty to disable CRM calls cleanly. |
| Lookup returns 200 but the caller is never recognized | The response shape does not match `data["results"][0]` with `id` / `name` / `email` / `company` / `open_tickets`. | Adapt the parsing in `crm_lookup_contact()` to your CRM's response, as described under Adapting to your CRM. |
| Notes come back as `Note saved locally (no CRM contact ID available).` | The pre-call lookup found no contact, so `contact.id` is `None` and there is nothing to attach a note to. | Expected for unknown callers and for inbound calls with no metadata. The note is kept in `CallRecord.events` and ships with `call.ended`. |
| `Transfer failed: could not identify SIP participant.` | `userdata.phone_number` is empty and the room has no remote participant to fall back on — usually a transfer attempted before the SIP leg joined. | Only offer transfer once the caller is connected. |
| Transfer is rejected by the trunk | `VOBIZ_SIP_DOMAIN` is empty, so a `tel:` URI was built instead of a `sip:` one, or the destination is not permitted for REFER on your trunk. | Set `VOBIZ_SIP_DOMAIN`, and check the destination against your trunk configuration. See [Vobiz outbound trunks](https://www.vobiz.ai/docs/platform/sip/outbound-trunks). |
| Worker runs but no dispatch arrives | The `agent_name` in `WorkerOptions` and in `make_call.py` must match, and both processes must use the same LiveKit project. | Both ship as `webhook-crm-agent`. If you rename one, rename the other, and confirm both use the same `LIVEKIT_URL`. |

## Before you go to production

- **Two sets of third-party credentials live in `.env`** — your LiveKit and AI keys, and a CRM bearer token that can usually read and write customer records. `.gitignore` excludes `.env`; rotate anything that reaches a commit, the CRM token first.
- **Webhook payloads carry personal data.** Phone numbers, contact IDs, names and stated intent leave your worker on every event. Send them only to an HTTPS endpoint you control, and apply the same retention rules you would to call recordings.
- **Always set `WEBHOOK_SECRET` outside local testing.** Without it no signature header is sent, and any party that learns your URL can post fabricated call events into whatever your receiver drives.
- **Verify, then trust.** Check `X-Webhook-Signature` against the raw body with `hmac.compare_digest`, reject unsigned requests outright, and consider a freshness window on `timestamp` — the signature alone does not prevent replay.
- **Notes and intents are model-generated text** written into your CRM under `"source": "ai-agent"`. Keep that attribution so a human reading the record knows where it came from.
- **Transfer destinations come from the environment.** Anyone who can set `TRANSFER_*` can redirect live calls, so treat `.env` as a controlled configuration surface in a shared deployment.
- **Transcripts pass through third parties** — Deepgram for speech-to-text, OpenAI for the conversation. Confirm this is compatible with your obligations before dialing real customers.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/livekit-vobiz-webhook-integration-example)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [LiveKit call transfer: send callers to staff](https://github.com/vobiz-ai/Vobiz-Livekit-Call-Transfer-Example): transfer callers to a person.
- [LiveKit all-in-one voice agent for Vobiz](https://github.com/vobiz-ai/Livekit-Vobiz-All-feature-Example): AMD, handoffs, DTMF and transfers in one agent.
- [Validate callbacks: verify Vobiz signatures](https://www.vobiz.ai/docs/concepts/validating-callbacks): how Vobiz signs its own callbacks.
- [LiveKit and Vobiz: real-time AI calls on SIP](https://www.vobiz.ai/docs/integrations/livekit): set up the Vobiz and LiveKit trunks.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Livekit-Vobiz-Webhook-Integration-Example/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
