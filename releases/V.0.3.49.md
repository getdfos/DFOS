DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.49

_Built 12 Dec 2026._

- **Note On and the double hit guard.** A pad that bounces as it goes down no longer ends its note: a pad let go within 60 ms of its hit holds its note until that time is up, and an echo press keeps it held. Chords played on several pads with Note On (16 Levels too) now hold every note. A Note On tap shorter than 60 ms sounds for about 60 ms.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
