# Setup Guide

End‑to‑end setup for the Lead‑Profiling Workflow: run n8n locally, wire up the three
credentials, and test. There are two ways to get the workflow — **import** it, or **build
each node by hand** (recommended at least once so you understand every node).

---

## 1. Run n8n locally

n8n needs **Node.js LTS** (v20+). On Windows the quickest install is winget:

```bash
winget install OpenJS.NodeJS.LTS --accept-package-agreements --accept-source-agreements
```

Open a **new** terminal (so `PATH` refreshes), verify, then start n8n:

```bash
node -v
npx n8n
```

Wait for `Editor is now accessible via http://localhost:5678`, open it, and create the local
owner account. **Keep that terminal open** — closing it stops the server (Ctrl+C to stop on
purpose).

---

## 2. Import the workflow

In n8n → **⋯ menu (top‑right) → Import from File →** select `workflow.json`. All 7 nodes and
their wiring appear. Then set up the credentials below.

---

## 3. Credential — Anthropic (Header Auth)

The Anthropic API authenticates with the header `x-api-key`.

1. Open node ③ **Claude - Categorize** → **Credential → Create New → Header Auth**.
2. **Name:** `x-api-key` · **Value:** your `sk-ant-…` key.
3. Save.

The other two headers (`anthropic-version: 2023-06-01`, `content-type: application/json`) are
set directly on the node, so single‑header Header Auth is correct. Model used is
`claude-opus-5`; swap to `claude-sonnet-5` in node ② for cheaper/faster runs.

---

## 4. Credential — Google Sheets (Service Account)

A Service Account avoids the OAuth consent screen entirely — ideal for a local/self‑hosted run.

**Create the sheet first:** a spreadsheet with a tab named **`Leads`** and this exact header
row in A1 (paste it — the tabs split it across A1:L1):

```
submittedAt	name	email	company	role	phone	message	pagesVisited	category	confidence	priority	reasoning
```

**In Google Cloud Console** (create/select a project):
1. **APIs & Services → Library** → enable **Google Sheets API** *and* **Google Drive API**.
2. **APIs & Services → Credentials → Create Credentials → Service account** → name it → Create → Done.
3. Open the service account → **Keys → Add key → Create new key → JSON** → downloads a key file.

**In n8n** — open node ⑤, create a **Google Sheets → Service Account** credential:
- **Service Account Email** = the JSON's `client_email` (`…@….iam.gserviceaccount.com`)
- **Private Key** = the JSON's `private_key` (the whole `-----BEGIN…END PRIVATE KEY-----` block)
- Save.

**Share the sheet** with that `client_email` (Share → paste → **Editor** → Send). A service
account can only access sheets explicitly shared with it.

**Point node ⑤ at the sheet:**
- **Document:** *By ID* → paste the Sheet ID (the code in the URL between `/d/` and `/edit`)
- **Sheet:** `Leads` · **Operation:** `Append Row` · **Mapping:** `Map Automatically`

> Map Automatically matches each incoming field to the header cell of the same name — which is
> why the header row must read exactly `submittedAt, name, … reasoning`.

---

## 5. Credential — Email (SMTP)

Sending mail over SMTP with a Gmail **App Password** avoids Gmail OAuth.

1. Enable **2‑Step Verification** on your Google account (`myaccount.google.com/security`).
2. Create an **App Password** (`myaccount.google.com/apppasswords`) → copy the 16‑char code.
3. In node ⑥ **Send Email**, create an **SMTP** credential:
   - Host `smtp.gmail.com` · Port `465` · SSL/TLS **ON**
   - User = your Gmail address · Password = the App Password (no spaces)
4. Fill the node:
   - **From Email** = your Gmail · **To Email** = the sales address (use your own for the demo)
   - **Subject:** `=New {{ $json.category }} lead - {{ $json.name }} ({{ $json.priority }} priority)`
   - **Email Format:** HTML · **HTML:** the body block (see node ⑥ in the workflow)

> The imported workflow ships with a **Gmail** node as node ⑥. To use SMTP, delete it and add a
> **Send Email** node wired ⑤ → Send Email → ⑦. (SMTP needs no OAuth; the Gmail node would
> require the consent‑screen setup this guide skips.)

---

## 6. Test end to end

1. Click **Listen for test event** on the Webhook node (or toggle the workflow **Active** to use
   the production URL).
2. Submit a lead — either open `form.html`, paste the webhook URL, pick a persona, and submit; or:

```bash
curl.exe -X POST http://localhost:5678/webhook-test/lead-intake -H "Content-Type: application/json" -d "@sample-payload.json"
```

3. Watch the canvas light up node‑by‑node. Confirm: a new row in **Leads**, an email in the
   inbox, and the form/curl response `{"status":"received","category":"Sales Bots","priority":"High"}`.

---

## Building each node by hand (reference)

If you're rebuilding without the import:

- **① Webhook** — Method `POST`, Path `lead-intake`, Respond = *Using Respond to Webhook node*, Options → Allowed Origins `*`. Submitted JSON arrives under `{{ $json.body }}`.
- **② Prepare & Prompt (Code)** — normalise the lead, flatten `pageVisits` to text, build the Anthropic `body` object (`model`, `max_tokens`, `system`, `messages`). Return `{ lead, body }`.
- **③ HTTP Request** — POST `https://api.anthropic.com/v1/messages`; Header Auth (`x-api-key`) + headers `anthropic-version`/`content-type`; JSON body `{{ JSON.stringify($json.body) }}`.
- **④ Parse Result (Code)** — the answer is the `content` block where `type === 'text'`; `JSON.parse` it; merge with the original lead via `$('Prepare & Prompt').item.json.lead`.
- **⑤ Google Sheets** — Append Row, Map Automatically.
- **⑥ Send Email** — SMTP, HTML body with `{{ $json.* }}` expressions.
- **⑦ Respond to Webhook** — Respond With JSON.

---

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| Node ③ `Authorization failed` (401) | Header Auth value blank/typo, or name isn't exactly `x-api-key`. Re‑paste the key. |
| Node ③ `credit balance too low` | Key is valid; add credit to the Anthropic account. |
| Node ⑤ `Google Sheets API … disabled` | Enable **Google Sheets API** (and Drive API) in the Cloud project; wait ~1 min. |
| Node ⑤ `caller does not have permission` | Share the spreadsheet with the service‑account `client_email` as Editor. |
| Node ⑤ `Sheet with name Leads not found` | Rename the tab to exactly `Leads`. |
| Data lands in wrong / duplicate columns | Header row has duplicates — clear the sheet, paste one clean header row (A1:L1). |
| Node ⑥ `Invalid login (535)` | Wrong SMTP password — use the 16‑char **App Password**, not your Gmail password. |
| Form: "browser blocked the request" | CORS — set Webhook Allowed Origins `*`, or test with `curl.exe`. |
| Test URL 404s | The Test URL fires once after **Listen for test event**; for repeated runs, toggle the workflow **Active** and use the production URL. |
