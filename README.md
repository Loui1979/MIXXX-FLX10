# Pioneer DDJ-FLX10 mapping for Mixxx

**Work in progress — testers welcome.**

A community controller mapping for the Pioneer DDJ-FLX10 in Mixxx, plus a Linux
daemon that drives the jog-wheel LCD screens from Mixxx's own track analysis:
coloured moving waveform, full-track overview, playhead, BPM / time, album art.

Tested on Mixxx 2.7.0 (Flatpak nightly) on MX Linux. The mapping files target
Mixxx 2.6+.

## Status

### Working on my FLX10
- All 4 decks and mixer channels, transport, jog wheels
- Beat Jump forward/back search buttons
- Hot Cue pads light up in their Mixxx cue colours (empty pads stay dim)
- Channel VU meters
- Sound through the FLX10's USB sound card — in Mixxx Sound Hardware use
  `JACK → DDJ-FLX10 Analog Surround 4.0` (that lets the sound through the FLX10
  mixer on my system)
- Jog screens (Linux only, with the daemon — see [HID/README.md](HID/README.md)):
  - coloured moving waveform and full-track overview
  - smooth playhead marker, BPM, countdown time
  - album art

### Not working yet / known issues
- Pad modes other than **Hot Cue** are not mapped yet: Pad FX, Beat Jump pads,
  Sampler, Beat Loop, Key Shift, Keyboard, Pad FX 2
- The moving waveform on the jog screen looks vertically squashed; there is no
  waveform zoom setting yet
- Elapsed-time mode has not been checked
- Jog screens are Linux only (one-time udev rule for USB access, then no root),
  and Windows / macOS are untested

## Repository layout

| Path | What it is |
|---|---|
| `Controllers/` | The MIDI mapping: `Pioneer-DDJ-FLX10.midi.xml` + `Pioneer-DDJ-FLX10-script.js` |
| `HID/` | Jog-screen daemon for Linux — see [HID/README.md](HID/README.md) |
| `tools/` | USB capture and decode scripts used to reverse-engineer the FLX10 |
| `captures/` | Findings from our rekordbox USB captures (protocol notes) |
| `CREDITS.md` | Who did what |
| `LICENSE` | Unlicense (public domain) for this repo's own work |

## Install the mapping (pads, mixer, jogs, lights — no screens)

1. Copy these two files into your Mixxx controllers folder:

   | OS | Controllers folder |
   |---|---|
   | Linux (Flatpak) | `~/.var/app/org.mixxx.Mixxx/.mixxx/controllers/` |
   | Linux (deb / rpm) | `~/.mixxx/controllers/` |
   | Windows | `%LOCALAPPDATA%\Mixxx\controllers\` |
   | macOS | `~/Library/Application Support/Mixxx/controllers/` |

   Files: `Controllers/Pioneer-DDJ-FLX10.midi.xml` and
   `Controllers/Pioneer-DDJ-FLX10-script.js`.

2. Start Mixxx → **Preferences → Controllers**.

3. Select the DDJ-FLX10 MIDI port, tick **Enabled**, and load
   `Pioneer-DDJ-FLX10.midi.xml` (the script loads with it).

4. **Preferences → Sound Hardware**: pick your outputs. With the FLX10's USB
   sound card, `JACK → DDJ-FLX10 Analog Surround 4.0` works on my setup.

> I have only driven this mapping through my daemon's virtual MIDI port
> (`DDJ-FLX10 (live)`) so far. Plain MIDI mode is the intended baseline — if you
> try it without the daemon, please report what works.

## Jog-wheel screens (Linux, experimental)

The jog displays need a small daemon that keeps the kernel drivers bound, opens
a virtual MIDI port for Mixxx and writes the screen data over hidraw. Full
instructions, settings and troubleshooting: **[HID/README.md](HID/README.md)**.

## Credits

- **Victor Pineda (Veezuhz)** — earlier FLX10 work this repo builds on:
  [Veezuhz/Mixxx_FLX10_Controller_Mapping](https://github.com/Veezuhz/Mixxx_FLX10_Controller_Mapping).
  His: the **audio unlock** (7 vendor control transfers; fixes "no audio driver"
  on Linux), the original jog-screen daemon and HID mapping (now in
  `HID/experiments/`), the waveform engine, the millisecond sub-second field
  fix, and his screen-protocol findings. He never got the screens rendering on
  Linux — he guessed at the display handshake and sent Serato's waveform packets.
- **Lougazi (Loui1979)** — this MIDI mapping and the channel-16 jog-display MIDI
  outputs; the **display handshake** (replaying rekordbox's captured SysEx init
  with the `50 00` keepalive over native ALSA MIDI puts the controller into live
  HID display mode with the kernel drivers still bound); the rekordbox-native
  screen protocol (`0x21` state/clock, `0x37` overview, `0x38` scrolling
  waveform, `0x2b` album art) that replaced Serato's `0x36`; the live daemon
  (`HID/flx10_live_daemon.py`) with its virtual MIDI port and playhead PLL;
  and the USB capture tooling in `tools/` and `captures/`.

See [CREDITS.md](CREDITS.md) for details, and
[captures/FINDINGS_rekordbox_jogscreen.md](captures/FINDINGS_rekordbox_jogscreen.md)
for the protocol findings.

## License

This repo's own work is released under the [Unlicense](LICENSE) (public
domain). Veezuhz's code and Pioneer's protocol documentation remain theirs.
