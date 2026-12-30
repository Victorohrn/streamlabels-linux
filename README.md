<img src="assets/icon.svg" width="64" height="64" alt="">

# streamlabels-linux

A Linux replacement for the Streamlabs **Stream Labels** app. It keeps a folder of small
text files (`most_recent_follower.txt`, `session_top_donator.txt`, `all_time_top_cheerer.txt`, …)
up to date while you stream, so OBS text sources can show your latest follower, top tipper,
sub count and so on, exactly like the Windows/macOS app did.

![Terminal demo: streamlabels test fills 120 label files with sample values, then the newest follower, the top tipper and the top cheerers are read from their text files](assets/demo.gif)

Streamlabs never shipped the Stream Labels app or their OBS plugin for Linux. This daemon talks
to the same Streamlabs socket that Streamlabs Desktop uses, and optionally to Twitch directly.

* Streamlabs **alerts** (Alert Box, Event List, Goals, Chat Box) are *browser sources* and already
  work in OBS on Linux. Copy the widget URL from the Streamlabs dashboard into an OBS Browser
  Source. Nothing in this repo is needed for alerts.
* Stream **labels** (text files) are what was missing. That is what this provides.

## What you get

A `StreamLabels` folder (default `~/Documents/StreamLabels`, localised, e.g. `~/Dokument/StreamLabels`)
with one `.txt` per label, about 150 files. Names and default formats follow the official Stream Labels
app, so a scene built on Windows keeps working with the same file names.

For each period `session_`, `weekly_`, `monthly_`, `30day_` and `all_time_`:

| Tips | Bits | Subs | Gifted subs |
|---|---|---|---|
| `*_top_donator` ("name: $5.00") | `*_top_cheerer` ("name: 500") | `*_top_subscriber` ("name: months") | `*_top_sub_gifter` ("name gifted 3 times") |
| `*_top_donators` (list, per person) | `*_top_cheerers` (list) | `*_top_subscribers` (list) | `*_top_sub_gifters` (list) |
| `*_top_donations` (biggest single tips) | `*_top_cheers` (biggest single cheers) | `*_subscriber_count` | `*_gifted_sub_count` |
| `*_donation_amount` (sum) | `*_cheer_amount` (sum) | `*_subscriber_score` (sub points) | |

Plus:

* `most_recent_follower`, `most_recent_subscriber`, `most_recent_resubscriber`, `most_recent_sub_gifter`,
  `most_recent_donator`, `most_recent_donation_amount`, `most_recent_cheerer`, `most_recent_cheer_amount`,
  `most_recent_raider`, `most_recent_raid_viewers`
* session lists and counts: `session_followers`, `session_follower_count`, `session_subscribers`,
  `session_resubscribers`, `session_sub_gifters`, `session_donators`, `session_cheerers`, `session_raiders`,
  `session_most_recent_*` for each, `session_top_raider`
* totals: `total_cheer_amount`, `total_donation_amount`, `total_subscriber_score`,
  `total_follower_count` *, `total_subscriber_count` *
* trains: `followtrain_clock/counter/latest_follower`, `subtrain_clock/counter/latest_sub`,
  `donationtrain_clock/counter/latest_donator/latest_amount/total_amount` (`train_duration`, default 5 min)

`*` needs the optional Twitch connection (see below). "Top" means the highest *cumulative* amount per
person in that window; `*_top_donations` / `*_top_cheers` rank single events. Weekly and monthly are
calendar windows (Monday, 1st); 30day is rolling.

Any label can be reformatted in the config, e.g. `all_time_top_donator = "{name}"` or
`most_recent_donator = "{name} - {formatted}"`. Run `streamlabels test` to fill every file with sample
values while you lay out your scene (existing files are backed up to `.before-test/` first).

**Already have a Stream Labels folder from Windows?** Point `output_dir` at it. On first start the daemon
reads it: every old file stays as a fallback value, and the all-time top tipper/cheerer/gifter lists are
parsed into history so the all-time stats keep counting from your real totals instead of from zero.
(`streamlabels import-legacy [dir]` does the same by hand.)

## How it works

Streamlabs Desktop is open source ([streamlabs/desktop](https://github.com/streamlabs/desktop),
GPL-3.0). Its `app/services/streamlabels/index.ts` shows that labels arrive over the Streamlabs
Socket.IO server (`https://sockets.streamlabs.com`) as ordinary socket events: individual
`follow` / `subscription` / `donation` / `bits` / `raid` events, plus a `streamlabels` event that
carries a complete `{filename: value}` map computed server-side.

This daemon:

1. connects to that socket with your account's **Socket API token** (the public one from the
   dashboard, same one third-party bots use);
2. turns every event into label updates and persists them (`~/.local/state/streamlabels/state.json`),
   so "most recent follower" survives restarts;
3. Streamlabs also pushes its own ready-made `streamlabels` map (108 labels, verified with a plain
   socket token) every time something happens: your full account history, your Streamlabs label
   templates, totals, `donation_goal`. Those values are written as-is and win over the daemon's own
   computed values for the same file name. The daemon's own values cover what the map does not
   (raids, trains, a few extra counts) and keep the folder alive if the map stops coming;
4. optionally connects straight to Twitch (EventSub websocket + Helix) for follower/sub totals
   and for events even when Streamlabs hiccups.

Files are written atomically; OBS re-reads a file about once a second.

## Install

Requires Python 3.11+ (CachyOS/Arch: `sudo pacman -S python`), `git`, and OBS with a text source.

```bash
git clone https://github.com/Victorohrn/streamlabels-linux ~/streamlabels-linux   # or copy this folder anywhere
~/streamlabels-linux/install.sh
```

The installer creates a private virtualenv in `~/.local/share/streamlabels`, links
`~/.local/bin/streamlabels`, writes `~/.config/streamlabels/config.toml`, and registers a
`systemd --user` service (not started yet). Re-run it to upgrade. `uninstall.sh` reverses it.

## Configure

1. Streamlabs dashboard → **Settings → API Settings → API Tokens → "Your Socket API Token"** → Copy.
2. Edit `~/.config/streamlabels/config.toml` and paste it into `socket_token = "..."`.
3. Start it:

```bash
systemctl --user enable --now streamlabels
journalctl --user -u streamlabels -f      # should say "Streamlabs socket connected"
```

Send a test alert from the Streamlabs dashboard: the journal logs it as an ignored TEST event
(set `count_test_events = true` to count them while you are setting things up). Some dashboard
test buttons (gifted subs, the "Kevin" follow) send events *without* the test flag; names in
`ignore_names` are dropped regardless, and `streamlabels forget NAME ...` scrubs any that got
through. Streamlabs' own label map never counts tests, so the official labels stay clean either way.

Treat the socket token like a password. It only grants read access to your event stream, but
anyone who has it can see your tips and followers in real time. Regenerate it in the dashboard
if it leaks.

## OBS setup

For each label:

1. **Sources → + → Text (FreeType 2)**, name it after the label.
2. Tick **Read from file**, browse to `~/Documents/StreamLabels/<label>.txt`.
3. Pick font, colour, outline; position it.

Notes:

* Flatpak OBS (`com.obsproject.Studio`) ships `text-freetype2` and `obs-browser` and has host
  filesystem access, so reading the files works without extra permissions.
* Session lists (`session_followers`) are one line; set `list_separator = "\n"` for one name per
  line and tick *Chat log mode* or enable *Word wrap* in the text source if you prefer.
* The daemon only writes a file when its value changes, so OBS does not flicker.

Alerts and notifications: Streamlabs dashboard → **Alert Box** → copy the widget URL → OBS
**Browser Source**, 1920×1080, "Shutdown source when not visible" off. Same for Event List, Goals,
Chat Box. These are plain web pages; they work identically on Linux.

## Commands

```
streamlabels run [--dump] [-v]   run in the foreground (what the service does); --dump logs raw events
streamlabels init                write the config template and create folders
streamlabels test                fill every label file with sample values (for scene layout)
streamlabels show                print the current value of every label
streamlabels reset-session       start a new "session" (session_* labels back to zero)
streamlabels forget NAME [...]   drop recorded events from these names (test alerts that slipped through)
streamlabels import-legacy [DIR] import history from an existing Stream Labels folder
streamlabels twitch-login        device-code login for the optional Twitch connection
streamlabels paths               print config/state/output/pid paths
```

`systemctl --user reload streamlabels` also resets the session (it sends SIGUSR1; SIGUSR2 makes the
daemon re-read its state file). By default a new session starts whenever the daemon starts; set
`session_reset_on_start = false` to reset only manually, e.g. from a Stream Deck/keybind running
`streamlabels reset-session`. Note that the `session_*` labels Streamlabs itself provides follow
Streamlabs' idea of a session (it resets them around your stream), not this command.

Every raw event is appended to `~/.local/state/streamlabels/events.jsonl` (5 MB, rotated once) so
odd payloads can be inspected later; `raw_log = false` turns that off.

## Optional: talk to Twitch directly

Streamlabs relays Twitch follows, subs, bits and raids, so most people never need this. Enable it
to get `total_follower_count` / `total_subscriber_count`, to seed `most_recent_follower` from
Twitch on startup, and to keep receiving events if the Streamlabs socket is down.

1. <https://dev.twitch.tv/console/apps> → *Register Your Application* (needs 2FA on the Twitch
   account). Name: anything; OAuth redirect: `http://localhost`; Category: *Broadcaster Suite*;
   Client Type: **Public**. Copy the **Client ID**.
2. In the config: `[twitch] enabled = true`, `client_id = "..."`.
3. `streamlabels twitch-login` → open the printed URL *as the streamer*, enter the code.
4. `systemctl --user restart streamlabels`.

Scopes requested: `moderator:read:followers`, `channel:read:subscriptions`, `bits:read`. The token is
stored in `~/.config/streamlabels/twitch-token.json` (mode 600) and refreshed automatically.
When Twitch is enabled, the Twitch events relayed by Streamlabs are ignored so nothing is counted
twice (`relay_twitch_events = "auto"`).

## Troubleshooting

* `Streamlabs rejected the socket token`: re-copy the token; Streamlabs occasionally rotates
  them when you change account links.
* Files never change: `journalctl --user -u streamlabels -f`, then send a dashboard test alert
  with `count_test_events = true`. Also check `streamlabels paths` matches the folder OBS reads.
* Values look stale after a crash: the state file is only written after each event; nothing is
  lost except events that arrived while the daemon was down. With Twitch enabled, totals are
  re-polled every `poll_interval` seconds.
* `streamlabels run --dump -v` in a terminal prints every raw payload; `events.jsonl` keeps them.
* A label shows a test name such as "Kevin": `streamlabels forget Kevin`, and add the name to
  `ignore_names` if it keeps coming back.

## Why not port the official plugin?

The "Streamlabs Plugin for OBS" source is public ([stream-labs/obs-sl-browser](https://github.com/stream-labs/obs-sl-browser),
GPL-2.0) but it is a Windows-only Chromium Embedded Framework host: a separate `sl-browser.exe`
that embeds the Streamlabs web dashboard inside OBS and talks to the plugin over gRPC. The CMake
project declares a `WIN32` executable, its CI is PowerShell, and the label feature is just the
dashboard web app pushing text into OBS sources through that bridge. A Linux port would mean
re-doing the CEF host, gRPC bridge and Qt docking for Linux/Wayland to end up with a browser
window, which is not where the value is. The labels themselves come from the socket described
above, so a 600-line daemon reproduces the feature without any of that.

Other things that were checked and rejected: Streamlabs Desktop (no Linux build), the Stream
Labels app under Wine (Electron + login popups, fragile), OWN3D Pro plugin (archived Jan 2024,
X11 only), Casterlabs Caffeinated (Linux build not published), StreamElements overlays (browser
source labels work on Linux but tie you to StreamElements instead of Streamlabs tips).

## Development

```bash
python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'
.venv/bin/pytest            # unit tests + an end-to-end test against a local fake Streamlabs socket
```

MIT licensed. Not affiliated with Streamlabs or Logitech.
