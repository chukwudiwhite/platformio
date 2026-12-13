<h1 align="center">Platformio - Cross-Platform Embedded IDE on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3fb950?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Platformio - embedded development, board manager, firmware toolchain, unit testing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Platformio on Windows, reference page banner" width="100%"></p>

<h2 align="center">Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://chukwudiwhite.github.io/platformio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Platformio

PlatformIO is an open-source, cross-platform build system and IDE extension for embedded development, maintained by PlatformIO Labs. It handles board definitions, framework installation, library dependency resolution, unit testing, and debugging from a single environment on Windows desktops.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1909 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Required for first-time platform and library downloads | Broadband connection |
| Storage | 2 GB free for toolchains and frameworks | 10 GB SSD free |
| USB | One free USB port for board flashing and serial monitor | USB 3.0 port with data cable |

## Recipes

### Recipe 1: Create a new project for an ESP32 board

Set up a fresh project folder with the right board and framework selected.

1. Open the PlatformIO Home tab and click **New Project**.
2. Type a project name, then pick your board from the **Board** dropdown (for example, Espressif ESP32 Dev Module).
3. Choose **Arduino** or **Espressif IoT Development Framework** under Framework.
4. Click **Finish** and wait for the platform packages to download into `.platformio`.
​
**Gotcha:** The first build downloads hundreds of megabytes of toolchains, so do not cancel the task even if the progress bar stalls.

### Recipe 2: Add a library and pin its version

Pull a dependency into your project without breaking existing builds.
​
1. Open the **Libraries** tab in PlatformIO Home and search for the package.
2. Click **Add to Project** and select the target environment.
3. Open `platformio.ini` and confirm the `lib_deps` line now lists the library.
4. Pin the version by editing the entry, for example `bblanchon/ArduinoJson@^7.0.0`.

**Gotcha:** Editing `lib_deps` by hand triggers a re-resolve on the next build, which can silently upgrade transitive dependencies.

### Recipe 3: Upload firmware and open the serial monitor

Flash a compiled sketch to the board and watch its output.

1. Connect the board over USB and confirm the COM port appears in Device Manager.
2. Click the **Upload** arrow in the status bar, or run `pio run --target upload`.
3. Click the **Serial Monitor** plug icon and set the baud rate to match your `Serial.begin()` call.
4. Verify boot messages scroll in the terminal panel.

**Gotcha:** The serial monitor holds the COM port open, so close it before uploading again or the upload will fail with a port busy error.

### Recipe 4: Run unit tests on native and embedded targets

Execute test cases against your code without flashing hardware.

1. Create a `test` folder at the project root and add a file such as `test_main.cpp`.
2. Write Unity assertions inside `setup()` and `loop()`.
3. Run `pio test -e native` to execute on the host PC, or `pio test -e esp32dev` to run on the board.
4. Read pass and fail counts in the Test Results panel.

**Gotcha:** The `native` environment needs a desktop compiler toolchain and a `platform = native` line in `platformio.ini`, otherwise the test runner has nothing to build against.

### Recipe 5: Start a debug session with breakpoints

Step through firmware on a supported board using an attached debug probe.

1. Add `debug_tool = stlink` (or your probe type) to the environment in `platformio.ini`.
2. Click the **Debug** bug icon in the status bar to launch a session.
3. Set a breakpoint by clicking the gutter next to a source line.
4. Use the **Call Stack**, **Variables**, and **Watch** panes to inspect state.

**Gotcha:** Not every board exposes a debug interface; check the board page for the `debug` capability before wiring a probe.

### Recipe 6: Export a project to build outside PlatformIO

Hand off a working build tree to a plain toolchain or CI machine.

1. Open the PlatformIO sidebar and choose **Project Tasks**, then **Advanced**, then **Export compiled Binary**.
2. Alternatively run `pio run --target compiledb` to generate `compile_commands.json`.
3. Point your external toolchain or CI script at the generated artifact folder.
4. Verify the exported binary or build database matches your target environment.

**Gotcha:** Exported binaries are target-specific, so rebuild per board rather than reusing one output across variants.

## FAQ

### How do I check which platform and framework versions are installed?

Run `pio platform list` in the integrated terminal to see installed platforms with version numbers, then `pio platform update` to refresh them.

### Can I use PlatformIO inside Visual Studio Code and CLion?

Yes, the official extensions for VS Code and CLion wrap the same core, so `platformio.ini`, libraries, and tests stay portable between editors.

### Where are downloaded toolchains and packages stored on Windows?

They live under `%USERPROFILE%\.platformio`, including `packages`, `platforms`, and `lib`. Back up or relocate that folder to save disk space.

### How do I target multiple boards from one project?

Declare several `[env:name]` sections in `platformio.ini`, each with its own `board` and `framework` keys, then build or upload per environment.

## Notes

PlatformIO is developed by PlatformIO Labs. Arduino, Espressif, STM32, and other board and framework names are trademarks of their respective owners. This page is an independent guide and is not affiliated with or endorsed by PlatformIO Labs.

<!-- m:61a9582d35 -->

