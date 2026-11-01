# Migrating to ROCKNIX 20261001 (the ABL era)

> **Kept for the record.** ETK v0.11.0 needs ROCKNIX 20261101: follow [Migrating to ROCKNIX 20261101](Migrating-to-ROCKNIX-20261101) instead.

ROCKNIX 20261001 moved SM8250 handhelds (the Retroid Pocket Flip 2 and its siblings) from the GRUB boot menu to the **ROCKNIX ABL** bootloader. The new bootloader loads exactly one file — `/flash/KERNEL`, an Android-style `boot.img` with its command line baked in — and offers no menu to fall back to. ETK v0.10.0 is built for it: the kit owns that one file carefully, with the stock kernel parked beside it and the ETK OS Guard watching the slot after every OS update.

**The OS update is one-way.** Once a unit has taken 20261001 there is no path back to the GRUB menu short of a reflash. Read your starting point below before you touch anything.

## Before you start (every path)
- The charger on, **≥ 50 % battery** — the updater flashes the bootloader; don't interrupt it.
- **2 GB free on `/storage`** (the update is a 1.5 GB download).
- Know which unit you have: the **8 GB** Flip 2 or the **12 GB** Flip 2 with the Visionox panel. The first ABL boot asks.

## A. ETK v0.9.0 on ROCKNIX 20260901 (macOS / Linux host)
This is the normal upgrade path.
1. **Fetch the fixed `uninstall.sh` and run it.** Do not use the install one-liner for this — it reinstalls. Copies of `uninstall.sh` from before 2026-10-09 removed the GTK kernel but left the boot menu pointing at it, so get the current one first:
   ```sh
   curl -fsSL https://raw.githubusercontent.com/mercurious/etk/main/uninstall.sh -o ~/etk/uninstall.sh && bash ~/etk/uninstall.sh
   ```
   (Use your own ETK folder if it isn't `~/etk`.) It puts the stock kernel and the stock boot menu back and keeps your vault.
2. **Check the rig boots on its own**, unattended, into standard ROCKNIX. If it doesn't, see path B.
3. **Take the update** from the handheld: `START` → `UPDATES & DOWNLOADS` → stable channel → 20261001. The updater flashes the ROCKNIX-ABL bootloader and deletes GRUB.
4. **The first ABL boot stops at `DEVICE MODEL NOT SET`.** Hold **Vol−** at boot → *Set device model* → **Retroid Pocket Flip2**. Pick the **Flip2 Visionox** entry only on a 12 GB unit — the wrong pick is a black panel until you pick again.
5. **Install ETK v0.10.0** with the one-liner (`curl -fsSL https://raw.githubusercontent.com/mercurious/etk/main/get-etk.sh | bash`). The installer parks the OS's own kernel as `KERNEL.etk-stock` (proving it is really stock first), puts the GTK kernel in the slot, and the next cold boot is the full kit: boot logo, 120 Hz on a 12 GB unit, Internal Microphone, the works.
6. **Reboot once if the OS Guard asks.** Your shaders, saves and tunes come back with the install.

## B. You ran the pre-2026-10-09 `uninstall.sh` and the rig won't boot alone
The old uninstall edited nothing in the boot menu and then deleted the kernel the menu's default entry pointed at. The rig still boots — it just needs a hand.
1. At boot, pick **Retroid Pocket Flip2** in the boot menu (it shows for two seconds, or after the error message).
2. Fetch and run the fixed `uninstall.sh` once more (the `curl` line in path A step 1). It rebuilds the menu from the OS's own template and never deletes a kernel the menu still boots.
3. Confirm the rig boots unattended, then continue from path A step 3.

## C. You already took 20261001 on a GTK rig and it won't boot
The updater wrote its new kernel into the file your GTK boot used (`KERNEL.gtktest`), and the new bootloader loads `KERNEL` — which still holds the old GRUB-era kernel it cannot boot.
- **ROCKNIX on an SD card:** put the card in a computer, open the boot partition (labelled `ROCKNIX-GTK` or `ROCKNIX`), delete `KERNEL`, rename `KERNEL.gtktest` → `KERNEL`. The rig now boots standard ROCKNIX 20261001. Set the device model when asked (path A step 4), then install v0.10.0 (step 5). The installer recognises GRUB-era leftovers and re-parks them (`stock=replaced-grub-era` in its log).
- **ROCKNIX installed to internal storage:** please [open an issue](https://github.com/mercurious/etk/issues) before trying anything else — we'll walk it with you.

## D. Windows host
The PowerShell installer carries this release's rig steps but **cannot deliver the kernel**, so the GTK kernel (and with it the mic, USB-C video, boot logo and the OS Guard's re-stage) reaches a rig only through the **card image**. Flash the v0.10.0 card image for the full stack; on a rig already on 20261001, the PowerShell port installs the core, the driver catalog and the kit on the stock kernel. Details: [Windows Host](Windows-Host).

## E. New rig
Flash the v0.10.0 card image (built on 20261001 with the GTK kernel already in the slot and stock parked beside it). Boot 1 resizes the card and reboots itself; boot 2 is live. Set the device model if asked. See the README's Quick Start for the first-boot key chord.

**Then run the one-liner once.** A card boot never runs `install.sh`: it carries the GTK kernel (slot + parked stock), the 0.10.0 core and the whole driver catalog, but not the kit's boot-time services — the Internal Microphone (UCM bind), the USB-net heal, the battery guard, the USB-wake and mDNS fixes, Pitlink. Turn on **SSH** in ROCKNIX's settings (a fresh card ships with it off, and with USB gadget networking off — enable that too if you connect by cable), then run `curl -fsSL https://raw.githubusercontent.com/mercurious/etk/main/get-etk.sh | bash` from your computer; it pairs the rig and installs the rest. The card's first-boot console line names the release and the kernel (`ROCKNIX-GTK 0.10.0-20261001 -- 120Hz Edition -- kernel 0.6.4`).

## After the move: a reflash changes the rig's ssh identity
A reflashed card mints new ssh host keys, so your computer will say `REMOTE HOST IDENTIFICATION HAS CHANGED` the first time. Clear the stale entry (`ssh-keygen -R SM8250.local`, and the same for its IP) and re-pair; `install.sh` and `etk-pair.ps1` pair the rig again.

## What changed under the hood
| | GRUB era (≤ 20260901, ETK ≤ 0.9.0) | ABL era (20261001+, ETK 0.10.0) |
|---|---|---|
| Boot menu | GRUB, with ETK's own entries; `Volume`+`Power` picked a kernel | none — the ABL boots one file; **Vol−** opens the ABL's own menu (device model, boot target) |
| Where the GTK kernel lives | `/flash/KERNEL.gtktest` (stock stayed in `KERNEL`) | `/flash/KERNEL` (a `boot.img`); stock parked as `KERNEL.etk-stock` |
| Kernel command line | GRUB entry | baked into the `boot.img` (the ABL appends nothing) |
| What an OS update does | regenerated the menu and stranded the kit (no WiFi, no sound on the next boot) | silently puts the stock kernel in the slot — a quiet downgrade, never a brick |
| The OS Guard's job | heal the frankenboot | park the updater's kernel as the new stock, restore the GTK kernel, ask for one reboot; a kernel that doesn't match the new OS is named and left on stock (`ETK_OSGUARD_ABL_RESTAGE=0` = report only) |
| Recovery when a unit won't boot | GRUB pick | `uninstall.sh` (rig up), or card in a PC: `tools/abl_slot.sh restore --card <mount>` puts `KERNEL.etk-stock` back |
| Labels | — | the in-place updater leaves `KERNEL.md5` stale, so the Guard's and the uninstaller's "pristine stock" label can read UNPROVEN on an updated handheld. Labels only: the slot is judged against the official release's pinned hash |

## Known behaviour on 20261001
- **Wi-Fi can take 25–70 s to join after boot** on some access points (an OS-side handshake setting); the menu reads "Not Connected" until it does. Not fixed in this cut.
- **The USB network link** to your computer came up half-configured on stock 20261001; the kit heals it a few seconds into boot (`ETK_USBNET_HEAL=0` to turn that off).
- **The boot logo** is dark on stock 20261001 until the menu; the GTK kernel brings it back.
- **A stray `GPcal.sh`** (an RP5 calibration script) in `/storage/.config/autostart/` freezes the pad at the menu for a few seconds on a Flip 2 — move it aside.

See also: [Using ROCKNIX](Using-ROCKNIX-Guide) · [Kill-Switch Index](Kill-Switch-Index) · [Windows Host](Windows-Host)
