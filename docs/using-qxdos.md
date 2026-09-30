# Using qxDOS: networking, file transfer and the disk catalog

## Networking

The emulated NE2000 Ethernet adapter connects DOS to the internet through
your device's network connection via SLIRP (a virtual NAT router). The
FreeDOS disk comes with mTCP, a TCP/IP suite with FTP, Telnet, Ping, and
an HTTP downloader.

Type `FDNET` at the DOS prompt to get online:

```
C:\> FDNET
Loading NE2000 packet driver...
Getting IP address via DHCP...
Network is ready.

C:\> FTP ftp.example.com
C:\> HTGET http://example.com/GAME.ZIP GAME.ZIP
```

## File Transfer

Two built-in commands let you move files between DOS and your device:

- **R** (Read) — copies a file from your device into DOS
- **W** (Write) — copies a file from DOS to your device

```
C:\> R myfile.txt C:\MYFILE.TXT
C:\> W C:\DOCUMENT.TXT document.txt
```

Files are stored in the qxDOS folder in the Files app (iPad/iPhone) or
the app container's Documents directory (Mac).

## Disk Catalog

The app includes a downloadable catalog of disk images:

- **FreeDOS Hard Disk** — ~320 MB bootable FreeDOS with 230 utilities, full source under `C:\SOURCE\` and per-package `SOURCE/` trees
- **FreeDOS Starter** — ~32 MB minimal bootable FreeDOS, also with kernel/FreeCom/mTCP source
- **FreeDOS Boot Floppy (qxDOS)** — 1.44 MB FreeDOS boot floppy with attribution/credits
- **FreeDOS 1.4 / 1.3 LiveCD** — official installer ISOs (from freedos.org)
- **MS-DOS 4.0 Hard Disk** — 64 MB bootable Multitasking MS-DOS 4.0 BETA from microsoft/MS-DOS, with source ZIP on disk
- **MS-DOS 4.0 Boot Floppy** — 1.44 MB bootable Multitasking MS-DOS 4.0 BETA
- **Simtel MS-DOS Archive** — thousands of DOS utilities and shareware (from archive.org)
- **Walnut Creek CD-ROMs** — classic DOS software collections (from archive.org)

CD-ROM ISOs are downloaded directly from their original hosts. ZIP files
are automatically extracted.

### Source code on bundled disks

In accordance with section 3 of the GNU General Public License, every
GPL binary on a bundled FreeDOS disk image is shipped together with
its corresponding source code on the same disk:

- The kernel, FreeCom, and mTCP source archives live in `C:\SOURCE\`
- Each FreeDOS package directory (`C:\FREEDOS\<PKG>\`) contains a
  `SOURCE\` subdirectory with the package's original source as
  published by the FreeDOS Project
- License texts (GPL v2, GPL v3, MIT) live in `C:\LICENSE\`
- Credits and attribution: `C:\CREDITS.TXT`, `C:\README.TXT`,
  `C:\SOURCE.TXT`

The MS-DOS bundled disk ships with `C:\SOURCE\MSDOS40.ZIP` (the MIT-
licensed production MS-DOS 4.00/4.01 source from
github.com/microsoft/MS-DOS) plus `C:\LICENSE.TXT`.
