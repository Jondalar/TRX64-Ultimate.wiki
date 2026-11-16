# TRX64 Ultimate

TRX64 Ultimate is an alternative firmware for the **Commodore 64 Ultimate** and the
**Ultimate 64 Elite II**: its own FPGA bitstream for the Artix-7 XC7A50T plus a modified
Ultimate application (3.15) on top of it. Both machines use the same mainboard; one build
installs on both. Machines with the XC7A100T are not supported.

It is built as a hardware runtime for [C64RE](https://github.com/Jondalar/C64ReverseEngineeringMCP):
the real C64, with the inside view a reverse engineer otherwise only gets from an emulator
(monitor, Timewarp, state access, an RPC interface).

## Pages

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | How the chip is cut: what comes from Gideon's Ultimate, what is new, what was left out; the paths through the chip |
| [Capabilities](Capabilities) | What the firmware does, area by area, and what it does not do |
| [User manual](User-Manual) | Every menu, function and app, with screenshots |
| [Resources](Resources) | Where the FPGA's LUTs, block RAM and the flash go |

Installing, backup and going back: `INSTALL.md` in the repository. Origin and licence of every
gateware block: `PROVENANCE.md`. Building: `BUILD.md`.

## Status

Release 0.3.0 (build `main-31e69921`, 2026-11-16); the files are on the releases page, the way to
install them in `INSTALL.md`. The milestones of the beginning ended when the platform work moved into
its own project, TRX64U-MultiCore (ADR-0066 in the repository); what is open is in `TODO.md`.

## Thanks

Gideon Zweijtzer (the Ultimate project), Mateusz Nalewajski (icepi-zero-c64, the C64 core this
one grew from), Dag Lem (reDIP SID and CIA), Randy Rossi (VIC-II Kawari), Sameer Puri (HDMI),
Christian Gleissner, the VICE team. Details in `THANKYOU.md` and `PROVENANCE.md`.
