# hypha

hi, I'm hypha — local-first, end-to-end encrypted notes with peer-to-peer sync.

hypha is a notes application — desktop (Electron: macOS, Windows, Linux) and
iPhone / iPad (a Swift `WKWebView` shell) — where your data lives on your
devices, encrypted at rest with keys that stay on those devices, and syncs
directly between your devices over an encrypted peer-to-peer connection. No
central server required.

## Features

- **Local-first.** Your database lives on your device; reads and writes never
  block on the network.
- **End-to-end encryption at rest.** A vault lives in a keyed SQLCipher
  database, and the content of its notes and attachments is sealed in chunks
  with XChaCha20-Poly1305 under the vault's read key, which is wrapped for each
  member device with a hybrid post-quantum KEM (X-Wing: ML-KEM-768 + X25519).
  A vault has no passphrase: a 24-word recovery key, made when the vault is
  created, is the way back in. On the desktop the keys that open a vault are
  held only by that vault's own background process, never by a window.
- **Peer-to-peer sync.** Devices sync notes, tags, notebooks, note content,
  attachments, chat and comments directly over a Noise-secured connection
  (Hyperswarm DHT hole-punching + LAN discovery). No account, no server. Every
  device editing a note shows its caret to the others, in its own colour.
- **Conflict-free.** A note — its text and its metadata — is one Yjs CRDT
  document; tags, notebooks, links and the other vault records are signed
  operations merged last-writer-wins, and a restore wins over a concurrent
  permanent delete — so concurrent edits on multiple devices converge without
  conflicts.
- **Links are relations.** A note→note link (typed with `@` or `[[`), an inline
  `#tag` chip, a notebook, a reminder and an attachment are edges in one
  relation table — so backlinks come free,
  and links converge across devices by the same rules as everything else. Link
  to a note that does not exist yet and hypha writes it for you, inheriting the
  tags and notebooks of the note you linked from.
- **Highlights, Quotes and Literature.** A highlight colour marks a whole note
  *and* highlights passages in notes, PDFs and EPUBs: clicking a highlight in
  the sidebar lists every note, passage and file that carries it and jumps
  straight to it. Passages worth curating can be saved separately as **Quotes**
  (`⌘⇧Q` in notes, or the **Quote** button in the PDF and EPUB readers) linked
  to **Literature** works with citations, shelves and bibliographies.
- **Note types and typed properties.** A note can be a Movie, Literature, a Recipe,
  an Event or a type you make, with its own properties under the title. A web
  clip is typed by what the page is and its details filled in from the page,
  where the device has a language model by that model.
- **Views.** Every notebook, tag, highlight or type page has saved views — a
  list, cards, a table with a column per property, a board in columns made
  from a property, a calendar by a date property — and the Tasks page has a
  board and a calendar of its own. Views sync; the phone shows them as chips.
- **Tasks where they belong.** A Project, an Area, a Contact or any type you let
  collect gathers the tasks that link to it, wherever they were written; weekly
  and monthly Tidy reviews and a Weekly Task Check help file and reschedule.
- **A map of your notes.** The relation table is a graph, so it can be drawn:
  the note map lays out notes and the edges between them, per vault, with the
  view options it remembers for each.
- **Search that reads the note, not the title.** Full-text search over note
  bodies (SQLite FTS5), and search by *meaning* through an embedding model
  that ships inside the app and runs on the device (back since 1.0.0, on a new
  engine). Nothing is sent anywhere to make search work.
- **Writing.** A TipTap editor over the note's Yjs document: headings, lists
  you can fold, tasks that can be done or cancelled, tables with row and column
  handles that also calculate, code blocks, callouts, embeds, equations,
  whiteboards drawn inside a note, and page styles — paper, textures, fonts,
  covers — saved per note or as a vault default.
- **Chat and comments.** A vault-wide chat between the people whose devices
  share the vault, and comment threads anchored to a passage of a note that
  follow the text through edits. Messages are sealed and signed like notes.
  A device joins a shared vault as Owner, Member or read-only Guest.
- **Content-addressed attachments.** Images, video, audio, PDFs, EPUBs and documents
  are stored as deduplicated ciphertext blobs, transferred in chunks, and can
  carry tags, notebooks and highlights of their own. Text in a picture and words
  in a recording are read on the device and made searchable (on Windows and
  Linux once the optional models below are set up).
- **Language models on your own hardware.** Title suggestions, web-clip filling
  and day summaries use Apple Intelligence on a Mac, iPhone or iPad that has it.
  For everything but the day summaries, a desktop without it can use a model server you run on the
  same computer, or models it downloads when you ask (Qwen3 4B for text,
  Qwen3-VL 2B for pictures and handwriting, Whisper for speech). iPhone and iPad
  use Apple's frameworks only. There is no cloud model.
- **Local MCP (desktop, off by default).** AI agents on the same computer can
  work in the vaults you allow, over a loopback-only server with named keys and
  separate permissions; every web publish by an agent waits for your approval.
- **Notes that come to you.** Reminders that fire natively on both platforms,
  daily notes as a continuous stream with the events of calendars you
  subscribe to, note history you can restore from,
  templates, an archive and a trash — and web pages clipped into notes,
  sanitized on the way in.
- **Backups.** One automatic backup (including deduplicated attachments by
  default) kept by day, week and month, plus manual backup and restore. A
  restore merges so it never clobbers newer local notes, or can restore a backup
  as a separate new independent vault.
- **Optional always-on relay.** `hypha-peer` is a headless, ciphertext-only
  store-and-forward daemon, so two devices that are rarely online together can
  still sync. It never holds a vault's read keys.
- **Publish without a backend.** A note can be published as a static page
  straight from the app to an S3 bucket you own (hand-rolled SigV4, no AWS SDK),
  optionally passphrase-encrypted so the bucket holds only ciphertext.
- **More than one vault.** Separate encrypted vaults, each with its own
  keys, peers, icon and settings; one window is bound to one vault.

## The name

A *hypha* (plural *hyphae*) is one filament of a fungus: a single thread, one
cell wide, branching as it grows. Filaments meet and fuse, and the network they
form is the mycelium — the actual body of the fungus, spread through the soil,
with no trunk, no root and no centre. Nutrients and signals move along whatever
filaments happen to be connected; sever one and the rest carry on, and the whole
network can regrow from a surviving fragment.

That is the shape hypha is built in, in two places.

**Between devices.** Each device runs one node — one filament. Pair two and they
fuse into a network with nothing in the middle of it: every device holds the
entire vault, an edit made anywhere travels along whichever connections exist at
that moment, and edits reconcile where filaments meet rather than at a server
(which is what the CRDTs are for). Any one device can regrow the rest. The relay
daemon is not a centre either — just a filament that happens to always be there,
and one that can only carry ciphertext.

**Between notes.** The same shape runs one level down, in how notes hold on to
each other. There is no separate "links" feature: a note→note link, a tag on a
note, a notebook holding a note, an attachment and a reminder are all one kind
of thing — a row in a single general-purpose edge table (`p_edge`), untyped at
the schema level and merged by the same rules as every other vault record.
Notebooks are the one place a hierarchy is imposed on top; underneath, it is all
the same undirected-in-practice tissue.

Two consequences worth naming:

- **Edges are read from either end.** A link is stored with a direction, but
  `relations.from` and `relations.to` both cost the same, so backlinks are not a
  feature that had to be built — they fall out of the substrate. Open a note and
  its References section shows what points at it, without anything having
  indexed the body.
- **Writing is growing.** Type `@` in a note and pick another, and the inline
  link and the edge appear together; delete the link text and the edge goes with
  it. Type `#` and the chip in the body *is* the tag relation the sidebar filters
  on — not a copy of it. The body and the graph are not two representations kept
  in step; the filament is the connection.

Hence `hypha://`, `@hypha/*`.

## Download

**`0.13.0` was the first public build** and `1.0.0` followed on 2026-12-06;
the newest is whatever the Releases page marks *Latest*. Everything before
`0.13.0` was a tag, not a release: built on one machine, never signed for
distribution, never uploaded anywhere.

**[Releases](https://github.com/marcolaux/hypha-releases/releases)** carries
macOS (Apple silicon) as a notarized `.dmg` (a release that only updates carries a `.zip` and points new installs at the last `.dmg`) that updates itself through Sparkle,
Windows as an installer and a portable build, and Linux as an AppImage, a
`tar.gz` and a Flatpak repository — the Windows and Linux builds are unsigned
and tested only occasionally. iPhone and iPad are through **TestFlight**, by
invitation. The **[Install guide](INSTALL.md)** is the procedure for all of them, and the
website is <https://hypha.miniml.net>.

Read **[Known limitations](KNOWN-LIMITATIONS.md)** before putting
anything in it you would be upset to lose — it is the one canonical list, and
the Status section below is its summary.

Problems and security reports: **[SECURITY.md](SECURITY.md)**.

## Status

The apps are real and are used daily by their author on a Mac and an iPhone.

The desktop and iOS apps are functional, the data engine and encryption are
real, and peer-to-peer sync is wired end to end over LAN and DHT. The iOS
shell runs on real hardware and converges with a desktop peer in both
directions, over both LAN and the DHT, directly and through a relay.

Three caveats that matter more than the feature list:

- the cryptography has **not** been independently audited;
- a backup file carries the encrypted vault export: its contents are sealed,
  and it should still be treated as sensitive. There is no server-side
  recovery — lose every device and the 24-word recovery key, and the notes
  are gone;
- sync has been run end to end by the author Mac-to-phone (over LAN, DHT and a
  relay) and Mac-to-Mac (on a LAN and across the internet).

**Onboarding & sync model.** hypha is local-first and peer-to-peer — there is
**no central server with login credentials**. First start is a guided deck that
creates a vault and shows its 24-word recovery key once (there is no
passphrase); further devices are added by pairing — one QR code or link, and
a 6-digit code to confirm — not by signing in. A "server" is just a relay —
the `apps/peer` daemon, which is not a member of the vault and holds only
ciphertext. Every vault is the same kind of thing: local-first, encrypted at
rest, and syncable to peers. There is no separate "local" mode and no "synced"
mode to choose between.

## Architecture

- **Content** = a Yjs document per note (high-churn, multi-writer), live-bound
  to TipTap via y-prosemirror. FTS5 search and vector rows are Yjs-derived
  projections.
- **Metadata + relations** = a note's metadata lives in its Yjs document beside
  the body; tags, notebooks, links and the other vault records are signed item
  operations in deterministic CBOR (`@hypha/hypha-sync`), merged
  last-writer-wins. On disk a vault is an encrypted `truth.sqlite`, written
  first, and a disposable `projection.sqlite` rebuilt from it — the queryable,
  transactional side.
- **Encryption** = content chunks sealed with XChaCha20-Poly1305 under the
  vault's read key, with the scope, key epoch, author and item id bound in as
  associated data; read keys wrapped per device with X-Wing (ML-KEM-768 +
  X25519); an Ed25519-signed, hash-linked membership log; a 24-word recovery
  key and no passphrase. The SQLite files underneath are keyed (SQLCipher).
- **Transport** = one authenticated `Noise_XX` session on every path:
  Hyperswarm (DHT hole-punching, a rotating topic per vault) for global reach,
  LAN discovery by UDP beacons keyed to the vault followed by a direct TCP
  connection, and `wss:` to a relay.
- **Processes.** On the desktop each open vault runs in its own **Vault Host**
  — an Electron `utilityProcess` holding the engine, the Yjs authority, the
  keys and that vault's sync session; every window of the vault is an
  `@hypha/engine-rpc` client over a MessagePort, and the main process
  supervises hosts and brokers ports but runs no SQL and no sync itself. On iOS the
  host is native too (`apps/mobile/ios/HyphaHost/`): the same engine and sync
  session run in a JavaScriptCore context on a thread of their own, outside
  the WebView, over native sockets (`HyphaHostNet.swift`), with the DHT in
  BareKit worklets the host drives through a byte pipe (`HyphaHostDht.swift`);
  the WebView is an `@hypha/engine-rpc` client.
- **Search by meaning** runs on the device:
  `granite-embedding-97m-multilingual-r2` (ModernBERT, 384 dimensions) as a
  GGUF file, run by `llama.cpp` (`native/embed`) in a process of its own on
  the desktop and outside the WebView on iOS. Each device indexes its own
  notes — `sqlite-vec` rows on the desktop, a portable table on the phone.
  `docs/SEARCH-EVAL.md` holds the measurements of the earlier ONNX engine that
  the ranking was tuned on.

## What is in this repository

There is **no source code here.** Hypha is source available, not open source,
and the source lives in a private repository. This one exists because GitHub
release assets inherit repository visibility: a private repo cannot serve public
downloads, and `electron-updater` cannot read an update manifest it needs a
token to fetch.

| File | What it is |
|---|---|
| [Releases](../../releases) | The installers, with `SHA256SUMS.txt` for each |
| [`CHANGELOG.md`](CHANGELOG.md) | Every user-visible change. The desktop app's *What's New* window fetches this file directly |
| [`KNOWN-LIMITATIONS.md`](KNOWN-LIMITATIONS.md) | What is wrong, missing or unproven — read before trusting it with notes |
| [`INSTALL.md`](INSTALL.md) | Installing a build, on each platform |
| [`SECURITY.md`](SECURITY.md) | What Hypha claims, what it does not, and how to report a vulnerability |
| [`privacy.md`](privacy.md) | The privacy policy the App Store listing points at |

Every file here is a **copy**, generated from the private repository by
`npm run release:changelog`. Edits made here are overwritten by the next sync.

## License

**Hypha Source Available License 1.0** — see LICENSE, NOTICE
and THIRD-PARTY.md.

This is **not** an open source license, and Hypha should not be described as
open source. It is source available. You may use Hypha for anything, including
at work; you may read it, change it, and share it and your changes with anyone,
at no charge. You may not charge for it, sell it, bundle it into something you
charge for, or defeat the mechanism that decides which features a user has.
Those rights stay with the copyright holder.

Versions 0.1.0–0.11.0 were released under AGPL-3.0-or-later. Those grants stand
for those versions and cannot be withdrawn.

---

*This page is generated from the source repository's `README.md`. The website is
[hypha.miniml.net](https://hypha.miniml.net).*
