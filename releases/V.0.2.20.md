DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.20

_Built 1 Dec 2026._

- **"Saved" means on the card:** after a save the message reads "Saving" until every file is on the SD card, then "Saved". The pads and buttons never wait for it.
- **Grid says when a bar repeats:** on a track shorter than its sequence, the bars past its length repeat earlier ones, and their notes are drawn hollow. The ruler now says REPEATS BAR 1 (or whichever bar) over such a bar.
- **Mixer names:** a name too long even at the smaller size now shows its first three letters, so the returns view reads DEL instead of DELA.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
