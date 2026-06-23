# WhatsApp AI Bot — n8n Workflow

An n8n automation that connects **WhatsApp Business** to an **AI agent** (powered by Groq/Llama 3) and logs every conversation to **Google Sheets** — all for free.

![Workflow Diagram](n8n_workflow.png)

---

## How It Works

```
WhatsApp Message → n8n Webhook → AI Agent (Llama 3 via Groq) → WhatsApp Reply
                                                              ↓
                                                      Google Sheets Log
```

1. A user sends a WhatsApp message to your business number.
2. Meta's Cloud API delivers it to an n8n webhook.
3. An AI agent processes the message with conversation memory (last 10 messages per user).
4. The bot replies instantly via WhatsApp.
5. The full conversation is logged to a Google Sheet (timestamp, phone, name, message, reply).

---

## Prerequisites

| Requirement | Notes |
|---|---|
| [n8n](https://n8n.io) | Self-hosted or cloud |
| [Meta Developer Account](https://developers.facebook.com) | Free |
| WhatsApp Business number | Added in Meta App |
| [Groq API key](https://console.groq.com) | Free tier available |
| Google account | For Sheets logging |

---

## Setup

### 1. Import the Workflow

In n8n: **Workflows → ⋮ menu → Import from JSON** → select `whatsapp_bot_workflow.json`

### 2. Create Credentials

**Groq API**
- Go to **Credentials → New → Groq API**
- Paste your key from [console.groq.com](https://console.groq.com)

**Meta WhatsApp Token**
- Go to **Credentials → New → HTTP Header Auth**
- Name: `Authorization` · Value: `Bearer YOUR_META_ACCESS_TOKEN`
- Get your token from the Meta Developer Portal → WhatsApp → API Setup

**Google Sheets OAuth2**
- Go to **Credentials → New → Google Sheets OAuth2**
- Sign in with your Google account

### 3. Configure the Workflow

Open the workflow and update these three nodes:

| Node | What to change |
|---|---|
| **Groq Chat Model** | Select your Groq API credential |
| **Send WhatsApp Reply** | Select your Meta credential |
| **Log to Google Sheets** | Select your Google credential + set your Sheet ID |

**Google Sheet ID** — found in your sheet's URL:
```
https://docs.google.com/spreadsheets/d/SHEET_ID_IS_HERE/edit
```

Your sheet needs these column headers in row 1:
```
Timestamp | Phone Number | Customer Name | Incoming Message | Bot Response
```

### 4. Set Environment Variable

In n8n Settings → Environment Variables, add:
```
WHATSAPP_PHONE_NUMBER_ID = your_phone_number_id
```
(Found in Meta Developer Portal → WhatsApp → API Setup)

### 5. Activate & Connect Webhook

1. **Activate** the workflow (toggle in top-right)
2. **Copy** the webhook URL from the WhatsApp Trigger node
3. In Meta Developer Portal → WhatsApp → Configuration:
   - Paste the URL as your **Webhook URL**
   - Set any string as the **Verify Token** (the workflow handles verification automatically)
   - Subscribe to the `messages` webhook field

### 6. Test It

Send a WhatsApp message to your business number and watch the n8n execution log.

---

## Customizing the AI

Edit the **AI Agent** node's system prompt to change the bot's personality or focus:

```
You are a helpful, friendly WhatsApp assistant. Keep your replies short
and conversational — no long paragraphs. If you don't know something, say so honestly.
```

To switch models, change `llama3-8b-8192` in the **Groq Chat Model** node to any model available on [Groq](https://console.groq.com/docs/models) (e.g., `llama3-70b-8192`, `mixtral-8x7b-32768`).

---

## Workflow Nodes

| Node | Purpose |
|---|---|
| WhatsApp Trigger | Receives POST requests from Meta |
| Is Verification Request? | Handles Meta's webhook verification challenge |
| Respond to Meta Verification | Returns the hub.challenge token |
| Extract Message Data | Parses phone, name, message text from the payload |
| AI Agent | Processes message with memory and generates a reply |
| Groq Chat Model | LLM backend (Llama 3 8B) |
| Simple Memory | Keeps last 10 messages per user (keyed by phone number) |
| Send WhatsApp Reply | POSTs the reply back via Meta Graph API |
| Log to Google Sheets | Appends the full exchange to a spreadsheet |

---

## License

MIT — free to use, modify, and distribute.
