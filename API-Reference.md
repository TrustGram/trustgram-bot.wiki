# API Reference

Base URL (local): `http://127.0.0.1:8000`

Base URL (production): `https://trustgram-bot.onrender.com`

All endpoints under `/api/v1/` require a valid `X-Init-Data` header containing the Telegram Mini App `initData` string. See [Security Model](Security-Model) for how it is validated.

Interactive documentation is available at `/docs` (Swagger UI) and `/redoc` (ReDoc). On production both are gated behind the `X-Docs-Key` header (see [Configuration Reference](Configuration-Reference)).

Every route is rate-limited per client; exceeding a limit returns `429 Too Many Requests`. Limits are noted on each endpoint.

---

## Endpoint Map

```mermaid
graph LR
    subgraph Meta
        HEALTH["GET /health"]
    end

    subgraph Auth["Auth — /api/v1/auth"]
        ME["GET /me"]
    end

    subgraph Keys["Key Management — /api/v1/keys"]
        REGISTER["POST /register"]
        GETBUNDLE["GET /{telegram_id}"]
        GETBYUSER["GET /by-username/{username}"]
        OTKCOUNT["GET /otk/count"]
        SPK["PUT /spk"]
        OTK["POST /otk"]
    end

    subgraph Chat["Messaging — /api/v1/chat"]
        SEND["POST /send"]
        INBOX["GET /inbox"]
        DELETE["DELETE /message/{id}"]
    end

    subgraph Feedback["Feedback — /api/v1/feedback"]
        FB["POST /feedback"]
    end
```

---

## Meta

### `GET /health`

Liveness probe for Render / load-balancers. No authentication required.

**Response `200 OK`:**

```json
{
  "status": "ok",
  "service": "TrustGram",
  "version": "1.2.3"
}
```

`version` is read from the `VERSION` file at startup.

---

## Auth — `/api/v1/auth`

### `GET /api/v1/auth/me`

Returns the Telegram user data extracted from the `X-Init-Data` header. Useful for verifying the authentication pipeline is working.

**Headers:**

| Header        | Required | Description                         |
|---------------|----------|-------------------------------------|
| `X-Init-Data` | ✅       | Telegram Mini App `initData` string |

**Response `200 OK`:**

```json
{
  "id": 123456789,
  "first_name": "Alice",
  "last_name": "Smith",
  "username": "alice",
  "language_code": "en"
}
```

---

## Key Management — `/api/v1/keys`

Key management endpoints implement the server side of the **X3DH (Extended Triple Diffie-Hellman)** pre-key scheme. See [Cryptography](Cryptography) for protocol details.

A bundle has two distinct keys:

- **`identity_key`** — the long-term ECDH P-256 public key, used in X3DH key agreement.
- **`signing_key`** — the long-term ECDSA P-256 public key, the trust anchor that signs the signed pre-key. It is uploaded at registration and never rotates.

### `POST /api/v1/keys/register`

Upload (or rotate) the caller's public key bundle. Returns `201 Created`. **Rate limit: 20/hour.**

If the user already has a bundle on the server, it is **replaced** (key rotation). All one-time pre-keys from the prior registration are **deleted** and replaced with the ones in this request — old OTKs are no longer valid once the bundle rotates.

The server **verifies the signed-pre-key signature** against `signing_key` before storing anything. A bundle with a bad signature is rejected with `400` and nothing is persisted.

**Headers:**

| Header        | Required | Description                  |
|---------------|----------|------------------------------|
| `X-Init-Data` | ✅       | Telegram Mini App `initData` |

**Request body:**

```json
{
  "identity_key": "<base64 ECDH P-256 public key>",
  "signing_key": "<base64 ECDSA P-256 public key>",
  "signed_pre_key": "<base64 ECDH P-256 signed pre-key>",
  "signature": "<base64 ECDSA signature of signed_pre_key>",
  "one_time_keys": [
    { "key_id": "otk-1", "public_key": "<base64>" },
    { "key_id": "otk-2", "public_key": "<base64>" }
  ]
}
```

`one_time_keys` may be an empty array `[]` (max 100 per request).

**Response `201 Created`:**

```json
{ "ok": true, "detail": "Bundle registered" }
```

**Response `400 Bad Request`** — invalid SPK signature, or a username longer than 32 chars in `initData`:

```json
{ "detail": "Invalid SPK signature" }
```

---

### `GET /api/v1/keys/{telegram_id}`

Fetch the public bundle for any registered user. Used by Alice before initiating an X3DH session with Bob. **Rate limit: 20/minute.**

**One-time pre-key consumption:** If OTKs are available in the pool, exactly **one** is returned and **deleted** from the server, so each OTK is used at most once.

**Headers:**

| Header        | Required | Description                  |
|---------------|----------|------------------------------|
| `X-Init-Data` | ✅       | Telegram Mini App `initData` |

**Path parameter:**

| Parameter     | Type  | Description               |
|---------------|-------|---------------------------|
| `telegram_id` | `int` | Target user's Telegram ID |

**Response `200 OK`:**

```json
{
  "telegram_id": 987654321,
  "telegram_username": "bob",
  "identity_key": "<base64>",
  "signing_key": "<base64>",
  "signed_pre_key": "<base64>",
  "signature": "<base64>",
  "one_time_key": {
    "key_id": "otk-1",
    "public_key": "<base64>"
  }
}
```

`one_time_key` is `null` when the pool is exhausted — the client must still be able to establish a session using only the signed pre-key. `telegram_username` is `null` if the user has none.

**Response `404 Not Found`:**

```json
{ "detail": "User has no registered bundle" }
```

---

### `GET /api/v1/keys/by-username/{username}`

Fetch the public bundle for a registered user by their Telegram username. Case-insensitive, `@` prefix optional. Internally resolves the username to a `telegram_id` and returns the same payload as `GET /{telegram_id}` (including OTK consumption). **Rate limit: 20/minute.**

**Path parameter:**

| Parameter  | Type     | Description                                   |
|------------|----------|-----------------------------------------------|
| `username` | `string` | Telegram username, with or without `@` prefix |

**Response `200 OK`:** same shape as `GET /{telegram_id}`

**Response `404 Not Found`:**

```json
{ "detail": "User not found" }
```

> The user must have registered their bundle at least once via `POST /keys/register` for this endpoint to return a result.

---

### `GET /api/v1/keys/otk/count`

Return how many one-time pre-keys the **caller** still has in the server pool. The client polls this to decide when to replenish. **Rate limit: 30/minute.**

**Response `200 OK`:**

```json
{ "count": 18 }
```

---

### `PUT /api/v1/keys/spk`

Rotate the caller's signed pre-key **without** touching identity key, signing key, or OTKs. **Rate limit: 10/hour.**

The new signed pre-key must be signed by the **same long-term signing key** already on file. The server verifies the signature against the stored `signing_key`; a client without the matching private signing key cannot rotate.

**Request body:**

```json
{
  "signed_pre_key": "<base64 ECDH P-256 public key>",
  "signature": "<base64 ECDSA signature>"
}
```

**Response `200 OK`:**

```json
{ "ok": true, "detail": "SPK updated" }
```

**Response `400 Bad Request`** — signature does not verify against the stored signing key:

```json
{ "detail": "Invalid SPK signature" }
```

**Response `404 Not Found`** — caller has no bundle yet:

```json
{ "detail": "No bundle registered for this user" }
```

---

### `POST /api/v1/keys/otk`

Replenish the caller's one-time pre-key pool. The client calls this when `GET /otk/count` reports a low value (the server never proactively notifies the client). New keys are **appended** to the pool. **Rate limit: 10/hour.**

**Request body:**

```json
{
  "one_time_keys": [
    { "key_id": "otk-10", "public_key": "<base64>" },
    { "key_id": "otk-11", "public_key": "<base64>" }
  ]
}
```

At least one key is required; at most 100 per request.

**Response `200 OK`:**

```json
{ "ok": true, "detail": "Added 2 one-time keys" }
```

**Response `409 Conflict`** — a `key_id` collides with one already in the pool:

```json
{ "detail": "Duplicate OTK key_id" }
```

---

## Messaging — `/api/v1/chat`

The messaging endpoints implement a **store-and-forward inbox**. The server is a blind relay — `encrypted_payload` is opaque ciphertext that it never inspects.

### `POST /api/v1/chat/send`

Deliver an encrypted message blob to a recipient's inbox. Returns `201 Created`. **Rate limit: 60/minute.**

A Telegram push notification is sent to the recipient, **throttled to at most once per minute per (sender, recipient) pair** so rapid follow-up messages don't spam. Notification failures (e.g. the recipient never started the bot) never fail the send.

**Request body:**

```json
{
  "recipient_id": 987654321,
  "encrypted_payload": "<base64 AES-256-GCM ciphertext, ≤ 2 MiB>"
}
```

`encrypted_payload` is capped at 2 MiB to leave headroom for the crypto layer's bucket padding (see [crypto wiki](https://github.com/TrustGram/trustgram-crypto/wiki)).

**Response `201 Created`:**

```json
{ "ok": true, "detail": "Message delivered to inbox" }
```

---

### `GET /api/v1/chat/inbox`

Fetch all encrypted messages waiting in the **caller's** inbox, ordered oldest-first. **Rate limit: 120/minute.**

The first fetch stamps each message's `first_fetched_at` timestamp (idempotently — a re-poll does not reset it). This starts a short post-delivery TTL so delivered-but-undeleted messages are swept ~1 hour later instead of lingering for the full 30-day inbox TTL. See [Database Schema](Database-Schema).

**Response `200 OK`:**

```json
{
  "messages": [
    {
      "id": 42,
      "sender_id": 123456789,
      "sender_username": "alice",
      "encrypted_payload": "<base64>",
      "timestamp": "2025-05-09T08:00:00.000Z"
    }
  ]
}
```

`sender_username` is `null` if the sender has no Telegram username or has not registered. An empty inbox returns `{ "messages": [] }`.

---

### `DELETE /api/v1/chat/message/{message_id}`

Acknowledge that a message has been successfully decrypted on the client, and instruct the server to delete it. **Rate limit: 300/minute.**

**Path parameter:**

| Parameter    | Type  | Description                |
|--------------|-------|----------------------------|
| `message_id` | `int` | ID from the inbox response |

**Response `200 OK`:**

```json
{ "ok": true, "detail": "Message deleted" }
```

**Response `404 Not Found`** — message does not exist **or** belongs to a different user:

```json
{ "detail": "Message not found" }
```

> Security: the server checks `message.recipient_id == caller.telegram_id` before deleting. Unauthorized attempts return the same `404` so existence is not leaked.

---

## Feedback — `/api/v1/feedback`

### `POST /api/v1/feedback`

Submit a bug report. The server relays it as a plain-text message to the configured admin chat (`ADMIN_CHAT_ID`) via the bot and **persists nothing**. **Rate limit: 5/minute.**

Privacy: the report carries only what the user typed plus client metadata. No message content and no key material ever reach this endpoint.

**Request body:**

```json
{
  "category": "crypto",
  "message": "Decryption fails after I change my PIN",
  "app_version": "a1b2c3d4e5f6",
  "platform": "android"
}
```

| Field         | Required | Limit       | Notes                                            |
|---------------|----------|-------------|--------------------------------------------------|
| `category`    | ✅       | ≤ 32 chars  | Free-form tag (UI uses `crypto`/`ui`/`delivery`/`other`) |
| `message`     | ✅       | ≤ 2000 chars| The user's description                           |
| `app_version` | ➖       | ≤ 64 chars  | Build commit hash from the client                |
| `platform`    | ➖       | ≤ 64 chars  | `tg.platform` (android/ios/web/desktop)          |

**Response `201 Created`:**

```json
{ "ok": true, "detail": "Feedback received" }
```

**Response `503 Service Unavailable`** — `ADMIN_CHAT_ID` is not configured on the server:

```json
{ "detail": "Feedback channel is not configured" }
```

**Response `502 Bad Gateway`** — Telegram refused delivery (e.g. the admin chat never started the bot):

```json
{ "detail": "Could not deliver feedback" }
```

---

## Error Responses

| Status                     | When                                                             |
|----------------------------|------------------------------------------------------------------|
| `400 Bad Request`          | Invalid SPK signature, or oversized username                     |
| `403 Forbidden`            | Missing, tampered, expired, or invalid `X-Init-Data`             |
| `404 Not Found`            | Resource not found or owned by another user                      |
| `409 Conflict`             | Duplicate OTK `key_id` on refill                                 |
| `422 Unprocessable Entity` | Request body fails Pydantic validation (size limits, types)      |
| `429 Too Many Requests`    | Per-route rate limit exceeded                                    |
| `502 Bad Gateway`          | Feedback could not be delivered to the admin chat                |
| `503 Service Unavailable`  | Feedback endpoint hit while `ADMIN_CHAT_ID` is unset             |

All error responses follow FastAPI's standard format:

```json
{ "detail": "<human-readable message>" }
```

---

## Authentication Flow Summary

```mermaid
sequenceDiagram
    participant C as Client (Mini App)
    participant TG as Telegram
    participant S as trustgram-bot

    TG-->>C: initData (signed by Telegram, refreshed each open)
    C->>S: API request + X-Init-Data: <initData>
    S->>S: HMAC-SHA256 verify initData
    S->>S: Reject if older than init_data_max_age_seconds
    S->>S: Extract user.id from initData
    S-->>C: Response (authenticated as user.id)
```

---

## Related Pages

- [Security Model](Security-Model) — how `X-Init-Data` is validated
- [Database Schema](Database-Schema) — what each endpoint reads/writes
- [Cryptography](Cryptography) — why the payloads are opaque
- [Configuration Reference](Configuration-Reference) — env vars including `ADMIN_CHAT_ID`
- [Testing Guide](Testing-Guide) — how to test endpoints locally
