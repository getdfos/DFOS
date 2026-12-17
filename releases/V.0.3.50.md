DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.50

_Built 12 Dec 2026._

- **MIDI feedback.** Settings > MIDI, USB and Export > MIDI FEEDBACK (Off as first installed). On: every value learned with MIDI learn is sent back to its controller on its own CC and channel when it changes on the panel, by undo, or by a track's level, pan and sends automation while playing; all of them at once when a project opens or it is switched on, so motorized knobs follow. A value just moved by its own controller is not sent back. CC only.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
