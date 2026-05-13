# Configuration Reference

All configuration is loaded from environment variables at startup using `pydantic-settings`. Values are read from the `.env` file and validated into typed Python attributes on the `Settings` class (`app/core/config.py`).

---

## Environment Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `BOT_TOKEN` | ✅ Yes | — | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `WEBAPP_URL` | ✅ Yes | — | Public URL of the TrustGram Mini App (`trustgram-ui`) |
| `DATABASE_URL` | ❌ No | `sqlite+aiosqlite:///./trustgram.db` | SQLAlchemy async database URL |
| `API_V1_PREFIX` | ❌ No | `/api/v1` | URL prefix for all v1 API routes |
| `PROJECT_NAME` | ❌ No | `TrustGram` | Service name returned by `/health` and shown in OpenAPI docs |
| `DEBUG` | ❌ No | `false` | Skip `initData` validation and use mock user ID `12345678` — **never enable in production** |
| `LOG_LEVEL` | ❌ No | `INFO` | Root log level: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` |
| `LOG_FORMAT` | ❌ No | _(see below)_ | Python `logging` format string applied to all handlers |
| `LOG_FILE_PATH` | ❌ No | `logs/trustgram.log` | Path of the rotating log file (relative to project root) |
| `LOG_TO_FILE` | ❌ No | `true` | Write logs to file via a `RotatingFileHandler` |
| `LOG_TO_CONSOLE` | ❌ No | `true` | Write logs to stdout |
| `ENVIRONMENT` | ❌ No | `development` | Runtime environment — `"development"` or `"production"` |
| `DOCS_API_KEY` | ❌ No | _(none)_ | Secret required in `X-Docs-Key` header to access `/docs` on prod |

---

## Variable Details

### `BOT_TOKEN`

The Telegram bot token issued by [@BotFather](https://t.me/BotFather) when you create a bot.

Format: `123456789:ABCDEFghijklmnopqrstuvwxyz`

Used for:

- Authenticating all calls to the Telegram Bot API (aiogram).
- Computing the HMAC secret key used to validate `initData` from the Mini App.

> ⚠️ **Never commit this value to source control.** Keep it only in `.env` or your hosting platform's secret manager.

### `WEBAPP_URL`

The public HTTPS URL where `trustgram-ui` is deployed (e.g. `https://trustgram-ui.pages.dev`).

Used by the bot's `on_startup()` to configure the Telegram menu button so it points to your Mini App.

For local development you can use a tunneling tool like [ngrok](https://ngrok.com/) or [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/):

```bash
ngrok http 5173  # for the trustgram-ui dev server
```

### `DATABASE_URL`

An [SQLAlchemy async-compatible](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html) connection string.

| Environment | Example URL |
| --- | --- |
| Development (SQLite) | `sqlite+aiosqlite:///./trustgram.db` |
| Development (Docker Compose) | `postgresql+asyncpg://trustgram:trustgram@localhost:5432/trustgram` |
| Production (Render) | `postgresql+asyncpg://user:password@host:5432/trustgram` |

### `DEBUG`

When `true`, the `get_current_user` dependency skips `X-Init-Data` validation and returns a fixed mock user:

```json
{ "id": 12345678, "first_name": "Test", "username": "test_user" }
```

This allows testing all API endpoints locally without a real Telegram session.

> ⚠️ Always set `DEBUG=false` in production — leaving it `true` allows anyone to call the API unauthenticated.

---

## CORS

Allowed origins are configured in `app/main.py`:

| Origin | Purpose |
| --- | --- |
| `http://localhost:5173` | Local Vite dev server |
| `https://trustgram-ui.pages.dev` | Cloudflare Pages production |
| `https://*.trustgram-ui.pages.dev` | Cloudflare Pages preview deployments (regex) |

Add your custom domain to the list when deploying to a non-default URL.

---

## Logging

The logging system is configured in `app/core/logger.py` and driven entirely by the five variables below. It mirrors a properties-file pattern similar to Java's Logback — no code change is required to adjust log verbosity or output targets.

### `LOG_LEVEL`

Sets the root logger level. Accepted values (case-insensitive): `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`.

| Environment | Recommended level |
| --- | --- |
| Development | `DEBUG` |
| Production | `INFO` or `WARNING` |

The level also applies to uvicorn's `access` and `error` loggers, which are wired into the same handler chain on startup.

> SQLAlchemy engine logs are always clamped to `WARNING` regardless of this setting to avoid flooding output with SQL statements.

### `LOG_FORMAT`

A Python [`logging` format string](https://docs.python.org/3/library/logging.html#logrecord-attributes) applied to every handler.

Default:

```text
%(asctime)s | %(levelname)-8s | %(name)s:%(funcName)s:%(lineno)d - %(message)s
```

Example output line:

```text
2026-05-10 15:29:38,165 | INFO     | trustgram:setup_logging:56 - Logging configured via properties. Level: INFO
```

### `LOG_FILE_PATH`

Path to the log file, relative to the project root. The parent directory is created automatically if it does not exist.

Default: `logs/trustgram.log`

The handler is a `RotatingFileHandler` with these fixed limits:

| Parameter | Value |
| --- | --- |
| Max file size | 10 MB |
| Backup count | 5 rotated files |
| Encoding | UTF-8 |

To disable file logging entirely, set `LOG_TO_FILE=false`.

### `LOG_TO_FILE`

Boolean (`true` / `false`). When `true`, a `RotatingFileHandler` writing to `LOG_FILE_PATH` is added to the handler chain.

### `LOG_TO_CONSOLE`

Boolean (`true` / `false`). When `true`, a `StreamHandler` writing to `stdout` is added to the handler chain.

> Both handlers can be active simultaneously, which is the default. On Render you may want to set `LOG_TO_FILE=false` since the platform captures stdout automatically.

---

### `ENVIRONMENT`

Controls docs access. Accepted values: `development` (default) or `production`.

| Value | `/docs` behaviour |
| --- | --- |
| `development` | Always accessible — no key required |
| `production` | Returns **404** unless `X-Docs-Key` matches `DOCS_API_KEY` |

Set this in Render's environment dashboard alongside your other secrets.

### `DOCS_API_KEY`

A strong random secret used to gate `/docs`, `/redoc`, and `/openapi.json` in production.

Generate one:

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Pass it via the `X-Docs-Key` HTTP header when opening docs in a browser or `curl`:

```bash
curl -H "X-Docs-Key: YOUR_SECRET" https://your-api.onrender.com/openapi.json
```

> ⚠️ **Never commit this value.** Store it only in `.env` locally or in your hosting platform's secret manager. The endpoint returns `404` — not `401` — on a bad or missing key, so it appears non-existent to scanners.

## `.env.example`

The repository ships a template at `.env.example`:

```env
# ── Telegram ──────────────────────────────────────────────────
BOT_TOKEN=your_telegram_bot_token
WEBAPP_URL=https://your-mini-app-url.com

# ── Database ──────────────────────────────────────────────────
# Local development (SQLite — no Docker needed):
DATABASE_URL=sqlite+aiosqlite:///./trustgram.db
# Local development (PostgreSQL via Docker Compose):
# DATABASE_URL=postgresql+asyncpg://trustgram:trustgram@localhost:5432/trustgram

# ── Debug ─────────────────────────────────────────────────────
DEBUG=false

# ── Logging ───────────────────────────────────────────────────
LOG_LEVEL=INFO
LOG_FORMAT="%(asctime)s | %(levelname)-8s | %(name)s:%(funcName)s:%(lineno)d - %(message)s"
LOG_FILE_PATH=logs/trustgram.log
LOG_TO_FILE=true
LOG_TO_CONSOLE=true

# ── Docs access ───────────────────────────────────────────────
ENVIRONMENT=development
DOCS_API_KEY=
```

Copy it and fill in your values:

```bash
cp .env.example .env
```

---

## Settings Class

The `Settings` class lives in `app/core/config.py` and is instantiated once as the module-level `settings` singleton:

```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
    )

    bot_token: str
    webapp_url: str
    database_url: str = "sqlite+aiosqlite:///./trustgram.db"
    api_v1_prefix: str = "/api/v1"
    project_name: str = "TrustGram"
    debug: bool = False

settings = Settings()
```

All other modules import `settings` from `app.core.config`:

```python
from app.core.config import settings
```

> **pydantic-settings** will raise a `ValidationError` on startup if a required variable (`bot_token`, `webapp_url`) is missing. This fails fast rather than silently.

---

## Configuration Loading Order

```mermaid
flowchart LR
    A["Environment Variables\n(OS / shell)"] --> C
    B[".env file"] --> C
    C{pydantic-settings\nSettings.__init__} --> D["settings singleton\napp.core.config.settings"]
    D --> E["config.py consumers:\ndatabase.py · security.py · bot.py · main.py"]

    style D fill:#1e3a5f,color:#fff
```

> **Priority:** Real environment variables override `.env` file values. This is the standard pydantic-settings behaviour and means production secrets set in Render's dashboard always win over any committed `.env`.

---

## Related Pages

- [Getting Started](Getting-Started) — how to create and populate `.env`
- [Deployment](Deployment) — setting variables in Render's dashboard and `render.yaml`
- [Security Model](Security-Model) — how `BOT_TOKEN` is used for auth
- [CI/CD Pipelines](CI-CD-Pipelines) — how environment variables are used in CI
