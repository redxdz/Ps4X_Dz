# Getting ps4x_dz.exe for Windows

This fork's changes are already applied in this source tree
(vblank default 120 Hz, executable OUTPUT_NAME = ps4x_dz, Ps4X_Dz window title).
shadPS4's Windows build needs Microsoft's toolchain, so the .exe is produced
either in GitHub's cloud (Route A, nothing to install) or locally in
Visual Studio (Route B).

## Route A - GitHub Actions (easiest)
1. Create a free GitHub account if you don't have one.
2. Upload/push this whole folder as a new repository (keep the .github folder).
   Easiest: install GitHub Desktop, "Add an Existing Repository", publish.
3. On the repo page: Actions tab -> enable workflows if asked.
4. Click "Build and Release" -> "Run workflow" (this workflow supports
   workflow_dispatch and builds on a Windows runner).
5. When it finishes, open the run and download the Windows artifact.
   The emulator inside is named **ps4x_dz.exe**.
6. Put ps4x_dz.exe where your launcher expects the emulator, or point the
   launcher at it. It reads the same config/game folders as shadPS4.

## Route B - Visual Studio 2022 on your PC
Follow `documents/building-windows.md` in this folder exactly
(VS2022 + CMake + Vulkan SDK), then in a developer prompt:
  cmake --preset x64-Clang-Release   (or the preset the doc names)
  cmake --build build --config Release
The output executable is named **ps4x_dz.exe**.

## Notes
- License: GPLv2 (see LICENSE). This is a fork of shadPS4; keep the license
  file with any copy you share, and share the source with it.
- 120 FPS: default vblank is 120 Hz. If a specific game runs double-speed,
  set that game's Vblank Frequency back to 60 in settings - some games tie
  their logic speed to vblank. Games with a hard internal FPS lock may also
  need a game-specific patch from the shadPS4 patch system.
