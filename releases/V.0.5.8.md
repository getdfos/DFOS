DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.5.8

_Built 24 Dec 2026._

- **MIDI clips in the .als export.** Export > Sequence as track stems and Song as track stems now also put your notes in the .als: a MIDI track for every track with notes, after the audio tracks, with its notes as a clip in the first scene. They lie where the stems play them, with swing, ratchets, trig conditions, chance and tempo changes worked in. Pad A01 is C1 (note 36). The MIDI tracks have no instrument yet, so you hear only the stems until you add one. Audio tracks stay audio, and effects and pad sounds are not in it.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
