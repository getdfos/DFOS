DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.4

_Built 17 Dec 2026._

- **Beats on PERFORM's BOTH view.** − and + queue the beat before or after, each by its own switch, so an effect can be latched and the beat changed on the same screen. Back to the beat playing takes the queue away. The pads stay the effects and the encoder still chooses the FX pad.
- **LOOP heard at once.** Changing a pad's LOOP (off, forward, ping-pong) while it sounds is heard right away, not at the next hit. A loop turned off plays on to its END and stops there.
- **Web console Update tab: both zips.** The tab now takes "DFOS V.x.y.z FULL.zip" as well as the zip without the stem models. Stem models already on the card are kept and not copied again. Until now it refused every release zip; this works from this version on, so V.0.4.4 itself goes on the card from a computer.
- **The USB check reads more.** The read-only USB check (an empty dfos-usb-check file in autorun) now also lists the host mode drivers and the USB port's mode.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
