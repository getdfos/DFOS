DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.4.5

_Built 17 Dec 2026._

- **Chop keeps cutting past pad 16.** In Manual chop, the cut that fills a bank's last empty pad now shows the next bank ("Bank B: keep cutting"), so a long sample can be cut on into banks B to H without pressing PAD BANK. Playing pad 16 of a bank that is already full still leaves the bank as it is.
- **A read-only plugin check.** An empty file called dfos-check-plugins in the card's autorun folder makes DFOS write dfos-check-plugins.log beside it at the next start: the system's plugin folders and the plugin files in them, and the files the stock system ships for its Pad FX and its screens (listed, never copied). It only reads and writes nothing but that log. Delete the file afterwards.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
