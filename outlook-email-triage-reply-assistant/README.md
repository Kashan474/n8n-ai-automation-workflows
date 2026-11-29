# Outlook Email Triage & Reply Assistant (n8n)

An n8n workflow that reads unread Outlook emails, classifies them with an LLM, files them into folders, alerts Slack, drafts threaded replies for billing emails (never sent automatically), and logs every decision to an audit table.

## Workflow Architecture
![Outlook Email Triage Workflow](assets/Outlook-Email-Triage-Workflow.png)

## How it works

```
Outlook Trigger (every minute, unread only)
  -> Clean Email (HTML -> text, redact card/IBAN-like numbers, cap at 4000 chars)
  -> Text Classifier (OpenAI gpt-5-mini)
       |- High-Priority -> move to folder -> Slack alert -> audit log
       |- Billing       -> move to folder -> Billing Reply Writer (AI agent + Outlook Draft tool)
       |                   -> Slack "draft ready" -> audit log
       |- Promotion     -> move to folder -> audit log
       '- Other (fallback) -> audit log (email stays in Inbox)

Error Trigger -> Slack failure alert
```

## Safety design

- Replies are saved as **drafts only**. Nothing is sent automatically.
- Email content is treated as untrusted data in the agent prompt (prompt-injection guard).
- The reply writer may only use facts in the email; no invented amounts, dates, links or bank details.
- Card-like numbers and IBAN-like strings are masked before reaching the LLM.
- Every email gets an audit-log row.

## Requirements

- n8n (self-hosted or Cloud) with Data Tables available
- Microsoft Outlook account (OAuth2 credential)
- OpenAI API credential
- Slack account (OAuth2 credential)

## Setup

1. **Outlook folders:** create `High-Priority`, `Billing`, `Promotion` folders.
2. **Data table:** create an n8n Data Table named `Email Triage Audit Log` with columns:
   `processed_at` (date), `received_at` (date), `sender`, `subject`, `category`, `action`, `message_id` (all string).
3. **Import:** n8n > Workflows > Import from File > `outlook-email-triage-reply-assistant.json`.
4. **Credentials:** assign your Outlook, OpenAI and Slack credentials on every node showing a warning.
5. **Replace placeholders:**

| Placeholder | Where | What to set |
|---|---|---|
| `REPLACE_WITH_HIGH_PRIORITY_FOLDER_ID` | Trigger exclusions, Move to High-Priority | Pick the folder from the list |
| `REPLACE_WITH_BILLING_FOLDER_ID` | Trigger exclusions, Move to Billing | Pick the folder from the list |
| `REPLACE_WITH_PROMOTION_FOLDER_ID` | Trigger exclusions, Move to Promotion | Pick the folder from the list |
| `REPLACE_WITH_SLACK_CHANNEL_ID` | 3 Slack nodes | Pick your channel |
| `REPLACE_WITH_DATA_TABLE_ID` | 4 Log nodes | Pick `Email Triage Audit Log` |

6. **Test:** send yourself a sample billing email, run the trigger manually, check the Billing folder, Drafts, Slack and the audit table.
7. **Activate** once results look right. Set the workflow's Error Workflow to itself or a dedicated one so the Error Trigger fires.

## Customising

- **Categories:** edit the Text Classifier categories and add matching move/log branches.
- **Reply tone:** edit the system message in `Billing Reply Writer`.
- **Model:** swap `gpt-5-mini` in both OpenAI Chat Model nodes.
- **Poll interval:** change the Outlook Trigger poll time.

## Known notes

- The Outlook Trigger and Error Trigger cannot be run via MCP/API execute; test from the n8n editor.
- Review drafts before sending; LLM output can be wrong.

## License

MIT
