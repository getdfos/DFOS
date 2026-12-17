DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.102

_Built 5 Dec 2026._

- **Favourites open faster:** FAVORITES no longer checks every favourite on the card when it opens, only the rows on screen and the one you choose. A long list now opens at once.
- **Start-up pop, a test:** the log now records each sound step as DFOS starts. With an empty file named `dfos-pop-test` in the card's `autorun` folder, DFOS waits a second after each step, so you can hear which one makes the pop. Remove the file afterwards. The pop itself is not fixed yet.
- **Track Mute:** B3 now reads PADS, matching what it does: it opens Pad Mutes.
- **Dexed and Chiptune:** every value fits on screen now. Dexed's Voice shows the voice's name alone, and three of its voices have shorter names (Soft EP, Hot Brass, Hard Pluck). Chiptune's channels read P1, P2, T and N.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
