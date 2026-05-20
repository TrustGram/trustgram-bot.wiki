# Database Schema

The database layer is implemented with **SQLAlchemy 2.0 async ORM** using `AsyncSession` and an `asynccontextmanager`-based dependency (`get_db`).

In development, the backend is **SQLite** via `aiosqlite`. For production, simply swap `DATABASE_URL` to a `postgresql+asyncpg://...` connection string — the ORM layer is identical.

Schema changes are managed by **Alembic** migrations (see `alembic/versions/`). The legacy `init_db()` / `create_all` pattern has been removed.

---

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS {
        bigint telegram_id PK
        varchar username
        datetime registration_date
    }

    PUBLIC_BUNDLES {
        int id PK
        bigint user_id FK
        text identity_key
        text signed_pre_key
        text signature
    }

    ONE_TIME_KEYS {
        int id PK
        bigint user_id FK
        varchar key_id
        text public_key
    }

    MESSAGES {
        int id PK
        bigint recipient_id FK
        bigint sender_id
        text encrypted_payload
        datetime timestamp
    }

    SESSION_REQUESTS {
        int id PK
        bigint from_id
        bigint to_id FK
        varchar from_username
        datetime created_at
    }

    USERS ||--o| PUBLIC_BUNDLES : "has one bundle"
    USERS ||--o{ ONE_TIME_KEYS : "has many OTKs"
    USERS ||--o{ MESSAGES : "receives messages"
    USERS ||--o{ SESSION_REQUESTS : "receives requests"
```

---

## Table Descriptions

### `users`

Registered TrustGram users, identified solely by their Telegram user ID.

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `telegram_id` | `BIGINT` | PRIMARY KEY, INDEX | Telegram's unique user identifier |
| `username` | `VARCHAR(255)` | nullable | Telegram username (may be absent) |
| `registration_date` | `DATETIME` (tz-aware) | default: `now()` | UTC timestamp of first registration |

**Relationships:**

- `bundle` → one `PublicBundle` (one-to-one, cascade delete)
- `one_time_keys` → many `OneTimeKey` (one-to-many, cascade delete)

### `public_bundles`

X3DH public key bundle — one row per user. Replaced entirely on key rotation.

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | PRIMARY KEY, autoincrement | Surrogate PK |
| `user_id` | `BIGINT` | FK → `users.telegram_id`, UNIQUE, INDEX | Owner of this bundle |
| `identity_key` | `TEXT` | not null | Base64-encoded ECDH P-256 identity public key |
| `signed_pre_key` | `TEXT` | not null | Base64-encoded ECDH P-256 signed pre-key |
| `signature` | `TEXT` | not null | Base64-encoded signature of `signed_pre_key` by `identity_key` |

The `UNIQUE` constraint on `user_id` enforces one bundle per user at the database level.

### `one_time_keys`

Expendable one-time pre-keys. Each key is consumed **exactly once** when another user initiates an X3DH session. After consumption it is deleted from the database.

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | PRIMARY KEY, autoincrement | Surrogate PK |
| `user_id` | `BIGINT` | FK → `users.telegram_id`, INDEX | Owner of these keys |
| `key_id` | `VARCHAR(255)` | not null | Client-assigned identifier for the key |
| `public_key` | `TEXT` | not null | Base64-encoded ECDH P-256 one-time public key |

Keys are popped FIFO (first uploaded = first served) by `GET /api/v1/keys/{telegram_id}`.

### `messages`

Encrypted message blobs sitting in a recipient's inbox. The server treats `encrypted_payload` as an opaque byte string.

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | PRIMARY KEY, autoincrement | Surrogate PK (used for DELETE acknowledgment) |
| `recipient_id` | `BIGINT` | FK → `users.telegram_id`, INDEX | Inbox owner |
| `sender_id` | `BIGINT` | not null | Sender's Telegram ID (no FK — sender need not be registered) |
| `encrypted_payload` | `TEXT` | not null | Opaque AES-256-GCM ciphertext blob |
| `timestamp` | `DATETIME` (tz-aware) | default: `now()` | UTC time of delivery; inbox is sorted ascending by this |

### `session_requests`

Pending chat initiation requests. Alice creates one via `POST /api/v1/session/init`; Bob sees it via `GET /api/v1/session/pending` and can accept or decline.

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | PRIMARY KEY, autoincrement | Surrogate PK |
| `from_id` | `BIGINT` | not null, INDEX | Requesting user's Telegram ID |
| `to_id` | `BIGINT` | FK → `users.telegram_id`, INDEX | Target user's Telegram ID |
| `from_username` | `VARCHAR(255)` | nullable | Requesting user's username at time of request |
| `created_at` | `DATETIME` (tz-aware) | default: `now()` | UTC timestamp of request creation |

When Bob accepts, the row is deleted. When Bob declines, the row is also deleted.

---

## Database Module (`app/core/database.py`)

```python
engine = create_async_engine(settings.database_url, future=True)

async_session_factory = async_sessionmaker(
    bind=engine, class_=AsyncSession, expire_on_commit=False
)

async def get_db() -> AsyncSession:
    """FastAPI dependency — yields a transactional session."""
    async with async_session_factory() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

> **Note:** Schema creation is handled by Alembic (`alembic upgrade head`), not by `create_all`.

### Session Lifecycle

```mermaid
sequenceDiagram
    participant FA as FastAPI route
    participant Dep as get_db dependency
    participant DB as AsyncSession

    FA->>Dep: inject get_db
    Dep->>DB: open session
    DB-->>Dep: session ready
    Dep-->>FA: yield session

    FA->>DB: db.add(...) / db.execute(...)

    alt Success
        Dep->>DB: await session.commit()
    else Exception
        Dep->>DB: await session.rollback()
        Dep->>FA: re-raise exception
    end

    Dep->>DB: close session
```

---

## Cascade Delete Behaviour

All child records are automatically removed when the parent `User` is deleted:

```mermaid
graph TD
    U["users row deleted"] --> B["public_bundles row deleted\n(CASCADE)"]
    U --> O["one_time_keys rows deleted\n(CASCADE)"]
    U --> M["messages rows deleted\n(CASCADE)\nwhere recipient_id = user"]
```

---

## Alembic Migrations

Schema changes are version-controlled with Alembic.

### Applied migrations

| Version | Description |
|---------|-------------|
| `001_initial` | Initial schema — users, public_bundles, one_time_keys, messages, session_requests |
| `002_fix_id_autoincrement` | Fixed autoincrement on `id` columns for SQLite compatibility |

```bash
# Apply all pending migrations
alembic upgrade head

# Auto-generate a new migration from model changes
alembic revision --autogenerate -m "add column X to table Y"

# Rollback one step
alembic downgrade -1
```

On Render, migrations run automatically before the server starts via the Docker `CMD`.

---

## Switching to PostgreSQL

Change only `DATABASE_URL` in `.env`:

```env
# Local (via Docker Compose)
DATABASE_URL=postgresql+asyncpg://trustgram:trustgram@localhost:5432/trustgram

# Production (Render managed)
DATABASE_URL=postgresql+asyncpg://user:password@host:5432/trustgram
```

The `asyncpg` driver is already included in `requirements.txt`. No ORM code changes are needed.

---

## Related Pages

- [API Reference](API-Reference) — how endpoints read/write these tables
- [Architecture](Architecture) — where the database sits in the system
- [Deployment](Deployment) — production database and migration setup
- [CI/CD Pipelines](CI-CD-Pipelines) — how migrations are tested
