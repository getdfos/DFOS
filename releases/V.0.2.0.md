DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.0

_Built 29 Nov 2026, 16:04._

- **Release:** V.0.2.0 is the next public release after V.0.1.105. It brings together every change from V.0.1.106 on; those builds are listed in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
- **Shared drum programs:** on the Track page (STOP + pad 12), PADS FROM lets a drum track play another drum track's pads. Change a pad on either track and both hear it, while each track keeps its own notes, mix, inserts and sends. Set it back to Own to give the track its own copy of the pads as they are. A project with shared pads still opens in older builds, with each track's pads as its own.
- **Pad colours on Pad Mutes:** a pad with its own colour shows it as a band along the foot of its tile.
- **Projects page:** B1 is now SAVE AS and SHIFT + B1 is SAVE (they were the other way round).
- **Pad FX:** a new installation starts with Settings > PAD FX on "Several", so up to four effects play at once. A settings file that already has a choice keeps it.
- **Settings export and import:** Settings now has one EXPORT DFOS SETTINGS and one IMPORT DFOS SETTINGS, the last two rows of its list. They save and load every setting in one file, DFOS_Settings.txt, at the root of the card. The B1 EXPORT and B2 IMPORT buttons and the EXPORT ALL / IMPORT ALL rows (one file per group) are gone.
- **Track page in menus:** the Track page (B1 TRACK on Main, or STOP + PAD 12) groups its rows into menus: FAVOURITES, TYPE AND SOUND, PLAYING, MIDI OUT, MIDI IN, MIX AND ROUTING, DUCKING SOURCE, DUCKING SHAPE and JOBS. PUSH on a menu opens or closes it, and B1 / B2 jump between menus. SHIFT + PUSH on a row makes it a favourite: it gets a star and also appears in FAVOURITES at the top. Favourites are kept on the card for every project.
- **Pad FX, one at a time:** pressing a second effect pad while one is held now tells you that Settings > PAD FX "Several" plays up to four at once.
- **Browser BACK:** B1 is now BACK instead of UP. Going back out of a folder (B1 or −) leaves the folder you came from selected, instead of jumping to the top of the list.
- **Grid, SELECT ROW:** B2 now selects the row's notes in the whole sequence, not only the ones on screen.
- **Lining up layers (L PART):** STOP + encoder zooms in on the shown layer's START (or its END, with K2 in focus), and the encoder then moves it by a pixel of the zoomed view. START and END are also shown in time beside the pad name. SHIFT + PUSH is SKIP SILENCE: the layer starts on its first sound, 2 ms early so the attack stays whole. Line up a second kick with the first, for example.
- **Fix, Start and End when zoomed in (Chop and Trim):** on Chop, an edge moved by hand while zoomed in now stays exactly where you put it. Chop At Zero Crossings used to move it up to 10 ms to the nearest crossing; zoomed in, it now looks no further than one pixel of the view. Zoomed in, a quick turn of K1 or K2 on Chop moves the edge from where it is, instead of jumping across the slice. On Chop and Trim, Start and End show to a thousandth of a percent while zoomed in, so every fine move shows.
- **Fix, Nudged Notes Swing:** with the setting On, a note just before the end of a sequence with an odd number of swing steps (for example 3/4 with a quarter-note swing) no longer goes silent.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
