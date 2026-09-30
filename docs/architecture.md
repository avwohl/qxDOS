# Architecture

```
SwiftUI App (qxDOS/)
  ├─ Emu88Emulator.h/.mm — Objective-C++ bridge, DEFAULT backend
  │    ├─ emu88/ — the 386 core and the PC around it
  │    │    ├─ emu88.cc, emu88_pmode.cc, emu88_mem.cc — CPU, protected mode, memory
  │    │    ├─ emu88_fpu.cc, emu88_f80.h — x87 decode; 80-bit soft float
  │    │    ├─ dos_machine.cc, dos_bios.cc — machine, BIOS, VGA/VESA, INT 10h/13h/16h
  │    │    ├─ dos_dpmi.cc — DPMI host (INT 2Fh AX=1687h, INT 31h)
  │    │    └─ ne2000.cc, opl.cc, sound_blaster.cc, uart16550.cc — hardware
  │    └─ Emu88SlirpNet.h/.mm — libslirp NAT behind the NE2000, using the
  │         libslirp symbols the dosbox-core static library already exports
  └─ DOSEmulator.h/.mm — Objective-C++ bridge, selectable backend
       └─ dosbox-ios/ (C bridge layer)
            ├─ dosbox_bridge.cpp — config, lifecycle, input
            ├─ int_e0_hostio.cpp — INT E0h host file transfer
            └─ DOSBox-staging (git submodule)
                 ├─ CPU: 386/486/Pentium with FPU, dynamic recompiler
                 ├─ DOS: kernel, DPMI, drives, shell
                 ├─ Hardware: VGA, Sound Blaster, NE2000, keyboard, mouse
                 └─ SDL2: video output, audio, input events
```

Both bridges deliver frames through the same
`emulatorFrameReady:width:height:` selector, so the SwiftUI view model has one
render path rather than two.

## emu88 is compiled by a second project

`dosiz`, a separate DOS emulator, does not vendor emu88.
`dosiz/src/CMakeLists.txt` sets `EMU88_DIR` to
`${CMAKE_SOURCE_DIR}/../../qxDOS/emu88`
and compiles six files straight out of this working tree — `emu88.cc`,
`emu88_pmode.cc`, `emu88_fpu.cc`, `emu88_mem.cc`, `opl.cc` and
`sound_blaster.cc`, 9,065 lines as measured here, plus the headers they
include - among them the 1,852-line `emu88_f80.h`. There is no submodule, no
copy, no version constant and no checksum, so a local build there picks up
whatever is in this checkout at that moment; their CI is pinned separately, to a
full 40-character qxDOS SHA in `QXDOS_REF`, bumped by hand on their side.

A change under `emu88/` therefore changes a second product. [CLAUDE.md](../CLAUDE.md)
states the rule that follows from that, including the command to run first.

There is a gate for it, and it is worth knowing which direction the coverage
runs. This repository owns emu88's validation suites and they are real-mode
per-instruction plus one full-system ROM; dosiz owns roughly thirty
**protected-mode** DPMI fixtures in its own CI. So the only automated check on
emu88's protected-mode behaviour lived in the repository that is forbidden to
fix emu88. `tests/check_dosiz.sh` runs those fixtures from here: it builds dosiz
from a sibling checkout against this tree, fails on any warning out of `emu88/`,
and runs every fixture its `ci.yml` asserts.

```sh
bash tests/check_dosiz.sh            # expects ../dosiz
DOSIZ_DIR=/path/to/dosiz bash tests/check_dosiz.sh
```

It exits 2, not 1, when there is no dosiz checkout — that is "not checked",
which is a different thing from a failure. It is deliberately not in CI here:
it needs a checkout this repository does not carry and must not depend on.
