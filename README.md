# qxDOS — DOS for iOS and Mac

A DOS emulator for iOS and Mac. The default hardware backend is **emu88**, a
from-scratch 8088/286/386 interpreter written for this project and living in
[`emu88/`](emu88/). [DOSBox Staging](https://dosbox-staging.github.io/) is still
bundled and still selectable per machine profile.
Boots [FreeDOS](https://www.freedos.org/), [MS-DOS](https://github.com/microsoft/MS-DOS), or [DOSBox](https://dosbox-staging.github.io/)'s built-in DOS.

## What is this?

qxDOS is a SwiftUI front-end that lets you run DOS on iPad and Mac. It provides
the user interface, touch controls, disk management, the infrastructure to boot
different DOS operating systems, and — since commit `932af28`, "Make emu88 the
default hardware backend" — the PC emulation itself.

The operating systems themselves — [FreeDOS](https://www.freedos.org/),
[MS-DOS](https://github.com/microsoft/MS-DOS), etc. — are independent projects
with their own developers and licenses, as is DOSBox Staging. qxDOS did not
write or contribute code to any of them.

Choose which DOS to run:

- **FreeDOS** — free, open-source DOS by the [FreeDOS Project](https://www.freedos.org/) (GPL v2+)
- **MS-DOS** — [Microsoft](https://github.com/microsoft/MS-DOS)'s original DOS; bring your own media, or use MS-DOS 4.0 (MIT license)
- **DOSBox DOS** — [DOSBox Staging](https://dosbox-staging.github.io/)'s built-in kernel and shell, no OS on disk needed. This one requires the DOSBox backend; emu88 has no built-in shell and boots a DOS from a disk image.

Use it to run classic DOS games, utilities, learn DOS programming, or
explore period software archives like Simtel and Walnut Creek.

## Emulation backends

One backend is chosen per machine profile.

- **emu88 — the default.** A from-scratch 8088/286/386 interpreter plus the PC
  around the CPU, written for qxDOS, source in `emu88/`.
- **DOSBox Staging — selectable.** Still a submodule at `dosbox-staging/`, and
  still the only way to get the DOSBox built-in kernel and shell, custom cycle
  counts, or a 486/Pentium CPU.

[docs/emulation-backends.md](docs/emulation-backends.md) describes both backends
and lists what emu88 does not do.

## Features

- Two hardware backends: emu88 (default) and DOSBox Staging
- 386 CPU with an x87 FPU and a DPMI host. Under emu88 the FPU's register
  stack is 80-bit double extended precision, and its arithmetic is checked
  against a real x87 by [tests/f80_unit.cc](tests/f80_unit.cc). Unmasked
  exceptions are still not *delivered*; see
  ["What emu88 does not do"](docs/emulation-backends.md#what-emu88-does-not-do).
- VGA/SVGA graphics (S3 Trio64 under DOSBox; VESA VBE 2.0 with an 8 MB linear
  framebuffer under emu88)
- Sound Blaster 16 audio under DOSBox; Sound Blaster DSP with 8237 DMA plus
  OPL3 FM under emu88
- Mouse and keyboard input
- Configurable virtual touch controls (D-Pad, analog stick, buttons)
- NE2000 Ethernet networking with SLIRP (FTP, Telnet, HTTP downloads)
- Host file transfer (R and W commands to move files between DOS and your device)
- Disk image management (floppy, HDD, CD-ROM ISO)
- Downloadable disk catalog with FreeDOS images and archive.org collections
- Multiple machine configuration profiles
- Built-in help system with in-app documentation
- iPad and Mac (Catalyst) support

## Quick start

Type `FDNET` at the DOS prompt to get online, then use the R and W commands to
move files between DOS and your device:

```
C:\> FDNET
C:\> HTGET http://example.com/GAME.ZIP GAME.ZIP
C:\> W C:\DOCUMENT.TXT document.txt
```

[docs/using-qxdos.md](docs/using-qxdos.md) covers networking, file transfer, the
disk catalog, and the source code shipped on bundled disks.

## Building

emu88 and the test harnesses build on any machine with a C++20 compiler:

```bash
bash tests/fetch_tests.sh
bash tests/build.sh
bash tests/run_suites.sh
```

The SwiftUI app requires a Mac, Xcode and XcodeGen. The `dosbox-staging`
submodule pin is currently broken, so read
[docs/building.md](docs/building.md) before cloning.

## Documentation

- [docs/emulation-backends.md](docs/emulation-backends.md) - emu88 and DOSBox Staging, and what emu88 does not do
- [docs/using-qxdos.md](docs/using-qxdos.md) - networking, file transfer, disk catalog, source on bundled disks
- [docs/building.md](docs/building.md) - building emu88 alone, and building the Mac and iOS app
- [docs/architecture.md](docs/architecture.md) - component tree, and how the dosiz project compiles emu88
- [docs/emu88-downstream.md](docs/emu88-downstream.md) - what the dosiz project needs to know about `emu88/`
- [docs/hardware-roadmap.md](docs/hardware-roadmap.md) - emu88 hardware still to emulate
- [docs/dos-iso-archives.md](docs/dos-iso-archives.md) - DOS CD-ROM ISO archives on Internet Archive
- [docs/restart-static-state.md](docs/restart-static-state.md) - DOSBox in-process restart state audit
- [docs/main-thread-checker.md](docs/main-thread-checker.md) - Main Thread Checker UIView bounds warning
- [tests/README.md](tests/README.md) - emu88 validation harnesses
- [CHANGELOG.md](CHANGELOG.md) - change history

## License

qxDOS is licensed under GPL-3.0-or-later. See [LICENSE](LICENSE) for
the full license text.

qxDOS repackages FreeDOS, MS-DOS, DOSBox Staging, mTCP, libslirp and other
independent projects, each under its own license. emu88 is this project's own
work. [docs/licenses.md](docs/licenses.md) lists every project, its license and
its source, and [RIGHTS.md](RIGHTS.md) has the full attribution list.
