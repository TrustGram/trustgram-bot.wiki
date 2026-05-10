# Roadmap

This page tracks planned features, improvements, and known limitations of `trustgram-bot`. It is updated as the project evolves.

> **Status key:**
> ✅ Done · 🚧 In Progress · 📋 Planned · 💡 Under Consideration

---

## Current Status (MVP)

The MVP is a functional **Zero-Trust Key Server and Encrypted Message Relay** with:

- ✅ X3DH public key bundle management (register, fetch, rotate, refill OTKs)
- ✅ Encrypted message relay with store-and-forward inbox
- ✅ Telegram Mini App menu button integration
- ✅ Telegram `initData` HMAC authentication
- ✅ PostgreSQL production database with async driver (asyncpg)
- ✅ Alembic schema migrations (version-controlled)
- ✅ Docker containerization with Docker Compose
- ✅ CI/CD pipelines (GitHub Actions: lint, test, release, version bump)
- ✅ Full automated test suite (unit + integration, 98% coverage)
- ✅ Render hosting with automatic deployment from `main`
- ✅ FastAPI interactive docs (Swagger UI + ReDoc)
- ✅ Telegram authentication integration

---

## Roadmap Overview

```mermaid
gantt
    dateFormat  YYYY-MM
    title trustgram-bot Roadmap
    section MVP (done)
        Key Server (X3DH)           :done, 2025-04, 2025-05
        Message Relay               :done, 2025-04, 2025-05
        Telegram Auth               :done, 2025-04, 2025-05
        Test Suite                  :done, 2025-04, 2025-05
    section v0.2
        Push Notifications          :active, 2025-05, 2025-06
        Rate Limiting               :2025-05, 2025-06
        OTK Low-Level Alerts        :2025-05, 2025-06
    section v0.3
        PostgreSQL Migration        :2025-06, 2025-07
        Alembic Migrations          :2025-06, 2025-07
        Render Autoscaling          :2025-06, 2025-07
    section v1.0
        Key Expiry & Rotation Policy :2025-07, 2025-09
        Message TTL                 :2025-07, 2025-09
        Admin Dashboard             :2025-08, 2025-09
```

---

## v0.2 — Notifications & Protection

### 📋 Telegram Push Notifications

When Alice sends a message to Bob, the bot should proactively notify Bob via Telegram so he knows to open the Mini App.

**Implementation sketch:**

```python
# In chat.py — POST /chat/send
# TODO: after storing the message, send a Telegram notification:
await bot.send_message(
    chat_id=body.recipient_id,
    text="📨 You have a new encrypted message in TrustGram.",
)
```

**Considerations:**

- The bot can only message users who have started it (`/start` or opening the Mini App).
- Notification text must never reveal sender identity or message content.
- Requires the `bot` instance to be accessible inside the route (dependency injection via `app.state`).

### 📋 Rate Limiting

Protection against:

- **Key exhaustion attacks** — draining Bob's one-time pre-key pool by repeatedly calling `GET /api/v1/keys/{id}`.
- **Inbox flooding** — sending unlimited messages to a victim.

Implementation options:

- FastAPI middleware using [`slowapi`](https://github.com/laurentS/slowapi) (per-user rate limits keyed on `telegram_id`).
- Render edge rate limiting (simpler but less granular).

### 📋 OTK Low-Level Alerts

When Bob's one-time pre-key pool drops below a threshold (e.g. fewer than 5 remaining), the server should alert the Mini App so it can proactively refill.

**Options:**

- Include `otk_count` in the `GET /keys/{id}` response.
- Add a `GET /api/v1/keys/status` endpoint that returns the caller's pool size.

---

## v0.3 — Production Hardening

### ✅ PostgreSQL Migration

Replaced SQLite with PostgreSQL via `asyncpg` driver:

- `asyncpg` added to `requirements.txt`.
- `DATABASE_URL` supports both SQLite (dev) and PostgreSQL (prod).
- No ORM code changes required.

### ✅ Alembic Schema Migrations

Replaced `init_db()` (`create_all`) with Alembic migrations:

- Version-controlled schema changes in `alembic/versions/`.
- Safe forward and rollback migrations.
- Auto-runs before server start via Docker `CMD`.

### ✅ Docker Containerization

- `Dockerfile` with non-root user, cached dependency layer.
- `docker-compose.yml` with PostgreSQL + bridge network.
- `render.yaml` Blueprint for infrastructure-as-code.

### ✅ CI/CD Pipelines

- GitHub Actions: lint (Ruff) + test (pytest) + coverage gate (90%).
- Release pipeline: auto-tag, changelog, GitHub Release on PR merge to main.
- Version bump: auto-increment patch on develop after release.

### 📋 Render Autoscaling

Upgrade the Render service from Free to a paid tier with:

- Multiple instances (horizontal scaling).
- Persistent disk or external PostgreSQL (SQLite is not suitable for multi-instance).
- Health check integration with Render's load balancer.

---

## v1.0 — Security Hardening

### 📋 Key Expiry and Rotation Policy

- Enforce a maximum age for signed pre-keys (e.g. rotate every 7 days).
- Server-side tracking of `signed_pre_key` upload timestamp.
- Reject bundles with an expired signed pre-key in `GET /keys/{id}`.

### 📋 Message TTL (Time-to-Live)

- Automatically delete messages that have been sitting in an inbox for more than N days.
- Prevents unbounded inbox growth for users who never come back online.
- Configurable via environment variable: `MESSAGE_TTL_DAYS`.

### 📋 Admin Dashboard / Monitoring

- Prometheus metrics endpoint (`/metrics`) for:
  - Active users count.
  - Inbox depth distribution.
  - OTK pool sizes.
  - Request latency percentiles.
- Integration with Render's monitoring or an external tool (Grafana Cloud, Datadog).

---

## 💡 Under Consideration

| Feature | Notes |
| ------- | ----- |
| Group chats | Requires multi-party key agreement (Sender Keys protocol) — significant complexity |
| Message search | Requires server-side search over encrypted data — fundamentally incompatible with zero-trust |
| Web Push Notifications | Browser push API as an alternative to Telegram notifications |
| Key transparency log | Append-only public log of key uploads to detect MITM key substitution |
| WebSocket inbox | Real-time inbox via WebSocket instead of polling — reduces latency |

---

## How to Contribute

1. Pick a **📋 Planned** item from this page.
2. Open a GitHub Issue to discuss scope and approach.
3. Branch from `main`, implement, and write tests.
4. Open a Pull Request referencing the issue.
5. Update this Roadmap page and the relevant wiki pages.

---

## Related Pages

- [Architecture](Architecture) — current system design
- [API Reference](API-Reference) — current endpoint documentation
- [Security Model](Security-Model) — security considerations for new features
- [Development Guide](Development-Guide) — how to add new endpoints
