# Project Overview

TrustGram is an **end-to-end encrypted messenger built on top of Telegram**. It uses Telegram as the delivery transport and address book while all encryption happens entirely in the user's browser — the server is structurally incapable of reading messages.

---

## The Three Repositories

The project is split across three repositories with strict separation of concerns:

```mermaid
graph LR
    UI["trustgram-ui\n(Telegram Mini App)\nCloudflare Pages"]
    BOT["trustgram-bot\n(Key Server + Relay)\nRender"]
    CRYPTO["trustgram-crypto\n(Crypto Engine)\nCloudflare Pages"]

    UI -->|"loads via SRI"| CRYPTO
    UI -->|"HTTPS API calls"| BOT
    CRYPTO -->|"encrypts/decrypts\nin browser"| UI
```

| Repository | Role | Hosting |
| ---------- | ---- | ------- |
| [trustgram-ui](https://github.com/TrustGram/trustgram-ui) | Telegram Mini App (frontend UI) | Cloudflare Pages |
| **[trustgram-bot](https://github.com/TrustGram/trustgram-bot)** | **Bot + Key Server + Message Relay (this repo)** | **Render** |
| [trustgram-crypto](https://github.com/TrustGram/trustgram-crypto) | Cryptographic engine (`crypto.js`) | Cloudflare Pages |

---

## What trustgram-bot Does

`trustgram-bot` has three distinct responsibilities.

### 1. Zero-Trust Key Server (X3DH)

Stores and distributes **public** cryptographic bundles so two users can establish an encrypted session without being online simultaneously (the X3DH pre-key scheme):

- Accepts an initial bundle upload: identity key + signed pre-key + signature + one-time pre-keys.
- Hands out one-time pre-keys **one at a time** (consumed and deleted on first use).
- Supports key rotation — a user can re-upload a bundle at any time.

### 2. Encrypted Message Relay (Inbox)

Provides a **store-and-forward** mailbox for encrypted payloads:

- Receives opaque ciphertext blobs from senders and queues them for recipients.
- Returns pending messages when recipients poll their inbox.
- Deletes messages from the server once the client acknowledges successful decryption.

### 3. Telegram Bot Interface

- Displays a **menu button** in the Telegram chat UI so users can tap to open the Mini App.
- Receives Telegram updates via a **webhook**.
- Will send real-time **push notifications** when a new message arrives (planned).

---

## What trustgram-bot Does NOT Do

| What | Why |
| ----- | ----- |
| Read message content | Payloads are opaque ciphertext — the server has no decryption key |
| Store private keys | Private keys never leave the user's browser |
| Authenticate users independently | Identity comes from Telegram — the server only verifies Telegram's HMAC |
| Perform key agreement | X3DH computation happens in `trustgram-crypto` on the client |

---

## End-to-End Message Flow

```mermaid
sequenceDiagram
    participant Alice as Alice (browser)
    participant Crypto as trustgram-crypto
    participant Server as trustgram-bot
    participant Bob as Bob (browser)

    Alice->>Crypto: Plaintext message
    Crypto->>Crypto: AES-256-GCM encrypt
    Crypto->>Server: POST /api/v1/chat/send (ciphertext only)
    Server->>Server: Store in Bob's inbox
    Note over Server: Server never sees plaintext

    Bob->>Server: GET /api/v1/chat/inbox
    Server-->>Bob: Encrypted blob
    Bob->>Crypto: Decrypt locally
    Crypto-->>Bob: Plaintext message
    Bob->>Server: DELETE /api/v1/chat/message/{id}
    Server->>Server: Discard ciphertext
```

---

## Key Design Principles

- **Zero-trust to the server** — Even a compromised server cannot read messages.
- **Keys never leave the device** — Private keys are stored in the browser's IndexedDB with `extractable: false`.
- **Transparent cryptography** — The crypto engine is a single auditable file, loaded via SRI hash.
- **Minimal user effort** — Encryption is invisible; users just chat.

---

## Related Documentation

- [Architecture](Architecture) — component diagram and interaction model
- [Cryptography](Cryptography) — the full cryptographic protocol
- [Security Model](Security-Model) — how authentication and zero-trust work
- [API Reference](API-Reference) — all HTTP endpoints
