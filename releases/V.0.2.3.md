DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.3

_Built 30 Nov 2026._

- **Erase a whole pad bank:** hold ERASE and press PAD BANK to erase the notes of the 16 pads in the bank shown, on the current track and sequence. DFOS asks first ("Erase 12 notes in bank B of T03? B1 YES"); B1 erases, anything else (or waiting six seconds) leaves everything as it was. One undo brings the notes back. The pads' sounds and settings stay. On an audio track the bank's regions are removed and its pads emptied.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
