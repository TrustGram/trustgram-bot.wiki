# Roadmap

This page tracks planned features, improvements, and known limitations of `trustgram-bot`. It is updated as the project evolves.

> **Status key:**
> ✅ Done · 🚧 In Progress · 📋 Planned · 💡 Under Consideration

---

## Current Status (MVP)

The MVP is a functional **Zero-Trust Key Server and Encrypted Message Relay** with:

- ✅ X3DH public key bundle management (register, fetch, rotate, refill OTKs)
- ✅ Server-side signed-pre-key signature verification (register + rotate)
- ✅ Encrypted message relay with store-and-forward inbox
- ✅ Throttled Telegram push notifications on new message
- ✅ Per-route rate limiting (SlowAPI)
- ✅ OTK pool count endpoint (`GET /keys/otk/count`)
- ✅ Dual-TTL message cleanup (30-day inbox + 60-min post-fetch)
- ✅ Bug-report relay endpoint (`POST /feedback` → admin chat)
- ✅ Telegram Mini App menu button integration
- ✅ Telegram `initData` HMAC authentication + `auth_date` replay window
- ✅ Authenticated Telegram webhook (secret-token header)
- ✅ Docs access gating (`X-Docs-Key`) on production
- ✅ PostgreSQL production database with async driver (asyncpg)
- ✅ Alembic schema migrations (version-controlled, 001–008)
- ✅ Docker containerization with Docker Compose
- ✅ CI/CD pipelines (GitHub Actions: lint, test, release, version bump)
- ✅ Full automated test suite (unit + integration, 121 tests, ~99% coverage)
- ✅ Render hosting with automatic deployment from `main`
- ✅ FastAPI interactive docs (Swagger UI + ReDoc)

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

### ✅ Telegram Push Notifications

When Alice sends a message, the bot pushes a content-free notification to the recipient (`chat.py`, `POST /chat/send`). Delivery is throttled to **once per minute per (sender, recipient) pair** so rapid follow-ups don't spam, and `TelegramForbiddenError` (recipient never started the bot) is swallowed so the send never fails.

### ✅ Rate Limiting

Implemented with [`slowapi`](https://github.com/laurentS/slowapi), enforced per-route via `@limiter.limit(...)`. Counters live in `RATE_LIMIT_STORAGE_URI` (in-memory by default, Redis for multi-worker). Bounds both key-exhaustion (repeated bundle fetches) and inbox-flooding.

### ✅ OTK Low-Level Alerts

`GET /api/v1/keys/otk/count` returns the caller's remaining pool size. The client polls it and refills when it drops below its threshold (currently 10).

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

### ✅ Signed Pre-Key Rotation

- The client rotates its signed pre-key roughly weekly via `PUT /keys/spk`, retaining recently retired pre-keys so in-flight messages still decrypt.
- The server verifies each rotation's signature against the stored long-term signing key — only the legitimate client can rotate.
- 📋 *Still planned:* server-side rejection of an over-age signed pre-key at fetch time.

### ✅ Message TTL (Time-to-Live)

- A background sweeper (`app/core/cleanup.py`) deletes messages older than 30 days if never fetched, **or** 60 minutes after first delivery (`first_fetched_at`).
- Bounds inbox growth for absent users and limits forensic exposure after delivery.
- TTLs are module constants (`INBOX_TTL_DAYS`, `POST_FETCH_TTL_MINUTES`).

### ✅ Client-Side Hardening (delivered in `trustgram-ui` / `trustgram-crypto`)

- TOFU fingerprint pinning with key-change alerts.
- Bucket padding of plaintext (traffic-analysis defence).
- PIN lock with a failed-attempt cooldown ladder and 4/6-digit option.
- Encrypted backups with PBKDF2-600k and per-export random salt.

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
