DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.4

_Built 30 Nov 2026._

- **Saving no longer holds up the pads:** the slow last step of a save, waiting until the SD card has the files, now runs in the background, so pads, buttons and the screen keep responding while a project, a sample or the settings are saved. Files are still replaced only once they are whole. Before a project is loaded, the card is ejected or opened to a computer, or DFOS is left or switched off, any save still in progress is finished first. If the card refuses a file, the message line says "Not saved: card error" and the project shows as not saved.
- **Fix: Erase a whole pad bank** could erase without its question on screen. If another message (a knob or the fader, say) replaced "Erase ... notes in bank ...? B1 YES", B1 still erased. Now any other message withdraws the question, and B1 does its usual job.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
