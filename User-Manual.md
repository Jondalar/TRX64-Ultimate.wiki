# TRX64 Ultimate user manual

> **Old state, no longer built.** This page describes the stand-alone firmware up to release 0.3.1 (Gideon's
> application, installed with its own updater). TRX64 Ultimate now runs only as the core `trx64u` of
> [TRX64U-MultiCore](https://github.com/Jondalar/TRX64U-MultiCore): its menu is MultiCore's
> ([manual, 11.2](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/11-cores.md#112-trx64-c64)); installing ([chapter 2](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/02-installation.md)) and
> updating ([9.3](https://github.com/Jondalar/TRX64U-MultiCore/blob/main/docs/manual/09-update-restore-package.md#93-update-u)) are MultiCore's.

How to use TRX64 Ultimate on the C64 Ultimate and the Ultimate 64 Elite II: every menu, every
function and the apps. It describes release `0.3.1`, build `main-d94aa68e` (host `d94aa68`, app
`eb3e6be6`), a patch of `0.3.0`: the P7 keyboard scan uses the 1.8 V I2C bus only. Before it: `0.3.0`, builds
`main-31e69921` and `main-8f1dc184`; before that `0.2.0`, build `main-63761352`.

| Chapter | What it covers |
|---|---|
| [1. Basics](Manual-01-Basics) | Opening the menu, the two looks (Commodore and Ultimate), Freeze and Overlay, keys |
| [2. File browser](Manual-02-File-Browser) | Drives, navigation, what each file type offers |
| [3. Action menu](Manual-03-Action-Menu) | The task menu: machine, drive, configuration, streams, developer |
| [4. Settings](Manual-04-Settings) | Every settings page and item, with values, defaults and what they do on this bitstream |
| [5. Cartridges](Manual-05-Cartridges) | CRT files, real cartridges in the port, saving changes, the cartridge tool `trex_crt` |
| [6. Monitor](Manual-06-Monitor) | The monitor in the firmware: commands, breakpoints, observers, the C64RE connection |
| [7. Timewarp](Manual-07-Timewarp) | Rewinding the machine, the Timewarp bar, saving the state with its medium and loading it back |
| [8. Apps](Manual-08-Apps) | Installing apps; `softboot` and `unzip` |
| [9. Network](Manual-09-Network) | REST API, FTP, Telnet, streams, discovery |
| [10. Differences](Manual-10-Differences) | What the stock firmware has and this one does not, and settings without effect |

## Conventions

- Key names are those printed on the C64 keyboard. **C=** is the Commodore key; C= R means hold C=
  and press R.
- Menu paths are written **Menu > Entry > Entry**.
- "Our bitstream" is the TRX64 Ultimate FPGA bitstream. Where the stock bitstream behaves
  differently it is said.

## About the pictures

The screenshots come from the ue2emu emulator with the capability word of our bitstream, so menus,
texts and order are the firmware's own. Most of them were taken from the `b151154b` package; the
freeze menu (1.) on 2026-10-31 from the U5 build, because the old picture was cut off on the left;
the C64 Machine category (3.), the Timewarp bar (7.) and the three pictures of the snapshot app (8.)
on 2026-10-31 from the build that carries that app; the monitor's first two pictures (6.) on
2026-11-01 from the build whose service starts at boot, over a cartridge running in the expansion
port, so the disassembly is a program and not empty memory. The other two monitor pictures are from
the board. Values that depend on the machine (IP and MAC addresses, the USB stick's name, the host name, dates) are the
emulator's. Pages whose content depends on hardware the emulator does not model the same way
(the reSID8 page, the drive menu, real cartridges) are described in tables only.
