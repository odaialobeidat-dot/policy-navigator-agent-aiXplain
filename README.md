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
python main.py
```

Preparing for GitHub

- This repo is prepped to be pushed to GitHub. It already includes `.gitignore`, `LICENSE`, and a `README.md`.
- Secrets are now read from environment variables. Remove any local `.env` before pushing.

How to upload to GitHub

1. Initialize a local Git repo and commit the code (done by the preparation script).
2. Create a GitHub repository (on github.com) and copy its remote URL.
3. Add the remote and push:

```powershell
git remote add origin <GIT_REMOTE_URL>
git branch -M main
git push -u origin main
```

If you want me to add the remote and push, provide the HTTPS remote URL and a personal access token (or grant repo access) and I can run the push for you.
