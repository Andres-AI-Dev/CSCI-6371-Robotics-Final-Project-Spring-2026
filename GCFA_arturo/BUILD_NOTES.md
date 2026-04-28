# Build Notes (macOS Apple Silicon)

How to build Arturo's GCFA fork (`artetrv/Collision_Free_CPFA` @ `cpfa-efficient-exploration-working`) on a modern Apple Silicon Mac with Homebrew.

## Prerequisites

- ARGoS installed via `brew tap ilpincy/argos3 && brew install argos3` (verified with version `3.0.0-beta56`, install prefix `/opt/homebrew/Cellar/argos3/HEAD-a96e090`)
- Qt 6 from Homebrew (`/opt/homebrew/Cellar/qt/6.9.1`)
- Xcode Command Line Tools

## Build command

From the repo root:

```bash
rm -rf build && mkdir build
cmake -S . -B build \
  -DBUILD_EVOLVER=NO \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
  -DARGOS_CMAKE_DIR=/opt/homebrew/Cellar/argos3/HEAD-a96e090/share/argos3/cmake \
  -DWrapOpenGL_AGL:FILEPATH=/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/OpenGL.framework/OpenGL.tbd
make -C build -j8
```

Three non-obvious flags are required. Don't drop them.

## Why each flag is needed

### `CMAKE_POLICY_VERSION_MINIMUM=3.5`

The repo's `CMakeLists.txt` declares `cmake_minimum_required(VERSION 2.8.12)`. Modern CMake (4.x) refuses to honor anything below 3.5 by default. This flag tells CMake to apply the 3.5-era policy set, which is enough to configure successfully.

Long-term fix: bump the line to `cmake_minimum_required(VERSION 3.10)` in the repo, but don't if we want to send PRs back to Arturo's branch unchanged.

### `ARGOS_CMAKE_DIR=...`

Homebrew installs ARGoS under `/opt/homebrew/Cellar/argos3/...`. The shipped `ARGoSConfig.cmake` searches a hardcoded list (`/usr/share/argos3/cmake`, `/usr/local/share/argos3/cmake`, etc.) for `FindARGoSQTOpenGL.cmake`, none of which match Apple Silicon Homebrew. Pointing `ARGOS_CMAKE_DIR` at the actual location skips that broken search.

### `WrapOpenGL_AGL=...OpenGL.tbd`

Qt 6.9.1's `FindWrapOpenGL.cmake` (around line 45) calls `find_library(WrapOpenGL_AGL NAMES AGL)` and falls back to `set(__opengl_agl_fw_path "-framework AGL")` if the search fails. AGL (Apple Graphics Library) was deprecated in macOS 10.14 and removed in macOS 11+, so the linker errors with `framework 'AGL' not found` on every Apple Silicon machine.

We pre-seed the cache var with the OpenGL framework's `.tbd` stub, which makes the if-branch take and avoids the bad fallback. Linking OpenGL twice is harmless — the linker dedupes (just produces a `ignoring duplicate libraries` warning).

## Verifying the build

```bash
ls build/source/Base build/source/CPFA | grep dylib
```

Expected:
- `libBaseController.dylib`
- `libNest.dylib`
- `libPheromone.dylib`
- `libCPFA_controller.dylib`
- `libCPFA_loop_functions.dylib`

## Running ARGoS with these plugins

```bash
export ARGOS_PLUGIN_PATH="$PWD/build/source/Base:$PWD/build/source/CPFA"
argos3 -nz -c experiments/Random_CPFA_r8_tag128_10by10.xml
```

Flags: `-n` no console GUI, `-z` no graphical visualizer (headless). Drop `-z` if you want the QT viewer.

A successful start prints the grid setup and robot count, e.g.:

```
Grid created with parameters:
  Arena size: 12 x 12
  Cell size: 1
  Grid dimensions: 12 x 12 cells
  Total cells: 144
Number of robots=16
```

Note: the XML filename's `r8_tag128_10by10` doesn't always match the actual `<arena>` and `<distribute>` values inside. Always verify by reading the XML itself before drawing comparisons.

## Known harmless warnings

- `ld: warning: ignoring duplicate libraries: '-largos3core_simulator', '-largos3plugin_simulator_footbot', '-largos3plugin_simulator_genericrobot'` — caused by the same libs being linked from both the project's `link_directories` and the ARGoS plugin discovery. Safe to ignore.
- `CMake Deprecation Warning at CMakeLists.txt:1 (cmake_minimum_required)` — the same 2.8.12 issue as above; CMake just warns once after the policy override.
