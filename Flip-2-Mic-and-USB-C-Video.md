# Flip 2 Microphone and USB-C Video Out

Two things the Retroid Pocket Flip 2 does on Android and didn't on ROCKNIX, fixed in the GTK kernel's device tree. Both ride inside the kernel `boot.img`, applied to **both** Flip 2 device trees (8 GB and the 12 GB Visionox unit) at build time. Windows-host installs get these only through the card image, because the PowerShell installer has no kernel step.

## The built-in microphone works
It worked on Android but was dead on ROCKNIX: the device tree never powered it. The kit's corrected device tree (two added audio routes, checked byte for byte) adds an **"Internal Microphone"** input in PipeWire; a plugged-in headset still takes priority. If anything doesn't match what the fix expects (another device, an OS update that changed the device tree or the sound card's profile), it quietly falls back to stock. Kill-switch: `ETK_INTERNAL_MIC=0` (takes effect on reboot).

## The 3.5 mm headset mic records speech, not white noise
This sound card only records correctly at 16-bit and the audio server was opening it at 24-bit. The kit pins every microphone input to 16-bit (`ETK_CAPTURE_S16=0` to undo). USB-C and Bluetooth headsets were never affected.

## USB-C video out works again
Since the 20260901 OS a USB-C to HDMI/DisplayPort adapter gave no picture: the newer kernel looks for the port's 5 V power switch in a different place in the device tree, so the handheld never powered the adapter — the same went for any bus-powered USB device (flash drives, wired pads). The kit's corrected device tree carries that one missing line, matching the fix ROCKNIX has queued upstream, and stands aside once the OS ships it. Charging was never affected.

What happens when you plug in:
- **Mirror mode** (`ETK_DP_MIRROR=1`, the default): the game stays native on the handheld *and* is mirrored to the TV or capture card. Both screens; a small GPU cost while capturing.
- **Record-only** (`ETK_DP_MIRROR=0`): the game renders directly on the external output at full quality with no mirroring cost; the handheld screen sits idle. Read live by the daemon, no reinstall. (`ETK_DP_MIRROR_DAEMON=0` is the separate switch that removes the daemon itself — don't use `ETK_DP_MIRROR=0` for that.)
- **The controller keeps focus on the TV.** When the menu restarts with the adapter connected it could come up on the TV without input focus and ignore every button; the kit gives it focus back, only when nothing else is on screen and never during a game (`ETK_DP_ESFOCUS=0`).
- **Pad self-heal on unplug.** Unplugging the cable could kill the controller system-wide; the kit detects the fault and restarts the affected services itself — you see "PAD RECOVERED" (`ETK_DP_PADHEAL=1`, `force`, or `0`).
- **Capture audio** is pinned to 16-bit on the DP path too (`ETK_DP_AUDIO_S16=0` to undo); the direct audio tap (`ETK_DP_AUDIO`) stays experimental and off.

## Two practical notes
- **Plug orientation.** DisplayPort only links in one orientation of the USB-C plug (a kernel AUX quirk). On the Anker adapter the garage uses, the working face is **logo-down**; if you get no picture, flip the plug.
- **USB-net and USB-C video share the one port.** The USB network link to your computer (and with it [Pitlink](Pitlink)) and a video adapter are mutually exclusive — one or the other.

See also: [Kill-Switch Index](Kill-Switch-Index) · [Windows Host](Windows-Host)
