# 🍲 Lezzet Kutusu – AI-Powered Customer Support Automation

An end-to-end workflow automation that uses **Claude AI** to triage customer support requests for a fictional meal-kit company. Every incoming message is classified, prioritized, logged and answered with a draft reply in seconds. Urgent cases are pushed to the support team instantly.

Built with **n8n**, the **Claude API (Anthropic)**, **Google Sheets**, **Gmail** and **Telegram**.

<!-- ![Workflow](screenshots/workflow.png) -->

---

## 🏢 The Business Problem

**Lezzet Kutusu** ("Tasty Box") is a fictional Turkish company that ships weekly recipe and ingredient boxes. Customers contact support through a web form with questions, complaints, cancellations and feedback.

Before automation, the support team:
- read and sorted every message by hand,
- had no central record of requests,
- sometimes left **urgent issues** (spoiled food, missing deliveries) waiting for hours,
- wrote every reply from scratch.

## ✅ The Solution

| Before | After |
|---|---|
| Manual reading and sorting | Claude classifies each request in seconds |
| No tracking | Every request is logged in Google Sheets |
| Urgent issues get buried | Urgent cases trigger an instant Telegram alert |
| Replies written from scratch | A personalised draft reply is waiting in Gmail |

## ⚙️ How It Works

```mermaid
flowchart LR
    A[📝 Customer Form] --> B[Prepare Prompt]
    B --> C[🤖 Claude API<br/>Analysis]
    C --> D[Parse Response]
    D --> E[📊 Google Sheets<br/>Request Log]
    D --> F{Urgent?}
    F -- Yes --> G[📱 Telegram Alert<br/>to Support Team]
    D --> H[✉️ Gmail<br/>Draft Reply]
```

1. **Customer form:** an n8n form collects name, email, order number and message.
2. **Claude analysis:** the message is sent to Claude (Haiku model) with a system prompt containing company policies. Claude returns structured JSON:
   ```json
   {
     "kategori": "Şikayet",
     "aciliyet": "Yüksek",
     "duygu": "Olumsuz",
     "ozet": "Customer reports spoiled yogurt and chicken in today's box",
     "cevap_taslagi": "Dear Ayşe Demir, we sincerely apologise..."
   }
   ```
   *(category, urgency, sentiment, summary, draft reply)*
3. **Logging:** the result is appended to a Google Sheets tracker.
4. **Urgency routing:** if urgency is *High*, the support team gets a Telegram alert.
5. **Draft reply:** a reply is saved as a Gmail draft for a human to review and send.

## 🧠 Design Decisions

- **Human-in-the-loop:** the workflow creates drafts and never sends emails on its own. An agent always reviews the reply before it reaches the customer.
- **Guardrails in the prompt:** Claude is told never to promise refunds or replacements. It asks for photos of damaged items and tells the customer the team will review the request.
- **Fail-safe parsing:** if Claude's response can't be parsed, the request is still logged and flagged as *High* urgency for manual review, so no customer message is ever lost.
- **Cost-efficient model:** Claude Haiku keeps the cost per request well under one cent.

## 🐞 Challenges & How I Solved Them

**1. Unexpected response format from the API**
The parsing step failed with `Cannot read properties of undefined (reading 'trim')`. Inspecting the raw API output showed that Claude's response contained a `thinking` block *before* the `text` block, so reading `content[0]` returned the wrong item.
**Fix:** search the content array for the block with `type === "text"` instead of assuming its position.

**2. "Forbidden" error when writing to Google Sheets**
The OAuth permissions were correct, but the spreadsheet had been created in a different Google account than the one connected to n8n.
**Fix:** identified the account mismatch from the OAuth URL and shared the sheet with the connected account as an editor.

## 🧪 Testing

The workflow was tested with 10 realistic customer messages ([`test-data/test-mesajlari.csv`](test-data/test-mesajlari.csv)) covering every category and urgency level, including both branches of the urgency check (alert sent / no alert).

<!-- ![Google Sheets results](screenshots/sheets.png) -->
<!-- ![Telegram alert](screenshots/telegram.png) -->

## 🚀 Run It Yourself

1. Create an [n8n](https://n8n.io) account and import `workflow/lezzet-kutusu-workflow.json`.
2. In **Claude ile Analiz**, add a *Header Auth* credential: name `x-api-key`, value = your Anthropic API key.
3. Create a Google Sheet with a tab named **Talepler** and the headers from `test-data/talepler-sablonu.csv`. Paste its URL into **Talepler Tablosuna Yaz**.
4. Connect your Gmail account in **Gmail Cevap Taslağı**.
5. Create a Telegram bot with @BotFather, connect it in **Ekibe Telegram Bildirimi** and set your chat ID.
6. Click **Execute** and submit the form.

## 📁 Project Structure

```
├── workflow/lezzet-kutusu-workflow.json   # n8n workflow (import-ready)
├── prompts/claude-prompt.md               # Claude system prompt (Turkish)
├── test-data/test-mesajlari.csv           # 10 test messages + expected results
├── test-data/talepler-sablonu.csv         # Google Sheets headers
```

## 🔮 Future Improvements

- Rebuild the same pipeline on **AWS** (API Gateway + Lambda + Claude on Amazon Bedrock + DynamoDB)
- Weekly summary report of request categories and sentiment trends
- Auto-detect the customer's language and reply in it

---

**Built by Eda Fırat** · [GitHub](https://github.com/Cordelia98)
