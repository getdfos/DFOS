DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.52

_Built 12 Dec 2026._

- **Pad Mixer fader.** On the Pad Mixer the fader is the selected pad's level, as K1 is, and its strip moves with it. Before, it followed Settings > FADER CONTROLS and changed the track's level, so no pad strip moved.
- **Chop: knobs and the ASSIGN ALL bank chooser.** Turning a knob while ASSIGN ALL's bank chooser is up closes it and does the knob's job. Before, START and END could not be moved until the chooser was left. While the chooser asks a question, a knob says to answer it first.
- **Sample Record: an empty take says so.** A take with nothing in it says "Nothing recorded" and why (no sound over the threshold, or stopped too soon), even with MESSAGES off.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
