# Building qxDOS

## emu88 alone — no Xcode, no Mac

The core and its harnesses build on any machine with a C++20 compiler. This is
the whole development loop for `emu88/`, and it is what CI runs.

```bash
bash tests/fetch_tests.sh   # clones the two corpora into tests/data/ (gitignored, large)
bash tests/build.sh         # builds twelve harnesses into tests/build/
bash tests/run_suites.sh    # runs them and holds them to their recorded scores
```

`build.sh` uses `clang++` when it is present and `g++` otherwise. It needs no
SDL, no glib and no DOSBox submodule; only the SingleStepTests harness has an
external dependency, zlib. `run_suites.sh` is what
`.github/workflows/tests.yml` runs, so a green tick and a clean local run mean
the same thing.

Two more commands, neither in CI and both deliberately so:

```bash
ASAN=1 bash tests/build.sh   # everything again under -fsanitize=address,undefined
bash tests/check_dosiz.sh    # build the downstream consumer against this tree
```

The sanitized build lands in `tests/build-asan/` and is the thing to run by hand
after touching memory routing or a frame buffer; a sanitized SingleStepTests run
costs minutes rather than seconds, which is why CI does not. `check_dosiz.sh` is
described under [*emu88 is compiled by a second project*](architecture.md#emu88-is-compiled-by-a-second-project).

## The app — Mac and iOS

Requires a Mac. Nothing below this line can be built or checked on a Linux
checkout: the SwiftUI app, the Objective-C++ bridges, the CoreAudio path, the
joystick path and the DOSBox backend are all Xcode-only. `emu88/` and `tests/`
are the half that is portable.

### Prerequisites

- Xcode 15+
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) (`brew install xcodegen`)
- CMake (`brew install cmake`)
- SDL2 and dependencies (`brew install sdl2 sdl2_image libpng speexdsp iir1 opusfile`)

The DOSBox submodule is still required for an app build even though emu88 is the
default backend: the app links `dosbox-core`, and `Emu88SlirpNet.mm` uses the
libslirp symbols that library exports rather than linking libslirp itself. Which
makes the pin below a hard blocker on an app build, not a cosmetic problem —
see the warning under Steps.

### Steps

> **`--recursive` does not work right now.** The `dosbox-staging` submodule is
> pinned at a commit that no longer exists upstream, so the submodule checkout
> fails - and it fails *quietly*, leaving you on upstream's default branch tip
> rather than stopping. Broken since 2026-03-23, measured 2026-08-27; the
> evidence and the three ways out are the first entry in [todo.txt](../todo.txt).
> Everything in this section needs a Mac and none of it has been run on the
> machine that found this.

```bash
# Clone with submodules
git clone --recursive https://github.com/avwohl/qxDOS.git
cd qxDOS

# Configure CMake for Mac Catalyst
mkdir build-maccatalyst && cd build-maccatalyst
cmake ../dosbox-ios
cd ..

# Configure CMake for iOS (requires iOS toolchain)
mkdir build-ios && cd build-ios
cmake ../dosbox-ios -DCMAKE_SYSTEM_NAME=iOS
cd ..

# Generate Xcode project
xcodegen

# Open in Xcode and build
open qxDOS.xcodeproj
```

The Xcode pre-build script automatically runs `cmake --build` to
incrementally rebuild the DOSBox static libraries when sources change.
