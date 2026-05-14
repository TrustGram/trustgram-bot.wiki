# API Reference

Base URL (local): `http://127.0.0.1:8000`

Base URL (production): `https://trustgram-bot.onrender.com`

All endpoints under `/api/v1/` require a valid `X-Init-Data` header containing the Telegram Mini App `initData` string.

Interactive documentation is available at `/docs` (Swagger UI) and `/redoc` (ReDoc).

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
        OTK["POST /otk"]
    end

    subgraph Chat["Messaging — /api/v1/chat"]
        SEND["POST /send"]
        INBOX["GET /inbox"]
        DELETE["DELETE /message/{id}"]
    end

    subgraph Session["Session Requests — /api/v1/session"]
        SINIT["POST /init"]
        SPENDING["GET /pending"]
        SACCEPT["POST /accept"]
        SDECLINE["POST /decline"]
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
  "service": "TrustGram"
}
```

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

### `POST /api/v1/keys/register`

Upload (or rotate) the caller's public key bundle. Returns `201 Created`.

If the user already has a bundle on the server, it is **replaced** (key rotation). Existing one-time pre-keys from a prior registration are **not** removed; new ones are appended.

**Headers:**

| Header        | Required | Description                  |
|---------------|----------|------------------------------|
| `X-Init-Data` | ✅       | Telegram Mini App `initData` |

**Request body:**

```json
{
  "identity_key": "<base64-encoded ECDH P-256 public key>",
  "signed_pre_key": "<base64-encoded ECDH P-256 signed pre-key>",
  "signature": "<base64-encoded signature of signed_pre_key>",
  "one_time_keys": [
    { "key_id": "otk-1", "public_key": "<base64>" },
    { "key_id": "otk-2", "public_key": "<base64>" }
  ]
}
```

`one_time_keys` may be an empty array `[]`.

**Response `201 Created`:**

```json
{ "ok": true, "detail": "Bundle registered" }
```

---

### `GET /api/v1/keys/{telegram_id}`

Fetch the public bundle for any registered user. Used by Alice before initiating an X3DH session with Bob.

**One-time pre-key consumption:** If OTKs are available in the pool, exactly **one** is returned in the response and **deleted** from the server. This ensures each OTK is used at most once.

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
  "identity_key": "<base64>",
  "signed_pre_key": "<base64>",
  "signature": "<base64>",
  "one_time_key": {
    "key_id": "otk-1",
    "public_key": "<base64>"
  }
}
```

`one_time_key` is `null` when the pool is exhausted. The client must still be able to establish a session using only the signed pre-key.

**Response `404 Not Found`:**

```json
{ "detail": "User has no registered bundle" }
```

---

### `GET /api/v1/keys/by-username/{username}`

Fetch the public bundle for a registered user by their Telegram username. Case-insensitive, `@` prefix is optional.

**Headers:**

| Header        | Required | Description                  |
|---------------|----------|------------------------------|
| `X-Init-Data` | ✅       | Telegram Mini App `initData` |

**Path parameter:**

| Parameter  | Type     | Description                                   |
|------------|----------|-----------------------------------------------|
| `username` | `string` | Telegram username, with or without `@` prefix |

**Response `200 OK`:** same as `GET /{telegram_id}`

**Response `404 Not Found`:**

```json
{ "detail": "User not found" }
```

> Note: The user must have registered their key bundle at least once via `POST /keys/register` for this endpoint to return a result.

---

### `POST /api/v1/keys/otk`

Replenish the caller's one-time pre-key pool. The client should call this when its local OTK counter runs low (the server never proactively notifies the client).

**Headers:**

| Header        | Required | Description                  |
|---------------|----------|------------------------------|
| `X-Init-Data` | ✅       | Telegram Mini App `initData` |

**Request body:**

```json
{
  "one_time_keys": [
    { "key_id": "otk-10", "public_key": "<base64>" },
    { "key_id": "otk-11", "public_key": "<base64>" }
  ]
}
```

At least one key is required (`min_length=1`).

**Response `200 OK`:**

```json
{ "ok": true, "detail": "Added 2 one-time keys" }
```

---

## Messaging — `/api/v1/chat`

The messaging endpoints implement a **store-and-forward inbox**. The server is a blind relay — `encrypted_payload` is opaque ciphertext that it never inspects.

### `POST /api/v1/chat/send`

Deliver an encrypted message blob to a recipient's inbox. Returns `201 Created`.

**Headers:**

| Header        | Required | Description                  |
|---------------|----------|------------------------------|
| `X-Init-Data` | ✅       | Telegram Mini App `initData` |

**Request body:**

```json
{
  "recipient_id": 987654321,
  "encrypted_payload": "<base64-encoded AES-256-GCM ciphertext>"
}
```

**Response `201 Created`:**

```json
{ "ok": true, "detail": "Message delivered to inbox" }
```

---

### `GET /api/v1/chat/inbox`

Fetch all encrypted messages waiting in the **caller's** inbox, ordered oldest-first.

**Headers:**

| Header        | Required | Description                  |
|---------------|----------|------------------------------|
| `X-Init-Data` | ✅       | Telegram Mini App `initData` |

**Response `200 OK`:**

```json
{
  "messages": [
    {
      "id": 42,
      "sender_id": 123456789,
      "sender_username": "alice",
      "encrypted_payload": "<base64>",
      "timestamp": "2025-05-09T08:00:00Z"
    }
  ]
}
```

`sender_username` is `null` if the sender has no Telegram username or has not registered.

An empty inbox returns `{ "messages": [] }`.

---

### `DELETE /api/v1/chat/message/{message_id}`

Acknowledge that a message has been successfully decrypted on the client, and instruct the server to delete it.

**Headers:**

| Header        | Required | Description                  |
|---------------|----------|------------------------------|
| `X-Init-Data` | ✅       | Telegram Mini App `initData` |

**Path parameter:**

| Parameter    | Type  | Description                |
|--------------|-------|----------------------------|
| `message_id` | `int` | ID from the inbox response |

**Response `200 OK`:**

```json
{ "ok": true, "detail": "Message deleted" }
```

**Response `404 Not Found`** — if the message does not exist or belongs to a different user:

```json
{ "detail": "Message not found" }
```

> Security: The server checks that `message.recipient_id == caller.telegram_id` before deleting. A user cannot delete another user's messages.

---

## Session Requests — `/api/v1/session`

Session request endpoints manage chat initiation flow. Alice sends a request; Bob polls for it and accepts or declines. The encrypted `session_accepted` signal is delivered via the regular inbox.

### `POST /api/v1/session/init`

Create a chat initiation request for another user. Sends a Telegram bot notification to the recipient. Returns `201 Created`.

**Request body:**

```json
{ "to_id": 987654321 }
```

**Response `201 Created`:**

```json
{ "ok": true, "detail": "Session request sent" }
```

---

### `GET /api/v1/session/pending`

Return all incoming pending session requests for the caller.

**Response `200 OK`:**

```json
{
  "requests": [
    {
      "from_id": 123456789,
      "from_username": "alice",
      "created_at": "2025-05-14T10:00:00Z"
    }
  ]
}
```

---

### `POST /api/v1/session/accept`

Delete the pending request (acceptance is signalled separately via an encrypted `session_accepted` message in the inbox).

**Request body:**

```json
{ "from_id": 123456789 }
```

**Response `200 OK`:**

```json
{ "ok": true, "detail": "Session accepted" }
```

---

### `POST /api/v1/session/decline`

Delete the pending request without notifying the requester.

**Request body:**

```json
{ "from_id": 123456789 }
```

**Response `200 OK`:**

```json
{ "ok": true, "detail": "Session declined" }
```

---

## Dev Utilities

### `POST /dev/reset-db`

**Only available when `DEBUG=true`.** Drops and recreates all database tables. Used for local development when the schema needs a clean slate.

> ⚠️ Never enable `DEBUG=true` in production — this endpoint has no auth and destroys all data.

**Response `200 OK`:**

```json
{ "ok": true, "detail": "Database reset" }
```

---

## Error Responses

| Status                     | When                                         |
|----------------------------|----------------------------------------------|
| `403 Forbidden`            | Missing, tampered, or invalid `X-Init-Data`  |
| `404 Not Found`            | Resource not found or owned by another user  |
| `422 Unprocessable Entity` | Request body fails Pydantic validation       |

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

    TG-->>C: initData (signed by Telegram)
    C->>S: API request + X-Init-Data: <initData>
    S->>S: HMAC-SHA256 verify initData
    S->>S: Extract user.id from initData
    S-->>C: Response (authenticated as user.id)
```

---

## Related Pages

- [Security Model](Security-Model) — how `X-Init-Data` is validated
- [Database Schema](Database-Schema) — what each endpoint reads/writes
- [Cryptography](Cryptography) — why the payloads are opaque
- [Testing Guide](Testing-Guide) — how to test endpoints locally
