# Emulation backends

qxDOS runs PC emulation on one of two hardware backends, chosen per machine profile. The [README](../README.md) has the short version.

## Which backend runs the PC

The README says qxDOS provides "the PC emulation itself" since commit `932af28`,
"Make emu88 the default hardware backend". The "PC emulation itself" clause is a correction,
recorded rather than edited away. README.md
said "The qxDOS project provides only the iOS/Mac app shell" and "All PC
emulation is provided by DOSBox Staging". Both were false by the time you read
them. PC emulation now comes from `emu88/`: CPU, protected mode, x87, memory,
BIOS, VGA/VESA, DPMI host, NE2000, AdLib/OPL and Sound Blaster, 25 tracked files
and 19,072 lines. `qxDOS/Views/MachineConfig.swift` declares
`var backend: EmulatorBackend = .emu88` and decodes a missing key to `.emu88`,
so both a new profile and an old saved one land on emu88. DOSBox Staging is
still a git submodule at `dosbox-staging/` and still selectable; it is no longer
what runs unless you pick it.

## The two backends

One is chosen per machine profile.

**emu88 — the default.** A from-scratch interpreter for the 8088, 286 and 386,
plus the PC around it: an x87 FPU, a DPMI host, VGA and VESA VBE 2.0 (S3-class,
8 MB linear framebuffer), an NE2000 adapter, AdLib/OPL3, a Sound Blaster DSP
with 8237 DMA, a 16550 UART and a PC speaker. Written for qxDOS, GPL v3+, source
in `emu88/`. Its validation harnesses live in `tests/` and are described in
[tests/README.md](../tests/README.md).

**DOSBox Staging — selectable.** Still a submodule at `dosbox-staging/`, and
still the only way to get the DOSBox built-in kernel and shell, custom cycle
counts, or a 486/Pentium CPU. It is no longer the default.

### What emu88 does not do

Named here rather than left to be discovered.

- **The x87's transcendentals are not correctly rounded.** The register file is
  80-bit extended (`f80 regs[8]`, a soft float in `emu88/emu88_f80.h`), and
  `tests/f80_unit.cc` grades its arithmetic against the host's own x87 bit for
  bit, flags included. The eight transcendentals are the exception: no 387
  rounds them correctly either, and `tests/f80_unit.cc` holds them to a
  measured ulp bound instead. *(Two things were listed here as missing and are not
  any more: delivery of unmasked exceptions, closed 2026-08-28, and the BIOS
  telling guests there was no coprocessor at all, closed 2026-08-29. Both are
  in [`CHANGELOG.md`](../CHANGELOG.md).)*
- **Defects are recorded before they are fixed, and held at a baseline rather
  than hidden.** A harness that finds one asserts the architecturally correct
  answer and fails on purpose until somebody fixes it; fixing it then fails the
  harness the other way and says to lower the count, so a silent improvement
  cannot leave the number stale. Twenty-one were found this way in August 2026
  and all twenty-one are fixed, so every ledger currently reads zero.
  [tests/README.md](../tests/README.md) sections 4 to 7 carry the account of each
  one, which is the point of the mechanism - the record, not the count.
- **No built-in DOS.** Boot FreeDOS or MS-DOS from a disk image.
- **No 486 or Pentium, and no custom cycle counts.** 8088, 286 and 386 only.
- **The validation has a scope.** SingleStepTests/80386 is run in real mode
  only and its corpus injects a `HALT` at the exception ISRs, so its pass rate
  says nothing about 32-bit protected-mode instruction execution or about
  whether a fault dispatched the right vector. Those are covered only by the
  one full-system ROM, `test386.asm`.

