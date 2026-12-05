# Daybook for Windows

Current version: **0.1.4**

| PC | Setup |
|---|---|
| Arm (Snapdragon) | [Daybook.Windows-win-arm64-Setup.exe](https://github.com/bguliano/daybook-releases/releases/download/windows-v0.1.4/Daybook.Windows-win-arm64-Setup.exe) |
| Intel / AMD (most PCs) | [Daybook.Windows-win-x64-Setup.exe](https://github.com/bguliano/daybook-releases/releases/download/windows-v0.1.4/Daybook.Windows-win-x64-Setup.exe) |

Windows will say the app is from an unknown publisher (it is not code-signed): choose **More info**, then **Run anyway**.
Once installed, Daybook keeps itself up to date from the files in this folder.

The files `releases.win-*.json` and their `.sig` are what installed copies read. Each update is checked against
the signature and checksum in them before it is installed.
