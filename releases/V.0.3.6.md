DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.6

_Built 7 Dec 2026._

- **A faceplate for every plugin.** A plugin's page now opens on its faceplate. A plugin without a panel of its own gets one made for it: its name and its values as knobs, up to fifteen, the one K1 turns ringed. PUSH switches to all its values and back; SHIFT + B3 shows its live picture. The LCD looks draw faceplates too.
- **MIDI learn: forgetting waits for you.** Turning the knob of a learned value asks "Forget CC n?". Until now the same turn's next steps answered it at once, so the mapping was forgotten while the knob was still moving. Now only a turn after the knob has been still for a moment forgets it, and the question stays on screen while you turn.
- **Chop: the tab you choose keeps its knobs.** With SHIFT still held after SHIFT + B1, B2 or B3, K1-K3 now show and set the chosen tab's values (AMP ENV, TUNE, FILTER and so on) instead of ZOOM START, ZOOM END and THRESHOLD. The next press of SHIFT brings the zooms back.
- The manual on the card is the newest one from the website.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
