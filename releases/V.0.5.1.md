DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.5.1

_Built 24 Dec 2026._

- **ERASE + pad while playing, on more pages.** Hold ERASE and a pad while the beat plays and that pad's notes go as the playhead reaches them, now also in List Edit, in the Grid's EVENT mode and on Arrange. One undo brings back everything erased in that hold. While stopped, ERASE + pad does what it did on each page. On Arrange, silencing a track at a step is for while the song is stopped; with SHIFT it also works while playing.
- **A phone keyboard for names.** SHIFT + B2 on a name page now steps through 3 keyboards: Letters, Grid and Phone. Phone has the keys of a phone on the pads: press a key again for its next letter, and SHIFT + key for its number. Letters stays the keyboard as first installed.
- **Record Delay Comp.** A plugin that adds delay holds everything you hear back, so what you play along with it was recorded that much late. With Settings > Recording > RECORD DELAY COMP On, that time comes off the start of a take on an audio track, a Sync take and a resample. Off as first installed; keep it Off for gear synced over MIDI.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
