# Building

## Overview

These are native Windows development instructions. Building the application, assembling an accepted preview and publishing it are separate operations. No command on this page automatically uploads a release.

## Prerequisites and configuration

Use the project's supported native dependencies, including a static SurgeScript library and modular Allegro, with CMake, Ninja and the MSYS2 UCRT64 C/C++ toolchain. The `native` CMake preset selects SoLoud audio, static SurgeScript, run-in-place resources and the `out/native` compiler directory.

Configure the project after installing its dependencies:

```powershell
cmake --preset native
```

The preset describes the build; it does not install dependencies. Preserve bundled third-party notices when distributing the result.

## Rebuild the editable application

Close all PowerSurge instances before rebuilding. From the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File .\Build.ps1
```

The script assembles a candidate separately, preserves existing `build/images` files and user-owned or modified content, and reports conflicts in favor of the existing build copies. It checks for changes during staging, then retains the previous installation as a dated backup before switching to the candidate. A failed stage leaves the current installation in place; a failed switch attempts to restore it. Compiler intermediates in `out/native` are reused. The result is `build/powersurge.exe`; ZIP packaging is separate.

Keep independent backups of important projects. A build may refuse to continue if it encounters an unrecognized ownership marker, linked paths, concurrent edits or a running application. Inspect the reported issue rather than removing the retained files.

Once tool prerequisites pass, the script records the latest configure, compile and staging output in the ignored local file `out/build.log`. A new run replaces that transcript; copy it elsewhere if it must be retained for troubleshooting.

The staged executable is stripped; the native compiler output retains debugging information. Editable source resources belong in `assets/game/`, while maintained definitions remain under `labs/content/`. Builds do not write source changes back from staged copies.

## Other assembly targets

`cmake --build --preset portable` assembles the portable development preview. The `public-preview` preset targets `powersurge_public`, which verifies an explicitly accepted binary/source/content set before creating a separate public preview assembly. That target does not accept a changed working tree automatically and does not publish to GitHub.

A successful compile does not establish interactive correctness or release acceptance. See [Testing](Testing), [Feature status](Feature-Status), and [Sources and licenses](Sources-and-Licenses).

Documentation: Wiktor · 3 December 2026.
