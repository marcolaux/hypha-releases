# Privacy Policy

**hypha**
Last updated: 26 December 2026

<!--
  THIS FILE IS THE SOURCE. It is published at
  https://github.com/marcolaux/hypha-releases/blob/main/privacy.md — GitHub's
  own markdown view of a copy in `marcolaux/hypha-releases` — which is the
  address the App Store listing points at. Do not edit the copy there by hand;
  run `npm run release:changelog`, which republishes this file verbatim.

  It was served by GitHub Pages at
  https://marcolaux.github.io/hypha-releases/privacy until 2026-09-04, when
  Pages was turned off on that repo. That URL now 404s, so the App Store
  listing has to name the one above.

  An HTML comment rather than a visible note: this text is for whoever edits
  the policy, not for whoever has to read it.
-->

## The short version

Hypha collects nothing. There is no account, no server, and no analytics. Your
notes are stored on your own devices, encrypted, and synchronised directly
between devices you have paired together. Nothing about you or your notes is
sent to the developer or to any third party; the two exceptions on record —
an engine's telemetry in five earlier builds, and the optional beta relay
service — are described below, as is every feature that makes a network
connection.

The rest of this page says the same thing in the detail a policy needs.

## Who is responsible

Marco Laux. Contact: **krst@riseup.net**.

## What data Hypha collects

**None.**

Specifically, Hypha does not collect, transmit or store on any server:

- personal information of any kind;
- your notes, their titles, or their contents;
- your attachments, tags, notebooks or reminders;
- usage, analytics, telemetry, diagnostics or crash reports;
- advertising identifiers, device identifiers or IP addresses;
- contacts or health data, or the calendars on your device — a calendar you
  subscribe to by address (under *Optional features* below) is fetched by your
  own computer into your own encrypted vault and sent to no one;
- your location — with the exceptions you opt into, described under *Optional
  features* below: a coarse position, sent to a weather service or, on an
  iPhone or iPad, to Apple's geocoder for a place name, and never stored by the
  developer.

Hypha has no user accounts. There is nothing to sign up for and nothing for the
developer to hold.

Two things have to be disclosed against that list:

- **An engine's telemetry, in builds 0.99.25 to 0.99.30 (October 2026).** The
  search-by-meaning engine Hypha embeds (Microsoft's ONNX Runtime) enables its
  own usage telemetry by default, and those builds shipped without turning it
  off. While a model session was loaded they sent technical events about the
  engine itself (model loads, timings, device facts) to Microsoft's collector.
  No note content and nothing you typed was part of it. Every build from
  0.99.31 on has it switched off at both of the engine's switches. On Windows
  the engine handed the same kind of events to the system's own event tracing
  in every build from 0.99.25 to 0.99.46, where that switch does not exist
  (the known-limitations page has the detail). Since 0.99.47 no build carries
  the engine.
- **The beta relay service, if you enrol with an invite code.** This is the
  one thing run by the developer that your device talks to, and only if you
  enter a code under Settings → Sync. Its enrolment service sees your enrolment
  key's public half, the vault scope IDs and discovery keys you enrol (neither
  opens any content), each enrolled vault's signed membership history (its
  devices' public keys, their roles, and who added or removed them), your plan,
  stored byte volumes, and your IP address (its web server's own logs
  included). The relay itself sees those scope IDs and
  discovery keys, your devices' public keys, connection timings and byte
  volumes, your IP address, and op headers (such as item IDs and whether a
  change is flagged as a chat message, comment, or mention for wake pushes). It
  never sees vault read keys, note content, or an email address — there is none
  to give. "Stop using" in the same place ends it.

## Where your data lives

On your devices, and nowhere else.

Notes and everything synced alongside them — titles, bodies, properties, tags,
notebooks, reminders, settings, note types, chat messages, comments, and
attachments (including their filenames) — are stored in encrypted databases on
the device and sealed with XChaCha20-Poly1305 under keys that exist only on your
devices. There is no passphrase: a 24-word recovery key, made when the vault is
created, is the only way back in without one of your devices. The developer
cannot read your notes, and cannot recover them if you lose every device and
the recovery key.

A small amount of local app metadata needed before any vault is unlocked —
vault display names and icons (for the vault switcher and the iOS Share sheet),
app-level preferences (such as language, chosen backup folder paths, and sync
or biometric switches), and individual words you choose to add with *Learn
spelling* — is stored unencrypted on your own device. It never leaves your
devices. Temporary files created when you open an attachment in another app, or
when the system reads the text of a picture or recording, are kept in a private
temporary folder and cleaned up automatically, and reminder text is sent to the
operating system's notification store only if you turn on *Reminder details*
under Settings → Reminder notifications (off by default). This is documented in
the app's known-limitations page.

## Synchronisation

If you pair two or more of your own devices, Hypha synchronises directly between
them, peer to peer. There is no intermediary server that holds a copy.

- On the same local network, devices connect to each other directly. To find
  each other there, each device broadcasts a 52-byte UDP beacon every few
  seconds (port 47474) containing the port it listens on, a fresh random nonce,
  and a keyed hash tag that rotates every minute and can only be recognised by
  another device holding that vault's discovery key. The beacon carries no vault
  name, no static vault tag, and no device public key. Someone on the same
  network can see that a device at your local network address is sending Hypha
  discovery beacons and which port it listens on, but cannot read your notes,
  identify your vault, or recognise the same device on another network from the
  beacon itself.
- Across the internet, devices find each other through a public distributed hash
  table (DHT) using daily rotating topics derived from the vault's discovery
  key. Joining it starts with a request to public entry nodes
  (`hyperdht.org`, run by the makers of the DHT library), which see your
  device's IP address and connection routing, as does every peer the connection
  then passes through, as any peer-to-peer connection does. The contents of the
  connection are end-to-end encrypted using a Noise handshake, and only devices
  you have explicitly paired can join your vault.

If you never pair a second device, Hypha makes no network connections for
synchronisation at all.

## On-device language models

On a Mac, iPhone or iPad with Apple Intelligence (macOS 27 / iOS 27), Hypha uses
the system's **on-device** language model, and never a server — not Apple's
Private Cloud Compute, not anyone else's. On a Mac or PC you can also choose,
under Settings → Language models, models that Hypha downloads when you ask and
runs on that computer (*Model downloads* below), or a model server you run
yourself on that same computer. Hypha connects to such a server only at the
computer's own address (`localhost`) and skips models whose name marks them as
cloud models; what your server does with a request after that is up to it. The
models are used for:

- **Pictures in notes** get a one-sentence description of what they show, so
  search can find them. The text in a picture and the handwriting on a
  whiteboard are read on the device too, by the operating system or by the model
  you chose.
- **Recordings and dictation** are turned into text on the device, by the
  operating system's on-device speech recognition or by the model you chose. The
  audio is not sent to Apple or anyone else.
- **Talking to hypha** (iPhone): what you say is turned into text on the device,
  and the sound is not kept. To answer, Apple's on-device model reads your
  question and short passages of your notes, and the iPhone's own voice reads the
  answer aloud. The sentence is kept in a file iOS protects until it is
  answered, put into a note or discarded, and for at most about a week. Nothing
  is written into your notes unless you tap to do so.
- **Web clips** of pages that do not say what they are: the model reads the
  clipped page, decides which of your note types it fits, copies the facts the
  page states into the note's properties and writes a short summary. Values the
  page does not contain are discarded. This can be turned off in Settings →
  Capture & web clips.
- **The summary of the day**, only if you turn it on (each vault asks once):
  the model reads the notes you wrote or edited that day and writes a short
  summary into your daily note. The list of open and finished tasks next to it
  is taken from your notes, not from the model. The notification that brings
  you there carries a fixed text and nothing from your notes.
- **Suggestions**: titles, theme names, and the tasks and reviews in Tidy.

In none of these cases does Hypha send anything off the device. The
descriptions, properties and summaries are part of your notes: encrypted, and
synced to your other devices like the rest of the note.

**Note types** (Movie, Recipe, and the ones you make): their names, field
labels, and every note's property values are encrypted inside your vault with
XChaCha20-Poly1305 under your vault's keys, just like note titles and bodies.

## Optional features that make network connections

These are off unless you turn them on or use them — update checks and publication
data, which are on from the start, say so below — and each is listed because it is
the only way data leaves your device:

- **Update checks.** The desktop app checks for a new version by requesting a
  file from GitHub. This reveals your IP address to GitHub, as visiting any web
  page would, and nothing about you or your notes is sent with the request. The
  check runs by itself about ten seconds after the app starts and then every
  hour while it is open, and whenever you open Settings → Updates or ask for
  it. (Until 18 November 2026 this policy said the check never ran at
  startup or in the background. That was wrong: it has run this way since the
  first desktop release.)
- **Publishing a note to the web.** If you explicitly publish a note, its
  contents are uploaded to storage that you configure and control. Only notes you
  choose to publish are ever uploaded.
- **Notifications on iPhone.** If you turn on message notifications for a vault
  and use a relay configured with Apple push credentials, the relay sends a
  constant, content-free wake alert ("hypha — New activity") through Apple's
  Push Notification service (APNs) when a new chat message, comment, or mention
  arrives in that vault. Neither the relay nor Apple ever receives message text,
  note titles, sender names, vault names, or message contents. The relay knows
  your phone's APNs device token, your device's public key, which vault scope it
  belongs to, when a wake was sent, and that an incoming change was flagged as a
  chat message, comment, or mention; Apple sees only the app identifier, your
  phone's APNs token, the delivery time, and the generic alert text. Off by
  default; there is no separate push gateway — pushes are served only by a relay
  entitled to sync that vault.
- **Model downloads, on a Mac or PC.** When you press Download under Settings →
  Language models, Hypha fetches that model's files (about 0.5 to 2.3 GB) from
  Hugging Face (`huggingface.co`), which sees your IP address and which model you
  asked for. Nothing is downloaded unasked, and nothing from your notes is sent.
  On an Apple device the system may fetch its own speech model from Apple the
  first time a recording is turned into text; the recording stays on the device.
- **Semantic search.** Its engine and model ship inside the app and run
  entirely on your device; no note text is sent anywhere. (From 0.99.47 until
  1.0.0 the app carried no such engine and semantic search was off.)
- **Web clipping.** If you save a web page, Hypha fetches that page, and may
  fetch images it references, from the sites that host them. When the page
  says what it is about (a film, a recipe, a book, a product, an event), Hypha
  reads that from the page itself and fills in the note's properties; for such
  a page it also fetches the page's main picture once, to use as the note's
  cover. No other site is asked for anything, except for publications (next
  entry) — details the page does not state stay empty.
  Some sites refuse every request that does not come from a web browser. When
  a site refuses Hypha that way, the Mac and PC apps open the page once more in
  a hidden browser window of their own: the page's scripts run and its
  pictures load (the site's check needs them), but it cannot use your camera,
  microphone, location or notifications or start a download, no video, audio,
  fonts or styles are loaded, and the cookies it sets are kept apart from the
  rest of Hypha and thrown away when Hypha quits.
- **Publication data.** When you save a book or article, or a PDF or e-book in
  your vault names one, Hypha looks up its details by its identifier (DOI, ISBN,
  or a PubMed, OpenAlex or German National Library number). That identifier, and
  nothing else from your notes, goes to Crossref (`api.crossref.org`), OpenAlex
  (`api.openalex.org`), the German National Library (`services.dnb.de`) and lobid
  (`lobid.org`); they see your IP address and can tell which work you looked up.
  This is on by default and also runs without asking, for example when you add a
  PDF or import a work's reference list; turn it off with *Look up publication
  data* under Settings → Capture & web clips. If you keep the PDF option ticked
  when saving a work, its PDF is downloaded from the site that hosts it.
- **Searching the web for selected text.** If you choose *Search the web for …*
  on text you selected, your browser opens the search engine set under Settings →
  Editor (DuckDuckGo unless you change it) with that text.
- **Link previews in chat.** When you paste a link into the vault's chat, your
  device fetches the first part of that page to make the card (title,
  description, picture); the site sees your IP address, as visiting it would.
  The card then syncs with the message; the other devices fetch nothing.
- **External images, and web pages embedded in notes.** A note can point at an
  image on someone else's server, or embed a whole web page. Both are off by
  default, under Settings → Privacy: until you turn one on, or press
  the button on that particular image or page, nothing is requested. They are
  listed apart from everything above because they are the only ones that are
  not a single thing you asked for — loading them happens **every time the note
  is opened**, and notes arrive from the people you sync with, so what gets
  requested may be a site someone else chose. Turning either on tells the site
  your device's network address and when you opened the note; an embedded page
  additionally runs that site's own code on your device, inside a sandbox that
  cannot reach your notes, open windows, or use the camera, microphone or
  location.
- **Weather in daily notes.** A daily note can record its day's weather. To do
  that Hypha sends a position and a date to [Open-Meteo](https://open-meteo.com),
  a weather service, and nothing else — no identifier, no note text. The
  position is either a place you chose under Settings → Daily notes — what you
  type to find it is sent to Open-Meteo's place search — or, if you allow it,
  your device's location reduced to about a kilometre before it is stored or
  sent. Nothing is sent until you have done one of those two things;
  the switch beside them turns the feature off. Open-Meteo sees your IP
  address, as any site you visit does.
- **Calendar subscriptions.** Under Settings → Calendars you can give a Mac
  or PC the address of a calendar (a webcal or `.ics` link). That computer
  fetches the file from the address you entered, about once an hour while the
  app is open, and from nowhere else; the host sees your IP address and the
  request, as any site you visit does, and receives nothing from your vault.
  The fetched events are stored encrypted on that computer (`projection.sqlite`)
  and are not synchronised to your other devices; only the calendar's name,
  colour and kind sync with the vault. The address itself stays on the computer
  you entered it on. A calendar server that wants a sign-in, such as Nextcloud,
  also gets the username and app password you entered; they stay in that
  computer's keychain, go to that server and nowhere else, and are never in your
  vault. Remove the calendar and its events leave that computer.
- **Microsoft calendars.** Under Settings → Calendars you can sign in to a
  Microsoft account (Outlook.com or Microsoft 365). The sign-in happens in your
  browser, on Microsoft's own page; hypha asks only to read your calendars.
  Microsoft gives that computer a token, which stays in its keychain and is
  never in your vault. The computer then reads the calendars you chose from
  Microsoft (`graph.microsoft.com`) about once an hour while the app is open,
  and from that computer only. Microsoft sees the request and your IP address
  and receives nothing from your vault. The fetched events are stored encrypted
  on that computer only, like a subscribed calendar's above. Remove the
  account's last calendar and the token is deleted; you can also withdraw
  hypha's access in your Microsoft account at any time.
- **The place of a quick capture or photo, on iPhone and iPad.** With *Record the
  place* on (Settings → Capture & web clips, off by default), the place is given
  a name by Apple's geocoder, which is sent a position rounded to about a
  kilometre — when you make a quick capture, and when you open a photo's Info.
  With it off, nothing is sent and a photo's place stays rounded coordinates.
- **Local MCP server, on desktop.** Off by default, under Settings → Local MCP.
  When enabled, programs on this computer presenting an API key you created can
  read the vaults you checked on this device while those vaults are open and
  unlocked and, where you allowed it for that key, change them: edit notes,
  notebooks, tags and reminders, use the trash, post in chat, or publish a note to
  your own web storage, which you confirm each time. Nothing else leaves the device
  by itself; if you connect an external AI agent, whatever that agent sends to
  its own model provider is governed by that agent's policy, not Hypha's.

## Permissions the app asks for

- **Local network** — to find and connect to your other devices on the same
  Wi-Fi. Declining it means local sync will not work; everything else does.
- **Camera** — only when you take a photo or video for a note, scan a document,
  or scan the pairing code when you add a device.
- **Microphone / Photo library** — only when you choose to record, dictate, talk
  to hypha or attach something.
- **Speech recognition** — to turn what you record, dictate or say to hypha into
  text, on the device.
- **Face ID** — only if you turn on unlocking a vault with it.
- **Notifications** — when you first set a reminder, or turn on "Notify me
  about new messages" for a vault. Declining it means no reminder and no
  message notification is shown; everything else works.
- **Location** — only if you press *Use my location* under Settings → Daily notes,
  or turn on *Record the place* on an iPhone or iPad, and only at reduced
  accuracy. It is used for the weather line in daily notes and for the place of a
  quick capture or photo, and for nothing else. Declining it leaves everything else
  working; you can still type a place instead.

None of these send data anywhere except location, which goes to the weather
service and the geocoder described above. The rest are used to put data into
your vault.

## Children

Hypha is not directed at children and collects no data from anyone, including
children.

## Third parties

Hypha has no advertising, no attribution frameworks and no analytics
providers. The third parties it talks to on your behalf are the ones listed
above, each only for the feature named: the weather service and Apple's
geocoder (a coarse position), GitHub (update checks and release notes), the
DHT's entry nodes and the peers and relays of your vault (sync), Apple's push
service (notifications), Hugging Face (model downloads), Crossref, OpenAlex, the
German National Library and lobid (publication data), the search engine you
choose, the calendars you subscribe to, the sites you clip, preview or embed, and
the storage you publish to. The developer receives
nothing, except through the beta relay service if you enrol in it.

## Your rights

Because the developer holds no data about you, there is nothing to request,
correct, export or delete from any server. Your data is in your possession. You
can export it or delete it from within the app at any time, and uninstalling the
app removes it from that device.

## Changes to this policy

If this policy changes, the updated version will be published at the same
address and the date at the top will change. Material changes will be noted in
the app's changelog.

## Contact

**krst@riseup.net**
