# Policy Navigator Agent

This repository contains the Policy Navigator Agent — a Telegram bot that indexes documents and answers questions using the aiXplain platform.

Quick start

1. Create a Python virtual environment and install dependencies:

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install -r requirements.txt
```

2. Copy `.env.example` to `.env` and fill in values (do NOT commit `.env`).

3. Run the bot:

````powershell
# Policy Navigator Agent

**An AI-Powered Telegram Assistant for Policy Documents and Executive Orders**

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Policy Navigator Agent is a Telegram-based assistant that indexes policy documents (PDF, DOCX, TXT, HTML) into an aiXplain-backed vector index and answers user questions with contextual, sourced responses.

Key features

# Policy Navigator Agent

An AI-powered Telegram assistant for policy documents, executive orders, and government guidance. This repository implements a document ingestion and retrieval pipeline backed by aiXplain for embeddings and agent-based responses.

![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)

What this agent does

- Accepts document uploads (PDF, DOCX, TXT, HTML) via Telegram or local files.
- Extracts text, chunks content with overlap, computes checksums, and avoids duplicate indexing.
- Creates or reuses an aiXplain index and upserts chunk records (embeddings + metadata).
- Runs an aiXplain Agent for session-aware conversational Q&A and returns answers with source citations.

Why use it

- Quick way to provide searchable, source-backed answers over a corpus of policy documents.
- Lightweight Telegram interface for non-technical users.

Prerequisites

- Python 3.8+
- Telegram bot token (create with BotFather)
- aiXplain API key (sign up at https://aixplain.com)
- Recommended: 4GB RAM, internet access

Quick setup

1. Create a Python virtual environment and install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Configure environment variables locally (never commit `.env`):

```powershell
copy .env.example .env
# Edit .env and set AIxPLAIN_API_KEY and TELEGRAM_BOT_TOKEN (and optional IDs)
```

3. Run the bot:

```powershell
python main.py
```

Configuration reference

- `config/secrets.py` — loads env vars via `python-dotenv`.
- `config/settings.py` — application settings: chunk sizes, telegram limits, etc.

Important env vars (from `.env.example`):

- `AIxPLAIN_API_KEY` (required)
- `TELEGRAM_BOT_TOKEN` (required)
- `DEFAULT_INDEX_ID` (optional)
- `DEFAULT_AGENT_ID` (optional)

Dataset & source links

- Sample included: `data/default/Executive-Order-13849-.pdf` (used for demonstration).
- Recommended official sources to integrate:
	- Federal Register API: https://www.federalregister.gov/ (document metadata and feeds)
	- White House Presidential Actions: https://www.whitehouse.gov/briefing-room/presidential-actions/
	- govinfo (U.S. Government Publishing Office): https://www.govinfo.gov/

Tool integrations

- aiXplain Python SDK (`aixplain`) — index, agent, and model interactions. Ensure `AIxPLAIN_API_KEY` set.
- python-telegram-bot — Telegram framework used for handlers and message routing.
- Document parsers: `PyPDF2`, `pdfplumber`, `python-docx`, and `beautifulsoup4` for HTML.

Step-by-step: connect aiXplain

1. Install requirements: `pip install -r requirements.txt`.
2. Set `AIxPLAIN_API_KEY` in `.env`.
3. `document/indexer.py` uses `IndexFactory` to list/get/create indexes.
4. To use an existing agent, place its ID in `DEFAULT_AGENT_ID` in `.env`.

Example inputs & outputs

User message (Telegram):

```
Is Executive Order 13849 still in effect?
```

Typical internal call (simplified):

```
agent.run(query="Is Executive Order 13849 still in effect?", session_id=None)
```

Bot reply (example):

```
Executive Order 13849 remains in effect. Source: Executive-Order-13849-.pdf (page 2).

Citation: Executive-Order-13849-.pdf — chunk 3/8 — checksum: 1a2b3c4d
```

Notes

- Agent responses may be plain text or structured JSON depending on the configured agent. The bot extracts `output` when available.

Project structure

```
Policy Navigator Agent/
├── main.py
├── requirements.txt
├── config/
│   ├── secrets.py
│   └── settings.py
├── bot/
│   ├── handlers.py
│   ├── commands.py
│   └── utils.py
├── document/
│   ├── indexer.py
│   ├── processor.py
│   └── default_data.py
├── aixplain/
│   └── executive_order_retrieval_agent/
├── data/
│   └── default/
└── temp_uploads/
```

Development & testing

- Use a virtualenv and install `requirements.txt`.
- Quick syntax check: `python -m py_compile` on project files.
- Suggested tests to add: unit tests for `document/processor.py` and `document/indexer.py` using `pytest`.

Troubleshooting

- "AIxPLAIN_API_KEY is not set": ensure `.env` contains the key or export the env var.
- "Error creating index": check API key permissions and network connectivity.
- "Bot not responding": verify `TELEGRAM_BOT_TOKEN`, bot is enabled, and polling is running.

Future improvements

Short-term enhancements

- Add a summarization agent to auto-generate document summaries on upload.
- Provide a lightweight web UI (React) for browsing documents and chatting.
- Implement OCR (Tesseract) for scanned PDFs.

Medium-term enhancements

- Add analytics agents for trend detection and topic extraction across documents.
- Integrate Federal Register live ingestion and other public feeds.
- Add Redis-backed caching and a memory layer for longer conversational context.

Long-term enhancements

- Multi-tenant deployment, role-based access control, SSO/enterprise auth.
- Allow model selection, fine-tuning, and custom prompt templates.
- Slack/Teams native integrations and mobile clients.

Guide: create a GitHub repository and push

1. Create a new repository on GitHub.
2. Locally:

```powershell
git remote add origin <GIT_REMOTE_URL>
git branch -M main
git push -u origin main
```

If you want me to push, provide the remote URL and preferred auth method (PAT or SSH) and I will push for you.

License

MIT — see `LICENSE`.

Contact & support

Open an issue on GitHub for bugs, feature requests, or support.

---

Policy Navigator Agent — AI-assisted document search and Q&A for policy professionals.
