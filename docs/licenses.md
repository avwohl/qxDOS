# Third-party licenses and source code

This app distributes binaries from several independent open-source
projects. Each project's license is respected and its source code is
available — both directly on every disk image we ship (under
`C:\SOURCE\` and per-package `SOURCE/` trees) and from the upstream
sources listed below:

- **qxDOS** (GPL v3+) — https://github.com/avwohl/qxDOS
- **DOSBox Staging** (GPL v2+) — https://github.com/dosbox-staging/dosbox-staging
- **emu88** default hardware backend, written for qxDOS (GPL v3+) — `emu88/` in this repository
- **FreeDOS kernel** (GPL v2+) — https://github.com/FDOS/kernel
- **FreeCom (COMMAND.COM)** (GPL v2+) — https://github.com/FDOS/freecom
- **FreeDOS utilities** (GPL v2+ / BSD) — https://github.com/FDOS
- **CWSDPMI** (modified GPL v2) — http://sandmann.dotster.com/cwsdpmi/
- **mTCP** (GPL v3) — https://www.brutman.com/mTCP/
- **NE2000 packet driver** (Crynwr, GPL v2+) — http://crynwr.com/drivers/
- **libslirp** (BSD-3-Clause) — https://gitlab.freedesktop.org/slirp/libslirp
- **ZIPFoundation** (MIT) — https://github.com/weichsel/ZIPFoundation
- **MS-DOS** (MIT, © IBM and Microsoft) — https://github.com/microsoft/MS-DOS

qxDOS did not write any of the operating systems listed above, or
DOSBox Staging. All credit for FreeDOS, MS-DOS, DOSBox Staging, mTCP,
libslirp, and the rest belongs to their respective authors. emu88 is
the one entry in that list that is this project's own work; everything
else is repackaged into a SwiftUI app shell.

You may also request source code by opening an issue at
https://github.com/avwohl/qxDOS/issues. This offer is valid for at
least three years from the date of each release. See
[RIGHTS.md](../RIGHTS.md) for the full attribution list, the trademark
notice, and the explicit GPL §3 source-on-disk statement.
