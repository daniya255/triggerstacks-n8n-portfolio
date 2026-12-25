
# TriggerStacks — n8n Workflow Automation Portfolio

Lightweight, maintainable **n8n** workflows built for small B2B service firms, bookkeeping/accounting practices, and boutique digital agencies. Every workflow uses clean verb-first node naming, structured state tracking, and real-time alerting—no bloated SaaS subscriptions required.

---

## Core Workflows

### 1. API-to-Summary (Pending-Tasks Summarizer)
- **Problem:** Teams waste time manually checking project boards or APIs every morning to see what's overdue or pending.
- **Solution:** Runs on a scheduled trigger, fetches pending tasks via REST API, filters and groups priorities in a JavaScript Code node, and posts a crisp daily digest to Discord/Slack.
- **Stack:** n8n · HTTP Request · JavaScript · Discord/Slack Webhooks

### 2. Lead Capture & Triage (Webhook Lead-Scoring Pipeline)
- **Problem:** Inbound leads sit in an email inbox for hours without qualification or routing.
- **Solution:** Captures inbound leads via webhook, validates and scores priority in real time, logs every record to Google Sheets, and routes hot leads to an instant alert channel while standard leads get a separate notice.
- **Stack:** n8n · Webhooks · JavaScript · Google Sheets · Discord/Slack

### 3. Stateful Invoice & Overdue Reminder Pipeline
- **Problem:** Tracking retainer due dates in spreadsheets leads to missed follow-ups or accidentally double-pinging clients.
- **Solution:** Reads invoice rows from Google Sheets on a daily schedule, evaluates reminder stages (`due_soon`, `overdue_7`, `overdue_14`), routes each stage to the right alert, updates the sheet state to prevent duplicate pings, and sends a single daily digest.
- **Stack:** n8n · Google Sheets · Switch/Routing · JavaScript · Discord/Slack

### 4. Global Error Monitor
- **Problem:** Automations fail silently for days before anyone notices missing leads or invoices.
- **Solution:** Uses n8n's Error Trigger to catch failed executions in real time, normalizes error payloads, logs incident details to Google Sheets, and fires an immediate alert.
- **Stack:** n8n Error Trigger · Google Sheets · Discord/Slack

---

## Quick Sanitization Note
All exported `workflow.json` files use placeholder webhook URLs and Sheet IDs—import into n8n and connect your own credentials to test.

## Contact
**TriggerStacks** — Custom n8n Workflow Automation  
Connect on LinkedIn or reach out for a quick 45-second workflow demo.
