# 📧 AI-Powered Email Management System

Automatically classifies and processes incoming Gmail messages using **Google Gemini** for categorization and **OpenRouter AI agents** for content handling.

![Workflow Diagram](workflow.png)

## How It Works

Incoming emails are classified into 7 categories and routed to dedicated pipelines:

| Category | Action |
|---|---|
| Promotion | Mark as read |
| Social / Misc | AI process → Log to Google Sheets |
| Personal | AI draft → Save as Gmail draft |
| Sales / Recruitment | AI response → Auto-send |
| Receipts | OpenRouter model → Send reply |

## Tech Stack

- **Google Gemini** — email classifier
- **OpenRouter** — AI agents for response generation
- **Gmail API** — trigger, drafting, sending
- **Google Sheets API** — structured data logging
- **JavaScript** — output cleaning & formatting

## Setup

1. Import the workflow into n8n
2. Add credentials: Gmail OAuth2, Google Sheets OAuth2, Gemini API key, OpenRouter API key
3. Update the Sheets node with your spreadsheet ID
4. Activate — done ✅

---

> Demonstrates practical AI integration, multi-branch workflow design, and end-to-end automation using no-code/low-code tooling.
