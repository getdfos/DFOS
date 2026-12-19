DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.14

_Built 19 Dec 2026._

- **The LED meter keeps moving while Resample is the record input.** The panel's LED meter and the meters on Main stopped following the output when the Record input was Resample; they follow it again.
- **Dotted Note Repeat.** Press the same B button of NOTE REPEAT twice and its rate becomes dotted (1/16D); a third press makes it straight again. Choosing another rate clears the dot. It is saved with the project.
- **FX ON BEAT CHANGE.** Settings > Performing. Keep (as first installed) lets latched FX play on through a beat change on PERFORM; Per beat keeps each beat's own set as before.
- **LOOP BUTTON.** Settings > Performing. Pad (as first installed) is the pad's loop as before. Sequence makes LOOP on Main and Grid play the sequence once and stop, or go round again; the LOOP light shows it. One undo.
- **MUTE TIMING for pad mutes.** A pad muted with MUTE + pad while playing now waits for the MUTE TIMING line like a track mute does; the same pad again takes it back. At Once stays instant.
- **BARS goes no wider than the sequence.** On the Grid the fader and SHIFT + K3 stop at the sequence's length (2 bars: 2; 3 bars: 4), with the whole travel spread over what is left.
- **Erase everything.** On the Grid, ERASE + B3 twice within two seconds erases every lane of the whole sequence (the button then reads ALL SEQ). One undo each.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
