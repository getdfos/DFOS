DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.2

_Built 16 Dec 2026._

- **Kits load into the bank shown.** A kit of 16 pads or fewer, loaded onto a track that already has sounds, goes into the bank on screen ("Kit on bank B, 16 pads"); a bigger kit, a keygroup program or an empty track takes the whole track. Sounds a load would replace are asked about first: "Replace the 12 sounds in bank B? PUSH again".
- **SAMPLE held + pad selects the pad.** However long SAMPLE was held, a pad pressed with it selects that pad without sound, on every page. Tracks are chosen in the track overview with the encoder, or with the pads once B1 pins it.
- **Chop: END follows.** Moving a slice's END while zoomed in moves the view to the slice's end.
- **Grid: nudging while it plays.** Moving notes with − and + while the sequence plays no longer moves the playhead, and a note moved past the playhead is not heard twice on that pass.
- **No stuck MIDI notes.** Note Repeat on a MIDI track ends every note: a pad let go on another page, pressure after the track was changed, and NOTE REPEAT let go on another track all left notes sounding on outside gear. A step entered on the Grid while stopped now ends its note too.
- **Song Build keeps the mutes.** A track or pad muted at every step of the song stays muted in the built sequence, its notes kept; one silent at some steps only has its notes left out there, so the sequence plays as the song did.
- **Programs saved by MPC 3.** Programs saved on their own by MPC 3 open with their sounds, and keygroup programs open as keygroups.
- **Random project names of two words.** B2 RANDOM on SAVE AS's name page now draws two words ("Amber Falcon").
- **Gain reduction for pad inserts and the input.** A compressor or ducker on a pad's insert or on the input's effects shows how much it takes off on its Channel page; it said "Not compressing".
- **Update tab.** Installing or going back waits until nothing sounds: a pad on its own, a preview, a loop playing, a recording armed. The new build is written to the card at a steady pace, so sounds streaming from the card keep up.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
