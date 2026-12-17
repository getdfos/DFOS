DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.3.41

_Built 11 Dec 2026._

- **Web console: Files.** Browse and download anything on the SD card (internal storage too, read only). With Settings > WEB CONSOLE on Full control, upload, rename and delete on the SD card, each after a question. The autorun folder and the card's system files are never changed; uploads wait while DFOS saves or records.
- **Web console: Plugins.** Every plugin DFOS offers, with its check (OK, MIDI only, Heavy, Failed check). Add one as a .zip of its folder, or remove one, which is refused while the open project uses it. DFOS's own plugins show their front.
- **Web console on a tablet.** Drag on the encoder strip or across the screen to turn the encoder; ◀ Turn and Turn ▶ repeat when held; with an Apple Pencil, how hard a pad is pressed is its velocity; Add to Home Screen opens it full screen.
- **Web console: more room.** More browsers and tabs at once, and a tab that is hidden asks for no picture. Pages left open could stop a new one from connecting until a restart.
- **A footswitch for the transport.** With Settings > MIDI LEARN on, press PLAY, STOP, SHIFT + PLAY (PLAY/STOP) or SEQ RECORD, then the footswitch (a note or a CC). While MIDI LEARN is on those buttons only choose what to learn.
- **MIDI START IN.** Settings > MIDI: DFOS follows MIDI Start, Continue and Stop with no clock, at its own tempo. With MIDI CLOCK IN on, nothing changes.
- **Project search.** SHIFT + B2 SEARCH on Projects: type a few letters, and every project on the card whose name holds them is listed with its folder. B2 ALL goes back.
- **Sequence colours.** K3 on Next Sequence gives the playing sequence a colour, shown as a band along its tile and saved with the project.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
