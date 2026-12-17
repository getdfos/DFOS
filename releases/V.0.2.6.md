DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.6

_Built 30 Nov 2026._

- **Track page shows only what the track uses:** rows that don't apply to the track's type are no longer listed, and a menu with nothing left in it goes too. MIDI OUT appears only on a MIDI track; VOICES not on MIDI or plugin tracks; LEGATO, GLIDE and GLIDE ON only on a Keygroup track; PITCH / TRANSPOSE not on an audio track; PADS FROM only on a drum track; BOUNCE TO AUDIO only on a plugin track; FX PLUGIN not on a MIDI track (unless it already has one). Their values are kept, so changing the track's TYPE brings them back as they were. Favourites follow the same rule.
- **Loading a long sample no longer freezes DFOS:** with DISK STREAMING Off, a file of 2 MB or more (about 12 seconds of 16-bit stereo) is now read in the background. The screen says "Loading ..." and the pads, buttons and screen keep working; the sound lands on the pad that was chosen when PUSH was pressed, even if another pad is selected by then. While one file is loading, PUSH on another says "Still loading". If another project is opened before it finishes, the load is dropped and the screen says so.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
