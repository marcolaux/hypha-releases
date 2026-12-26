# Installing Hypha

Hypha is a real notes app holding real notes. Read
[Known limitations](KNOWN-LIMITATIONS.md) before you put anything in it that you
would be upset to lose, and **keep your own backups**.

> The procedure below was written and checked long before it was ever walked
> by a stranger — so if a step does not match what you see, that is worth
> reporting rather than working around.

Downloads: <https://github.com/marcolaux/hypha-releases/releases>

---

## macOS

**Requirements: an Apple-silicon Mac (M1 or later), macOS 13 Ventura or newer.**

Intel Macs are not supported and there is no Intel build. This is deliberate,
not an oversight.

1. Download `hypha_mac_arm64.dmg` from the website's Download section. Not every
   release carries a DMG, so this one may be a few versions old; Hypha updates
   itself from there.
2. Open the `.dmg` and drag Hypha to Applications.
3. Open Hypha from Applications.

**What to expect on first run:** Hypha will ask for permission to find devices
on your local network. That is how it syncs to your other devices directly,
without a server. If you decline, the app still works; sync over Wi-Fi will not.

**Updates.** Hypha checks for updates and will offer to install them. From
0.98.9 the Mac updates through Sparkle: if the app was installed by an
administrator and you run it from a standard account, macOS asks for an
administrator password when you press *Restart to update* — that is the
update installing, not the app misbehaving. If a build turns out not to be
notarized, each update is signed with a different identity, so macOS asks you
to re-grant local-network permission after updating. A copy older than 0.98.9
that "updated" and came back on the same version needs one fresh install from
the DMG.

---

## Windows

The Windows build is **unsigned** and tested only occasionally — see
[Known limitations](KNOWN-LIMITATIONS.md). It is built for 64-bit Intel/AMD
(x64) only.

1. From the latest release, download the installer (`.exe`), or the
   `_portable.exe` if you want to run Hypha without installing it.
2. Run it. Windows SmartScreen warns about an unrecognised app because the
   build is not signed: choose **More info → Run anyway**.

The installed copy checks for updates and offers to install them.

## Linux

Three forms, x64 only, all unsigned and tested only occasionally:

- **Flatpak** (updates through `flatpak update` or your software center):
  ```bash
  flatpak install --user https://hypha.miniml.net/flatpak/hypha.flatpakref
  ```
- **AppImage**: download it, `chmod +x` it, run it. It checks for updates itself.
- **`tar.gz`**: unpack and run the `hypha` binary inside; it does not update
  itself.

---

## iPhone and iPad

**Requirements: iOS / iPadOS 16.4 or newer.**

The same app runs on both. An iPad gets the desktop layout (sidebar, notes
list and editor side by side, tabs, split panes); an iPhone gets the
one-panel-at-a-time phone layout. The iPad layout has been run in the
simulator only — no iPad hardware has been available — so expect rough edges
there, and see `docs/IPAD-DESIGN.md` §6 for what is known to be missing.

The iOS build is distributed through **TestFlight**. You need an invitation —
ask for one at the address in [SECURITY.md](SECURITY.md), or use the public
link on the releases page if one is posted.

1. Install **TestFlight** from the App Store.
2. Open the invitation link on the device.
3. Install **hypha notes** from TestFlight — that is the App Store listing
   name; the app itself appears on the home screen as **hypha**.

TestFlight builds expire after 90 days. When one does, update from TestFlight
again — **your notes are not affected**, they live on the device and on
whatever other devices you have paired.

**There is no `.ipa` on the releases page, and there will not be one.** From
0.13.0 the iOS build is an `app-store-connect` export — the package format Apple
accepts for TestFlight and the App Store, which iOS refuses to side-load at all.
Publishing it would offer a download that nobody, including the developer, can
install. TestFlight is the only way onto a phone.

(Before 0.13.0 the `.ipa` WAS published, as a `development` export installable
on devices registered to the developer account. That stopped being true the
moment the first TestFlight build was cut.)

---

## An always-on relay (optional)

Hypha syncs your devices directly, so both have to be awake at the same time.
Write on your phone with the laptop shut and the laptop gets it the next time
you open it — not before. A relay is a third peer that is always awake, which
removes that wait.

It holds **ciphertext only**. It is not a member of your vault and holds no
key that opens anything in it, and a stolen relay disk yields sealed blobs, not
notes. It is a convenience, not a backup, and nothing about syncing changes if
you never run one.

It wants a machine that is always on and that your devices can reach by
address — a home server, a NAS, a small VPS.

From the [releases page](https://github.com/marcolaux/hypha-releases/releases),
download `hypha-peer-compose.yml` and `hypha-peer.env.example` into an empty
directory:

```sh
mv hypha-peer-compose.yml docker-compose.yml
mv hypha-peer.env.example .env

docker compose run --rm peer init
docker compose run --rm peer entitle <scope> --discovery-key <key>
docker compose up -d
```

`init` creates the relay's key and prints its `relayRef`, the key your devices
check the relay against. A 1.0 relay has no passphrase and joins nothing, and
no device has to be online while you run these.

The `entitle` line comes from the app. On a device that is an admin of the
vault, open **Settings → Sync → Add a relay**: under *On your relay* it shows
the command with the vault's scope and discovery key filled in. Run it on the
relay — with Docker, what follows `hypha-peer` goes after
`docker compose run --rm peer`. Then, on the same page under *By address*,
enter the relay's address and the `relayRef` that `init` printed. The relay
list travels inside the vault, so the vault's other devices learn the address
when they next sync.

The relay listens on port 8443 unless `--listen` (or `HYPHA_PEER_LISTEN`) says
otherwise. **Phones need `wss://`**: put a web server that terminates TLS with a
real certificate in front of it and enter `wss://relay.example.com`, no path. A
plain `ws://` address works from a Mac or PC only.

Afterwards, `docker compose logs -f` shows what it is doing and
`docker compose exec peer node /app/dist/cli.cjs status` prints a snapshot
without disturbing it.

Two things worth knowing before you rely on it. Its data volume holds
`relay.key`, the relay's identity and the only key to the files it stores, so
**back it up** — losing it means setting the relay up again under a new key
(your notes are unaffected; they live on your own devices). And
`docker compose run --rm peer usage` shows how much it stores; `prune`, run
with the relay stopped, drops what the vault no longer needs.

**hypha's own relay, by invite code (beta).** If you were given an invite code,
you do not need a relay of your own: on a device that is an admin of the
vault, open **Settings → Sync → Add a relay**, enter the code under *hypha's relay*, and the vault is enrolled on
hypha's relay with a small quota of vaults and storage per code. The relay sees
ciphertext only, like any relay; the service behind the codes can see your
key's public half, the ids and discovery keys of the vaults enrolled with it, the
signed membership changes that show an admin asked (device public keys and
roles), how many bytes they store, and your IP address — never vault keys, note
content, or an email address (there is none). **Stop using** in the same place un-enrols the vault.

---

## Setting it up

Hypha has **no account and no server**. There is nothing to sign up for and no
password to recover.

- **First device:** Hypha creates the vault and shows you its 24-word recovery
  key, once. There is no passphrase. If you lose every device and the recovery
  key, the notes are gone. Nobody can reset it. Write it down somewhere
  safe — a password manager, or paper.
- **Second device:** on the first device, open **Settings → Sync → Add a
  device…**. On the new device, scan the QR code it shows or paste its link,
  then enter the 6-digit code and confirm. The two devices sync directly to
  each other, over Wi-Fi when they are on the same network and over the
  internet when they are not.

Sync needs both devices to be running. There is no server holding a copy while
one of them is asleep.

**Optional models (desktop).** Search by meaning works as installed. The
language, picture and speech features of a computer without Apple's own are set
up under **Settings → Language models**: point hypha at a model server on the
same computer, or download a model there — about 2.3 GB for text, 1.5 GB for
pictures and handwriting, 0.6 GB for speech, from Hugging Face, only when you
press Download.

---

## If something goes wrong

**Report it.** The address is in [SECURITY.md](SECURITY.md). For a
security problem, use that address and please do not post it publicly first.

Useful things to include:

- what you did, and what happened instead;
- the version (Settings → Updates shows it);
- your OS version;
- whether it involved two devices, and if so what each was doing.

**Do not send your notes or a backup file** to report a bug. A backup is an
export of your vault: its contents are sealed, and it should still be treated
as sensitive — see [SECURITY.md](SECURITY.md).
