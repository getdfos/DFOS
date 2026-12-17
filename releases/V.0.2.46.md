DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.46

_Built 2 Dec 2026._

- **Mixer, SHIFT + encoder is the level:** on the Mixer, hold SHIFT and turn the encoder to change the selected strip's level in fine steps of 0.5 dB: a track, a submix, a return or Main. It works like K1, and undo brings the level back. A submix moves at least one percent a step.
- **USB outputs on the Mixer:** a submix's USB output is now on K3, and a return's on SHIFT + K3, shown in the knob's cell. A track's USB output stays on K3 OUTPUT, and Main's in Settings > USB Main Out. USB outputs you set before are kept.
- **New first-time settings:** on a card with no settings yet, MAX SAMPLE TIME starts at 10 min and THRESHOLD MAX SLICES at 32. If you already use DFOS, your settings stay as they are.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
