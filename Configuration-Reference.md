# Configuration Reference

All configuration is loaded from environment variables at startup using `pydantic-settings`. Values are read from the `.env` file and validated into typed Python attributes on the `Settings` class (`app/core/config.py`).

---

## Environment Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `BOT_TOKEN` | ✅ Yes | — | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `WEBAPP_URL` | ✅ Yes | — | Public URL of the TrustGram Mini App (`trustgram-ui`) |
| `DATABASE_URL` | ❌ No | `sqlite+aiosqlite:///./trustgram.db` | SQLAlchemy async database URL |
| `DEBUG` | ❌ No | `false` | Enables debug mode (SQL logging + auth bypass) |
| `API_V1_PREFIX` | ❌ No | `/api/v1` | URL prefix for all v1 API routes |
| `PROJECT_NAME` | ❌ No | `TrustGram` | Service name returned by `/health` and shown in OpenAPI docs |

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
| Development | `sqlite+aiosqlite:///./trustgram.db` |
| Production | `postgresql+asyncpg://user:password@host:5432/trustgram` |

The SQLite file is created automatically in the project root on first startup.

### `DEBUG`

When set to `true`:

- SQLAlchemy prints every SQL statement to stdout (`echo=True`).
- The `X-Init-Data` header becomes **optional** — missing header returns a mock user (ID `12345678`).

> ⚠️ **`DEBUG=true` disables authentication.** Never use it in production.

---

## `.env.example`

The repository ships a template at `.env.example`:

```env
# ── Telegram ──────────────────────────────────────────────────
BOT_TOKEN=your_telegram_bot_token
WEBAPP_URL=https://your-mini-app-url.com

# ── Database ──────────────────────────────────────────────────
DATABASE_URL=sqlite+aiosqlite:///./trustgram.db

# ── Debug ─────────────────────────────────────────────────────
DEBUG=false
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
- [Deployment](Deployment) — setting variables in Render's dashboard
- [Security Model](Security-Model) — how `BOT_TOKEN` is used for auth
