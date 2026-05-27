# Database Schema

The database layer is implemented with **SQLAlchemy 2.0 async ORM** using `AsyncSession` and an `asynccontextmanager`-based dependency (`get_db`).

In development, the backend is **SQLite** via `aiosqlite`. For production, swap `DATABASE_URL` to a `postgresql+asyncpg://...` connection string — the ORM layer is identical.

Schema changes are managed by **Alembic** migrations (see `alembic/versions/`).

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
        text signing_key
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
        datetime first_fetched_at
    }

    USERS ||--o| PUBLIC_BUNDLES : "has one bundle"
    USERS ||--o{ ONE_TIME_KEYS : "has many OTKs"
    USERS ||--o{ MESSAGES : "receives messages"
```

There are exactly four tables. (Earlier docs mentioned a `session_requests` table — it does not exist; chat initiation is handled entirely client-side via encrypted inbox messages.)

---

## Table Descriptions

### `users`

Registered TrustGram users, identified solely by their Telegram user ID.

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `telegram_id` | `BIGINT` | PRIMARY KEY, INDEX | Telegram's unique user identifier |
| `username` | `VARCHAR(255)` | nullable | Telegram username (may be absent), stored case-preserving |
| `registration_date` | `DATETIME` (tz-aware) | default: `now()` | UTC timestamp of first registration |

**Relationships:** `bundle` → one `PublicBundle` (cascade delete); `one_time_keys` → many `OneTimeKey` (cascade delete).

A **functional lowercase index** on `username` (migration 005) backs the case-insensitive `GET /keys/by-username/{username}` lookup.

### `public_bundles`

X3DH public key bundle — one row per user. Replaced entirely on key rotation.

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | PRIMARY KEY, autoincrement | Surrogate PK |
| `user_id` | `BIGINT` | FK → `users.telegram_id`, UNIQUE, INDEX | Owner of this bundle |
| `identity_key` | `TEXT` | not null | Base64 ECDH P-256 identity public key (X3DH key agreement) |
| `signing_key` | `TEXT` | not null | Base64 ECDSA P-256 public key — the long-term trust anchor |
| `signed_pre_key` | `TEXT` | not null | Base64 ECDH P-256 signed pre-key |
| `signature` | `TEXT` | not null | Base64 ECDSA signature of `signed_pre_key`, **signed by `signing_key`** |

The server verifies `signature` against `signing_key` on register and on SPK rotation. The `UNIQUE` constraint on `user_id` enforces one bundle per user.

> `identity_key` (ECDH) and `signing_key` (ECDSA) are **distinct** keys: one does key agreement, the other does signing. The signed pre-key is signed by `signing_key`, not by `identity_key`.

### `one_time_keys`

Expendable one-time pre-keys. Each is consumed **exactly once** when another user fetches the bundle to start an X3DH session, then deleted.

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | PRIMARY KEY, autoincrement | Surrogate PK |
| `user_id` | `BIGINT` | FK → `users.telegram_id`, INDEX | Owner of these keys |
| `key_id` | `VARCHAR(255)` | not null | Client-assigned identifier |
| `public_key` | `TEXT` | not null | Base64 ECDH P-256 one-time public key |

A `UNIQUE(user_id, key_id)` constraint (migration 006) stops a buggy/malicious client inserting duplicates — a collision on refill surfaces as `409 Conflict`. Keys are popped FIFO.

### `messages`

Encrypted message blobs sitting in a recipient's inbox. The server treats `encrypted_payload` as an opaque byte string.

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | PRIMARY KEY, autoincrement | Surrogate PK (used for DELETE acknowledgment) |
| `recipient_id` | `BIGINT` | FK → `users.telegram_id` | Inbox owner |
| `sender_id` | `BIGINT` | not null | Sender's Telegram ID (no FK — sender need not be registered) |
| `encrypted_payload` | `TEXT` | not null | Opaque AES-256-GCM ciphertext blob (≤ 2 MiB) |
| `timestamp` | `DATETIME` (tz-aware) | default: `now()` | UTC time of delivery; inbox sorted ascending by this |
| `first_fetched_at` | `DATETIME` (tz-aware) | nullable | Set on first inbox fetch; drives the short post-delivery TTL |

A composite index `messages_inbox_idx (recipient_id, timestamp)` (migration 007) backs inbox queries.

**Two-stage TTL** (see `app/core/cleanup.py`): a background sweeper deletes a row when **either**
- it was never fetched and is older than **30 days** (`INBOX_TTL_DAYS`), or
- `first_fetched_at` is older than **60 minutes** (`POST_FETCH_TTL_MINUTES`).

`first_fetched_at` is stamped idempotently on the first `GET /chat/inbox` (a re-poll won't reset it), so a delivered-but-undeleted message is purged ~1 hour after delivery instead of lingering for the full 30 days — reducing forensic exposure if the device is lost between fetch and explicit `DELETE`.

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

---

## Cascade Delete Behaviour

All child records are removed when the parent `User` is deleted:

```mermaid
graph TD
    U["users row deleted"] --> B["public_bundles row deleted (CASCADE)"]
    U --> O["one_time_keys rows deleted (CASCADE)"]
    U --> M["messages rows deleted (CASCADE) where recipient_id = user"]
```

---

## Alembic Migrations

Schema changes are version-controlled with Alembic.

| Version | Description |
|---------|-------------|
| `001_initial_schema` | Initial schema — users, public_bundles, one_time_keys, messages |
| `002_fix_id_autoincrement` | Fixed autoincrement on `id` columns for SQLite compatibility |
| `003_add_signing_key` | Added `signing_key` column to `public_bundles` |
| `004_reset_data` | Reset all user data + ensure `signing_key` exists |
| `005_username_lower_index` | Functional lowercase index on `users.username` |
| `006_otk_unique_constraint` | `UNIQUE(user_id, key_id)` on `one_time_keys` |
| `007_messages_inbox_index` | Composite index `messages(recipient_id, timestamp)` |
| `008_messages_first_fetched_at` | Added `messages.first_fetched_at` for the post-fetch TTL |

```bash
alembic upgrade head            # apply all pending migrations
alembic revision --autogenerate -m "add column X"   # scaffold a new migration
alembic downgrade -1            # roll back one step
```

On Render, migrations run automatically before the server starts.

---

## Switching to PostgreSQL

Change only `DATABASE_URL`:

```env
DATABASE_URL=postgresql+asyncpg://user:password@host:5432/trustgram
```

The `asyncpg` driver is already in `requirements.txt`. No ORM code changes needed.

---

## Related Pages

- [API Reference](API-Reference) — how endpoints read/write these tables
- [Architecture](Architecture) — where the database sits in the system
- [Security Model](Security-Model) — the inbox TTL and metadata-minimal logging
- [Deployment](Deployment) — production database and migration setup
