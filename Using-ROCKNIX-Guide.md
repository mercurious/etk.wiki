# Getting Started with ROCKNIX and Pro-tips

ROCKNIX 20261001 and later boot the SM8250 handhelds through the **ROCKNIX ABL** bootloader. There is no GRUB menu any more: the bootloader loads one kernel file and has its own small menu on **Vol−**. This page is the ABL-era guide; if you are still on 20260901 or older, read [Migrating to ROCKNIX 20261001](Migrating-to-ROCKNIX-20261001) first.

## The boot menu (Vol−)
Hold **Vol−** while powering on to open the bootloader's menu. The two things you will use:
- **Set device model.** The first boot on the new bootloader stops at `DEVICE MODEL NOT SET`. Choose **Retroid Pocket Flip2**; choose **Flip2 Visionox** only on a 12 GB unit (the wrong pick is a black panel until you pick again). ROCKNIX uses this to load the right device tree — on the 12 GB unit that is what brings up the 120 Hz panel.
- **Boot target.** Pick what boots by default — ROCKNIX from the SD card, ROCKNIX from internal storage, or Android — so you don't race the logos at every power-on. <!-- OPERATOR: verify --> *(The menu's exact item names — on the older Qualcomm loader they read `Switch Boot mode` → `Loader`/`Android`, then `START`; the ROCKNIX-ABL v1.2 wording has not been transcribed from a screen yet.)*

Use the volume buttons to move and **Power** to select. Vol-Up at power-on is the bootloader's one-time boot-target override (internal / SD / USB / Android); <!-- OPERATOR: verify --> *(whether a unit that has only ever run Android still needs the stock Retroid loader's `Volume-Up` → U-Boot chord to boot a fresh card the first time, and whether that first card boot installs ROCKNIX-ABL by itself, is unconfirmed in the garage — tell us what you see.)*

## First boot from a card
Boot 1 resizes the card's storage partition and reboots itself; boot 2 is live. Then in EmulationStation: add your WiFi, enable SSH, set the update channel to stable (`START` → `UPDATES & DOWNLOADS`). The handheld answers at `SM8250.local` with the default `rocknix` password; the kit keeps that name alive across WiFi reconnects.

**A reflash mints new ssh host keys**, so your computer will say `REMOTE HOST IDENTIFICATION HAS CHANGED` the first time. `ssh-keygen -R SM8250.local` (and the IP), then re-pair.

## To share games between ROCKNIX and Android
1. Store your games in `/storage/games-internal/roms/` and see the [ROCKNIX documentation](https://rocknix.org/play/add-games/) for details.
2. Let your Android apps gain permissions for this folder.

## To access your card after installing ROCKNIX
Your PC or Mac will no longer read the card through an SD card reader because of its ROCKNIX partition. Instead:
1. Use SMB in Windows or macOS to mount `SM8250` as a drive.
2. Use an SFTP client.
3. Use [ROCKNIX USB-gadget mode](https://rocknix.org/play/add-games/#option-2-usb-gaget-modes) — the same USB link the kit uses for `ssh` over the cable (on 20261001 the kit heals the link at boot if the OS left it half-configured).

## ROCKNIX OS updates on a kit rig
The updater writes its own kernel over the boot slot every time. The ETK OS Guard puts the GTK kernel back and asks for one reboot when the two match; when they don't (a new OS before a new GTK kernel) it says so and leaves stock in place, which still boots. Recommended order: ETK first (Pitstop TOOLS → Check for ETK Updates), then ROCKNIX, then the one reboot. The updater needs 2 GB free on `/storage` and ≥ 50 % battery on the charger.

## Sleep, lid and battery
Closing the lid or tapping the power key sleeps the handheld and it stays asleep on this kit, cable in or not. It is a light sleep (the chip never reaches its deep states on this OS), so a sleeping handheld still drains over a day or two; the kit powers it off cleanly at 10 % before the battery is harmed. The OS ignores the lid for 30 seconds after every wake. Details and knobs: [Sleep and Battery](Sleep-and-Battery).

## Internal Storage (Advanced — Optional)
**SD-card support was proven first and is the recommended default.** For advanced operators who want a faster shader rig, ETK also supports running the shader vault and games on the device's internal **UFS** partition instead of the SD card. This is an **optional, opt-in** upgrade aimed at intensive shader-harvesting runs.

Retroid Pocket SM8250 devices support [ROCKNIX's Install (internal) option](https://rocknix.org/play/installtointernal/), which runs the OS from a partition inside the internal storage rather than from the SD card. This dramatically speeds up ROCKNIX boot and OS update times. The ETK also supports a medium-sized internal partition for shaders (better performance, less card wear — see [Treadwear](Treadwear)) and a large one for games and shaders (faster game launches). These partitions take away from your Android storage, so factor that in when you size them with `installtointernal.sh` on the rig.

### Advancements
- **Durability.** The shader vault is rewritten every session; moving it off the wear-prone SD card to internal UFS reduces card wear and corruption exposure (the SD card is the rig's single point of failure). Shaders write, credit and survive an `L1`+`R3` recovery correctly on UFS.
- **Speed.** The OS boots faster, games launch quicker, shader I/O is just better.

### Caveats
- **The crash-card storage model.** With the OS internal and a card labelled `SDGAMES` holding the game tree, the kit binds the card's tree at boot and the installer refuses (with a verdict on the handheld's screen) if it cannot — an unbound reinstall used to hide the kit under the card's tree on the next boot.
- **`./install.sh` is internal-aware.** Once the vault is symlinked into internal UFS, the installer detects it and syncs symlink-safely — no workflow change.
- **The internal `/storage` is also the system partition.** Leave **≥ 1.5 GB headroom** (2 GB before an OS update); filling it breaks EmulationStation and boot.
- Managing partitions from a host uses `fastboot` in the bootloader (the Vol− menu's fastboot mode); `fastboot` in U-Boot is not supported.

See also: [ETK Pitstop App](ETK-Pitstop-App) · [Migrating to ROCKNIX 20261001](Migrating-to-ROCKNIX-20261001) · [Track Manual](Track-Manual)
