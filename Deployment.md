# Deployment

This page covers deploying `trustgram-bot` to production on Render, setting up the Telegram webhook, and managing environment variables.

---

## Infrastructure Overview

```mermaid
graph TB
    subgraph Cloudflare["Cloudflare Pages"]
        UI["trustgram-ui\nhttps://trustgram-ui.pages.dev"]
        CRYPTO["trustgram-crypto\nhttps://trustgram-crypto.pages.dev"]
    end

    subgraph Render["Render"]
        BOT["trustgram-bot\nhttps://trustgram-bot.onrender.com"]
        DB[("SQLite (MVP)\nor PostgreSQL (prod)")]
        BOT --> DB
    end

    TG["Telegram Bot API\nhttps://api.telegram.org"]

    UI -->|"loads crypto.js via SRI"| CRYPTO
    UI -->|"HTTPS API calls"| BOT
    BOT <-->|"webhook updates + bot API"| TG
    TG -->|"users open Mini App"| UI
```

---

## Render Deployment

### Automatic Deployment

`trustgram-bot` is connected to Render via GitHub integration. Every push to the `main` branch triggers an automatic deployment (typically 30–60 seconds).

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub
    participant Render as Render
    participant Live as Live Service

    Dev->>GH: git push origin main
    GH->>Render: Webhook — new commit
    Render->>Render: Pull code + install deps
    Render->>Render: Build & start uvicorn
    Render-->>Live: New version live (~30-60s)
```

### Manual Setup (First Deploy)

1. Create a new **Web Service** on [Render](https://render.com/).
2. Connect your GitHub repository (`TrustGram/trustgram-bot`).
3. Configure the service:

   | Setting | Value |
   | --- | --- |
   | **Runtime** | Python 3 |
   | **Build Command** | `pip install -r requirements.txt` |
   | **Start Command** | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |
   | **Instance Type** | Free (MVP) / Starter (production) |

4. Add environment variables (see below).
5. Deploy.

---

## Environment Variables on Render

Set these in the Render dashboard under **Environment → Environment Variables**:

| Variable | Value |
| --- | --- |
| `BOT_TOKEN` | Your Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `WEBAPP_URL` | `https://trustgram-ui.pages.dev` |
| `DATABASE_URL` | Omit for SQLite, or set PostgreSQL URL for production |
| `DEBUG` | `false` (never `true` in production) |

> ⚠️ Variables set in the Render dashboard **always override** any `.env` file. Never commit secrets to source control.

---

## Webhook Configuration

Telegram delivers bot updates via a webhook — a POST request to a URL you register. This must be configured after every new deployment if the URL changes.

### Register the Webhook

```bash
curl "https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=https://trustgram-bot.onrender.com/webhook"
```

Expected response:

```json
{
  "ok": true,
  "result": true,
  "description": "Webhook was set"
}
```

### Verify the Webhook

```bash
curl "https://api.telegram.org/bot<BOT_TOKEN>/getWebhookInfo"
```

Key fields to check:

```json
{
  "url": "https://trustgram-bot.onrender.com/webhook",
  "has_custom_certificate": false,
  "pending_update_count": 0,
  "last_error_message": ""
}
```

### Remove the Webhook (for local polling)

```bash
curl "https://api.telegram.org/bot<BOT_TOKEN>/deleteWebhook"
```

---

## Deployment Checklist

```mermaid
flowchart TD
    A([Start deployment]) --> B{Render service\nexists?}
    B -->|No| C[Create Web Service\non Render]
    C --> D
    B -->|Yes| D[Set ENV variables\nin Render dashboard]
    D --> E[Push to main branch]
    E --> F[Wait for Render build\n~30-60 seconds]
    F --> G[Verify /health endpoint]
    G --> H{Health OK?}
    H -->|No| I[Check Render logs]
    I --> J[Fix and re-push]
    J --> F
    H -->|Yes| K[Register Telegram webhook]
    K --> L[Verify getWebhookInfo]
    L --> M([Deployment complete])
```

---

## Render Logs

View real-time logs in the Render dashboard → **Logs** tab.

Common startup log messages:

```text
INFO:     Started server process [...]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:10000
```

If startup fails, check for:

- `ValidationError` — a required environment variable (`BOT_TOKEN`, `WEBAPP_URL`) is missing.
- `Cannot connect to host` — database URL is incorrect.
- `aiogram` errors — bot token is invalid.

---

## Production Database

For MVP, SQLite is sufficient. For production traffic, use **PostgreSQL via Render's managed database service**:

1. Create a **PostgreSQL** database on Render.
2. Copy the **Internal Database URL** (use internal URL for same-region performance).
3. Add it as `DATABASE_URL` in the Web Service environment variables.
4. Install the async PostgreSQL driver:

   ```bash
   # Add to requirements.txt:
   asyncpg>=0.29.0
   ```

5. Use **Alembic** for schema migrations instead of `create_all`:

```bash
pip install alembic
alembic init alembic
# Configure alembic.ini with async engine
alembic revision --autogenerate -m "initial schema"
alembic upgrade head
```

---

## Local Development with Production Tunnel

To receive real Telegram webhook updates locally (instead of deploying for every test):

```bash
# 1. Start the local server
uvicorn app.main:app --reload

# 2. In a second terminal, start a tunnel
ngrok http 8000

# 3. Register the ngrok URL as the webhook
curl "https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=https://<ngrok-id>.ngrok.io/webhook"
```

---

## Related Pages

- [Getting Started](Getting-Started) — local development setup
- [Configuration Reference](Configuration-Reference) — all environment variables
- [Architecture](Architecture) — how the deployed service fits in the system
