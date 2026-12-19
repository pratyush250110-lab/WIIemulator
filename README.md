# WIIemulator

Android APK build pipeline for Dolphin, the open-source GameCube and Wii emulator.

This repository builds the Android app from the official Dolphin source:
https://github.com/dolphin-emu/dolphin

## Build an APK

1. Open the **Actions** tab.
2. Select **Build Dolphin Android APK**.
3. Choose **Run workflow**.
4. When the run finishes, open its artifacts and download `WIIemulator-debug-apk`.

The first build is the upstream Dolphin debug app. The custom WIIemulator branding and UI changes can be layered on after the baseline build works.

## Requirements

- Android 7.0+ (API 24+)
- 64-bit ARM or x86-64 CPU
- OpenGL ES 3.0-capable graphics
- Your own legally obtained game backups and required system files

Performance depends heavily on the device. This project does not include commercial games or copyrighted system files.

## License

Dolphin is licensed under GPL-2.0-or-later. This build pipeline fetches Dolphin's source at build time; see the upstream repository for its source and license notices.
