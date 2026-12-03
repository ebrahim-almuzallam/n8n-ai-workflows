# n8n AI Workflows

Eight working n8n workflows covering lead scoring, support routing, AI inbox triage, document Q&A, human handoff, CRM integration and automated reporting. All are self-built demo projects that I run on my own self-hosted n8n instance. Import them, add your own credentials and they run.

---

## 1. AI Lead Scoring → Google Sheets

An inbound lead arrives by webhook. n8n reads the company's website, an LLM scores how well the lead fits the seller's offer, every lead is logged to Google Sheets, and high-fit leads are separated from the rest.

**Flow**

1. **Webhook** receives `Lead Name`, `Email`, `Company Website URL`, `Stated Challenge`
2. **HTTP Request** fetches the company website (adds `https://` if missing, follows redirects, retries, and keeps running if the site is down)
3. **Code** strips scripts, styles and HTML down to about 5,000 characters of plain text
4. **OpenAI (GPT-4o-mini)** returns JSON: company, business model, fit score (1–10), pain points, a personalised opening line, and a recommended next step
5. **Code** parses the JSON and flags the lead for manual review if the AI answer can't be read, instead of writing made-up values
6. **Google Sheets** gets one row per lead
7. **IF** fit score ≥ 7 → sales briefing (Slack-formatted text). Below 7 → qualification email draft

**Design choices**

- The fit score is measured against a **SELLER CONTEXT** block in the prompt, so the score means "fit for *this* business", not a generic guess. Edit it for your offer.
- The prompt includes a scoring guide (8–10 / 5–7 / 1–4) so scores stay consistent between leads.
- Failures stay visible: an unreachable website or unreadable AI output is marked as such and never hidden behind default text.

**Test request**

```bash
curl -X POST "https://YOUR-N8N-DOMAIN/webhook-test/lead-scoring-demo" \
  -H "Content-Type: application/json" \
  -d '{"Lead Name":"Lies Van den Broeck","Email":"lies.vandenbroeck@example.com","Company Website URL":"lotusbakeries.com","Stated Challenge":"We get many wholesale inquiries and struggle to see which ones are worth a call."}'
```

**Google Sheet columns (row 1):**
`Timestamp | Lead Name | Email | Company | Fit Score | Business Model | Pain Points | Icebreaker | Recommended Action`

---

## 2. AI Support Inquiry Router

A customer message arrives by webhook. The LLM classifies it and writes a draft reply, and the workflow routes it as urgent or standard.

**Flow**

1. **Webhook** receives `{"message": "..."}` (a Tally form submission also works)
2. **OpenAI (GPT-4o-mini)** returns JSON: category (Billing / Technical / General Inquiry), sentiment, priority, a one-line summary and a draft response
3. **Switch** sends high priority *or* frustrated customers to the urgent branch, and everything else to standard
4. **Code** prepares the alert or reply data for each branch

The end nodes prepare the data but don't send anything. Connect a Slack, Gmail or helpdesk node to deliver it.

**Test request**

```bash
curl -X POST "https://YOUR-N8N-DOMAIN/webhook-test/support-inquiry-demo" \
  -H "Content-Type: application/json" \
  -d '{"message":"I was charged twice this month and nobody has answered my last two emails."}'
```

---

## 3. Form to Sheet with Email Drafts

A public-facing lead form, with validated submissions logged and flagged, and a draft notification prepared for every valid lead.

**Flow**

1. **Form Trigger** collects Name, Email and Message, with built-in required-field and email-format validation
2. **IF (Valid Lead?)** separates valid submissions from anything that fails validation
3. **Google Sheets** logs valid leads to a "Leads" tab and invalid attempts to a "Rejected" tab, using explicit manual column mapping so headers never silently mismatch
4. **Gmail** creates a draft (never sent) alerting about the new lead, built from the original form data rather than a chained node's output

**What this demonstrates:** careful n8n expression scoping (`$('Node Name').item.json.field` instead of a bare `$json`, which only ever refers to the immediately preceding node), and catching a Google Sheets node silently writing to an empty column because of a case mismatch between a field name and a header.

---

## 4. AI Inbox Triage

Every incoming email is read, classified and drafted a reply by an LLM, with everything logged for review.

**Flow**

1. **Gmail Trigger** watches an inbox for new mail
2. **OpenAI** returns structured JSON: category, urgency and a suggested reply, using the model's native JSON response mode (not a hand-parsed string)
3. **Gmail** creates a draft reply (never sent)
4. **Google Sheets** logs every triaged email — category, urgency and summary — to a "Triage Log" tab

Live-tested against three real emails of different tone and urgency (a calm support question, a high-urgency account issue, and a plainly frustrated complaint), all triaged and logged correctly.

---

## 5. Document Q&A with Citation

Answers questions from a fixed internal document, grounded strictly in that document's text — a small, honest contrast to an ungrounded chatbot that will confidently invent an answer rather than admit it doesn't know.

**Flow**

1. **Form Trigger** takes a free-text question
2. **OpenAI** is given the full source document in its prompt and instructed to answer only from it, cite the relevant section, and say "Not found in document" when the answer isn't covered
3. **Google Sheets** logs every question and answer to a "QA Log" tab

Tested against both an in-document question (correctly cited) and an out-of-scope question (correctly declined rather than guessed).

---

## 6. Chatbot Human Handoff

A support chatbot that knows when to stop pretending it can help, and hands off a frustrated or refund-seeking customer to a human instead of answering anyway.

**Flow**

1. **Form Trigger** takes a chat message
2. **OpenAI** answers the question and separately judges whether the message needs a human (frustration, refund requests, anything outside its scope)
3. **IF (needs_human)** — every message is logged either way; messages needing a human also get a Gmail draft alert and a row in a "Handoff Log" tab
4. **Google Sheets** logs all conversations to a "Chatbot Log" tab, and escalated ones additionally to "Handoff Log"

Both branches live-tested: a normal question was answered and logged; a frustrated refund request correctly triggered the handoff draft and log entry.

---

## 7. CRM Intake Pipeline

A lead-capture form that writes straight into a real CRM, not just a spreadsheet.

**Flow**

1. **Form Trigger** collects Name, Email, Company and Message
2. **HubSpot** creates or updates a contact with that information (via a HubSpot private-app Service Key, since HubSpot discontinued API-key auth in 2022)
3. **Google Sheets** logs the same submission to a "CRM Intake Log" tab for an independent record

**What this demonstrates:** debugging an n8n node version that silently drops its configuration when the version isn't registered on the instance, and working around a HubSpot-reserved internal property name (`message`) by using a custom property instead.

---

## 8. Weekly Activity Report

A Monday-morning digest that reads across every other workflow's activity log and writes a plain-language summary — so nobody has to check seven tabs by hand.

**Flow**

1. **Schedule Trigger** fires every Monday at 9:00 AM
2. **Google Sheets** reads the last 7 days of rows from all seven other workflows' log tabs (Leads, Rejected, Triage Log, QA Log, Chatbot Log, Handoff Log, CRM Intake Log), normalizing each tab's own date-column naming into one consistent field
3. **Merge + Filter + Aggregate** combine everything into one dataset scoped to the last 7 days
4. **OpenAI** summarizes the week's activity in plain language — totals, trends, anything that needs attention (like a pending human handoff)
5. **Gmail** creates a draft report (never sent) with that summary

---

## Setup

1. In n8n: **Workflows → Import from File** and choose the `.json` file
2. Open the OpenAI node and select or create your **OpenAI** credential
3. Lead scoring only: select your **Google Sheets** credential, then pick your sheet in the "Append row in sheet" node
4. Lead scoring only: edit **SELLER CONTEXT** in the system prompt of the "Message a model" node
5. Click **Execute workflow** and send one of the test requests above (workflows 3–8 use form/schedule triggers instead of webhooks — trigger them from the n8n editor or the form URL)

No credentials, API keys or personal data are included in these files.

---

Built by Ebrahim · n8n, API integrations and AI automation
