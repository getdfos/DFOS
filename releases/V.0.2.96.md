DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.96

_Built 5 Dec 2026._

- **Chop, WRITE NOTES:** when you press ASSIGN ALL, the bank chooser now has a WRITE NOTES row (- / + or the wheel turns it on). With it on, the slices go to their pads as before and each one also gets a note in the current sequence, at its own time in the loop, so the sequence plays the loop back as it was. One undo takes back the pads and the notes together.
- If the track already has notes in this sequence, DFOS asks first: NO, PADS ONLY or REPLACE. Under the row it says whether the loop's tempo matches the project's; if it doesn't, the notes keep the loop's timing and won't line up with the bars. Notes that would start after the end of the sequence are left out, and DFOS tells you how many fit.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
