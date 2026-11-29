# n8n Gmail Triage & Reply Assistant

An n8n workflow that triages unread Gmail with an LLM: it labels and archives mail, alerts Slack, flags likely phishing, saves **draft-only** replies for billing emails, and logs every decision to an audit table.

> Replies are saved as Gmail drafts. Nothing is ever sent automatically.

## Workflow Architecture

![Gmail Triage & Reply Assistant](assets/Gmail-Triage-Reply-Assistant.png)

## Features

- **AI classification** into High-Priority, Billing, Promotion, Suspicious, or Other (fallback), with an explicit precedence rule and temperature 0.
- **High-Priority:** Slack alert first, then label (stays in Inbox).
- **Billing:** AI writes a short reply, saved as a threaded Gmail draft, then labelled and archived. Draft is created before archiving, so a failure never loses the email.
- **Promotion:** labelled and archived.
- **Suspicious:** Slack warning only, stays in Inbox, no draft.
- **Reply eligibility filter:** no-reply senders, bulk/list mail and your own address never get a draft.
- **Audit log** row for every email (n8n Data Table).
- **Error alerts** to Slack for production failures.

## Flow

```
Gmail Trigger (every 3 min, unread inbox mail not yet labelled)
  -> Clean Email (normalise, redact card/IBAN-like numbers, cap 4000 chars, eligibility flags)
  -> Text Classifier (OpenAI)
       |- High-Priority -> Slack alert -> label -> log
       |- Billing -> Reply Eligible?
       |      |- yes -> Billing Reply Writer (LLM, no tools) -> Reply Text OK?
       |      |            |- yes -> Create Reply Draft (Gmail) -> Label Billing
       |      |            '- no  -> Label Billing
       |      '- no  -> Label Billing
       |   Label Billing -> Archive -> Slack -> log
       |- Promotion -> label -> archive -> log
       |- Suspicious -> Slack warning -> log
       '- Other (fallback) -> log

Error Trigger -> Slack failure alert
```

## Safety design

- Email text is treated as untrusted data in every prompt (prompt-injection guard).
- The reply-writing model has no tools and no Gmail access; a normal Gmail node saves the draft.
- Card-like numbers and IBAN-like strings are masked before reaching the LLM.
- Successful executions are not stored, so email bodies are not kept in n8n.
- Suspicious mail is never replied to or moved.

## Requirements

- n8n (self-hosted or Cloud) with Data Tables
- Gmail OAuth2 credential
- OpenAI API credential
- Slack OAuth2 credential

## Setup

1. **Gmail labels:** create `High-Priority`, `Billing`, `Promotion` (names must match; the trigger query excludes them).
2. **Data table:** create `Email Triage Audit Log` with columns `processed_at` (date), `received_at` (date), and `sender`, `subject`, `category`, `action`, `message_id` (string).
3. **Import** `gmail-triage-reply-assistant.json` (Workflows > Import from File).
4. **Credentials:** assign Gmail, OpenAI and Slack credentials on each node with a warning.
5. **Replace placeholders:**

| Placeholder | Node(s) | Set to |
|---|---|---|
| `REPLACE_WITH_HIGH_PRIORITY_LABEL_ID` | Label High-Priority | pick the label |
| `REPLACE_WITH_BILLING_LABEL_ID` | Label Billing | pick the label |
| `REPLACE_WITH_PROMOTION_LABEL_ID` | Label Promotion | pick the label |
| `REPLACE_WITH_SLACK_CHANNEL_ID` | all 4 Slack alert nodes + failure alert | pick your channel |
| `REPLACE_WITH_DATA_TABLE_ID` | all 5 Log nodes | pick the audit table |

6. **Own address:** add your mailbox address(es) to `OWN_ADDRESSES` in the *Clean Email* node.
7. **Test** with one email per category from the editor, then check labels, Drafts (thread and recipient), Slack and the audit table.
8. **Activate.** The Error Trigger only fires for production runs.

## Customising

- **Categories:** edit the Text Classifier categories and add a matching branch.
- **Reply tone:** edit the system message in *Billing Reply Writer*.
- **Models:** classifier uses `gpt-4o`, reply writer `gpt-5-mini`; swap as needed.
- **Polling and filters:** edit the Gmail Trigger interval and `q` search query.
- **Keep Billing/Promotion in Inbox:** delete the two Archive nodes and reconnect.

## Notes and limitations

- Triggers can't be executed via the n8n API/MCP; test from the editor.
- Mail from senders with unsubscribe/list headers gets a "manual review" Slack message instead of a draft, by design.
- The Gmail Trigger (v1.3) runs with newer v1.4 behaviour: up to 10 emails per poll, the rest on the next poll.
- The workflow's execution timeout is set to 180 s; adjust to your instance limit.
- LLM output can be wrong. Always review drafts before sending.
