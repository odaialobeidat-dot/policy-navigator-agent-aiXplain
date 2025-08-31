# Policy Navigator Agent

This repository contains the Policy Navigator Agent — a Telegram bot that indexes documents and answers questions using the aiXplain platform.

Quick start

1. Create a Python virtual environment and install dependencies:

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install -r requirements.txt
```

2. Copy `.env.example` to `.env` and fill in values (do NOT commit `.env`).

3. Run the bot:

```powershell
# Policy Navigator Agent

**An AI-Powered Telegram Assistant for Policy Documents and Executive Orders**

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Policy Navigator Agent is a Telegram-based assistant that indexes policy documents (PDF, DOCX, TXT, HTML) into an aiXplain-backed vector index and answers user questions with contextual, sourced responses.

Key features

* Document ingestion and processing (PDF, DOCX, TXT, HTML)
* Chunking and vectorization using aiXplain embeddings
* Session-aware conversational queries via aiXplain agents
* Telegram bot interface for upload, search, and Q&A
* Configurable via environment variables and `.env`

Table of contents

* [Architecture](#architecture)
* [Prerequisites](#prerequisites)
* [Installation](#installation)
* [Configuration](#configuration)
* [Usage](#usage)
* [API / Endpoints](#api--endpoints)
* [Project structure](#project-structure)
* [Development & testing](#development--testing)
* [Troubleshooting](#troubleshooting)
* [Contributing](#contributing)
* [License](#license)

Architecture

Backend

* `main.py` — Entrypoint: validates environment, initializes the Telegram `Application`, sets up handlers and starts polling.
* `document/indexer.py` — Manages index creation and document upsert (uses aiXplain IndexFactory).
* `document/processor.py` — Extracts text from uploaded files and prepares metadata.
* `bot/handlers.py`, `bot/commands.py`, `bot/utils.py` — Telegram handlers, command implementations and helpers.

AI Integration

* Uses the `aixplain` Python SDK for index, agent, and model interaction. API key is read from environment.

Prerequisites

* Python 3.8+
* Windows / macOS / Linux
* AiXplain account and API key

Installation

1. Create a virtual environment and install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Create a local `.env` file from the example and fill in credentials:

```powershell
copy .env.example .env
# Edit .env and add your AIxPLAIN_API_KEY and TELEGRAM_BOT_TOKEN
```

Configuration

Required environment variables (see `.env.example`):

* `AIxPLAIN_API_KEY` — Your aiXplain API key
* `TELEGRAM_BOT_TOKEN` — Telegram bot token
* `DEFAULT_INDEX_ID` — Optional pre-existing index id
* `DEFAULT_AGENT_ID` — Optional agent id

Usage

Start the bot locally:

```powershell
python main.py
```

Open Telegram and message your bot. Available commands include `/start`, `/help`, `/add`, `/search`, `/status`, `/session`.

API & Endpoints

This repository is centered on a Telegram bot and not a standalone HTTP API. The following components are available for programmatic use:

* `document/indexer.py` → functions to manage index and upsert records
* `document/processor.py` → file parsing helpers

Project structure

```
Policy Navigator Agent/
├── main.py
├── requirements.txt
├── config/
│   ├── secrets.py        # env-based secrets loader
│   └── settings.py       # app configuration
├── bot/
│   ├── handlers.py
│   ├── commands.py
│   └── utils.py
├── document/
│   ├── indexer.py
│   ├── processor.py
│   └── default_data.py
├── aixplain/             # local agent integrations
└── data/
	└── default/          # example documents
```

Development & testing

* Use a virtualenv and install `requirements.txt`.
* Keep your `.env` local and never commit it.
* Use `python -m py_compile` to surface syntax errors quickly.

Troubleshooting

* "AIxPLAIN_API_KEY is not set": ensure `.env` is configured and `AIxPLAIN_API_KEY` is present in the environment.
* Telegram token errors: verify the token at `https://t.me/BotFather` and make sure the bot is enabled.

Contributing

Contributions are welcome. Open an issue to discuss changes, then submit a PR. Keep secrets out of PRs.

License

MIT — see `LICENSE`.

Contact & support

Open an issue on GitHub for bugs and feature requests.

---

Policy Navigator Agent — AI-assisted document search and Q&A for policy professionals.
