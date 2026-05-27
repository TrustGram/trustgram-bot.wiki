# Cryptography

This page documents the cryptographic protocols used by TrustGram. All cryptographic operations happen **exclusively in the user's browser** — `trustgram-bot` (this repo) is a blind relay that stores and forwards public keys and opaque ciphertext.

---

## Algorithm Stack

| Purpose | Algorithm | Standard |
| --- | --- | --- |
| Key exchange | ECDH P-256 | NIST SP 800-56A |
| Initial session | X3DH (Extended Triple Diffie-Hellman) | Signal Protocol |
| Ongoing session | Double Ratchet (persisted per-contact state) | Signal Protocol |
| Pre-key signing | ECDSA P-256 (separate signing key) | NIST FIPS 186 |
| Key derivation | HKDF with SHA-256 | RFC 5869 |
| Symmetric encryption | AES-256-GCM | NIST FIPS 197 |
| Traffic-analysis defence | Bucket padding (`TGP1` framed plaintext) | — |
| Key storage | IndexedDB + `extractable: false` | Web Crypto API |
| Peer verification | Safety Numbers + TOFU pinning (SHA-256 fingerprint) | Signal-inspired |
| Server auth | HMAC-SHA256 (Telegram `initData`) | Telegram spec |

All client-side cryptography uses only the browser's built-in **Web Crypto API** — no third-party crypto library is needed or trusted. The full protocol implementation lives in [`trustgram-crypto`](https://github.com/TrustGram/trustgram-crypto/wiki); this page is a high-level overview.

---

## X3DH Session Establishment

X3DH allows Alice to start an encrypted conversation with Bob **without Bob being online**.

### Key Types

Note that the **identity key** (ECDH, for key agreement) and the **signing key** (ECDSA, for signatures) are two distinct long-term keys. The signing key — not the identity key — signs the pre-key.

```mermaid
graph LR
    subgraph Bob_Keys["Bob's Key Material"]
        IK["Identity Key (IK)\nLong-term ECDH P-256\nkey agreement"]
        SGN["Signing Key\nLong-term ECDSA P-256\ntrust anchor"]
        SPK["Signed Pre-Key (SPK)\nMedium-term ECDH P-256\nrotated ~weekly"]
        SIG["SPK Signature\nSigning Key signs SPK\nproves ownership"]
        OTK["One-Time Pre-Key (OTK)\nShort-term ECDH P-256\nconsumed once per session"]
    end

    SGN -->|"signs"| SIG
    SIG -->|"verifies"| SPK
```

### Session Initiation Flow

```mermaid
sequenceDiagram
    participant Alice as Alice (browser)
    participant Server as trustgram-bot
    participant Bob as Bob (browser)

    Note over Bob: On first launch
    Bob->>Server: POST /api/v1/keys/register (IK, SPK, Sig, OTKs)
    Server->>Server: Store bundle in public_bundles + one_time_keys

    Note over Alice: Starting a session with Bob
    Alice->>Server: GET /api/v1/keys/{bob_telegram_id}
    Server-->>Alice: Bundle (IK_B, SPK_B, Sig, OTK_B)
    Server->>Server: DELETE OTK_B from pool (consumed)

    Alice->>Alice: Verify Sig proves IK_B signed SPK_B
    Alice->>Alice: Generate ephemeral key EK_A
    Alice->>Alice: Compute 4 ECDH operations
    Note right of Alice: DH1 = ECDH(IK_A, SPK_B)<br/>DH2 = ECDH(EK_A, IK_B)<br/>DH3 = ECDH(EK_A, SPK_B)<br/>DH4 = ECDH(EK_A, OTK_B)
    Alice->>Alice: master_secret = HKDF(DH1 || DH2 || DH3 || DH4)

    Note over Alice: Session established — Bob offline throughout
    Alice->>Server: POST /api/v1/chat/send (ciphertext + EK_A + OTK_B.key_id)

    Note over Bob: When Bob comes online
    Bob->>Server: GET /api/v1/chat/inbox
    Server-->>Bob: Encrypted message + EK_A + OTK_B.key_id
    Bob->>Bob: Compute same 4 ECDH operations
    Bob->>Bob: Derive same master_secret via HKDF
    Bob->>Bob: Decrypt message
```

---

## HKDF Key Derivation

After the ECDH operations produce raw shared secrets, HKDF transforms them into usable symmetric keys:

```mermaid
graph TD
    DH["DH1 || DH2 || DH3 || DH4\n(concatenated ECDH outputs)"]
    HKDF["HKDF-SHA256"]
    ENC["AES-256 Encryption Key"]
    AUTH["Authentication Key"]
    NEXT["Next Ratchet Key"]

    DH --> HKDF
    HKDF --> ENC
    HKDF --> AUTH
    HKDF --> NEXT
```

HKDF provides **key separation** — even though all keys derive from the same secret, they are cryptographically independent.

---

## Double Ratchet — Forward Secrecy & Break-In Recovery

X3DH only establishes the **first** shared secret. From there the conversation runs on the **Double Ratchet**: each contact has persistent ratchet state (root key, sending/receiving chain keys, DH ratchet keypair) saved per-contact in IndexedDB (`ratchetStore`).

```mermaid
graph LR
    X3DH["X3DH master_secret"] --> ROOT["Root key"]
    ROOT --> CK1["Chain key → msg key 1"]
    ROOT --> CK2["Chain key → msg key 2"]
    CK1 -. "DH ratchet step on reply" .-> ROOT2["New root key"]
    ROOT2 --> CK3["Chain key → msg key 3"]
```

### Properties

- **Forward secrecy** — every message gets a unique message key derived from a ratcheting chain key. Compromising one message key reveals nothing about earlier ones.
- **Break-in recovery (future secrecy)** — a DH ratchet step on each reply introduces fresh entropy, so an attacker who steals current state loses the ability to read messages once the ratchet turns.
- **Out-of-order delivery** — skipped message keys are cached so messages arriving out of order still decrypt. The cache is bounded (max 500 skipped keys) to prevent unbounded memory growth from a malicious gap.
- **OTK consumption** — the server deletes the OTK on fetch; the sender consumes it for the initial X3DH only.
- **No-OTK fallback** — if Bob's OTK pool is empty, the initial X3DH uses 3 DH operations instead of 4 (no DH4); messaging continues uninterrupted.

### Pre-Key Rotation Recovery

When Bob rotates his signed pre-key, in-flight messages encrypted to the *old* pre-key must still decrypt. Bob retains recently retired pre-keys (`oldSignedPreKeys`); on an incoming initial message his client tries the current pre-key, then each retired one (`acceptSessionAndDecryptFirstMessage`). See the [crypto wiki](https://github.com/TrustGram/trustgram-crypto/wiki/Cryptography).

---

## AES-256-GCM Encryption

Each message is encrypted with:

- **Algorithm:** AES-256-GCM (authenticated encryption with associated data — AEAD)
- **Key size:** 256 bits
- **Nonce:** 96 bits, randomly generated per message
- **Authentication tag:** 128 bits (ensures ciphertext integrity)

Any tampering with the ciphertext is detected by the GCM authentication tag before decryption is attempted.

### Bucket Padding (Traffic-Analysis Defence)

Before encryption, the plaintext is wrapped in a `TGP1`-magic frame and padded up to the next size bucket (256 B → … → 1 MiB), so ciphertext length leaks only a coarse bucket rather than the exact message size. On decrypt the padding is stripped; if the magic prefix is absent (a pre-upgrade message) the buffer is returned as-is for wire compatibility. This is why `encrypted_payload` is capped at **2 MiB** server-side rather than 1 MiB.

---

## Key Storage

Private keys are stored using the Web Crypto API with `extractable: false`:

```javascript
const keyPair = await crypto.subtle.generateKey(
    { name: "ECDH", namedCurve: "P-256" },
    false,           // extractable: false — key cannot be exported from browser
    ["deriveKey"]
);
```

With `extractable: false`, the raw key bytes **cannot be accessed by JavaScript** — not by the application code, not by browser extensions, not by DevTools. The key exists only as an opaque object inside the browser's crypto subsystem and is stored in IndexedDB.

---

## Safety Numbers & TOFU Pinning

Users can verify they are communicating with the right person by comparing **Safety Numbers** out-of-band (voice call, in person, etc.). The fingerprint is a SHA-256 over both parties' long-term keys, displayed as grouped digits ("1234 5678 9012 …").

If both parties' Safety Numbers match, no man-in-the-middle attack is occurring — the server did not substitute keys.

On top of manual verification, the client does **Trust On First Use (TOFU)** pinning. The first time a contact's fingerprint is seen it is pinned in IndexedDB. If a later bundle fetch yields a *different* fingerprint, the client raises a **key-change alert** (red modal) and refuses to silently continue — the user must explicitly trust the new key, which also resets the ratchet. This catches a malicious server swapping keys mid-conversation, even for users who never manually compare Safety Numbers.

> TOFU pinning needs the full bundle (including the signing key), so it engages on the first outgoing send or when the user opens Safety Numbers — inbound-only messages don't carry enough to compute the full fingerprint.

---

## Code Auditability and SRI

All cryptographic code lives in `trustgram-crypto` — a TypeScript module with zero external dependencies, using only the browser's built-in Web Crypto API. It is bundled directly into `trustgram-ui` at build time (not loaded from a CDN).

Integrity is enforced via **Subresource Integrity (SRI)** injected into `dist/index.html` at build time by `scripts/inject-sri.js`:

```html
<script type="module"
  src="/assets/index-[hash].js"
  integrity="sha256-<hash-of-bundle>"
  crossorigin="anonymous">
</script>
```

The browser will refuse to execute the bundle if its content does not match the declared hash. Users can verify the deployed build against the GitHub source using the **Verify build** option in the app menu (⋮ → Verify build).

Source code: [trustgram-crypto on GitHub](https://github.com/TrustGram/trustgram-crypto) — also directly accessible from the app via ⋮ → Encryption source code.

---

## What the Server Knows vs. What It Cannot Know

```mermaid
graph TD
    subgraph Server_Knows["trustgram-bot CAN see"]
        PUB["Public key bundles\n(public by design)"]
        META["Message metadata\n(sender ID, recipient ID, timestamp)"]
        CIPHER["Opaque ciphertext\n(encrypted_payload column)"]
    end

    subgraph Server_Cannot["trustgram-bot CANNOT see"]
        PRIV["Private keys\n(never transmitted)"]
        PLAIN["Plaintext message content\n(encrypted before sending)"]
        SESSION["Session keys\n(derived locally, never uploaded)"]
    end

    style Server_Cannot fill:#1e3a5f,color:#fff
```

---

## Related Pages

- [Security Model](Security-Model) — server-side authentication and zero-trust design
- [Architecture](Architecture) — where encryption fits in the system flow
- [Project Overview](Project-Overview) — end-to-end message lifecycle
