DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.68

_Built 3 Dec 2026._

- **Automation for every knob:** while recording with the sequence playing, turning an insert effect's values is written into the sequence where it happens. That covers a track's four insert slots, a pad's four, the Pad FX insert, a return's effect and Main's eight, from the effect's page, Inserts, Patina, the Tape Machine or the mastering pages. Any Sample page value is written too (all but voices, mute group and STEREO), and so are the Pad Mixer's level and pan. Played back, the moves are heard live and in exports, and the project's own values stay as they were: stop, or set AUTOMATION to Off, and they come back. The Moves list shows each one.
- **Track level moves from the Mixer:** K1 and SHIFT + encoder on a Mixer strip now write the track's level while recording, as the fader does.
- **DFOS's effect plugins are offered as effects only:** Echo, Sweep, Crate, Motion, Space, Squeeze, Swirl, Reel, Hall and Program EQ are no longer listed as plugin tracks, and they now appear where an effect goes. A project that already has one on a track still opens it.
- **Octave on − / +:** on a plugin track's page, − and + move the pads an octave down or up, as SHIFT + encoder does. At either end the screen says so.
- **Firmware check:** a 1.3.0.12 or 1.4.0.8 unit is recognised by its stock app's size even when the system names its version another way.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
