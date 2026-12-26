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

**Do not attach a backup file or a vault to a report.** Even though vault content
inside a backup is encrypted, the file still contains cleartext structural
metadata — see below.

## What Hypha claims, and what it does not

Claiming precisely matters more here than claiming strongly.

**What is protected**

- **Vault content is encrypted at rest and in transit.** Vault data lives in
  SQLCipher-encrypted databases (`truth.sqlite`, `projection.sqlite`, and
  `local.sqlite` via `better-sqlite3-multiple-ciphers` on desktop and
  `sqlite3mc` on iOS) with all synced content chunks sealed using
  XChaCha20-Poly1305 AEAD bound to scope, epoch, author, and item id.
  Attachments live inside `truth.sqlite` as sealed manifests and ≤ 1 MiB
  encrypted chunks addressed by ciphertext digest.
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
  relay. The relay never holds vault read keys, encrypts each scope's stored
  database with a per-scope SQLCipher key derived from its local `0600`
  `relay.key`, and sends constant, content-free wake alerts for push.
- **Process/host isolation for vault keys on both desktop and iOS.** On desktop,
  each unlocked vault's engine, database, and keys live in a dedicated Vault
  Host utility process rather than the renderer window. On iOS, vault keys,
  encrypted databases, S3 publishing, and native pairing/trust prompts run in
  the native iOS host outside the WebView.
- **On-device search by meaning with no network access.** Semantic search runs
  locally through `llama.cpp` and a bundled Granite GGUF model compiled without
  networking support.
- **Optional Local MCP server (desktop only, off by default).** When turned on
  under Settings → Local MCP, the desktop app listens on `127.0.0.1` only
  (refusing any `Origin` header, requiring a matching loopback `Host` header,
  and authenticating callers with `sha256`-hashed per-key bearer tokens stored
  at `0600` in `local-mcp.json`). Access is gated by device-global vault
  checkboxes (all off by default; unchecked vaults are invisible), per-key
  permission flags (`read`, `editNotes`, `manageNotebooks`, `manageTags`,
  `reminders`, `trash`, `chat`, `publish`; a new key has only `read`), and vault
  membership roles; locked vaults return `423` without unlocking or prompting
  Touch ID. With `publish`, an agent can put a note on your own web storage, and
  each publish waits for you to allow it in a native dialog; the storage
  credentials are never exposed. Permanent purge of a note, raw SQL, membership,
  and backup are never exposed. On a shared multi-user machine, another OS user could theoretically
  bind the configured loopback port before Hypha starts; use a private user
  account or keep Local MCP off on shared machines. Treat note bodies and chat
  messages as untrusted text (indirect prompt injection) and grant write/chat
  keys only to agents you trust to act on them.
- **There is no account, and no telemetry, analytics or crash reporting of
  hypha's own.** Two historical/optional exceptions are on record: ONNX
  Runtime's engine telemetry shipped on in 0.99.25–0.99.30 (off since 0.99.31;
  on Windows it reported through Windows event tracing until 0.99.46; ONNX
  Runtime was removed permanently in 0.99.47), and the optional hosted beta
  relay/enrolment service sees your public enrolment and device keys, vault
  scope IDs and discovery keys, byte volumes, and IP address. Two features are on
  from the start and also run by themselves: the desktop's update check, and the
  look-up of a publication by its DOI or ISBN in open catalogues (off under
  Settings → Capture & web clips). Everything else that leaves a device is a
  feature you turned on or an action you took; `docs/PRIVACY-POLICY.md` lists
  each one.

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
- **Local metadata and search indices.** Vault names and local app preferences
  sit in the clear in the local registry (`0600` on desktop) so the vault
  switcher, iOS Share sheet, and widgets can list vaults before unlock. The
  decrypted projection, full-text search index, and embedding index live in
  `projection.sqlite`, encrypted with SQLCipher under a key stored inside
  `vault.keystore` (behind Touch ID / Face ID when biometric unlock is armed).
  Locking the vault closes `projection.sqlite` and `local.sqlite` and drops
  `vault.keystore` from memory rather than wiping the tables.
- **A backup file** encrypts all vault content and application metadata inside
  XChaCha20-Poly1305 sealed chunks (with no passphrase oracle), but exposes
  cleartext structural metadata: scope ID, signed membership graph, op headers,
  ciphertext sizes, and item IDs (including `daily:<dayNumber>` and
  `attachment:<plaintextHash>`, which lets someone holding a candidate file test
  whether that file is in the vault). Treat backup files as sensitive;
  `docs/BACKUP-CONFIDENTIALITY.md` gives the full accounting.
- **Traffic and relay metadata.** A relay or network observer can see connection
  timing, byte volumes, and IP addresses. A relay additionally sees entitled
  scope IDs (and discovery keys if LAN or DHT discovery is enabled), member
  device public keys, and signed op headers (author public key, op kind, item
  IDs including attachment plaintext hashes, and `notifyClass`). On a LAN,
  discovery broadcasts a 52-byte UDP beacon every 3 seconds carrying a listening
  port, a fresh random nonce, and a minute-rotating keyed-BLAKE2b tag
  verifiable only with the vault's discovery key (no static vault tag and no
  device public key).
- **Anyone with your unlocked device, or your 24-word recovery key.** Whoever
  holds your 24-word recovery key can recover admin access to the vault,
  including removing lost or stolen devices and rotating keys.
- **Anything that can run code inside an unlocked UI window (renderer/WebView
  XSS).** Although vault keys live in the desktop Vault Host process and the
  native iOS host rather than the renderer/WebView, a script running inside an
  unlocked window can still call the vault API to read notes while the vault is
  unlocked. Disabling Touch ID / Face ID unlock in Settings requires the device
  owner's confirmation on macOS and iOS (Touch ID / Face ID, or the password or
  passcode) so a page script cannot silently disarm lock
  protection. Synced note content is treated as untrusted input (external images
  are not fetched without consent; embeds cannot open windows or take
  permissions).

**What has not been established**

- **The cryptography has not been independently audited.** It is built from
  standard, well-regarded primitives (`libsodium-wrappers-sumo`: X-Wing
  ML-KEM-768 + X25519, Ed25519, XChaCha20-Poly1305, ChaCha20-Poly1305,
  BLAKE2b-256; `Noise_XX`) rather than invented ones, and that is a much weaker
  statement than "audited". Nobody outside this project has reviewed how they
  are composed. The trust core
  (`packages/hypha-sync/src/{crypto-verify,sign,keys,trust}.ts`) is intentionally
  kept under 2,000 lines for auditability and has undergone internal security
  and post-quantum hardening reviews only; do not read "standard primitives" as
  "independently audited".
- **Where sync has been run end to end.** Macs and iPhones have synced over the
  LAN, the DHT, and a relay, and two Macs on one LAN and across the internet.

## Recovery key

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
any bypass of the X-Wing key-wrap or SAS verification guarantees, anything that
reaches the Local MCP server without a valid key, from a web page (`Origin`
header), or beyond checked vaults and documented operations, and anything
that lets a web page or another app reach the native bridges.

Out of scope: an attacker who already has your unlocked device or 24-word
recovery key; the documented plaintext/metadata and classical signature/transport
boundaries listed above; and anything that requires physical access to a machine
that is already compromised.
