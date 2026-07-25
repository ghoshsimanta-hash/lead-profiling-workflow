# Lead‑Profiling Workflow — n8n × Claude

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71)
![LLM](https://img.shields.io/badge/LLM-Claude%20(Anthropic)-D97757)
![Runs](https://img.shields.io/badge/runs-localhost%3A5678-4B8BF5)
![License](https://img.shields.io/badge/license-MIT-blue)

An automated pipeline that turns a raw website enquiry into a **profiled, categorised sales lead** — with zero manual work in between. A visitor submits a form (with their page‑visit history); a webhook receives it; an LLM reads the details, message, and browsing behaviour and routes the lead to the right team; the result is logged to Google Sheets and the sales team is emailed instantly.

Built with **n8n** (self‑hosted, local) and **Claude** as the classification brain.

---

## What it does

```mermaid
flowchart LR
    F["Website form<br/>(form.html)"] -->|"POST JSON<br/>details + query + page visits"| W["① Webhook<br/>Lead Intake"]
    W --> P["② Prepare &amp; Prompt<br/>(Code)"]
    P --> C["③ Claude<br/>(HTTP Request)"]
    C --> R["④ Parse Result<br/>(Code)"]
    R --> G["⑤ Google Sheets<br/>Append Row"]
    G --> M["⑥ Send Email<br/>(SMTP)"]
    M --> RESP["⑦ Respond<br/>to Webhook"]
    RESP -.->|JSON reply| F
```

1. **Capture** — a contact form collects the visitor's details + query, bundled with their (simulated) page‑visit history.
2. **Receive** — an n8n **Webhook** ingests the submission.
3. **Profile** — **Claude** reads details + message + browsing behaviour and classifies the lead into one of two buckets:
   - **Organizational Development** — consulting, leadership, HR, coaching, culture, change management
   - **Sales Bots** — AI chatbots, voice bots, sales automation, conversational AI
4. **Log** — the profiled lead is appended to a **Google Sheet**.
5. **Notify** — the **sales team is emailed** about the new lead.
6. **Respond** — the form receives a JSON confirmation with the category and priority.

The LLM returns structured JSON — `category`, `confidence`, `priority`, and a short `reasoning` that cites the visitor's pages and message — so every row in the sheet is decision‑ready.

---

## Tech stack

| Layer | Choice |
|-------|--------|
| Orchestration | n8n (self‑hosted, `npx n8n`, http://localhost:5678) |
| LLM | Claude (`claude-opus-5`) via the Anthropic Messages API |
| Data store | Google Sheets (Service Account auth) |
| Notifications | Email over SMTP (Gmail App Password) |
| Front end | Static HTML form (`form.html`) simulating a website enquiry |

---

## The 7 nodes

| # | Node | Type | Job |
|---|------|------|-----|
| ① | Webhook — Lead Intake | `webhook` | Receives the `POST` submission at `/lead-intake` |
| ② | Prepare & Prompt | `code` | Normalises the lead and builds the Anthropic request body |
| ③ | Claude — Categorize | `httpRequest` | Calls the Anthropic Messages API — **the LLM layer** |
| ④ | Parse Result | `code` | Extracts the JSON classification, flattens it into one row |
| ⑤ | Append Lead to Sheet | `googleSheets` | Appends the profiled lead |
| ⑥ | Send Email | `emailSend` | Notifies the sales team over SMTP |
| ⑦ | Respond to Form | `respondToWebhook` | Returns a JSON confirmation to the form |

Full per‑node build instructions and credential setup are in **[docs/SETUP.md](docs/SETUP.md)**.

---

## Repository structure

```
lead-profiling-n8n/
├── workflow.json         # Importable n8n workflow (the 7 nodes + wiring)
├── form.html             # Simulated website contact form (fakes page-visit history)
├── sample-payload.json   # Example lead for curl testing
├── docs/
│   └── SETUP.md          # Step-by-step setup, credentials, testing, troubleshooting
├── .gitignore
├── LICENSE
└── README.md
```

---

## Quickstart

> Full detail in **[docs/SETUP.md](docs/SETUP.md)**. TL;DR:

```bash
# 1. Run n8n locally (needs Node.js LTS installed)
npx n8n                        # → http://localhost:5678

# 2. In the editor: ⋯ menu → Import from File → workflow.json

# 3. Add credentials (see docs/SETUP.md):
#    - Anthropic  → Header Auth, name "x-api-key", value = sk-ant-...
#    - Google Sheets → Service Account (share the sheet with the SA email)
#    - Email      → SMTP (smtp.gmail.com:465, Gmail App Password)

# 4. Test it
curl.exe -X POST http://localhost:5678/webhook-test/lead-intake \
  -H "Content-Type: application/json" -d "@sample-payload.json"
```

Expected result: a new row in the **Leads** sheet, an email to the sales inbox, and the form receives:

```json
{ "status": "received", "category": "Sales Bots", "priority": "High" }
```

---

## Example output

For the included [`sample-payload.json`](sample-payload.json) (a CX lead browsing bot pages), Claude returns:

| category | confidence | priority | reasoning |
|----------|-----------|----------|-----------|
| Sales Bots | 0.98 | High | Message asks about automating chats + qualifying leads; browsed `/products/sales-bots`, `/products/voice-bot-demo`, `/docs/chatbot-integration` — strong buying intent from a decision‑maker. |

Switch the persona in `form.html` to "Organizational Development pages" to see it route the other way.

---

## Security notes

- **No secrets live in this repo.** n8n stores credentials in its own encrypted store; the exported `workflow.json` only references them by type — API keys, the Google service‑account key, and the SMTP password are never committed.
- The Anthropic key is injected via a **Header Auth** credential (`x-api-key`), never hard‑coded in a node.
- Google Sheets access uses a **least‑privilege Service Account** shared only with the target spreadsheet.
- Replace the placeholders in `workflow.json` (`YOUR_GOOGLE_SHEET_ID`, the notification address) with your own before running.

---

## Extending it

- **Route to different teams** — drop a **Switch** node after ④ keyed on `{{ $json.category }}` and wire each branch to its own sheet tab / email recipient.
- **Enrich the lead** — add an HTTP node to look up the company (size, industry) before classification.
- **Score & prioritise** — have the LLM also return a 0–100 fit score and sort High‑priority leads into a separate view.
- **Go live** — flip the workflow to **Active** and point a real website form at the production webhook URL.

---

## License

MIT — see [LICENSE](LICENSE).
