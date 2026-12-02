# Tekken 3 — Native PC Static Recompilation (`SLUS-00402`)

A clean-room native Windows/PC static recompilation project for **Tekken 3 (NTSC-U / SLUS-00402)** built with [`psxrecomp`](https://github.com) and [`recomp-ui`](https://github.com).

> **Legal Notice:** This repository contains **zero copyrighted game assets, BIOS dumps, disc images, or recompiled game code**. You must supply your own legally dumped `Tekken 3 (USA)` `.cue`/`.bin` disc image to generate and build the executable locally.

## Features
- **Static Recompilation (`SLUS_004.02`):** Compiles the PlayStation 1 executable directly into native C/C++ with SDL3 rendering and OpenBIOS.
- **Custom Charcoal & Crimson Launcher Theme:** Preconfigured dark charcoal gray and crimson UI theme (`launcher_assets/theme.ini`).
- **Controller Support:** Full XInput/SDL3 controller mapping, memory card management, and controller Guide button / `Select + R1` in-game overlay shortcut.
- **Quiver Launcher Ready:** Includes `catalog_identity.json` for automatic catalog detection.

## How to Build (Windows)
1. **Clone with submodules:**
   ```bash
   git clone --recursive https://github.com/LittleHelperVR/tekken3-native-port.git
   cd tekken3-native-port
   ```
2. **Apply the `TEKKEN3/` subdirectory patch to `psxrecomp`** (required because *Tekken 3* stores `SLUS_004.02` inside a `TEKKEN3/` subfolder on disc):
   ```bash
   git -C psxrecomp apply ../patches/tekken3_subdir.patch
   ```
3. **Build the recompiler emitters** (using the portable `cmake-clang-v1` toolchain):
   ```bash
   bash psxrecomp/tools/ci/build_emitters.sh --toolchain-dir "<path-to-cmake-clang-v1>/latest"
   ```
4. **Generate the C sources from your legal *Tekken 3* `.cue` disc and compile:**
   ```bash
   python psxrecomp/psxrecomp_cli.py generate --config game.toml --project-root . --disc "<path-to>/Tekken 3 (USA).cue"
   python psxrecomp/psxrecomp_cli.py rebuild --config game.toml --project-root . --build-dir build-release --no-pgo --cmake-extra="-DCMAKE_CXX_FLAGS=-DFMT_CONSTEVAL="
   ```
5. **Run `build-release/Tekken3Native.exe`** and point it to your `Tekken 3 (USA).cue` disc image.
