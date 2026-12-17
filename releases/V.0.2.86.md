DFOS is a custom OS for the Akai MPC Sample, made independently. It runs from the SD card, in memory, while the unit's own application is stopped. It does not change the installed system and writes nothing to the unit's internal storage: everything it saves goes to the SD card. With the card out, the MPC starts as it always has. One card works on firmware 1.3 and 1.4.

This is beta software: keep a copy of your projects. DFOS is not made, endorsed or supported by Akai Professional or inMusic. "MPC" and "Akai" are their trademarks.

## New in V.0.2.86

_Built 4 Dec 2026._

- **Saved samples where you can find them:** SAVE WAV and SAVE PAD on the Sample Pool, and SLICES WAV on Chop, now save into a folder named Saved inside your samples folder (MPC-SAMPLE/Samples/Saved on the card), so the files show up in SELECT SAMPLE straight away. The message after a save shows where the file went and its name. Files saved before stay where they were (MPC-SAMPLE/Projects/Exports/Samples). Song and stem exports still go to Exports.
- **Name every saved sample:** after you choose the folder, SAVE asks for the file's name every time, with the sample's name already typed in. Change it or keep it, then press B3 to save. B1 goes back without saving.
- **Where a recording is kept:** after KEEP, the message says the recording is in the project, and that SAVE WAV on the Sample Pool makes it a file of its own.

Download DFOS from **[getdfos.com](https://getdfos.com)**. This repository holds release notes only: no source code and no downloads. Every build is in [CHANGELOG.md](https://github.com/getdfos/DFOS/blob/main/CHANGELOG.md).
