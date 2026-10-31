# 8. Apps

Functions beyond the base firmware come as apps: `.u2a` files that the firmware loads and runs.
This release has three: `trex_crt` ([5.](Manual-5-Cartridges)), `softboot` and `unzip`. The monitor
([6.](Manual-6-Monitor)) was one until it became part of the firmware.

## Installing

1. Put the `.u2a` files on a USB stick or SD card.
2. File browser: select the file, RETURN, **Run App**.

   ![Run App](img/context-u2a.png)

3. Answer **Yes** to "Copy <name> to Flash so it stays available?".

   ![Copy to Flash](img/app-copy-to-flash.png)

The app is now in `/Flash/apps` and registered: its entries appear in the action menu and in the
context menus of its file types, without the stick. Every `.u2a` in `/Flash/apps` is registered
again at each start. Running a different version from a stick asks "Update <name> on Flash with
this version?".

| App | Adds |
|---|---|
| trex_crt | C64 Machine > Dump Cartridge, Cart Inspector, Flash Cartridge; "Write to Cartridge" on `.crt` |
| softboot | "Run as Softboot" on `.cfw`, `.ue2`, `.u64` |
| unzip | "Unzip to folder", "Unzip here", "Extract one file" on `.zip` |

Apps run on the frozen machine; one at a time. Starting an app from the menu ends one that still
runs in the background. The monitor is no longer one of them: it is in the firmware, so it keeps its
breakpoints and its port while an app runs. An app that wants the debug block itself is refused
while a breakpoint or an observer is armed.

Messages when loading fails: "This is not a valid app file.", "This app needs a newer firmware.",
"This app was built for an older firmware. Please rebuild the app.", "The app file is damaged.",
"App not found, entry removed." (the file was deleted), "Medium not present." (its stick is not
plugged in).

## softboot

Starts the firmware of an update file from RAM, without writing the flash. The flash stays as it
is; a power cycle returns to the installed firmware. Used to try a new firmware.

**Run as Softboot** on the `.cfw` or `.ue2`:

1. "Verifying update file": the update must carry exactly the bitstream that is in the flash now.
   Otherwise: "This image brings another FPGA core than the one in flash. It can be flashed, not
   softbooted."
2. "Developer mode ... Continue?" Yes loads and starts it.

Started with Run App it only explains itself:

![softboot](img/softboot-hint.png)

## unzip

| Entry on a `.zip` | Effect |
|---|---|
| Unzip to folder | Into a new folder next to the zip, named after it (`games.zip` -> `games`, then `games_1` ...) |
| Unzip here | Into the zip's folder |
| Extract one file | Lists the files; extracts the chosen one next to the zip |

Existing files are overwritten without asking. Entries with unsafe names (absolute paths, `..`)
are skipped and counted in the final message.
