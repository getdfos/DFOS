DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.12

_Built 18 Dec 2026._

- **A loop start you move lands on a zero crossing.** Turning a knob or the encoder on LOOP START now goes on to the next place where the wave crosses zero, so a loop does not click where it starts. It follows Settings > CHOP AT ZERO CROSSING (On as first installed). Loops already set keep their place and sound as before.
- **The plugin check finishes.** The read-only check (an empty dfos-check-plugins file on the card) now lists the unit's own folders first, skips duplicate and socket files, and reads the plugin libraries last and only a bounded number of them, so the log always reaches its end.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
