# DDJ-FLX10 jog screens — Linux live daemon

Drives the Pioneer DDJ-FLX10 jog-wheel LCDs from Mixxx: a coloured moving
waveform, full-track overview, playhead marker, BPM / time and album art — while
Mixxx keeps full MIDI control **and** the FLX10's USB sound card.

Main program: `flx10_live_daemon.py`.

## What shows on the screens

- **Moving waveform** in colour (low / mid / high bands from Mixxx's waveform
  analysis), scrolling from the `0x38` blob the firmware scrolls itself
- **Full-track overview** from the `0x37` packet stream (1200 columns)
- **Playhead / marker, BPM and time** from the `0x21` / `xx27` state packets,
  smoothed by a PLL in the daemon so Mixxx's coarse position updates don't
  twitch the display
- **Album art** — the track's cover from Mixxx, 80×80 JPEG in `0x2b` packets
- Track must be **in the Mixxx library and analysed** (Mixxx's analysis holds
  the waveform data)

## How it works

```
   Mixxx  ◄── virtual ALSA port "DDJ-FLX10 (live)" ──►  flx10_live_daemon.py
   mapping                                                      │
                                     native ALSA MIDI (ep3/ep2)  │  /dev/hidrawN (ep5 → LCDs)
                                                         DDJ-FLX10 hardware
```

1. The daemon sends the **7 vendor control transfers on ep0** (the audio / HID
   unlock) without detaching the kernel drivers.
2. It replays the rekordbox **SysEx initialisation** frames
   (`rb_init_sequence.json`) over the controller's native ALSA MIDI port and
   keeps the HID session alive with a periodic SysEx keepalive.
3. It opens a **virtual MIDI port named `DDJ-FLX10 (live)`**. Mixxx is pointed at
   that port instead of the hardware port. The daemon passes everything both
   ways (buttons and jogs → Mixxx; LEDs, VU and SysEx → the controller).
4. The mapping script sends **private SysEx IPC** (`F0 7D …`, private ID) with
   track load, position and BPM. The daemon consumes those and never forwards
   them to the controller.
5. On track load it finds the track in Mixxx's library database (by samples,
   BPM, duration), parses Mixxx's analysis file for the waveform, and uploads
   the `0x37` overview + `0x38` waveform to `/dev/hidrawN` (interface 5,
   128-byte packets, leading `0x00` report ID).

The older approach — the daemon claiming the whole device with libusb and
exposing a relay port — is still in `flx10_relay_daemon.py`, but the live
daemon only imports it as a library (waveform engine, packet builders, deck
state, IPC parsing). Running `flx10_relay_daemon.py` directly loses the FLX10
sound card.

### IPC (Mixxx → daemon, consumed)

| Event | SysEx | Daemon action |
|---|---|---|
| Track load | `F0 7D 01 <deck> <samples:4×7> <bpm×100:3> <dur_ms:3> F7` | library lookup → parse waveform → upload |
| Position | `F0 7D 02 <deck> <pos×1e6:3×7> F7` | update playhead → scroll |
| BPM | `F0 7D 03 <deck> <bpm×100:3×7> F7` | BPM readout |

Emitter is in `../Controllers/Pioneer-DDJ-FLX10-script.js`
(`_ipcTrackLoad` / `_ipcPos` / `_ipcBpm`, gated by `USER_CONFIG.enableHidDaemonIpc`).

## Requirements

- Linux, tested on MX Linux 25 (Debian 13), PipeWire with JACK, Mixxx 2.7.0
  Flatpak nightly. Both Flatpak (`~/.var/app/org.mixxx.Mixxx/.mixxx`) and native
  (`~/.mixxx`) Mixxx data folders are detected automatically.
- Python 3 with `pyusb` and `python-rtmidi`
  (`python3 -m venv .venv-relay && .venv-relay/bin/pip install pyusb python-rtmidi`)
- FLX10 plugged directly into the Linux host — **not** passed through to a VM
  (disconnect it in the VM first). On my ThinkPad it only enumerates on the
  USB-C / Thunderbolt port, not USB-A.
- USB access permission — install the udev rule `HID/99-ddj-flx10.rules` once
  (see Setup). After that the daemon runs as your normal user, no sudo; your
  user must be in the `plugdev` group or logged in at the console (`uaccess`).
- Mixxx **closed** when the daemon starts (the daemon needs the native
  `DDJ-FLX10 MIDI 1` port)

## Setup & run

1. Put `Pioneer-DDJ-FLX10.midi.xml` and `Pioneer-DDJ-FLX10-script.js` in your
   Mixxx controllers folder (see the main [README](../README.md)).
2. Make sure the mapping's `USER_CONFIG` has these values (they are the defaults
   in this repo's script):
   - `enableHidDaemonIpc: true` — sends position / track / BPM to the daemon
   - `enableJogDisplay: false` — leave off; the channel-16 MIDI deck info wins
     over the HID waveform and the LCD flickers/stops
   - `enableRekordboxSysex: false` — the daemon does the handshake itself
3. One-time: install the udev rule so your user can open the FLX10's USB and
   hidraw nodes without sudo:

   ```bash
   sudo cp HID/99-ddj-flx10.rules /etc/udev/rules.d/
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```

   Then replug the FLX10. (Skip this only if you plan to run the daemon with
   `sudo`.)
4. Plug in the FLX10 (power-cycle it first if another program or a VM was using
   it). Close Mixxx.
5. From the `HID/` folder, create the venv once and start the daemon:

   ```bash
   cd HID
   python3 -m venv .venv-relay
   .venv-relay/bin/pip install pyusb python-rtmidi
   .venv-relay/bin/python flx10_live_daemon.py
   ```

   Wait for `virtual port 'DDJ-FLX10 (live)' open`.
6. Start Mixxx → **Preferences → Controllers** → select the
   `DDJ-FLX10 (live)` MIDI port (in and out) → load
   `Pioneer-DDJ-FLX10.midi.xml`.
7. **Preferences → Sound Hardware**: on my setup `JACK → DDJ-FLX10 Analog
   Surround 4.0` passes audio through the FLX10's mixer. Any other output
   works too.
8. Load an analysed track. The jog screens fill in.

`Ctrl+C` stops the daemon and releases the device.

## Files

| File | Role |
|---|---|
| `flx10_live_daemon.py` | **the daemon** — ep0 unlock, native MIDI handshake, virtual `DDJ-FLX10 (live)` port, IPC, hidraw screen writer |
| `flx10_relay_daemon.py` | library + older relay daemon: waveform engine, packet builders (`build_xx21`, `build_xx27`, `cover_jpeg`), `DeckState`, `feed_playhead`, IPC parse |
| `flx10_rb_waveform.py` | Mixxx analysis file → rekordbox `0x37` / `0x38` waveform packets |
| `rb_init_sequence.json` | 324 verbatim rekordbox connect frames (ep3 / ep5 display init) |
| `99-ddj-flx10.rules` | udev rule: lets a normal user open the FLX10's USB and hidraw nodes (one-time install) |
| `experiments/` | Earlier HID work kept for reference: Veezuhz's original `flx10_screen_daemon.py`, unlock script, HID mapping (`PioneerDDJFLX10-screen.*`), libusb probes, `start-mixxx-hid.sh`, old README-SCREEN |

## Troubleshooting

- **`native 'DDJ-FLX10 MIDI 1' not found`** — Mixxx is still running, or a VM /
  another app has the controller. Close Mixxx, replug the FLX10.
- **`no hidraw node`** — the kernel HID driver is not bound (a libusb program
  like the old relay is holding the device). Unplug / replug.
- **`no permission for /dev/hidrawN`** or **`USB permission denied`** — install
  the udev rule (Setup step 3) and replug the FLX10, or start the daemon with
  `sudo` as a quick fallback. If it still fails, check `id` shows `plugdev`
  (or that you are logged in at the console, which grants the `uaccess` ACL).
- **`FLD10 not found on USB`** — controller not plugged in, or in a VM.
- After an unplug, stop and restart the daemon before starting Mixxx again.

## Limitations

- Linux only. Windows / macOS are not supported yet.
- No systemd service / auto-start yet; start the daemon by hand.
- No waveform zoom setting; the moving waveform looks vertically squashed on
  some tracks.
- Elapsed-time mode untested.

## Provenance — what came from where

**From Veezuhz** (earlier work, his repo snapshot @ `c668a0b0`):
- the **audio unlock** — 7 vendor control transfers on ep0 (fixes "no audio
  driver" on Linux; verified against rekordbox in our Sep 2026 capture);
- the first jog-screen daemon and HID mapping (`experiments/`), and the PWV5
  waveform engine adapted here as `flx10_relay_daemon.py`;
- the millisecond sub-second field fix and his screen-protocol notes.

He never got the screens rendering on Linux — his own notes call it an
"unknown device-state gate". His handshake was a guess (`03 01` + `50 31`
keepalive) plus Serato's init SysEx, and his waveform packet family was
Serato's `0x36`.

**Found here (Loui1979), Sep 2026 rekordbox capture** — see
[`../captures/FINDINGS_rekordbox_jogscreen.md`](../captures/FINDINGS_rekordbox_jogscreen.md):
- **Display handshake** — replaying rekordbox's captured connect SysEx init
  (`rb_init_sequence.json`, 323 ep3 frames) with the `50 00` keepalive over the
  native ALSA MIDI port takes the controller off the "rekordbox" splash and
  into live HID display mode, with the kernel drivers still bound.
- **Controller wedge** — after repeated claim / mode-switch cycles the FLX10
  stops drawing (rekordbox included); a full power-cycle clears it.
- **The "gate" was the wrong packet family** — rekordbox paints with `0x21`
  state + `0x37` overview + `0x38` waveform, not Serato's `0x36`.
- **`0x37` / `0x38` payload encoding** — 6-byte header (deck, type, LE16 seq,
  LE16 total count), 3-byte columns `[HIGH, LOW, MID]`; `0x37` = 30-packet /
  ~1200-column overview; `0x38` = one-time bulk upload (~24,766 columns at
  150 cols/s) that the firmware scrolls from the `0x21` / `xx27` playhead.
- **The rest of the screen** — `0x21` clock/state, `0x2b` album art (80×80
  JPEG), the playhead PLL smoother, and this live-daemon layout (ep0 unlock
  without detach, virtual `DDJ-FLX10 (live)` MIDI port, hidraw with `0x00` prefix).

**Credit:** waveform / screen protocol and the original engine: **Veezuhz** —
[Veezuhz/Mixxx_FLX10_Controller_Mapping](https://github.com/Veezuhz/Mixxx_FLX10_Controller_Mapping)
@ `c668a0b0`.
