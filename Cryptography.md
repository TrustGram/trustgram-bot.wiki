# Cryptography

This page documents the cryptographic protocols used by TrustGram. All cryptographic operations happen **exclusively in the user's browser** — `trustgram-bot` (this repo) is a blind relay that stores and forwards public keys and opaque ciphertext.

---

## Algorithm Stack

| Purpose | Algorithm | Standard |
| --- | --- | --- |
| Key exchange | ECDH P-256 | NIST SP 800-56A |
| Session establishment | X3DH (Extended Triple Diffie-Hellman) | Signal Protocol |
| Key derivation | HKDF with SHA-256 | RFC 5869 |
| Symmetric encryption | AES-256-GCM | NIST FIPS 197 |
| Forward secrecy | Double Ratchet Algorithm | Signal Protocol |
| Key storage | IndexedDB + `extractable: false` | Web Crypto API |
| Peer verification | Safety Numbers (SHA-256 fingerprint) | Signal-inspired |
| Server auth | HMAC-SHA256 (Telegram `initData`) | Telegram spec |

All client-side cryptography uses only the browser's built-in **Web Crypto API** — no third-party crypto library is needed or trusted.

---

## X3DH Session Establishment

X3DH allows Alice to start an encrypted conversation with Bob **without Bob being online**.

### Key Types

```mermaid
graph LR
    subgraph Bob_Keys["Bob's Key Material"]
        IK["Identity Key (IK)\nLong-term ECDH P-256\nstored in IndexedDB"]
        SPK["Signed Pre-Key (SPK)\nMedium-term ECDH P-256\nrotated periodically"]
        SIG["SPK Signature\nIK signs SPK\nproves ownership"]
        OTK["One-Time Pre-Key (OTK)\nShort-term ECDH P-256\nconsumed once per session"]
    end

    IK -->|"signs"| SIG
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

## Double Ratchet (Forward Secrecy)

After the initial X3DH session, every message is encrypted with a **unique key** derived by advancing the ratchet. Old keys are deleted immediately after use.

```mermaid
graph LR
    K0["Master Secret\n(from X3DH)"]
    K1["Key₁"]
    K2["Key₂"]
    K3["Key₃"]
    DH1["New DH exchange\n→ new master secret"]
    K4["Key₄"]

    K0 -->|"HKDF"| K1
    K1 -->|"AES-GCM encrypt msg₁\nthen delete K1"| M1["Ciphertext₁"]
    K1 -->|"HKDF"| K2
    K2 -->|"AES-GCM encrypt msg₂\nthen delete K2"| M2["Ciphertext₂"]
    K2 -->|"HKDF"| K3
    K3 -->|"AES-GCM encrypt msg₃\nthen delete K3"| M3["Ciphertext₃"]
    K3 --> DH1
    DH1 -->|"HKDF"| K4
```

### Properties

- **Forward secrecy** — Compromising the current key gives no information about past messages (their keys have been deleted).
- **Break-in recovery** — The next Diffie-Hellman exchange after a compromise produces a fresh, unrelated chain of keys.

---

## AES-256-GCM Encryption

Each message is encrypted with:

- **Algorithm:** AES-256-GCM (authenticated encryption with associated data — AEAD)
- **Key size:** 256 bits
- **Nonce:** 96 bits, randomly generated per message
- **Authentication tag:** 128 bits (ensures ciphertext integrity)

Any tampering with the ciphertext is detected by the GCM authentication tag before decryption is attempted.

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

## Safety Numbers

Users can verify they are communicating with the right person by comparing **Safety Numbers** out-of-band (voice call, in person, etc.).

```javascript
const fingerprint = SHA-256(sort([myPublicKey, theirPublicKey]).join(""))
// Displayed as groups: "1234 5678 9012 3456 ..."
```

If both parties' Safety Numbers match, no man-in-the-middle attack is occurring — the server did not substitute keys.

---

## Code Auditability and SRI

All cryptographic code lives in `trustgram-crypto` — a **single isolated JavaScript file** with:

- Zero external dependencies.
- Only browser built-in Web Crypto API calls.
- Full readability via browser DevTools (F12 → Sources).

Integrity is enforced via **Subresource Integrity (SRI)**:

```html
<script
  src="https://trustgram-crypto.pages.dev/crypto.js"
  integrity="sha384-<hash-of-file>"
  crossorigin="anonymous">
</script>
```

The browser will refuse to execute `crypto.js` if the file content does not match the declared hash — preventing supply chain attacks where the CDN serves malicious code.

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
