DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.6

_Built 17 Dec 2026._

- **Finger drumming on the Sample page.** Key Detect no longer holds up the pads. Each sound's key is remembered, and a sound is only listened to once its pad has stayed selected for a moment, so pads played one after another are read at once.
- **PERFORM BOTH, split screen.** BOTH now shows the sixteen FX pads on the left, as pictures, and the bank's sixteen beats on the right, numbered as the pads lie. B3 on BOTH moves the pads between the two halves ("Pads: beats" / "Pads: FX"); the half they play is marked PADS and framed. With the pads on the beats, a pad queues its beat and K1-K3 are its tempo, switch and level. − / + go round the ends: + after H16 queues A1, − before A1 queues H16, empty beats passed over. BOTH always opens with the pads on FX.
- **PERFORM without FX and CPU.** The effect count and the CPU figure are gone from PERFORM; the strip on FX and BOTH now names the beats with their bank and pad ("A5 HOOK > A7 BREAK").
- **TOP LINE: Sequence or Off.** The CPU choice is gone from Settings > Screen > TOP LINE. A settings file that had CPU now shows Sequence.
- **SAMPLE held + a free track.** With the track overview showing, a pad on a free track's tile asks what the new track should be, as before. A pad on a track in use still just selects the pad.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
