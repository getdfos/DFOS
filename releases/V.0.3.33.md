DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.33

_Built 10 Dec 2026._

- **Pitch bend on Keygroup tracks.** A keyboard's pitch bend wheel from MIDI in now bends the sounding notes of a Keygroup track, smoothly, and back at the centre. Track page > BEND RANGE sets it per track: Off, 1 to 12 or 24 semitones; Keygroup tracks start at 2, Drum tracks at Off. Live only; bend is not recorded into sequences.
- **Four new compressors.** DFOS 1176, DFOS EL8, DFOS LA-2A and DFOS 160, each with a page of its own.
- **Six studio effects.** DFOS 250 and DFOS 224 reverbs, DFOS 1081 and DFOS 1081 SE equalisers, DFOS PE 1C and DFOS Limiter v2, each with a panel of its own.
- **Smoother plugin pages.** Arcs, lines and curves on the plugin and instrument pages are drawn more precisely.
- **Screen updates that did not arrive.** When the screen does not take an update, DFOS sends it again with the next frame, so nothing stays drawn that should be gone (reported: the MIDI Learn line staying after MIDI Learn was turned off). It is noted in dfos-last-run.log.
- **Tempo page.** With SHIFT held, B3 shows DOUBLE, as it doubles the tempo.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
