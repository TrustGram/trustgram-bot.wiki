# Configuration Reference

All configuration is loaded from environment variables at startup using `pydantic-settings`. Values are read from the `.env` file and validated into typed Python attributes on the `Settings` class (`app/core/config.py`).

Unknown keys are tolerated (`extra="ignore"`) — a leftover variable in `.env` or the environment will not crash startup.

---

## Environment Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `BOT_TOKEN` | ✅ Yes | — | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `WEBAPP_URL` | ✅ Yes | — | Public URL of the TrustGram Mini App (`trustgram-ui`) |
| `TELEGRAM_WEBHOOK_URL` | ❌ No | _(none)_ | Public HTTPS URL of this service's `/webhook` route. Set with the secret below to register the webhook on startup |
| `TELEGRAM_WEBHOOK_SECRET` | ❌ No | _(none)_ | Shared secret; `/webhook` rejects deliveries whose `X-Telegram-Bot-Api-Secret-Token` header doesn't match |
| `ADMIN_CHAT_ID` | ❌ No | _(none)_ | Telegram chat that receives bug reports (`POST /feedback`). Unset → the feedback endpoint returns `503` |
| `DATABASE_URL` | ❌ No | `sqlite+aiosqlite:///./trustgram.db` | SQLAlchemy async database URL |
| `API_V1_PREFIX` | ❌ No | `/api/v1` | URL prefix for all v1 API routes |
| `PROJECT_NAME` | ❌ No | `TrustGram` | Service name returned by `/health` and shown in OpenAPI docs |
| `INIT_DATA_MAX_AGE_SECONDS` | ❌ No | `86400` | Reject `initData` older than this (replay protection) |
| `RATE_LIMIT_STORAGE_URI` | ❌ No | `memory://` | Where SlowAPI stores rate-limit counters. Use `redis://…` for multi-worker deployments |
| `LOG_LEVEL` | ❌ No | `INFO` | Root log level: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` |
| `LOG_FORMAT` | ❌ No | _(see below)_ | Python `logging` format string applied to all handlers |
| `LOG_FILE_PATH` | ❌ No | `logs/trustgram.log` | Path of the rotating log file (relative to project root) |
| `LOG_TO_FILE` | ❌ No | `true` | Write logs to file via a `RotatingFileHandler` |
| `LOG_TO_CONSOLE` | ❌ No | `true` | Write logs to stdout |
| `ENVIRONMENT` | ❌ No | `development` | Runtime environment — `"development"` or `"production"` |
| `DOCS_API_KEY` | ❌ No | _(none)_ | Secret required in `X-Docs-Key` header to access `/docs` on prod |

> **There is no auth-bypass / debug-user flag.** `get_current_user` always validates `X-Init-Data`. Earlier builds documented a `DEBUG` shortcut — it no longer exists, and any `DEBUG` value left in `.env` is simply ignored.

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

### `TELEGRAM_WEBHOOK_URL` / `TELEGRAM_WEBHOOK_SECRET`

When **both** are set, `on_startup()` calls `setWebhook` so Telegram delivers updates to `TELEGRAM_WEBHOOK_URL` and signs each one with `TELEGRAM_WEBHOOK_SECRET` in the `X-Telegram-Bot-Api-Secret-Token` header. The `/webhook` route rejects any request whose header doesn't match (returning `404`, so the route looks non-existent to scanners).

If the secret is set without the URL, the webhook is not registered and a warning is logged. With neither, the webhook is unauthenticated — fine for local polling-free testing, not for production.

### `ADMIN_CHAT_ID`

The Telegram chat that receives user bug reports submitted via `POST /api/v1/feedback`. Set it to your own numeric Telegram user id, or a private channel id (`-100…`) the bot was added to.

- The target **must have started the bot**, otherwise Telegram refuses delivery and the endpoint returns `502`.
- When unset, the feedback endpoint returns `503` and reports are dropped.

The server relays reports as plain text and persists nothing. See [API Reference](API-Reference#feedback--apiv1feedback).

### `DATABASE_URL`

An [SQLAlchemy async-compatible](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html) connection string.

| Environment | Example URL |
| --- | --- |
| Development (SQLite) | `sqlite+aiosqlite:///./trustgram.db` |
| Development (Docker Compose) | `postgresql+asyncpg://trustgram:trustgram@localhost:5432/trustgram` |
| Production (Render) | `postgresql+asyncpg://user:password@host:5432/trustgram` |

### `INIT_DATA_MAX_AGE_SECONDS`

Telegram refreshes `initData` on every Mini App open. Requests whose `auth_date` is older than this window are rejected with `403`, bounding the replay window if a hash leaks. Default 24h keeps active sessions alive.

### `RATE_LIMIT_STORAGE_URI`

In-memory (`memory://`) counters work for a single instance. For multi-worker / multi-instance deployments, point this at Redis (`redis://host:6379`) so limits are shared across workers.

---

## CORS

Allowed origins are configured in `app/core/config.py` (`cors_origins` + `cors_origin_regex`) and applied in `app/main.py`:

| Origin | Purpose |
| --- | --- |
| `http://localhost:5173` | Local Vite dev server |
| `https://trustgram-ui.pages.dev` | Cloudflare Pages production |
| `https://trustgram-ui.stacksurfer.workers.dev` | Workers production |
| `https://<branch>.trustgram-ui.pages.dev` | Cloudflare Pages preview deploys (regex `https://[a-z0-9][a-z0-9-]*\.trustgram-ui\.pages\.dev`) |

Add your custom domain to `cors_origins` when deploying to a non-default URL.

---

## Logging

The logging system is configured in `app/core/logger.py` and driven entirely by the five `LOG_*` variables. It mirrors a properties-file pattern — no code change is required to adjust verbosity or output targets.

### `LOG_LEVEL`

Sets the root logger level (case-insensitive): `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`.

| Environment | Recommended level |
| --- | --- |
| Development | `DEBUG` |
| Production | `INFO` or `WARNING` |

The level also applies to uvicorn's `access` and `error` loggers.

> SQLAlchemy engine logs are always clamped to `WARNING` regardless of this setting.

### `LOG_FORMAT`

A Python [`logging` format string](https://docs.python.org/3/library/logging.html#logrecord-attributes) applied to every handler. Default:

```text
%(asctime)s | %(levelname)-8s | %(name)s:%(funcName)s:%(lineno)d - %(message)s
```

### `LOG_FILE_PATH` / `LOG_TO_FILE`

`RotatingFileHandler` writing to `LOG_FILE_PATH` (parent dir auto-created). Fixed limits: 10 MB max size, 5 backups, UTF-8. Disable with `LOG_TO_FILE=false`.

### `LOG_TO_CONSOLE`

When `true`, a `StreamHandler` writing to stdout is added. On Render set `LOG_TO_FILE=false` since the platform captures stdout automatically.

---

### `ENVIRONMENT`

Controls docs access. Accepted values: `development` (default) or `production`.

| Value | `/docs` behaviour |
| --- | --- |
| `development` | Always accessible — no key required |
| `production` | Returns **404** unless `X-Docs-Key` matches `DOCS_API_KEY` |

### `DOCS_API_KEY`

A strong random secret used to gate `/docs`, `/redoc`, and `/openapi.json` in production.

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Pass it via the `X-Docs-Key` header:

```bash
curl -H "X-Docs-Key: YOUR_SECRET" https://your-api.onrender.com/openapi.json
```

> The endpoint returns `404` — not `401` — on a bad or missing key, so it appears non-existent to scanners.

---

## `.env.example`

The repository ships a template at `.env.example`:

```env
# ── Telegram ──────────────────────────────────────────────────
BOT_TOKEN=your_telegram_bot_token
WEBAPP_URL=https://your-mini-app-url.com
# Chat that receives bug reports (your numeric user id, or a -100… channel id)
ADMIN_CHAT_ID=

# ── Database ──────────────────────────────────────────────────
DATABASE_URL=sqlite+aiosqlite:///./trustgram.db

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
        extra="ignore",  # unknown .env keys don't crash startup
    )

    # Telegram
    bot_token: str
    webapp_url: str
    telegram_webhook_url: str | None = None
    telegram_webhook_secret: str | None = None
    admin_chat_id: int | None = None
    # Database
    database_url: str = "sqlite+aiosqlite:///./trustgram.db"
    # API
    api_v1_prefix: str = "/api/v1"
    project_name: str = "TrustGram"
    # Security
    init_data_max_age_seconds: int = 86400
    # Rate limiting
    rate_limit_storage_uri: str = "memory://"
    # Logging
    log_level: str = "INFO"
    log_format: str = "..."
    log_file_path: str = "logs/trustgram.log"
    log_to_file: bool = True
    log_to_console: bool = True
    # CORS
    cors_origins: list[str] = [...]
    cors_origin_regex: str = r"https://[a-z0-9][a-z0-9-]*\.trustgram-ui\.pages\.dev"
    # Docs access
    environment: str = "development"
    docs_api_key: str | None = None

settings = Settings()
```

> **pydantic-settings** raises a `ValidationError` on startup if a required variable (`bot_token`, `webapp_url`) is missing — failing fast rather than silently.

---

## Configuration Loading Order

```mermaid
flowchart LR
    A["Environment Variables (OS / shell)"] --> C
    B[".env file"] --> C
    C{"pydantic-settings Settings.__init__"} --> D["settings singleton app.core.config.settings"]
    D --> E["consumers: database.py · security.py · bot.py · main.py · feedback.py"]

    style D fill:#1e3a5f,color:#fff
```

> **Priority:** Real environment variables override `.env` file values. Production secrets set in Render's dashboard always win over any committed `.env`.

---

## Related Pages

- [Getting Started](Getting-Started) — how to create and populate `.env`
- [Deployment](Deployment) — setting variables in Render's dashboard and `render.yaml`
- [Security Model](Security-Model) — how `BOT_TOKEN` is used for auth
- [API Reference](API-Reference) — endpoints that consume `ADMIN_CHAT_ID`
