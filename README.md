# 🧾 AI Invoice Processing Agent

<div align="center">

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange?style=for-the-badge&logo=n8n)
![Gemini AI](https://img.shields.io/badge/Gemini%20AI-Classification-blue?style=for-the-badge&logo=google)
![Gmail](https://img.shields.io/badge/Gmail-API%20Integration-red?style=for-the-badge&logo=gmail)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Storage-green?style=for-the-badge&logo=googlesheets)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend%20Processing-teal?style=for-the-badge&logo=fastapi)

**An intelligent invoice automation workflow that monitors Gmail inboxes, classifies documents using Gemini AI, and triggers backend processing pipelines — end to end, hands-free.**

[Overview](#overview) • [Architecture](#workflow-architecture) • [Features](#features) • [Getting Started](#getting-started) • [Configuration](#configuration) • [Author](#author)

</div>

---

## Overview

This repository contains the **n8n automation workflow** for an AI-powered invoice processing pipeline. The system eliminates manual invoice handling by automatically detecting invoice-related emails, extracting attached documents, running AI classification, and routing them through a processing backend — all without human intervention.

The automation layer is built on **n8n** and integrates with **Google Gemini AI** for intelligent document classification, **Gmail API** for inbox monitoring, **Google Sheets** for record management, and a **FastAPI backend** for invoice data extraction.

> **Note:** This repository contains only the workflow automation layer. The invoice extraction and processing backend is implemented separately using FastAPI and Python.

---

## Workflow Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Gmail Inbox                          │
│           (Incoming invoice emails)                     │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│                  n8n Trigger                            │
│         (Polls Gmail for new messages)                  │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│            Gemini AI Classification                     │
│     (Determines if email contains an invoice)           │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Invoice Validation                         │
│        (Checks attachment type and metadata)            │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│           FastAPI Processing API                        │
│      (Extracts structured data from invoice)            │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│            Google Sheets Storage                        │
│        (Records invoice data and metadata)              │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│               Status Tracking                           │
│     (Gmail labels updated, status logged)               │
└─────────────────────────────────────────────────────────┘
```

---

## Features

| Feature | Description |
|---|---|
| 📬 **Automated Email Monitoring** | Continuously polls Gmail for incoming invoice emails |
| 🤖 **AI-Powered Classification** | Uses Gemini AI to determine if an email contains a valid invoice |
| 📎 **PDF Attachment Handling** | Detects and extracts PDF attachments from emails |
| 🔗 **API Integration** | Triggers a FastAPI backend to extract structured invoice data |
| 🏷️ **Gmail Label Automation** | Automatically applies labels to processed emails |
| 📊 **Google Sheets Logging** | Records all invoice entries and processing status in a spreadsheet |
| 🔄 **Status Tracking** | Maintains a full audit trail of invoice processing states |

---

## Tech Stack

- **[n8n](https://n8n.io/)** — Workflow automation and orchestration
- **[Google Gemini AI](https://deepmind.google/technologies/gemini/)** — LLM-based email and document classification
- **[Gmail API](https://developers.google.com/gmail/api)** — Email inbox monitoring and label management
- **[Google Sheets API](https://developers.google.com/sheets/api)** — Invoice record storage
- **[FastAPI](https://fastapi.tiangolo.com/)** — Backend processing API (separate repository)

---

## Getting Started

### Prerequisites

Before importing the workflow, ensure you have:

- A running [n8n instance](https://docs.n8n.io/hosting/) (self-hosted or cloud)
- A Google Cloud project with the following APIs enabled:
  - Gmail API
  - Google Sheets API
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)
- The FastAPI invoice processing backend running and accessible

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/sumitghugare/ai-invoice-processing-agent.git
cd ai-invoice-processing-agent
```

**2. Import the workflow into n8n**

1. Open your n8n instance
2. Navigate to **Workflows** → **Import**
3. Upload the workflow JSON file from this repository
4. Click **Save**

**3. Configure credentials** (see [Configuration](#configuration) below)

**4. Activate the workflow**

Toggle the workflow status to **Active** in the n8n dashboard.

---

## Configuration

After importing, configure the following credentials in n8n:

### Gmail Credentials
1. Go to **Settings** → **Credentials** → **New Credential**
2. Select **Gmail OAuth2 API**
3. Enter your Google Cloud OAuth2 Client ID and Secret
4. Authorize access to your Gmail account

### Gemini API Credentials
1. Go to **Settings** → **Credentials** → **New Credential**
2. Select **Google Gemini API** (or HTTP Header Auth)
3. Enter your Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### Google Sheets Credentials
1. Go to **Settings** → **Credentials** → **New Credential**
2. Select **Google Sheets OAuth2 API**
3. Authorize access to your Google account

### Processing API Endpoint
1. Open the workflow in the n8n editor
2. Locate the **HTTP Request** node for the FastAPI backend
3. Update the URL to point to your deployed FastAPI service

---

## Repository Structure

```
ai-invoice-processing-agent/
│
├── workflow/
│   └── invoice_processing_workflow.json   # n8n workflow definition
│
└── README.md
```

---

## How It Works

1. **Trigger** — n8n polls the connected Gmail inbox at a configured interval.
2. **AI Classification** — Each new email is sent to Gemini AI with a prompt to determine whether it contains an invoice.
3. **Validation** — If classified as an invoice, the workflow checks for a valid PDF attachment.
4. **Processing** — The PDF is forwarded to the FastAPI backend, which extracts structured fields (vendor, amount, date, etc.).
5. **Storage** — Extracted data is written to a Google Sheet for record-keeping.
6. **Labeling** — The original Gmail message is labeled (e.g., `Invoice/Processed` or `Invoice/Failed`) for easy tracking.

---

## Related Projects

This workflow depends on a companion backend:

- **Invoice Extraction Backend** — Built with FastAPI and Python; handles PDF parsing, OCR, and structured data extraction. *(Link to backend repo if available)*

---

## Author

**Sumit Ghugare**

[![GitHub](https://img.shields.io/badge/GitHub-sumitghugare-black?style=flat&logo=github)](https://github.com/sumitghugare)

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">
  <sub>Built with ❤️ using n8n + Gemini AI</sub>
</div>
