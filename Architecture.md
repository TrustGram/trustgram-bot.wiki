# Architecture

This page describes how the three TrustGram components are structured, how they communicate, and the design decisions behind the architecture.

---

## System Overview

```mermaid
graph TB
    subgraph Device["User Device (Browser)"]
        TG["Telegram App\n(menu button)"]
        UI["trustgram-ui\nCloudflare Pages"]
        CRYPTO["trustgram-crypto.js\nWeb Crypto API · SRI verified"]
    end

    subgraph BotServer["trustgram-bot — Render"]
        subgraph FastAPI["FastAPI"]
            KEYS["POST /api/v1/keys/register\nGET  /api/v1/keys/{id}\nPOST /api/v1/keys/otk"]
            CHAT["POST /api/v1/chat/send\nGET  /api/v1/chat/inbox\nDELETE /api/v1/chat/message/{id}"]
            AUTH["GET /api/v1/auth/me\nGET /health"]
        end
        AIOGRAM["aiogram Bot\nWebhook · MenuButton"]
        DB[("SQLite (dev)\nPostgreSQL (prod)")]
    end

    TG_API["Telegram Bot API"]

    TG -->|"opens Mini App"| UI
    UI -->|"loads via SRI"| CRYPTO
    CRYPTO -->|"HTTPS (ciphertext only)"| KEYS
    CRYPTO -->|"HTTPS (ciphertext only)"| CHAT
    KEYS --> DB
    CHAT --> DB
    AIOGRAM -->|"Bot API calls"| TG_API
    TG_API -->|"webhook updates"| AIOGRAM
```

---

## Internal Module Structure

```mermaid
graph TD
    MAIN["app/main.py\nFastAPI app · lifespan · webhook"]

    subgraph API["app/api/v1/"]
        ROUTER["router.py"]
        AAUTH["auth.py\nGET /auth/me"]
        AKEYS["keys.py\nRegister · Fetch · Refill OTK"]
        ACHAT["chat.py\nSend · Inbox · Delete"]
    end

    subgraph Core["app/core/"]
        CONFIG["config.py\nSettings via pydantic-settings"]
        DATABASE["database.py\nEngine · Session · Base · init_db"]
        SECURITY["security.py\ninitData HMAC · get_current_user"]
    end

    BOT["app/bot/bot.py\nBot · Dispatcher · Handlers · Lifecycle"]
    MODELS["app/models/models.py\nUser · PublicBundle · OneTimeKey · Message"]
    SCHEMAS["app/schemas/schemas.py\nPydantic request/response models"]

    MAIN --> ROUTER
    MAIN --> BOT
    ROUTER --> AAUTH
    ROUTER --> AKEYS
    ROUTER --> ACHAT
    AAUTH --> SECURITY
    AKEYS --> SECURITY
    AKEYS --> DATABASE
    AKEYS --> MODELS
    AKEYS --> SCHEMAS
    ACHAT --> SECURITY
    ACHAT --> DATABASE
    ACHAT --> MODELS
    ACHAT --> SCHEMAS
    BOT --> CONFIG
    DATABASE --> CONFIG
    SECURITY --> CONFIG
```

---

## Startup Sequence

```mermaid
sequenceDiagram
    participant UV as Uvicorn
    participant FA as FastAPI lifespan
    participant DB as Database
    participant BOT as aiogram Bot
    participant TG as Telegram API

    UV->>FA: Start application
    FA->>DB: init_db() — CREATE TABLE IF NOT EXISTS
    DB-->>FA: Tables ready
    FA->>BOT: on_startup()
    BOT->>TG: set_chat_menu_button(MenuButtonWebApp)
    TG-->>BOT: OK
    FA-->>UV: Lifespan yield — server ready

    Note over UV,TG: Accepting requests...

    UV->>FA: Shutdown signal
    FA->>BOT: on_shutdown()
    BOT->>BOT: bot.session.close()
    FA-->>UV: Shutdown complete
```

---

## Request Authentication Flow

Every API endpoint (except `/health`) requires a valid Telegram `initData` token in the `X-Init-Data` header.

```mermaid
flowchart TD
    A([Client Request]) --> B{get_current_user\ndependency}

    B --> C{DEBUG=true\nAND no header?}
    C -->|Yes| D[/"Return mock user\nid: 12345678"/]

    C -->|No| E{X-Init-Data\nheader present?}
    E -->|No| F[HTTP 403\nMissing X-Init-Data header]

    E -->|Yes| G[_validate_init_data]
    G --> G1[Parse query string]
    G1 --> G2[Extract + remove hash field]
    G2 --> G3["Sort remaining fields\n→ data-check string"]
    G3 --> G4["HMAC-SHA256(\n  HMAC-SHA256('WebAppData', bot_token),\n  data_check_string\n)"]
    G4 --> H{Digest matches\nreceived hash?}

    H -->|No| I[HTTP 403\nInvalid initData signature]
    H -->|Yes| J{user field\npresent?}

    J -->|No| K[HTTP 403\nNo user payload in initData]
    J -->|Yes| L[/"Return parsed\nuser dict"/]

    style D fill:#2d6a4f,color:#fff
    style L fill:#2d6a4f,color:#fff
    style F fill:#7f1d1d,color:#fff
    style I fill:#7f1d1d,color:#fff
    style K fill:#7f1d1d,color:#fff
```

---

## Design Decisions

### Why FastAPI?

- Native async/await support matches the async DB and bot client perfectly.
- Auto-generated OpenAPI docs (Swagger + ReDoc) at zero cost.
- Pydantic v2 validation is built-in and fast.

### Why aiogram 3?

- Modern async-first Telegram bot library with a clean dispatcher model.
- Integrates naturally with FastAPI via the shared event loop.
- Webhook mode avoids polling overhead in production.

### Why SQLite for development?

- Zero setup — the database file is created automatically on first run.
- `aiosqlite` provides async access fully compatible with SQLAlchemy.
- Swapping to PostgreSQL for production requires only changing `DATABASE_URL`.

### Why separate `schemas/` from `models/`?

- ORM models (`models/`) define the database shape.
- Pydantic schemas (`schemas/`) define the API contract.
- This separation prevents accidental exposure of internal fields and allows the API to evolve independently of the DB.

---

## Related Pages

- [Project Overview](Project-Overview)
- [API Reference](API-Reference)
- [Database Schema](Database-Schema)
- [Security Model](Security-Model)
