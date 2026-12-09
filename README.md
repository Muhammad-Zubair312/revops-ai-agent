# WhatsApp AI Lead Agent + CRM Automation (n8n)

A production-style automation that answers customers on WhatsApp 24/7, captures qualified leads, scores them with an LLM, syncs them to HubSpot, logs them to Google Sheets, and alerts the sales owner on WhatsApp, all behind an HTTPS endpoint.

Built and deployed end to end by **Muhammad Zubair Arif**: workflow design, self-hosting on AWS, HTTPS, security, testing and debugging.

**Live endpoint (HTTPS):** `https://d2ssh9tlp6o458.cloudfront.net`

| Endpoint | Purpose | Access |
|---|---|---|
| `POST /webhook/lead-intake` | Lead intake API (score, CRM sync, log, alert) | Requires `X-API-Key` header |
| `/webhook/whatsapp-agent` | WhatsApp Cloud API webhook (GET verify, POST messages) | Called by Meta |

> Demo key and a WhatsApp demo number are available on request (see Contact). I also show the whole flow in the walkthrough video: `<ADD LOOM LINK>`.

---

## What it does

1. A customer messages the business on WhatsApp.
2. An AI agent (Groq-hosted LLM with conversation memory) answers FAQs and collects name, company, email and need, one question at a time.
3. When a lead is confirmed, the agent calls the **Lead Intake** API.
4. Lead Intake validates the payload, scores the lead (score, category hot/warm/cold, summary, next step), then creates or updates the HubSpot contact, deduplicating by email and falling back to phone.
5. The result is logged to a Google Sheet and the sales owner gets a WhatsApp alert (hot leads get a priority alert).
6. Any workflow failure triggers an **Error Alert** on WhatsApp.

## Architecture

```mermaid
flowchart LR
  U["Customer on WhatsApp"] -->|"Meta Cloud API"| CF["CloudFront (HTTPS)"]
  W["Website / ads / other systems"] -->|"POST + X-API-Key"| CF
  CF --> N["n8n (Docker on AWS EC2)"]

  subgraph WF1["01 WhatsApp FAQ + Lead Agent"]
    A1["Webhook"] --> A2["Filter (drop status receipts)"]
    A2 --> A3{"Text message?"}
    A3 -->|"yes"| A4["AI Agent (Groq + memory)"]
    A3 -->|"no"| A5["Unsupported media reply"]
    A4 --> A6["Clean reply"] --> A7["Send WhatsApp reply"]
    A4 -.->|"tool: save_lead_to_crm"| B1
  end

  subgraph WF2["02 Lead Intake to CRM"]
    B1["Webhook (Header Auth)"] --> B2["Validate"]
    B2 --> B3["LLM scoring (JSON, with fallback)"]
    B3 --> B4["HubSpot: find by email, else phone"]
    B4 --> B5["Create or update contact"]
    B5 --> B6["Merge result"]
    B6 --> B7["Log to Google Sheet"]
    B6 --> B8{"Hot?"}
    B8 -->|"hot"| B9["Priority WhatsApp alert"]
    B8 -->|"other"| B10["Normal WhatsApp alert"]
    B9 --> B11["Respond 200 JSON"]
    B10 --> B11
  end

  subgraph WF3["03 Error Alert"]
    C1["Error Trigger"] --> C2["WhatsApp alert to admin"]
  end

  N --> WF1
  N --> WF2
  N -. "on failure" .-> WF3
```

## Tech stack

- **Automation:** n8n (self-hosted, Docker, built-in nodes only)
- **LLM:** Groq (scoring JSON and conversational agent)
- **CRM:** HubSpot (contacts, dedupe by email then phone)
- **Messaging:** WhatsApp Cloud API (agent replies and admin alerts)
- **Logging:** Google Sheets via service account
- **Infra:** AWS EC2 (Amazon Linux 2023), CloudFront for HTTPS, locked-down security group
- **Persistence:** n8n data on a Docker volume, backed up before every infrastructure change

## Try it

```bash
curl -X POST https://d2ssh9tlp6o458.cloudfront.net/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <DEMO_KEY>" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com",
    "phone": "923001234567",
    "company": "Acme",
    "source": "website",
    "message": "We need 20 licenses this month, budget approved."
  }'
```

Example response:

```json
{ "status": "ok", "category": "hot", "score": 90, "action": "created", "hubspot_id": "<id>" }
```

`action` is `created` for a new contact and `updated` when the email or phone already exists.

## Testing

The intake API was tested with a scripted matrix before go-live, and re-tested through the public HTTPS URL after each change.

| Case | Expected | Result |
|---|---|---|
| Hot lead (clear intent and budget) | 200, created, hot | Pass |
| Warm lead | 200, created, warm | Pass |
| Cold lead | 200, created, cold | Pass |
| Same lead again | 200, `action: updated`, same HubSpot ID (dedupe) | Pass |
| Empty or invalid payload | 4xx (400 / 422) | Pass |
| Missing or wrong `X-API-Key` | 403 | Pass |
| WhatsApp "Hi" end to end | Agent replies, execution green | Pass (about 3 s per execution observed) |

## Reliability and security decisions

- **Auth on the intake API:** Header Auth credential; requests without the right key are rejected with 403.
- **No secrets in the repo:** tokens, IDs and keys live in n8n credentials or container environment variables. Workflow JSON in this repo uses placeholders.
- **Graceful degradation:** LLM output that is malformed falls back to a safe default and flags `needs_human`; complaints and manager requests are also routed to a human.
- **Retries and timeouts** on external calls (WhatsApp, HubSpot, LLM), with `onError` handling so one failing integration does not break the response.
- **Side effects are isolated:** Google Sheets logging runs in parallel with alerting, so a logging failure cannot block the alert or the API response.
- **Error workflow:** every failure sends the workflow name, failing node and execution link to the admin on WhatsApp.
- **Infrastructure hygiene:** SSH restricted by security group, container recreated from a pinned image digest with an env file, data on a volume, backup taken before changes, previous container kept as rollback.

## Problems I hit and fixed

These are the real issues from building and deploying this, and what they taught me.

| Problem | Root cause | Fix |
|---|---|---|
| Agent workflow errored on messages it should ignore | WhatsApp also sends delivery and read status events to the same webhook | Added a Filter node that drops status receipts before the agent runs |
| Google Sheets append failed with "columns.schema is required" | Manual column mapping needs a schema listing the sheet columns | Added the 12-column schema and matching header names |
| Admin alert showed `undefined` for every field | The Sheets node outputs the row it wrote, replacing the lead data for downstream nodes | Rewired so Merge Result feeds the Sheet log and the alert in parallel |
| Emoji in alerts rendered as garbage characters | Text saved with the wrong encoding in an earlier edit | Re-entered the strings as UTF-8 and kept all file tooling UTF-8 |
| Meta needs HTTPS callbacks, but n8n ran on plain HTTP | Webhook URL was an IP address and port | Put CloudFront in front for HTTPS and set `WEBHOOK_URL` accordingly |
| Default CLI workflow import deactivated the workflow | Activation flags only work in queue mode | Imported, verified by export, then published from the UI |

## Repository layout

```
workflows/
  01-whatsapp-faq-lead-agent.json   # WhatsApp front door + AI agent
  02-lead-intake-to-crm.json        # Intake API, scoring, CRM, log, alerts
  03-error-alert.json               # Global error notifier
.env.example                        # Environment variables (names only)
README.md
```

## Setup

1. **Server:** EC2 with Docker. Run n8n with a persistent volume:
   ```bash
   docker run -d --name n8n --restart unless-stopped \
     -p 5678:5678 -v n8n_data:/home/node/.n8n \
     --env-file ./n8n.env docker.n8n.io/n8nio/n8n:latest
   ```
2. **HTTPS:** put CloudFront (or a reverse proxy with a certificate) in front and set `WEBHOOK_URL` to the public HTTPS address.
3. **Environment:** copy `.env.example` to `n8n.env` and fill in the values.
4. **Credentials in n8n:** WhatsApp Cloud API, Groq, HubSpot, a Header Auth credential for the intake key, and a Google service account (share the sheet with its email as Editor).
5. **Google Sheet:** create a tab named `Leads` with the headers: `Timestamp, Name, Email, Phone, Company, Source, Score, Category, Summary, Next Step, HubSpot ID, Action`.
6. **Import** the three workflows, attach credentials, set `03 Error Alert` as the Error Workflow on the other two, then publish all three.
7. **Meta:** set the callback URL to `https://<your-host>/webhook/whatsapp-agent` and subscribe to messages.

## Known limitations and next steps

- Verify Meta's `X-Hub-Signature-256` on incoming webhooks.
- Add rate limiting or a WAF rule in front of the public endpoints.
- Use approved WhatsApp message templates for admin alerts outside the 24-hour customer-service window.
- Move n8n to a managed database and queue mode if traffic grows beyond a single instance.
- Add automated regression tests for the intake API (the scripted matrix above is currently run manually).
- Scoring currently runs on a free-tier LLM quota; add a fallback model or provider.

## Contact

Muhammad Zubair Arif, Pakistan
`<LinkedIn>` | `<GitHub>` | `<Email>`
