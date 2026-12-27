# Credits

## Victor Pineda — **Veezuhz**
Upstream: https://github.com/Veezuhz/Mixxx_FLX10_Controller_Mapping

Veezuhz did the hard reverse-engineering that keeps the Pioneer DDJ-FLX10 alive
on Mixxx. Specifically:

- **The audio unlock** (`HID/experiments/flx10_unlock_v2.py`) — he reverse-
  engineered the 7 vendor control transfers that unlock the FLX10's audio
  interface on Linux (before that the jog wheels reported "no audio driver").
  Our Sep 2026 rekordbox capture confirmed his 7 commands match rekordbox's
  own handshake exactly, in order. This unlocks audio only, not the screens.
- **The jog-screen (HID) groundwork** — the original screen daemon, the HID
  mapping (`HID/experiments/PioneerDDJFLX10-screen.js` / `.hid.xml`) and the
  screen-protocol findings that `HID/flx10_relay_daemon.py` builds on,
  including the millisecond sub-second field fix. His own notes say the
  screens never rendered for him on Linux ("unknown device-state gate"); he
  guessed at the handshake (`03 01` + `50 31` keepalive) and Serato's init
  SysEx, but did not capture rekordbox's actual display handshake. The
  waveform engine in `flx10_relay_daemon.py` is his engine adapted for this
  repo's daemon.

His repo snapshot is not published in this repo; the reference commit is
`c668a0b0aa3d1230e19806380f1a711ea7a0f271` (cloned 2026-09-12). Screen fixes
flow back upstream to him via the fork `Loui1979/Mixxx_FLX10_Controller_Mapping`.

**Thank you, Veezuhz, for keeping this controller alive on open-source software.**

## Lougazi — **Loui1979** (this repo)
- The MIDI mapping in `Controllers/` (Pioneer DDJ-FLX10 for Mixxx), including the
  **channel-16 jog-display MIDI outputs** (CC `0xBF` / Note `0x9F`) — the
  community discovery of the FLX10's channel-16 display CCs.
- `HID/flx10_live_daemon.py` — the native-driver live daemon: ep0 unlock
  without detaching, native MIDI handshake / keepalive, virtual
  `DDJ-FLX10 (live)` port, hidraw screen writer.
- **The display handshake** — captured a real rekordbox connect and found that
  replaying its SysEx init sequence (`HID/rb_init_sequence.json`, 323 ep3
  frames) with the `50 00` keepalive over the native ALSA MIDI port takes the
  controller off the "rekordbox" splash and into live HID display mode, while
  the kernel drivers stay bound. This is the piece Veezuhz never got.
- Rekordbox-native screen output in `HID/flx10_relay_daemon.py` and
  `HID/flx10_rb_waveform.py`: `0x37` overview, `0x38` full waveform, `0x21` /
  `xx27` state and clock, `0x2b` album art, playhead PLL smoothing.
- USB-capture tooling and protocol findings in `tools/` and `captures/`.

Veezuhz credits this work in his own repo:
- *"Protocol sourced from Loui1979 / community reverse-engineering of the FLX10"*
  (his mapping scripts)
- *"Loui1979 — community discovery of channel-16 display CCs"*
  (`FLX10-SCREEN-PROTOCOL-FINDINGS.md`, Credits)

## License

This repo's own work is released under the Unlicense (see `LICENSE`). Veezuhz's
work and Pioneer's documentation remain theirs.
