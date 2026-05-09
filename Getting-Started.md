# Getting Started

This guide walks you from zero to a fully running local instance of `trustgram-bot`.

---

## Prerequisites

| Requirement | Minimum Version | How to Check |
| --- | --- | --- |
| Python | 3.10+ | `python --version` |
| pip | latest | `pip --version` |
| Telegram Bot Token | — | Create via [@BotFather](https://t.me/BotFather) |
| Mini App URL | — | `trustgram-ui` deployment URL (or `localhost` for dev) |

> **Note:** If you only want to run the API server locally without a real Telegram bot, see [Local Testing Bypass](#local-testing-bypass) below.

---

## Setup Flow

```mermaid
flowchart LR
    A([Clone repo]) --> B[Create venv]
    B --> C[Install deps]
    C --> D[Configure .env]
    D --> E[Run uvicorn]
    E --> F([Verify /health])
```

---

## Step 1 — Clone the Repository

```bash
git clone https://github.com/TrustGram/trustgram-bot.git
cd trustgram-bot
```

---

## Step 2 — Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

```powershell
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source venv/bin/activate
```

> **Windows PowerShell tip:** If the activation script is blocked, run this first:
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```

---

## Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

To also install test tooling:

```bash
pip install -r requirements-dev.txt
```

---

## Step 4 — Configure Environment Variables

Copy the template:

```bash
# macOS / Linux
cp .env.example .env
```

```powershell
# Windows (PowerShell)
Copy-Item .env.example .env
```

Open `.env` and fill in your values:

```env
# ── Telegram ──────────────────────────────────────────────────
BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
WEBAPP_URL=https://your-mini-app-url.com

# ── Database ──────────────────────────────────────────────────
DATABASE_URL=sqlite+aiosqlite:///./trustgram.db

# ── Debug (optional) ──────────────────────────────────────────
DEBUG=false
```

See [Configuration Reference](Configuration-Reference) for full details on every variable.

---

## Step 5 — Run the Server

```bash
uvicorn app.main:app --reload
```

Expected output:

```text
INFO:     Started server process [...]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

On the very first launch, SQLite tables are created automatically — no migration needed.

---

## Step 6 — Verify

```bash
curl http://127.0.0.1:8000/health
```

Expected response:

```json
{"status": "ok", "service": "TrustGram"}
```

---

## Interactive API Documentation

With the server running, open your browser:

| Interface | URL |
| --- | --- |
| Swagger UI | <http://127.0.0.1:8000/docs> |
| ReDoc | <http://127.0.0.1:8000/redoc> |

Both are auto-generated from the FastAPI route definitions. Use Swagger UI to call endpoints interactively.

---

## Local Testing Bypass

When `DEBUG=true` is set in `.env`, the `X-Init-Data` authentication header is **optional**. If the header is missing, the server automatically uses a **mock user** with ID `12345678`.

This lets you:

- Test all API endpoints via Swagger UI without a real Telegram session.
- Run integration tests without a real bot token (the test suite always uses this path).

To enable:

```env
DEBUG=true
```

Then in Swagger UI, leave the `X-Init-Data` header empty and all endpoints will respond as the mock user.

> ⚠️ **Never deploy with `DEBUG=true`** — this disables real authentication.

---

## Running Tests

```bash
# Linux / macOS
BOT_TOKEN="mock_token" pytest tests -v

# Windows (PowerShell)
$env:BOT_TOKEN="mock_token"; pytest tests -v
```

See [Testing Guide](Testing-Guide) for full coverage options and test structure.

---

## What Happens on First Startup

```mermaid
sequenceDiagram
    participant UV as Uvicorn
    participant App as app.main lifespan
    participant DB as SQLite
    participant Bot as aiogram Bot
    participant TG as Telegram API

    UV->>App: Start lifespan
    App->>DB: init_db() — create tables
    App->>Bot: on_startup()
    Bot->>TG: set_chat_menu_button(Open TrustGram)
    TG-->>Bot: 200 OK
    App-->>UV: Ready
```

---

## Next Steps

- [Configuration Reference](Configuration-Reference) — all config knobs
- [API Reference](API-Reference) — endpoint documentation
- [Development Guide](Development-Guide) — workflow, IDE tips, debug mode
- [Testing Guide](Testing-Guide) — running and writing tests
