DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.8

_Built 30 Nov 2026._

- **Fix: sounds no longer change a little each time they are saved.** A 16- or 24-bit WAV that was loaded and saved again came out one step quieter in every sample, and the loss added up over repeated saves and edits. Saving now gives back exactly what was loaded.
- **Fix: the streamed-sample log line** added in V.0.2.7 counted about seventeen times too much; it now counts the silent frames themselves.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
