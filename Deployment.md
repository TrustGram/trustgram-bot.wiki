# Deployment

This page covers deploying `trustgram-bot` to production on Render, Docker containerization, Alembic database migrations, and the CI/CD pipeline.

---

## Infrastructure Overview

```mermaid
graph TB
    subgraph GitHub["GitHub Actions"]
        CI["CI Pipeline<br/>lint · test · coverage"]
        REL["Release Pipeline<br/>tag · changelog · GitHub Release"]
        BUMP["Version Bump<br/>patch++ on develop"]
        CI -->|PR merged| REL
        REL -->|success| BUMP
    end

    subgraph Render["Render"]
        BOT["trustgram-bot<br/>Docker container"]
        DB[("PostgreSQL<br/>trustgram-db")]
        BOT --> DB
    end

    subgraph Cloudflare["Cloudflare Pages"]
        UI["trustgram-ui"]
        CRYPTO["trustgram-crypto"]
    end

    TG["Telegram Bot API"]

    GitHub -->|push to main| Render
    UI -->|"HTTPS API calls"| BOT
    UI -->|"loads crypto.js"| CRYPTO
    BOT <-->|"webhook + bot API"| TG
    TG -->|"users open Mini App"| UI
```

---

## Render Setup

### Option A: Blueprint (Recommended)

The repository includes a `render.yaml` Blueprint that provisions everything automatically:

1. Go to [Render Dashboard](https://dashboard.render.com/) → **New** → **Blueprint**.
2. Connect your GitHub repository (`TrustGram/trustgram-bot`).
3. Render reads `render.yaml` and creates:
   - **Web Service** (`trustgram-bot`) — Docker-based, deploys from `main`.
   - **PostgreSQL Database** (`trustgram-db`) — managed, free tier.
4. Set the manual secrets in the Render dashboard (see below).

### Option B: Manual Setup

1. Create a **PostgreSQL** database on Render:
   - Dashboard → **New** → **PostgreSQL**
   - Name: `trustgram-db`
   - Database: `trustgram`, User: `trustgram`
   - Plan: Free
   - Copy the **Internal Database URL**.

2. Create a **Web Service**:
   - Dashboard → **New** → **Web Service**
   - Connect `TrustGram/trustgram-bot` repository.
   - Configure:

     | Setting | Value |
     | --- | --- |
     | **Runtime** | Docker |
     | **Branch** | `main` |
     | **Instance Type** | Free (MVP) / Starter (production) |
     | **Health Check Path** | `/health` |

3. Set environment variables (see below).

---

## Environment Variables on Render

Set these in the Render dashboard under **Environment → Environment Variables**:

| Variable | Source | Value |
| --- | --- | --- |
| `DATABASE_URL` | Auto (Blueprint) | Internal PostgreSQL URL — **change** the scheme from `postgresql://` to `postgresql+asyncpg://` |
| `BOT_TOKEN` | Manual | Your Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `WEBAPP_URL` | Manual | `https://trustgram-ui.pages.dev` |
| `ENVIRONMENT` | Auto (Blueprint) | `production` |
| `DOCS_API_KEY` | Manual | Generate with `python -c "import secrets; print(secrets.token_urlsafe(32))"` |
| `LOG_TO_FILE` | Auto (Blueprint) | `false` (Render captures stdout) |
| `LOG_TO_CONSOLE` | Auto (Blueprint) | `true` |
| `LOG_LEVEL` | Auto (Blueprint) | `INFO` |

> [!WARNING]
> Render provides the `DATABASE_URL` with the `postgresql://` scheme. You **must** change it to `postgresql+asyncpg://` for the async driver to work. Either:
> - Edit the environment variable manually in the dashboard, or
> - Handle the rewrite in `config.py` (not currently implemented).

> [!CAUTION]
> Never commit secrets (`BOT_TOKEN`, `DOCS_API_KEY`) to source control. Store them only in `.env` locally or in Render's dashboard.

---

## Docker

The application is containerized with Docker for consistent builds across environments.

### Dockerfile

The `Dockerfile` uses `python:3.12-slim`, installs dependencies in a cached layer, creates a non-root user, and runs Alembic migrations before starting uvicorn:

```dockerfile
CMD alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}
```

### Local Development with Docker Compose

```bash
# Start PostgreSQL + app (with hot-reload)
docker compose up

# Start only PostgreSQL (use local venv for the app)
docker compose up -d db

# Stop everything and remove volumes
docker compose down -v
```

The `docker-compose.yml` creates a dedicated `trustgram-net` bridge network and includes a health check on PostgreSQL so the app waits for the database to be ready.

#### Local development without Docker

You can still use SQLite locally without Docker:

```bash
# .env
DATABASE_URL=sqlite+aiosqlite:///./trustgram.db

# Run migrations and start
alembic upgrade head
uvicorn app.main:app --reload
```

---

## Database Migrations (Alembic)

Schema changes are version-controlled with [Alembic](https://alembic.sqlalchemy.org/). The `init_db()` / `create_all` pattern is no longer used.

### Running Migrations

```bash
# Apply all pending migrations
alembic upgrade head

# Rollback one step
alembic downgrade -1

# Rollback to empty database
alembic downgrade base
```

### Creating a New Migration

After modifying models in `app/models/models.py`:

```bash
# Auto-generate a migration from model changes
alembic revision --autogenerate -m "add column X to table Y"

# Review the generated file in alembic/versions/
# Then apply it
alembic upgrade head
```

### On Render

Migrations run automatically on every deployment via the Docker `CMD`:

```text
alembic upgrade head && uvicorn app.main:app ...
```

---

## Deployment Flow

### CI/CD Pipeline

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub
    participant CI as CI Pipeline
    participant REL as Release Pipeline
    participant Render as Render

    Dev->>GH: Push to develop
    GH->>CI: Trigger lint + test + coverage
    CI-->>GH: ✅ Status checks pass

    Dev->>GH: Create PR (develop → main)
    GH->>CI: Re-run quality gate
    CI-->>GH: ✅ Ready to merge

    Dev->>GH: Merge PR
    GH->>REL: Trigger release pipeline
    REL->>REL: Read VERSION file
    REL->>REL: Run final test gate
    REL->>GH: Create Git tag vX.Y.Z
    REL->>GH: Publish GitHub Release with changelog
    REL->>GH: Trigger version bump on develop

    GH->>Render: Webhook — new commit on main
    Render->>Render: Pull code + Docker build
    Render->>Render: alembic upgrade head
    Render->>Render: Start uvicorn
    Render-->>Dev: New version live
```

### Release Checklist

```mermaid
flowchart TD
    A([Start release]) --> B[Ensure develop is stable]
    B --> C[Create PR: develop → main]
    C --> D[CI runs lint + test + coverage]
    D --> E{All checks pass?}
    E -->|No| F[Fix on develop, push again]
    F --> D
    E -->|Yes| G[Merge PR]
    G --> H[Release pipeline auto-runs]
    H --> I[Git tag + GitHub Release created]
    I --> J[Render auto-deploys from main]
    J --> K[Verify /health endpoint]
    K --> L{Health OK?}
    L -->|No| M[Check Render logs]
    M --> N[Fix on develop, start over]
    N --> B
    L -->|Yes| O[Register webhook if URL changed]
    O --> P([Release complete])
```

---

## Webhook Configuration

After the first deployment (or if the URL changes), register the Telegram webhook:

```bash
# Register
curl "https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=https://trustgram-bot.onrender.com/webhook"

# Verify
curl "https://api.telegram.org/bot<BOT_TOKEN>/getWebhookInfo"

# Remove (for local polling)
curl "https://api.telegram.org/bot<BOT_TOKEN>/deleteWebhook"
```

---

## Render Logs

View real-time logs in the Render dashboard → **Logs** tab.

Common startup messages:

```text
INFO     | alembic.runtime.migration — Running upgrade  -> 001_initial ...
INFO     | alembic.runtime.migration — Running upgrade ... done
INFO     | trustgram — Application starting up...
INFO     | uvicorn — Uvicorn running on http://0.0.0.0:10000
```

If startup fails, check for:

- `ValidationError` — a required environment variable (`BOT_TOKEN`, `WEBAPP_URL`) is missing.
- `alembic.util.exc.CommandError` — migration issue (check `alembic/versions/`).
- `asyncpg.InvalidPasswordError` — `DATABASE_URL` credentials are wrong.

---

## Local Development with Production Tunnel

To receive real Telegram webhook updates locally:

```bash
# 1. Start the local server
alembic upgrade head && uvicorn app.main:app --reload

# 2. In a second terminal, start a tunnel
ngrok http 8000

# 3. Register the ngrok URL as the webhook
curl "https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=https://<ngrok-id>.ngrok.io/webhook"
```

---

## Related Pages

- [Getting Started](Getting-Started) — local development setup
- [Configuration Reference](Configuration-Reference) — all environment variables
- [CI/CD Pipelines](CI-CD-Pipelines) — pipeline details and GitHub Actions
- [Database Schema](Database-Schema) — ORM models and migration workflow
- [Architecture](Architecture) — how the deployed service fits in the system
