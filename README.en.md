<p align="center"><img src="logo.png" width="160" alt="DraftCalc"></p>

# DraftCalc — downloads

*[Versão em português](README.md)*

DraftCalc is a spreadsheet for macOS and Windows, made as a hobby.
**It is free and accepts no payment of any kind**: no sales, subscriptions, ads or donations.
It is not a commercial offering and is not in any app store.

Based on [GridCraft](https://github.com/storytold/gridcraft) (MIT OR Apache-2.0), with its own
interface, icons and themes. License notices and attributions ship inside each package.

## Downloads

| System | File | Notes |
|---|---|---|
| macOS 11+ (Intel and Apple Silicon) | [Download the universal DMG](https://github.com/alexanderlobo-spec/DraftCalc-releases/releases/download/v0.7.0-draftcalc.8/DraftCalc-0.7.0-draftcalc.8-macOS-universal-2026-12-02.dmg) | [Release notes and SHA-256](https://github.com/alexanderlobo-spec/DraftCalc-releases/releases/tag/v0.7.0-draftcalc.8) |
| Windows 10/11 (x64) | [`windows/`](windows/) — `.exe` or portable `.zip` | No code-signing certificate: on first launch SmartScreen may warn; choose "More info › Run anyway". |

Each file has a `.sha256` next to it for verification.

## How to install

### macOS

1. [Download DraftCalc for macOS](https://github.com/alexanderlobo-spec/DraftCalc-releases/releases/download/v0.7.0-draftcalc.8/DraftCalc-0.7.0-draftcalc.8-macOS-universal-2026-12-02.dmg).
2. Open the downloaded file. A window shows the DraftCalc icon next to the Applications folder.
3. Drag DraftCalc onto Applications.
4. Launch DraftCalc from Launchpad or the Applications folder. There is no warning: the app is notarized by Apple.
5. You can eject the "DraftCalc" disk and delete the `.dmg`.

### Windows

1. Open the [`windows/`](windows/) folder, click the `.exe` file, then the **Download** button.
2. If nothing shows up, check the browser's download list: Edge may hold the `.exe` because it has no paid certificate. Click the three dots next to the file and choose **Keep**. Chrome usually lets it through.
3. Double-click the downloaded file.
4. If the blue "Windows protected your PC" screen appears, click **More info**, then **Run anyway**. The button only shows after "More info". That is SmartScreen noting the app has no paid certificate; it happens on the first run only.
5. Follow the installer: accept the license, pick the folder, Install, Finish. It installs for your user only and does not ask for an administrator password.
6. DraftCalc is in the Start menu.

**Not allowed to install programs?** Download the portable `.zip`, unzip it into a folder of yours (Documents, for example) and open the `DraftCalc.exe` inside. Nothing is installed.

### Updating

Download the new version's file and install it over the old one. Your workbooks stay where you saved them; the installation does not touch them.

## Current macOS version

[0.7.0-draftcalc.8](https://github.com/alexanderlobo-spec/DraftCalc-releases/releases/tag/v0.7.0-draftcalc.8) (December 2, 2026).

Columns inserted next to a hidden column are visible. Press ⌘Y to repeat a row or column insertion. If an action has been undone, ⌘Y redoes it first.

## Source code

DraftCalc's source lives in a private repository. This repository holds only the installers.
