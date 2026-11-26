# Ps4X_Dz — a fork of shadPS4

Ps4X_Dz is a fork of the shadPS4 emulator (https://github.com/shadps4-emu/shadPS4),
created at the request of its owner for a 120 FPS-focused build.

## License & attribution (GPLv2)
shadPS4 is licensed under the GNU General Public License v2.0 (see `LICENSE`).
This fork is distributed under the same license. All copyright notices of the
shadPS4 Emulator Project are retained. Ps4X_Dz is NOT an original emulator and
must not be presented as one; it is shadPS4 with the changes below.
The full corresponding source code is this repository.

## Changes vs upstream shadPS4
1. **Executable name:** the built binary is `ps4x_dz` (Windows: `ps4x_dz.exe`)
   via CMake `OUTPUT_NAME`. Internal target/config names are unchanged for
   compatibility with existing shadPS4 data folders and the QtLauncher.
2. **120 FPS by default:** `GPUSettings::vblank_frequency` default changed
   from 60 to **120** (`src/core/emulator_settings.h`). In shadPS4 the vblank
   timer drives `sceVideoOut` vblank events; games that pace themselves to
   vblank (the common 30/60 FPS locks) can therefore run at up to 120 FPS.
   `present_mode` already defaults to `Mailbox` upstream (no FIFO vsync cap).
   Notes: a game whose internal logic is hard-locked in its own code may still
   need a game-specific patch (shadPS4 patch system, unchanged) to exceed its
   cap; rendering above 60 also needs a GPU/display that keeps up, and game
   speed in some titles is tied to vblank — if a title runs double-speed,
   set Vblank Frequency back to 60 for that game in settings.
3. **Window title:** shows `Ps4X_Dz v<version>` instead of `shadPS4 v<version>`.

## Building (Windows, the supported upstream route)
- Visual Studio 2022 (Desktop development with C++), CMake, Git, Vulkan SDK per
  upstream `documents/building-windows.md` in this repo.
- Or use the included GitHub Actions workflow (`.github/workflows/`) from the
  upstream project to build a Windows artifact in the cloud.
4. **Toolchain fix:** `src/common/logging/log.cpp` no longer uses `std::ranges::to`
   (only 4 uses, all in that file) — it failed with clang-23 + libstdc++ 13/14
   ("no member named 'to' in namespace 'std::ranges'"). Replaced with a
   manual split loop and plain string use; behaviour is unchanged.
