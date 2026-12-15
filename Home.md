# TRX64 Ultimate

TRX64 Ultimate is a C64 core for the **Commodore 64 Ultimate** and the **Ultimate 64 Elite II**: its own FPGA
bitstream for the Artix-7 XC7A50T plus its application, in one file, `trx64u.cor`. It runs only as a core of
[TRX64U-MultiCore](https://github.com/Jondalar/TRX64U-MultiCore), never on its own: MultiCore's host installs,
starts and updates it, and MultiCore's releases carry it. The new C64C Ultimate and the C77, with the XC7A100T, are not
supported for now.

It is built as a hardware runtime for [C64RE](https://github.com/Jondalar/C64ReverseEngineeringMCP):
the real C64, with the inside view a reverse engineer otherwise only gets from an emulator
(monitor, Timewarp, state access, an RPC interface). It also carries a cartridge tool for EF, EF3, GMOD2 and PTV
Megabyter: you can dump and write cartridges within 1-2 minutes.

So the focus of this is absolutely *not to use it to play games*, please use the original firmwares for this.

- Installing MultiCore (from the original firmware, with MultiCore's `.ue2`/`.cfw` installer): [chapter 2](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/02-installation.md)
- Updating (the `.txu`, F3 → **U**): [9.3](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/09-update-restore-package.md#93-update-u)
- The core's menu: [11.2](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#112-trx64-c64)
- Going back to the original firmware: [chapter 14](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/14-recovery-and-way-back.md)

There is no stand-alone TRX64 Ultimate firmware any more: no `.cfw` and no `.ue2` of this project, no **Run Update**.
The pages below describe that old firmware (up to release 0.3.1) and say so at their top.

## Pages

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | How the chip is cut: what comes from Gideon's Ultimate, what is new, what was left out; the paths through the chip |
| [Capabilities](Capabilities) | What the firmware does, area by area, and what it does not do |
| [User manual](User-Manual) | Every menu, function and app, with screenshots |
| [Resources](Resources) | Where the FPGA's LUTs, block RAM and the flash go |

Installing: `INSTALL.md` in the repository (it points to MultiCore). Origin and licence of every
gateware block: `PROVENANCE.md`. Building: `BUILD.md`.

## Status

Release 0.4.2 (2026-12-15): `trx64u.cor` on the releases page; a MultiCore release brings it to the board once it pins
it (MultiCore 0.3.3 carries 0.4.1). The last
stand-alone firmware was 0.3.1 (build `main-d94aa68e`, 2026-11-22). The milestones of the beginning ended when the platform work moved into
its own project, TRX64U-MultiCore (ADR-0066 in the repository); what is open is in `TODO.md`.

## Thanks

Gideon Zweijtzer (the Ultimate project), Mateusz Nalewajski (icepi-zero-c64, the C64 core this
one grew from), Dag Lem (reDIP SID and CIA), Randy Rossi (VIC-II Kawari), Sameer Puri (HDMI),
Christian Gleissner, the VICE team. Details in `THANKYOU.md` and `PROVENANCE.md`.
