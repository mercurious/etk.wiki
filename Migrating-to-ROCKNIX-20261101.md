# Migrating to ROCKNIX 20261101 (the OpenABL era)

ROCKNIX 20261101 moved SM8250 handhelds (the Retroid Pocket Flip 2 and its siblings) to a new bootloader, **OpenABL**. It boots from a list of entries instead of one file. That suits ETK much better: from **v0.11.0, the OpenABL Edition**, the GTK kernel no longer replaces the stock kernel. It sits beside it, in an entry of its own.

**The OS update is one-way.** It flashes the new bootloader to your handheld's internal storage, and the next ROCKNIX update would flash it again. Read your starting point below before you touch anything.

## Before you start (every path)
- The charger on, **≥ 50 % battery**: the updater flashes the bootloader, so don't interrupt it.
- **2 GB free on `/storage`** (the update is a 1.5 GB download).
- Know which unit you have: the **8 GB** Flip 2, or the **12 GB** Flip 2 with the Visionox panel.

## A. ETK v0.10.x on ROCKNIX 20261001 (macOS / Linux host)
This is the normal upgrade path.
1. **Take the update** from the handheld: `START` → `UPDATES & DOWNLOADS` → stable channel → 20261101. The screen shows the update, then the handheld restarts on its own.
2. It comes back on the stock kernel. If you see the toast *ROCKNIX moved to a new bootloader*, that's expected. Your device model carries over from the old bootloader, so there's nothing to set.
3. **Run the one-liner** from your computer. It brings the GTK kernel with it and checks it:
   ```sh
   curl -fsSL https://raw.githubusercontent.com/mercurious/etk/main/get-etk.sh | bash
   ```
4. **Shut down and power on** (a cold boot). Your shaders, saves and tunes are all still there.

**No computer to hand?** Pitstop `TOOLS` → **Check for ETK Updates** does the same job from the couch. Reboot when it asks.

## B. ETK v0.9.0 or older
1. **Remove the old kit first** with the current `uninstall.sh`. Don't use the one-liner for this: it reinstalls.
   ```sh
   curl -fsSL https://raw.githubusercontent.com/mercurious/etk/main/uninstall.sh -o ~/etk/uninstall.sh && bash ~/etk/uninstall.sh
   ```
   (Use your own ETK folder if it isn't `~/etk`.) Your vault is kept.
2. **Check the rig boots on its own**, unattended, into standard ROCKNIX.
3. Then follow path A from step 1. If the screen stays dark after the update, see path E.

## C. New rig
Flash the [card image](https://github.com/mercurious/etk/releases/latest). The GTK kernel, the kit's boot services, the emulator core and the whole driver catalog are already on it. There's no installer to run.

1. Boot 1 resizes the card and restarts on its own.
2. The kit finishes setting up over the next boot, and a toast asks for **one reboot** (*ETK kernel entry refreshed*).
3. After that reboot you're on the full stack, with the built-in microphone.

The card works on both Flip 2 panels, because it boots on the device model the bootloader already holds. On a unit that has only ever run Android, set the device model first (path E).

## D. Windows host
The PowerShell installer carries the kit's rig steps but **cannot deliver the kernel**. The GTK kernel reaches a Windows user's handheld through the **card image** (path C) or Pitstop's **Check for ETK Updates**. See [Windows Host](Windows-Host).

## E. The screen stays dark after the update
OpenABL needs to know your device model. It keeps the one you set on the old bootloader, so a unit that never set one is the one that can go dark.

Hold **Vol−** at power-on, open the bootloader menu, set *Device model* to **Retroid Pocket Flip2**, and press Start. Pick **Flip2 Visionox** only on a 12 GB unit: the wrong pick is a black panel until you pick again.

## The boot menu
Hold **Vol−** at power-on to reach it. It lists three entries:

| Entry | What it boots |
|---|---|
| **ROCKNIX-GTK** | the GTK kernel: anti-lock, the mic, the boot logo. The default |
| **ROCKNIX (stock kernel, ETK DTB line)** | the stock kernel on your device's stock tree: the kit's fallback |
| **ROCKNIX** | ROCKNIX's own entry, exactly as it ships |

A pick lasts one boot. On the 12 GB Flip 2 the menu can draw upside-down: it works normally, and its Rotation setting turns it around.

If the GTK kernel ever fails to load, the handheld falls through to the stock entry by itself.

## Taking a ROCKNIX update from now on
The updater replaces only its own files, so nothing happens to the GTK kernel. On the next boot the OS Guard refreshes our entry to match the new OS, and a toast asks for **one reboot**. If a new ROCKNIX moves to a new kernel version, the Guard sets stock as the default and tells you once, until an ETK kernel for it ships.

## Removing ETK
`uninstall.sh` removes the kit and the GTK kernel and leaves ROCKNIX's own files alone. It keeps the stock-kernel entry as a safe default, because ROCKNIX's own entry needs a device model set. `./uninstall.sh --stock-entry-too` removes that as well.

## After a reflash: new ssh identity
A reflashed card mints new ssh host keys, so your computer will say `REMOTE HOST IDENTIFICATION HAS CHANGED` the first time. Clear the stale entry (`ssh-keygen -R SM8250.local`, and the same for its IP) and re-pair. `install.sh` pairs the rig on its next run, and `./install.sh --pair` does only that.

## What changed under the hood
| | ABL era (20261001, ETK 0.10.x) | OpenABL era (20261101+, ETK 0.11.0) |
|---|---|---|
| Boot menu | none: the ABL boots one file; **Vol−** opens its small menu | a list of entries; **Vol−** picks any of them |
| Where the GTK kernel lives | `/flash/KERNEL` (a `boot.img`); stock parked as `KERNEL.etk-stock` | `/flash/KERNEL.gtk` (a raw kernel image); stock stays in `/flash/KERNEL` |
| Kernel command line | baked into the `boot.img` | plain text in the entry, built from ROCKNIX's own line |
| Device tree | baked into the `boot.img` at build time | derived on the handheld from the OS's own tree, in `/flash/dtbs/etk/` |
| What an OS update does | silently put the stock kernel in the slot | nothing to the kit's files; the Guard refreshes the entry |
| If the GTK kernel can't load | card in a PC | falls through to the stock entry |
| Reading the boot state | `tools/abl_slot.sh` | `tools/boot_slot.sh status` / `verify` |

## Known behaviour
- **Wi-Fi can take up to a minute to join after boot** on some access points; the menu reads "Not Connected" until it does.
- **A stray `GPcal.sh`** (an RP5 calibration script) in `/storage/.config/autostart/` freezes the pad at the menu for a few seconds on a Flip 2. Move it aside.

Coming from further back? The [20261001 guide](Migrating-to-ROCKNIX-20261001) is kept for the record.

See also: [Using ROCKNIX](Using-ROCKNIX-Guide) · [Kill-Switch Index](Kill-Switch-Index) · [Windows Host](Windows-Host)
