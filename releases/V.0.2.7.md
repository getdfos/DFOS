DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.7

_Built 30 Nov 2026._

- **Saving long samples no longer holds up the pads:** a sample's WAV file is now written to the card in the background too, not only its last step. A project with a long new recording saves without the pads and screen stopping while the card catches up. A long sample played from the card (DISK STREAMING) is copied into the project in the background as well.
- **Projects with several plugins save faster:** every plugin is asked for its own settings at the same time, so a save waits half a second at most in all, instead of up to half a second for each plugin.
- **Log for streamed samples:** if a sample played from the card ever goes silent because the card was too slow, DFOS's log (dfos-last-run.log) now says so, to help find the cause.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
