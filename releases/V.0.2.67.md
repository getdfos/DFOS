DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.67

_Built 3 Dec 2026._

- **Tape Machine, a new insert effect:** the sound played as if it went over tape. Choose it in DRIVE + LO-FI; B1 OPEN on its slot shows its page. PLAY draws two reels winding as the sequence goes on, with a time counter and the tape's state. CHARACTER has four characters (CASSETTE, DICTAPHONE, STUDIO, WORN) and six tiles: TAPE STOP and SPIN UP (the tape slows to a halt and comes back up to speed, 0.1 to 2 seconds each), WOW, DROPOUT, HISS and SATURATE. VARI lets the tape's speed drift slowly, up to 10 %. The encoder chooses, PUSH takes or switches, SHIFT + encoder sets a tile's amount, K1-K3 turn the main values, SHIFT + B1 goes back. Each change is one undo step. The tape is heard a little late: about 2 ms, up to about 48 ms with VARI and WOW at their most. PRINT (B3) is not built yet and says so.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
