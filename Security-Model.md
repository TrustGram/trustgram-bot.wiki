# Security Model

This page describes how `trustgram-bot` achieves its zero-trust security posture: how users are authenticated, how the server validates requests, and why it cannot read messages even if fully compromised.

---

## Security Guarantee

```mermaid
graph TD
    A["User sends message"] --> B["trustgram-crypto\nencrypts in browser"]
    B --> C["Ciphertext only\ncrosses the wire"]
    C --> D["trustgram-bot\nstores opaque blob"]

    D -->|"even if compromised"| E["Server cannot decrypt:\nno private key\nno plaintext ever transmitted"]

    style E fill:#7f1d1d,color:#fff
```

The server's security guarantee is **structural**, not policy-based: it is architecturally incapable of reading message content because it never possesses the keys required to decrypt ciphertext.

---

## Authentication: Telegram `initData`

Every API request (except `GET /health`) must carry a **Telegram Mini App `initData`** string in the `X-Init-Data` HTTP header.

When a user opens a Telegram Mini App, Telegram signs a data string containing the user's identity and passes it to the Mini App's JavaScript. The Mini App forwards this string to the server as the `X-Init-Data` header.

### `initData` Structure

The `initData` value is a URL-encoded query string. Example (decoded for readability):

```text
auth_date=1700000000
chat_instance=-99999
user={"id":123456789,"first_name":"Alice","username":"alice"}
hash=<HMAC-SHA256 computed by Telegram>
```

---

## HMAC Validation Algorithm

The server validates the `initData` signature following the [official Telegram specification](https://core.telegram.org/bots/webapps#validating-data-received-via-the-mini-app).

```mermaid
flowchart TD
    A["Received X-Init-Data header"] --> B["URL-decode → parse query string"]
    B --> C["Extract and remove 'hash' field"]
    C --> D{hash field present?}
    D -->|No| E["HTTP 403\nMissing hash in initData"]
    D -->|Yes| F["Sort remaining fields lexicographically\nJoin with '\\n' → data_check_string"]
    F --> G["secret_key = HMAC-SHA256('WebAppData', bot_token)"]
    G --> H["computed_hash = HMAC-SHA256(secret_key, data_check_string)"]
    H --> I{"hmac.compare_digest\n(computed_hash, received_hash)"}
    I -->|Mismatch| J["HTTP 403\nInvalid initData signature"]
    I -->|Match| K["Extract 'user' JSON field"]
    K --> L{user field present?}
    L -->|No| M["HTTP 403\nNo user payload in initData"]
    L -->|Yes| N["Return parsed user dict\n→ injected as route dependency"]

    style E fill:#7f1d1d,color:#fff
    style J fill:#7f1d1d,color:#fff
    style M fill:#7f1d1d,color:#fff
    style N fill:#2d6a4f,color:#fff
```

### Why Two-Stage HMAC?

The `secret_key` is not the raw `bot_token`. Telegram derives it as:

```text
secret_key = HMAC-SHA256(key="WebAppData", message=bot_token)
```

This prevents the `bot_token` from being used directly in the HMAC, adding an extra layer of indirection and ensuring the signature scheme is specific to the Mini App context.

### Constant-Time Comparison

The final hash comparison uses `hmac.compare_digest()` (Python stdlib), which runs in constant time regardless of where the strings differ. This prevents **timing attacks** where an attacker could infer the correct hash byte-by-byte by measuring response times.

### Replay Protection (`auth_date`)

A valid signature is not enough — the server also checks the `auth_date` field. Requests whose `auth_date` is older than `INIT_DATA_MAX_AGE_SECONDS` (default 24h), or implausibly far in the future (> 5 min), are rejected with `403 — initData expired`. Telegram refreshes `initData` on every Mini App open, so this bounds the window in which a leaked `initData` (e.g. from logs or a browser extension) could be replayed.

---

## FastAPI Dependency Injection

Authentication is implemented as a FastAPI **dependency**:

```python
async def get_current_user(
    x_init_data: str | None = Header(None, alias="X-Init-Data"),
) -> dict:
    ...
```

Every protected route declares this dependency:

```python
@router.get("/inbox")
async def get_inbox(user: dict = Depends(get_current_user), ...):
    telegram_id: int = user["id"]
    ...
```

This means:

- Authentication logic lives in exactly **one place**.
- Routes cannot accidentally skip auth — they must explicitly declare the dependency.
- The `user` dict is available to all route logic without additional lookups.

---

## Zero-Trust Architecture

The term **zero-trust** here means the server is designed to be safe even if fully compromised.

```mermaid
graph LR
    subgraph Server["trustgram-bot (can be compromised)"]
        STORE["Stores:\n• Public key bundles\n• Encrypted blobs\n• Telegram user IDs"]
        NEVER["Never has:\n• Private keys\n• Plaintext messages\n• Decryption capability"]
    end

    subgraph Client["User's browser (trusted)"]
        PRIV["Private keys\n(IndexedDB, extractable:false)"]
        PLAIN["Plaintext messages\n(only in memory during use)"]
    end

    STORE -.->|"even with DB dump"| SAFE["Attacker learns nothing\nabout message content"]
    style SAFE fill:#2d6a4f,color:#fff
    style NEVER fill:#1e3a5f,color:#fff
```

### What an Attacker Gains from a Full Server Compromise

| Data exposed | Impact |
| -------------- | -------- |
| `users` table | Telegram IDs and usernames (public information anyway) |
| `public_bundles` table | Public keys (public by design — must be shareable) |
| `one_time_keys` table | Unused public OTKs (again, public) |
| `messages` table | Opaque ciphertext blobs — **unreadable without the recipient's private key** |

---

## Additional Protections

### Ownership Check on Message Delete

`DELETE /api/v1/chat/message/{id}` verifies that the caller is the **recipient** of the message before deleting it:

```python
if not msg or msg.recipient_id != telegram_id:
    raise HTTPException(status_code=404, detail="Message not found")
```

A `404` is returned (not `403`) to avoid leaking information about message existence. Unauthorized attempts are logged at `debug` only, so prod logs never accumulate a who-tried-to-delete-whose-message graph.

### Signed Pre-Key Signature Verification

The server is a relay, but it does verify one cryptographic property: that a signed pre-key is actually signed by the user's long-term **signing key**. `verify_spk_signature` (`app/core/spk_verify.py`) converts the WebCrypto raw `r‖s` signature to DER and validates it as P-256 ECDSA.

- `POST /keys/register` verifies against the `signing_key` in the request.
- `PUT /keys/spk` verifies against the `signing_key` **already stored** — so only a client holding the matching private signing key can rotate a pre-key. An attacker who hijacks a session token cannot push their own pre-key.

Receivers independently re-verify; server-side rejection is defence-in-depth that keeps the OTK pool and storage clean.

### Rate Limiting

Implemented with **SlowAPI**, enforced per-route via `@limiter.limit(...)`. Representative limits: `register` 20/hour, key fetch 20/minute, `spk`/`otk` 10/hour, `send` 60/minute, `inbox` 120/minute, `delete` 300/minute, `feedback` 5/minute. Exceeding a limit returns `429`. Counters live in `RATE_LIMIT_STORAGE_URI` (in-memory by default; Redis for multi-worker). This bounds key-exhaustion (draining OTKs by repeated bundle fetches) and inbox-flooding attacks.

### Inbox TTL — Bounding Forensic Exposure

Stored ciphertext is unreadable, but the server still minimises how long it holds blobs. A background sweeper purges a message when it is older than 30 days if never fetched, **or** 60 minutes after its first inbox delivery (`first_fetched_at`). See [Database Schema](Database-Schema#messages). This limits the data recoverable from a disk image taken between delivery and the recipient's explicit `DELETE`.

### Metadata-Minimal Logging

`POST /chat/send` logs only `"Message relayed"` — it never writes the `(sender, recipient)` pair anywhere. The communication graph is exactly what a disk-level adversary would want, so it is deliberately kept out of logs.

### Webhook Authentication

When `TELEGRAM_WEBHOOK_SECRET` is set, the `/webhook` route rejects any delivery whose `X-Telegram-Bot-Api-Secret-Token` header doesn't match — returning `404` so the route looks non-existent. The bad-token warning is throttled so sustained scanning can't flood logs.

### Feedback Privacy

`POST /feedback` relays bug reports to the admin chat and **persists nothing**. By contract it carries only what the user typed plus client metadata (version, platform) — never message content or key material. The report is sent as plain text (no `parse_mode`), so user-supplied text cannot inject markup.

### HTTPS Only

All production traffic runs over TLS — enforced by Render. The `X-Init-Data` header (which functions as a bearer token) is never transmitted in plaintext.

---

## Related Pages

- [Architecture](Architecture) — request authentication flow diagram
- [Cryptography](Cryptography) — why the server cannot decrypt even in theory
- [API Reference](API-Reference) — which endpoints require auth
- [Configuration Reference](Configuration-Reference) — Environment variables configuration
