DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.48

_Built 2 Dec 2026._

- **Preview of programs in the Browser:** with Preview on, resting the cursor on a program file (.xpm, .xtd, .xty, .pgm), in the Expansions packs or anywhere else, now plays it. A keygroup program plays one note, middle C (or its nearest note when no zone holds C), about two seconds, as a hit at velocity 100 would sound. A drum program plays one hit of its first pad that holds a sound. Only that one sample is read, so a large program does not hold the Browser up. When a program cannot be heard, the screen says why. PUSH loads it as before.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
