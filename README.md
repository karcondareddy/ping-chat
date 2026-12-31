# ping_ — end-to-end encrypted chat

A small, self-hosted messenger where **the server only ever relays scrambled messages it cannot read**.
Keys are created in your browser; the server stores ciphertext, never plaintext.

**Live:** [chat.karconda.com](https://chat.karconda.com) · **Author:** Sai Harshith Reddy Karconda ([karconda.com](https://karconda.com))

> **Source code is private** — available to recruiters and reviewers on request: [contact@karconda.com](mailto:contact@karconda.com).
>
> Student portfolio project built for learning applied cryptography, real-time systems and deployment.
> Not a commercial product and not independently audited — see [Limitations](#limitations).

---

## Screenshots

Interface v2, shown with sample data.

![Chat on desktop](screenshots/chat.png)

![Sign-in page with the live encryption demo](screenshots/sign-in.png)

| Chat list (phone) | Conversation (phone) | Safety-number verification |
|---|---|---|
| ![Chat list on a phone](screenshots/phone-list.png) | ![Conversation on a phone](screenshots/phone-chat.png) | ![Verify a contact](screenshots/phone-verify.png) |

---

## Features

**Messaging**
- 1:1 direct messages and groups, all end-to-end encrypted
- Encrypted file sharing (chunked, per recipient)
- Delivery and read receipts (✓✓), typing indicator — both can be switched off
- Delete for me / delete for everyone, message history with paging
- Offline delivery with automatic retry, no duplicates
- Public lobby (clearly marked as *not* encrypted)

**Security & privacy**
- Safety-number verification (compare 12 blocks out-of-band), key-change warnings that pause the chat
- Block / unblock; strangers are capped until you reply, and people you block see you as offline
- Online status, typing and receipts visible only to people you've replied to or share a group with; hidden mode
- Sign-ins are tied to one browser, so a copied session token doesn't work elsewhere
- Password strength check + breach check (Have I Been Pwned, k-anonymity — only a 5-character hash prefix is sent)
- Replay protection, reflection-proof ciphertexts (see below)

**Groups**
- See who can read a group before you first write in it, and again whenever someone joins
- Owner tools: remove members, change or remove the group password, delete the group for everyone
- Ownership passes on automatically when the owner leaves; join/leave notices for everyone

**Admin console** (behind Cloudflare Zero Trust, separate short-lived sessions)
- Live stats, online users, accounts, storage per user, audit log
- Kick (signs the user out everywhere), ban, delete account, close sign-ups, announcements

**Interface**
- Light "Envelope" design: grey paper, navy ink and a cobalt accent; a crosshatch marks anything that is sealed
- Sign-in page demo that encrypts what you type with real AES-GCM, in your own tab
- On phones, the chat list and the conversation are separate screens, and the back gesture works
- Responsive down to small phones, keyboard accessible, no third-party scripts

---

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser (web/)"]
        UI["UI · app.js"]
        KS["Keys + encryption<br/>WebCrypto, IndexedDB"]
    end
    subgraph CF["Cloudflare"]
        Pages["Pages<br/>static site + security headers"]
        Proxy["Proxy (TLS)<br/>wss.karconda.com:8443"]
    end
    subgraph VM["Ubuntu VM"]
        Srv["server.py<br/>asyncio WebSocket relay"]
        DB[("SQLite (WAL)<br/>ciphertext only")]
    end
    UI -- "HTTPS" --> Pages
    UI -- "WebSocket (TLS)" --> Proxy -- "TLS · origin certificate" --> Srv --> DB
```

| Part | Tech | Notes |
|---|---|---|
| Web client | Vanilla JS, WebCrypto, IndexedDB | No framework, no build step, no third-party scripts; strict CSP |
| Server | Python 3 · `asyncio` · `websockets` · `aiosqlite` · `argon2-cffi` | Single process, ~3,800 lines |
| Storage | SQLite in WAL mode | Ciphertext, public keys, encrypted key backups, hashed sessions |
| Hosting | Cloudflare Pages + Cloudflare proxy, Ubuntu VM, systemd | Firewall allows only Cloudflare IPs to reach port 8443; the server runs as its own account without sudo |

---

## How the encryption works

1. **Identity key** — on first sign-in the browser generates an **X25519** key pair. The private key is
   stored as a **non-extractable** WebCrypto key in IndexedDB: page code can use it, but can't read its bytes.
2. **Per-conversation key** — two users' keys are combined with **ECDH**, then **HKDF-SHA-256** derives an
   **AES-256-GCM** key. Each message gets a fresh random 96-bit nonce.
3. **Direction binding** — every ciphertext carries additional authenticated data
   `ping-aad-v1|<sender public key>><recipient public key>`, so a message you sent can't be bounced back
   to you as if the other person wrote it.
4. **Groups** — no shared group key: each message is encrypted separately for every member (pairwise fan-out).
5. **Replay protection** — each message carries a random id and timestamp *inside* the encryption;
   re-delivered ciphertexts are recognised and dropped.
6. **Verification** — a **safety number** derived from both public keys lets two people confirm, over
   another channel, that nobody swapped a key. Key changes are flagged and pause the chat until reviewed.

**Passwords never leave the browser.**
- Sign-in sends `PBKDF2-SHA-256(password, per-account salt, 300,000 iterations)`; the server stores only an
  **Argon2id** hash of that value.
- To use the account on another device, the private key is backed up to the server encrypted with
  **AES-GCM** under a key from `PBKDF2-SHA-256(password, 600,000 iterations)`.
- Reconnects use random session tokens; the server stores only their SHA-256 hash. Each use also needs a proof
  (HMAC over a fresh server challenge) made with a non-extractable key that stays in that browser.

---

## Threat model

| The server **cannot** | The server **can** see / do |
|---|---|
| Read private or group messages and files | Usernames, who talks to whom, when, and message sizes; everything in the public lobby |
| Change a message without detection | Group names and members, block lists, read status, IP addresses (basic logs) |
| Replay or reflect old messages unnoticed | Delay, drop or withhold messages |
| Learn passwords | Offer a fake public key — **detectable** with safety numbers |
| Unlock the key backup without the password | Add someone to a group — **visible** as a join notice, and you're asked before writing to them |

---

## Engineering highlights

- **Security work done in rounds** — production audit, then fixes for authentication (derived login secrets,
  hashed session tokens, scoped admin sessions), ciphertext reflection (AAD binding), key storage
  (non-extractable keys), replay protection, abuse limits (rate limits, bans, stranger caps, blocking),
  and sessions bound to one browser.
- **Tested end to end** — server unit tests plus real-browser tests (Playwright) covering encryption,
  reconnects, groups, admin actions, and a visual audit of 136 screens on desktop and phone.
- **Deployed and operated** — Cloudflare Pages + proxy, origin certificates, firewall limited to Cloudflare,
  locked-down systemd service, strict Content-Security-Policy, self-hosted fonts, pinned and checksummed Python
  packages, nightly backups, and an installer that backs up first and rolls back if the new version won't start.

---

## Limitations

Honest list of what this project does **not** do (yet):

- **No forward secrecy** — static identity keys; a stolen private key plus password could decrypt past messages.
  A Signal-style ratchet would fix this.
- **Metadata is visible** to the server (who, when, how big).
- **Group membership is server-controlled** — join notices make changes visible, but they aren't cryptographically signed.
- **No account recovery** — forgetting the password means losing the encryption key (by design).
- **Not audited** — built for learning; don't rely on it for anything sensitive.

## Future work

Forward secrecy (prekeys / Double Ratchet) · signed group membership · message padding ·
installable PWA with notifications · reply/reactions · voice and video calls (WebRTC).

---

## Tech stack

**Client:** JavaScript (no framework), WebCrypto (X25519, HKDF, AES-GCM, PBKDF2), IndexedDB, CSS
**Server:** Python 3, asyncio, websockets, SQLite (aiosqlite), Argon2id
**Infrastructure:** Cloudflare Pages, Cloudflare proxy + origin certificate, Ubuntu VM, systemd, ufw

---

## Contact

Sai Harshith Reddy Karconda · [karconda.com](https://karconda.com) · [contact@karconda.com](mailto:contact@karconda.com)

© 2026 Sai Harshith Reddy Karconda. All rights reserved. This repository contains documentation only.
