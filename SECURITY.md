# Security

Hypha encrypts your notes and syncs them directly between your own devices. If
that is going to be worth anything, the failures have to be findable and
reportable. This page is how.

## Reporting a vulnerability

**krst@riseup.net**

Please report privately first, and give a reasonable window before disclosing.
There is no bug bounty — this is one person's project — but every report gets a
reply and credit in the changelog unless you would rather not have it.

Useful in a report:

- what an attacker gets, and what they need to have or to be in order to get it;
- steps to reproduce, or the reasoning if it is a design flaw rather than a bug;
- the version, and which platform.

**Do not attach a backup file or a vault to a report.** A backup is not an
encrypted file — see below.

## What Hypha claims, and what it does not

Claiming precisely matters more here than claiming strongly.

**What is protected**

- **Vault content is encrypted at rest and in transit.** Vault data lives in a
  keyed SQLCipher database (`better-sqlite3-multiple-ciphers` on desktop,
  `sqlite3mc` on iOS) with content chunks sealed using XChaCha20-Poly1305 AEAD
  with context-bound associated data (scope, epoch, author, and item id).
  Attachments are encrypted at rest and content-addressed by ciphertext hash;
  files over 4 MiB are split into 1 MiB encrypted chunks.
- **Hybrid post-quantum key confidentiality (X-Wing: ML-KEM-768 + X25519).**
  Every vault read key wrap, pairing discovery secret, and hosted subscription
  key uses the X-Wing hybrid KEM (`draft-connolly-cfrg-xwing-kem` via
  `libsodium-wrappers-sumo`), combining ML-KEM-768 with X25519 and binding key
  wraps to the recipient and membership log context. Recorded ciphertext and
  key handovers therefore resist "harvest now, decrypt later" attacks even if
  classical discrete-log cryptography is later broken, provided either
  ML-KEM-768 or X25519 holds.
- **Signed membership and verified pairing.** Vault membership (`admin`,
  `writer`, `reader`) is governed by a hash-linked, Ed25519-signed log. Pairing
  uses commitment + typed 6-digit SAS verification across live Noise, short
  code, and offline QR carriers, and removing a device rotates the vault's read
  key so revoked devices cannot decrypt future epochs.
- **End-to-end encrypted sync and strictly blind relays.** Devices sync directly
  over a `Noise_XX` handshake, or through an optional self-hosted or hosted
  relay. The relay never holds vault read keys and encrypts its own stored
  metadata per scope with a local `0600` key; wake pushes carry no note
  content.
- **Process/host isolation for vault keys on both desktop and iOS.** On desktop,
  each unlocked vault's engine, database, and keys live in a dedicated Vault
  Host utility process rather than the renderer window. On iOS, vault keys,
  encrypted databases, S3 publishing, and native pairing/trust prompts run in
  the native iOS host outside the WebView.
- **On-device search by meaning with no network access.** Semantic search runs
  locally through `llama.cpp` and a bundled Granite GGUF model compiled without
  networking support.
- **There is no account, and no telemetry, analytics or crash reporting of
  hypha's own.** Two historical/optional exceptions are on record: ONNX
  Runtime's engine telemetry shipped on in 0.99.25–0.99.30 (off since 0.99.31;
  on Windows it reported through Windows event tracing until 0.99.46; ONNX
  Runtime was removed permanently in 0.99.47), and the optional hosted beta
  relay/enrolment service sees your public sync key, route tags, byte volumes,
  and IP address. Everything else that leaves a device is a feature you turned
  on or an action you took; the known-limitations page lists them.

**What is not protected, and you should assume is readable**

- **Classical signature and transport-metadata boundaries (post-quantum scope).**
  X-Wing protects **confidentiality** of vault keys and payloads against
  harvest-now-decrypt-later quantum adversaries, but **Ed25519 signatures**
  (membership log and authority verification) and **`Noise_XX` (X25519)
  transport encryption** remain classical. A future cryptographically relevant
  quantum computer could forge active signatures in real time or decrypt
  recorded `Noise_XX` transport framing (packet sizes, timing, and peer routing
  metadata), though the inner X-Wing key wraps and 256-bit XChaCha20-Poly1305
  content encryption keep vault payloads confidential.
- **Local metadata and search indices while unlocked.** Vault names sit in the
  clear in the local registry (so the OS share sheet and widgets can list them).
  Inside the keyed vault database, the full-text search index and embedding
  index cover plaintext while the vault is unlocked; both are cleared when the
  vault locks and again on startup of a locked vault (after a crash or
  force-quit, a stale copy remains in the keyed database until the next launch).
- **A backup file** carries the encrypted vault export and should be treated as
  sensitive even though its contents are sealed. `docs/BACKUP-CONFIDENTIALITY.md`
  gives the full accounting.
- **Traffic and relay metadata.** A relay or network observer can see connection
  timing, byte volumes, IP addresses, and (on a relay) opaque scope/route tags
  and device public keys. On a LAN, discovery announces a vault discovery tag,
  device public key, and port.
- **Anyone with your unlocked device, or your 24-word recovery key.** Whoever
  holds your 24-word recovery key can recover admin access to the vault,
  including removing lost or stolen devices and rotating keys.
- **Anything that can run code inside an unlocked UI window (renderer/WebView
  XSS).** Although vault keys live in the desktop Vault Host process and the
  native iOS host rather than the renderer/WebView, a script running inside an
  unlocked window can still call the vault API to read notes while the vault is
  unlocked. Disabling Touch ID / Face ID unlock in Settings requires biometric
  confirmation on macOS and iOS so a page script cannot silently disarm lock
  protection. Synced note content is treated as untrusted input (external images
  are not fetched without consent; embeds cannot open windows or take
  permissions).

**What has not been established**

- **The cryptography has not been independently audited.** It is built from
  standard, well-regarded primitives (`libsodium-wrappers-sumo`: X-Wing
  ML-KEM-768 + X25519, Ed25519, XChaCha20-Poly1305, ChaCha20-Poly1305,
  BLAKE2b-256, Argon2id; `Noise_XX`) rather than invented ones, and that is a
  much weaker statement than "audited". Nobody outside this project has reviewed
  how they are composed. The trust core (`packages/hypha-sync/src/{crypto-verify,sign,keys,trust}.ts`)
  is intentionally kept under 2,000 lines for auditability and has undergone
  internal security and post-quantum hardening reviews, including an earlier
  internal audit on 2026-08-25 (`docs/history/SECURITY-AUDIT-2026-08-25.md`);
  do not read "standard primitives" as "independently audited".
- **Where sync has been run end to end.** Macs and iPhones have synced over the
  LAN, the DHT, and a relay, and two Macs on one LAN and across the internet.

## Passphrases and recovery

Every Hypha 1.0 vault has a **24-word paper recovery key** generated when the
vault is created (and replaceable by an admin under Settings → Security). The 24
words derive a per-vault recovery principal (Ed25519 + X-Wing) that lets you
recover access on a new or existing device, mark lost or stolen devices for
removal, or trigger remote erase of a removed device's copy.

There is **no server-side recovery** — no reset link, no support account, and no
escrow. If you lose all of your devices and also lose the 24-word recovery key,
your notes are unrecoverable by anyone including the author. This is the
intended behaviour and the direct cost of having no server.

Keep the 24-word recovery key written down somewhere you will still have it in a
year, and keep your own backups of anything you cannot lose.

## Scope

In scope: anything that reads note contents without authorization, anything that
lets a device sync into a vault it was not paired with or bypass membership/role
enforcement, anything that writes plaintext where the design says ciphertext,
any bypass of the X-Wing key-wrap or SAS verification guarantees, and anything
that lets a web page or another app reach the native bridges.

Out of scope: an attacker who already has your unlocked device or 24-word
recovery key; the documented plaintext/metadata and classical signature/transport
boundaries listed above; and anything that requires physical access to a machine
that is already compromised.
