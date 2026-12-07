# Known limitations

This is the list of things to know about Hypha 1.0, written for someone deciding whether to trust it with their notes. Most of what is here is a deliberate trade-off rather than a bug waiting to be fixed.

If something here is a dealbreaker for you, that is the right reaction, and saying so is useful.

---

## Your data & security

**Keep your own backups.** Everything below assumes you have them.

**There is no server-side recovery.** Every Hypha 1.0 vault generates a 24-word paper recovery key that lets you recover access, remove lost devices, or trigger remote erase (and an admin can replace it under Settings → Security). If you lose all of your devices and also lose the 24-word recovery key, nobody can reset or recover the vault, including the author — this is the direct cost of having no server. Keep the 24 words written down somewhere safe, and keep your own backups.

**The cryptography has not been independently audited.** It uses standard primitives — libsodium (`X-Wing` ML-KEM-768 + X25519, Ed25519, XChaCha20-Poly1305, ChaCha20-Poly1305, BLAKE2b, Argon2id) and `Noise_XX` — rather than invented ones. That is a much weaker claim than "audited", and it is the only claim being made. See [SECURITY.md](../SECURITY.md) for the exact post-quantum confidentiality and classical signature/transport boundaries.

**Locking a vault without Touch ID or Face ID armed is a window lock, not a key boundary.** When biometric unlock is turned off, the vault's at-rest key remains readable from the device's OS keychain without a prompt so the vault can reopen smoothly. Turn on Touch ID / Face ID in Settings → Security when you want unlocking (and turning biometric unlock back off) to require physical presence.

**Vault names are stored in the clear** in the local registry. This is needed on iOS so the Share sheet lets you pick a vault without unlocking first.

**A backup folder on a network share that stops responding** fails the backup after about three minutes, and the app quits normally. A backup folder whose drive or share is not connected fails the backup instead of being created on this computer's disk — **unless the folder you picked is the share's mount point itself**: unmounted, that is an empty local folder, and backups would go into it. Pick a folder inside the share.

**Search by meaning runs locally on `llama.cpp` and a bundled Granite GGUF model.** The engine is compiled without networking support and makes no network calls. While a vault is unlocked, its embedding index lives inside the keyed database and is cleared on lock and on startup of a locked vault.

**A subscribed calendar is fetched by one of your computers and read by all your devices.** Settings → Calendars takes a webcal or `.ics` address on a Mac or PC; that computer fetches it about once an hour while the app is open, and the events go into the vault so your phone shows them too (the phone does not fetch calendars on its own). The address stays in that computer's keychain and is sent only to the host it names, with your IP address. Calendars are read-only in Hypha, and event text is sealed in the vault like a note. CalDAV servers (such as Nextcloud) take a username and app password stored in the keychain; over plain `http://` they are sent unencrypted on your local network, and self-signed or private-CA certificates are not accepted. Microsoft accounts (Outlook.com / Microsoft 365) sign in through your browser; work or school accounts may require admin approval. iCloud CalDAV, Digest auth, Google OAuth, and all-day events on the day's timeline rail are not supported (all-day events appear in the day's Calendar rows). Only an Owner device can add or remove a calendar in the UI.

**Weather and optional photo places send a coarse position off the device.** Weather uses Open-Meteo, which receives a place you typed or your device's position rounded to two decimals (about a kilometre) and a date, plus your IP address. The position stays in local settings and is never written into a note. Hypha never raises a location prompt except from *Use my location* in Settings. On macOS, Electron's geolocation can time out without answering; Hypha gives up after 8 seconds and falls back to the place you typed. On iPhone and iPad, with *Note where I captured it* enabled, a photo's rounded position is sent to Apple's geocoder when you open its Info or use Quick Capture so it can display a place name; with it off, nothing is sent.

**Upgrading a 0.99 vault into 1.00 does not migrate chat messages, comments, or older note history.** Notes, tags, notebooks, settings, and attachments move into 1.00 while the local 0.99 vault files stay untouched on disk.

---

## Sync, devices & relays

**Both devices have to be awake to sync directly (without a relay).** There is no central server holding a copy while one device is asleep. If your laptop is shut and you write on your phone, the laptop catches up the next time both are online together — or via an optional always-on relay (`hypha-peer`).

**An erased device deletes its copy only once everything on it is confirmed held elsewhere.** "Revoke and delete" removes the device and orders its copy erased. The next time that device connects it locks the copy for good and destroys the key that opens it immediately, then deletes the remaining files once the vault's relay — or another member that is neither the device that gave the order nor one it admitted — confirms it holds every change stored there. Until then the copy stays on disk as unopenable ciphertext. An erase order signed with the 24-word recovery key (*Settings → Sync → Devices → ⋯ → Erase with recovery key*) deletes the copy immediately in every case; anything only that device held is lost with it.

**A device that was only removed does not hear a later erase order.** A removed device stops syncing for good, so an erase order issued after removal never reaches it. Use *Revoke and delete* or *Erase with recovery key* in one step. The same holds for a device marked lost or stolen during recovery with the 24 words: it is removed immediately and reads nothing written afterwards, but keeps the copy it had.

**An erased vault leaves its entry until every window of it closes.** If two windows have the vault open when it is erased, both show "This copy was erased", and *Remove* finishes once one window is closed.

**Permanently deleting a note does not remove its ciphertext from a relay immediately.** Your own devices reclaim deleted text when you empty the trash and refuse to accept it back. A relay stores opaque encrypted envelopes it cannot read, so it keeps them until its operator prunes by age (`hypha-peer prune`, or `--auto-prune-age`, which is off by default).

**A relay address reaches a new device after its first sync.** The relay list travels inside the vault itself, so a newly joined device learns it the first time it meets another device over Wi-Fi or the internet.

**A relay learns connection metadata, never note content.** A relay you connect to by address sees your IP address, which vault route tags a device wants, connection timings/byte volumes, and whether a sync batch carries a chat message, comment, or `@mention` (used for locked-vault notifications) — never note text, titles, senders, or recipients. An enrolled hosted relay's enrolment service likewise sees your public key, route tags, byte/connection volumes, and IP address, never vault keys, note content, or an email address.

**A relay in `grace-readonly` rejects new writes, including membership removals.** While a hosted relay is in its 60-day read-only grace window, devices can still read and sync directly peer-to-peer, but new signed changes must reach peers directly or wait until the relay is active again.

**A relay's storage quota counts attachments only, and frees late.** Encrypted notes and chat envelopes sit outside the attachment quota, and deleted attachments free space on the relay once an owner device syncs the deletion.

**A relay announced on your LAN (`--advertise`) or by `--public-url` is verified by key only.** Compare the 96-bit fingerprint shown in the dialog with the relay's administrator before accepting a LAN-advertised relay. For `--public-url`, an owner device checks that the host answers with the relay's key, not where the DNS name points; remove the entry if you do not trust the host.

**The always-on relay does not resume partial uploads *to* the relay.** If an attachment upload to a relay is interrupted, it restarts from the beginning; resuming downloads *from* the relay works.

**Background sync of a closed vault is Mac-only.** On macOS, with *Sync in the background* enabled, vaults without Touch ID open in the background to sync. Vaults protected by Touch ID (or locked vaults with no window open) stay locked and receive encrypted updates on disk ("Locked — receiving", up to 64 MB) to apply on the next unlock; while locked they send nothing. Windows and Linux quit when the last window closes.

**Push notifications on iPhone require a relay with Apple push credentials.** A self-hosted relay cannot send APNs pushes without Apple's push key. Notifications show who wrote and whether it was a message, comment, or mention — never the text (or "New activity" before the phone's first unlock after restart). `@mention` notifications in notes wait about 30 seconds after you stop typing so deleted or undone mentions do not fire; pasted mentions do not notify.

---

## Platforms

**macOS is Apple-silicon only.** No Intel build exists and none is planned.

**Windows and Linux builds are unsigned and tested only occasionally.** They are built on GitHub Actions for every release.

**iPad layout is tested mainly in the simulator.** Expect occasional layout rough edges compared to iPhone and macOS.

**Large backups on iPhone can hit iOS memory limits.** Restoring a very large backup (thousands of notes) directly inside the iOS app can be terminated by iOS for memory; restore large vaults on a desktop computer and pair the phone.

**Desktop notifications require Hypha to be running.** macOS, Windows, and Linux receive no notifications while the app is quit.

**Desktop "Reclaim storage" compaction pauses the vault while running** and temporarily needs free disk space of twice the vault's size to write and verify the compacted copy before swapping it in.

**On desktop, each vault runs in its own background process.** Activity Monitor or Task Manager therefore shows multiple Hypha processes.

---

## Editor & feature edge cases

**Apple Intelligence features require compatible Apple hardware with Apple Intelligence turned on.** Title suggestions, picture descriptions, daily summaries, and smart Product photo capture run strictly on-device via Apple Intelligence and are not available on Windows, Linux, or unsupported Macs/iPhones. Picture text (OCR) uses Apple Vision on macOS and iOS; Windows and Linux index PDF text layers only (not scanned PDFs).

**Daily summaries run while the app is open.** On macOS the summary runs at the set time while Hypha is running and unlocked; on iOS a notification prompts you to open and unlock the app so the summary can be written. A note counts for the day it was last edited.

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

**Word-forms search uses simple suffix stemming, not a grammar dictionary.** Irregular forms (e.g. "ging" → "gehen") are not matched, and queries with boolean operators (`AND`/`OR`/`NOT`/`NEAR`) or more than 12 words use exact matching.

**Web clipping cannot bypass sites that block automated requests or whole networks.** On iOS, Safari shares pass the URL and Hypha fetches the page itself, so bot-gated sites fall back to a plain link. On macOS, a render window handles script challenges, but cannot solve interactive CAPTCHAs or network blocks.

**Voice recordings & Quick Capture on iPhone:** Background recording stops automatically after two minutes of rough silence detection; if iOS terminates the app mid-recording, that recording is lost. Recordings are transcribed in one configured language (*Settings → Language → Speech language*), with no automatic language detection. Siri understands "Note in hypha" in English and German only.

**Publishing to S3** has been tested primarily against local MinIO / standard S3-compatible endpoints; temporary STS credentials and custom CDN invalidation are not built in.

**A table's sticky header band** lifts multi-row headers as one, skips rows that mix header and ordinary cells, and measures on scroll.

---

## What is deliberately absent

Decisions that are sometimes mistaken for oversights:

- **No telemetry, analytics, or crash reporting of Hypha's own.** Everything that leaves a device is a feature you turned on or an action you took: sync with devices and relays you paired (internet discovery contacts Hyperswarm's public bootstrap nodes at `hyperdht.org`, which see your IP and device public key); optional hosted-relay enrolment; optional weather; optional photo place names / Quick Capture location on iOS; web clipping; chat link previews; embedded pages and external images; update checks and release notes from GitHub; and publishing to your own S3 bucket.
- **No account, no cloud, no server.** There is nothing to sign up for.
- **No web version.**
