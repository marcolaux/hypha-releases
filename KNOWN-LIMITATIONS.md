# Known limitations

This is the list of things to know about Hypha, written for someone deciding whether to trust it with their notes. Most of what is here is a deliberate trade-off rather than a bug waiting to be fixed.

If something here is a dealbreaker for you, that is the right reaction, and saying so is useful.

---

## Your data & security

**Keep your own backups.** Everything below assumes you have them.

**A restore is disaster recovery, not going back in time.** Restoring a backup is meant for getting your vault back on a fresh device with your 24 words after the others are lost. Into a vault that already exists, a restore only adds back what is missing: it never undoes a change or a deletion made after the backup was taken, and a note deleted for good since then stays deleted on every device that syncs. To get back a single note that was deleted for good, restore the backup using *Restore as a separate new vault* (which creates an independent local copy with its own 24-word recovery key and disconnects relays and web publishing so no deletion syncs into it) or on a spare device that is **offline** and has never synced, copy or export the note out, and only then let a synced device go online or remove it — once an original-vault copy syncs, the deletion reaches it too. A restore says what it brought back and how many files it could not, because the backup did not contain them; it starts the trash period of restored notes in the trash at the restore, so the first cleanup does not empty them at once.

**Notes set to "Only on this device" are in no backup.** They are sealed to that device's own key, which no other device and no backup has — not even the 24 words open them — so a backup cannot carry them in a form a restore could read. Export them to Markdown to keep a copy, or move them back into the vault before you back up.

**A backup with attachments that was cut short is marked.** A folder is written under a temporary name and renamed when it is whole, and it ends with `backup-manifest.json`, which a restore checks. Folders written by earlier versions have no such record: the restore list shows them normally, a restore of one says it cannot tell whether it was complete, and one that was clearly cut short is listed last as *incomplete*. Automatic rotation always keeps the newest backup with attachments that is missing nothing, so backups from a device that lacks some files never push out the last complete one.

**There is no server-side recovery.** Every Hypha 1.0 vault generates a 24-word paper recovery key that lets you recover access, remove lost devices, or trigger remote erase (and an admin can replace it under Settings → Security). If you lose all of your devices and also lose the 24-word recovery key, nobody can reset or recover the vault, including the author — this is the direct cost of having no server. Keep the 24 words written down somewhere safe, and keep your own backups.

**The cryptography has not been independently audited.** It uses standard primitives — libsodium (`X-Wing` ML-KEM-768 + X25519, Ed25519, XChaCha20-Poly1305, ChaCha20-Poly1305, BLAKE2b) and `Noise_XX` — rather than invented ones. That is a much weaker claim than "audited", and it is the only claim being made. See [SECURITY.md](../SECURITY.md) for the exact post-quantum confidentiality and classical signature/transport boundaries.

**Locking a vault without Touch ID or Face ID armed is a window lock, not a key boundary.** When biometric unlock is turned off, the vault's at-rest key remains readable from the device's OS keychain without a prompt so the vault can reopen smoothly. Turn on Touch ID / Face ID in Settings → Security when you want unlocking (and turning biometric unlock back off) to require physical presence.

**Vault names are stored in the clear** in the local registry. This is needed on iOS so the Share sheet lets you pick a vault without unlocking first.

**A backup folder on a network share that stops responding** fails the backup after about three minutes, and the app quits normally. A backup folder whose drive or share is not connected fails the backup instead of being created on this computer's disk — **unless the folder you picked is the share's mount point itself**: unmounted, that is an empty local folder, and backups would go into it. Pick a folder inside the share.

**Search by meaning runs locally on `llama.cpp` and a bundled Granite GGUF model.** The engine is compiled without networking support and makes no network calls. Its embedding index lives inside `projection.sqlite`, encrypted with SQLCipher under a key kept in `vault.keystore` (behind Touch ID or Face ID when biometric unlock is armed); locking the vault closes `projection.sqlite` and drops `vault.keystore` from memory.

**A subscribed calendar is fetched and stored on that computer only.** Settings → Calendars takes a webcal or `.ics` address on a Mac or PC; that computer fetches it about once an hour while the app is open, and stores the fetched events encrypted in its local `projection.sqlite` (only the calendar's name, colour, and kind sync with the vault — fetched events do not sync to other devices, and the phone does not fetch calendars on its own). The address stays in that computer's keychain and is sent only to the host it names, with your IP address. Calendars are read-only in Hypha. CalDAV servers (such as Nextcloud) take a username and app password stored in the keychain; over plain `http://` they are sent unencrypted on your local network, and self-signed or private-CA certificates are not accepted. Microsoft accounts (Outlook.com / Microsoft 365) sign in through your browser; work or school accounts may require admin approval. iCloud CalDAV, Digest auth, Google OAuth, and all-day events on the day's timeline rail are not supported (all-day events appear in the day's Calendar rows). Only an admin device can add or remove a calendar in the UI.

**Weather and optional photo places send a coarse position off the device.** Weather uses Open-Meteo, which receives what you type when you search for a place, and the chosen place or your device's position rounded to two decimals (about a kilometre) and a date, plus your IP address. The weather position stays in local settings and is never written into a note. Hypha never raises a location prompt except from *Use my location* in Settings. On macOS, Electron's geolocation can time out without answering; Hypha gives up after 8 seconds and falls back to the place you typed. On iPhone and iPad, with *Record the place* enabled, a photo's rounded position is sent to Apple's geocoder when you open its Info or use Quick Capture so it can display a place name; with it off, nothing is sent.

---

## Sync, devices & relays

**Both devices have to be awake to sync directly (without a relay).** There is no central server holding a copy while one device is asleep. If your laptop is shut and you write on your phone, the laptop catches up the next time both are online together — or via an optional always-on relay (`hypha-peer`).

**An erased device deletes its copy only once everything on it is confirmed held elsewhere.** "Revoke and delete" removes the device and orders its copy erased. The next time that device connects it locks the copy for good and destroys the key that opens it immediately, then deletes the remaining files once the vault's relay — or another member that is neither the device that gave the order nor one it admitted — confirms it holds every change stored there. Until then the copy stays on disk as unopenable ciphertext. An erase order signed with the 24-word recovery key (*Settings → Sync → Devices → ⋯ → Erase with recovery key*) deletes the copy immediately in every case; anything only that device held is lost with it.

**A device that was only removed does not hear a later erase order.** A removed device stops syncing for good, so an erase order issued after removal never reaches it. Use *Revoke and delete* or *Erase with recovery key* in one step. The same holds for a device marked lost or stolen during recovery with the 24 words: it is removed immediately and reads nothing written afterwards, but keeps the copy it had.

**An erased vault leaves its entry until every window of it closes.** If two windows have the vault open when it is erased, both show "This copy was erased", and *Remove* finishes once one window is closed.

**Permanently deleting a note drops its ciphertext from a relay on handover or prune, while keeping the signed deletion header.** Your own devices drop purged content chunks and refuse to accept them back. A relay drops chunks of purged items automatically at the end of a clean sync handover, or when its operator runs `hypha-peer prune` (`--superseded` also drops compacted version chunks; `--vacuum` reclaims freed SQLite pages on disk while the relay is stopped). The signed truth log headers stay on the relay so late-syncing devices can verify the deletion.

**A relay learns connection and protocol metadata, never note content.** A relay sees your IP address, entitled vault scope IDs (and discovery keys if LAN or DHT discovery is enabled), member device public keys, op headers (author public key, op kind, item IDs including attachment plaintext hashes, and `notifyClass` — whether an op is a chat message, comment, or mention), connection timings, and byte volumes — never note text, titles, or file contents. An enrolled hosted relay's enrolment service sees your enrolment public key, enrolled scope IDs and discovery keys, the vault's signed membership changes sent to prove that an admin asked (device public keys and roles), byte volumes, and IP address — never vault read keys, note content, or an email address.

**A relay in `grace-readonly` rejects new writes, including membership removals.** While a hosted relay is in its 60-day read-only grace window, devices can still read and sync directly peer-to-peer, but new signed changes must reach peers directly or wait until the relay is active again.

**A relay's storage quota counts all stored encrypted chunk bytes, and frees on handover or prune.** Notes, chat, metadata, and attachments all count toward a scope's or group's byte quota (`chunkBytesTotal`). Purged items free quota space after a member syncs the purge and the relay drops unused chunks at a clean handover end (or when the operator runs `hypha-peer prune`).

**Background sync of a closed vault is Mac-only.** On macOS, with *Sync in the background* enabled, vaults without Touch ID open in the background to sync. Vaults protected by Touch ID (or locked vaults with no window open) stay locked and keep syncing verified ciphertext directly into `truth.sqlite` ("Locked — receiving") to project on the next unlock. Windows and Linux quit when the last window closes.

**Push notifications on iPhone require a relay with Apple push credentials, and iOS relay registration is not yet wired end to end.** A self-hosted relay cannot send APNs pushes without Apple's push key. When enabled, a Hypha 1.0 relay sends a constant, content-free wake alert (`hypha` — `New activity`) carrying no sender name, vault name, message kind, or text. The iOS app does not yet transmit `POST /v1/push/register` requests to relays, so no relay can wake an iPhone (desktop and online synced devices receive `@mention` banners over sync).

---

## Platforms

**macOS is Apple-silicon only.** No Intel build exists and none is planned.

**Windows and Linux builds are unsigned and tested only occasionally.** They are built on GitHub Actions for every release.

**Vaults and backups from Hypha 0.99 cannot be opened or restored by this version.** Transfer them with Hypha 1.1.0 on a desktop first, then update.

**iPad layout is tested mainly in the simulator.** Expect occasional layout rough edges compared to iPhone and macOS.

**Large backups on iPhone can hit iOS memory limits.** Restoring a very large backup (thousands of notes) directly inside the iOS app can be terminated by iOS for memory; restore large vaults on a desktop computer and pair the phone.

**A backup with attachments holds only the files that are on the device making it.** A file added on another device and never opened here is not in the backup. The backup folder then contains `MISSING-ATTACHMENTS.md`, which lists those files and the vault's other devices; open them on this device, or run the backup on a device that has them. That list is plain text and shows file and device names, unlike the rest of the backup.

**A notes-only backup of a very large vault needs a current version to restore.** Releases up to 1.3.2 read only a notes-only backup that fits one data file (about 8 MB).

**Desktop notifications require Hypha to be running.** macOS, Windows, and Linux receive no notifications while the app is quit. A reminder in a vault that has no open window does not alert either, even while Hypha runs.

**Desktop "Reclaim storage" compaction pauses vault writes while running** and checks for free disk space of twice the vault's size before running `VACUUM` on the vault's projection and local databases.

**On desktop, each vault runs in its own background process.** Activity Monitor or Task Manager therefore shows multiple Hypha processes.

---

## Editor & feature edge cases

**Language, picture and speech features need a model on the device.** On an iPhone or iPad, title suggestions, picture descriptions, daily summaries and smart Product photo capture need Apple Intelligence; an unsupported device does not have them. A computer without Apple Intelligence needs a model server on the same computer or a model downloaded under *Settings → Language models* (about 2.3 GB for text, 1.5 GB for pictures and handwriting, 0.6 GB for speech). On Windows and Linux, picture text (OCR) and transcription also need these, and the downloaded models run on the CPU; their speed there has not been measured.

**A scanned PDF without a text layer is not searchable.** A PDF is indexed from its text layer only.

**Daily summaries run while the app is open, and only on a device with Apple Intelligence.** A downloaded model or a local model server does not bring them to Windows, Linux or an older Mac yet. On the desktop the summary runs at the set time while Hypha is running and unlocked; on iOS a notification prompts you to open and unlock the app so the summary can be written. A note counts for the day it was last edited.

**Inline `$math$` is kept as code, not rendered as a formula.** Pasted or imported `$x^2$` becomes inline code (and `$$` becomes a code block). Four-space indentation is treated as code only during Markdown import or when the paste contains other Markdown.

**A pasted `[[wiki link]]` links only an exact title match.** If no note or more than one note shares that title, it stays plain text; pasting never creates a note.

**Footnote text is plain text and stays with its note.** Markdown inside a footnote is kept verbatim and links in it are not clickable. Copying a footnote marker alone into another note does not copy its definition (paste as Markdown with `[^1]: …` to bring both). Footnote labels with spaces (`[^my note]`) are not recognized.

**The Note Map's Links view draws recorded edges.** Links added only in a note's footer appear even if not in the body; archived and trashed notes are omitted.

**Moving a table row or column concurrently can lose simultaneous edits in that row.** Yjs has no native move primitive, so a moved row is recreated; text typed by another device into that exact row at the same instant is lost. On Linux, `Ctrl+Alt+Shift+Arrow` may be intercepted by the window manager; use the Table menu instead.

**"Turn into" starting inside a list item's sub-items converts the parent item too.** Start the selection on the parent item's line or convert only the sub-items.

**A comment can lose its highlight if the exact same passage appears twice.** Comments follow blocks through splits, conversions, drags, and table row moves; if an edit arrives while the note is closed and duplicate passages cannot be disambiguated by surrounding text (or the passage exceeds ~2,000 characters), the comment falls back to showing its quoted text.

**Rollups skip archived, trashed, and template notes.** A cycle shows `#CYCLE!`, and chains deeper than eight rollups/formulas show `#NUM!`. Markdown export writes computed rollup/formula values only for non-archived notes.

**Dismissed connection suggestions are stored per device.**

**Who's here presence tracks active editor tabs only.** Restored-but-unclicked tabs and PDF/attachment/search tabs do not broadcast presence. In "Only where I'm typing" or "Invisible" modes, another person's cursor can take up to ~15 seconds to appear; a peer disconnected abruptly through a relay can linger for up to 35 seconds.

**Local MCP is desktop-only and opt-in per vault.** Checked vaults must be open and unlocked (locked vaults return `423` without prompting Touch ID). On shared vaults, peers running older Hypha builds display a connected agent as a plain presence face and its chat messages under the host device's name until updated.

**Word-forms search uses simple suffix stemming, not a grammar dictionary.** Irregular forms (e.g. "ging" → "gehen") are not matched, and queries with boolean operators (`AND`/`OR`/`NOT`/`NEAR`) or more than 12 words use exact matching.

**Web clipping cannot bypass sites that block automated requests or whole networks.** On iOS, Safari shares pass the URL and Hypha fetches the page itself, so bot-gated sites fall back to a plain link. On macOS, a render window handles script challenges, but cannot solve interactive CAPTCHAs or network blocks.

**Voice recordings & Quick Capture on iPhone:** Background recording stops automatically after two minutes of rough silence detection; if iOS terminates the app mid-recording, that recording is lost. Recordings are transcribed in one configured language (*Settings → Language → Speech language*), with no automatic language detection. Siri understands "Note in hypha" in English and German only.

**Publishing to S3** has been tested primarily against local MinIO / standard S3-compatible endpoints; temporary STS credentials and custom CDN invalidation are not built in.

**A table's sticky header band** lifts multi-row headers as one, skips rows that mix header and ordinary cells, and measures on scroll.

**Highlights, Quotes, Literature & colour field — update every device together.** Releases older than 1.5.1 do not recognise the standalone `quote` mark (`<mark data-quote>`) introduced when Highlights and Quotes separated, releases older than 1.3.2 drop quote attributes when editing a note, and releases 1.4.2 and earlier write note colours through the retired relation edge; after conversion, a colour edit made by an un-updated device is discarded. Keep all devices in a shared vault updated together.

**Quotes editor & version-restore edge cases.** Cutting an inline quote in one window and pasting it into another window that has never loaded that quote creates a copy and leaves the original quote without an anchor; undoing a paste that minted a new quote leaves an unanchored copy. Restoring a note version from before a private/shared scope move brings back marks without a live quote in the new scope, and restoring a version does not automatically restore a quote that was trashed while its mark stayed. Toggling a note's "Template" flag while it is open takes effect once reopened.

**Literature metadata lookups can be switched off at any time.** When *Look up publication data* is enabled (*Settings → Capture & web clips*), adding or clipping a scholarly work queries Crossref, OpenAlex, the German National Library (DNB) or lobid.org using only the work's identifier (DOI, ISBN, PMID, PMCID, OpenAlex ID or DNB IDN), plus your IP address — never note prose. Turning the setting off disables all catalogue requests; Unpaywall is not called, and Local MCP quote/literature tools never make network requests.

---

## What is deliberately absent

Decisions that are sometimes mistaken for oversights:

- **No telemetry, analytics, or crash reporting of Hypha's own.** Everything that leaves a device is a feature you turned on, an action you took, or one of the two that run without asking (update checks, and publication look-ups, which you can turn off): sync with devices and relays you paired (internet discovery contacts Hyperswarm's public bootstrap nodes at `hyperdht.org`, which see your IP and device public key); optional hosted-relay enrolment; optional weather; optional photo place names / Quick Capture location on iOS; web clipping; chat link previews; embedded pages and external images; calendars you subscribe to; publication look-ups by identifier; web searches for selected text; model downloads you start; update checks and release notes from GitHub; and publishing to your own S3 bucket.
- **No account, no cloud, no server.** There is nothing to sign up for.
- **No web version.**
