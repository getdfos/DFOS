DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.92

_Built 5 Dec 2026._

- **Screenshots:** press STOP and ERASE together to save the screen as a picture (PNG) in the Screenshots folder on your card. It doesn't matter which you press first; the second one does nothing else, so nothing is erased and playback doesn't stop. The file is named by date and time when the MPC's clock is set, otherwise by number.
- **A plugin's own knobs:** a plugin that names its Knob FX in its plugin.json now gets them in DFOS. SHIFT + K1-K3 on its page turn its maker's SHIFT knobs, and a plugin without a DFOS faceplate gets its maker's three knobs as the page's first row. If that list can't be read, DFOS says so and keeps its usual rows.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
