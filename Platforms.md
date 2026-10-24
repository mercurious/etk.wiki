# ETK-Tuned Products by Platform

House-developed Gran Turismo-specific bug fixes and special tunings to the emulator are validated across platforms, with executables available for download and testing. **Only ROCKNIX offers the complete kit** — the forked OS, kernel, driver and emulator as one chassis, with the ETK middleware on top.

| OS | Chipset | Vulkan | Emulator | Fork | Download | Source | ETK features |
|---|---|---|---|---|---|---|---|
| **ROCKNIX** | arm64 (SM8250) | Adreno 650 / Mesa Turnip | RPCS3 | ROCKNIX-GTK fork | [.img.gz](https://github.com/mercurious/etk/releases/latest) (card image) | [repo](https://github.com/mercurious/etk-rpcs3-gtk) | **complete** 🏁 |
| Android | arm64 | Adreno 650 / Mesa Turnip | aPS3e | ETK-tuned fork | [.apk](https://github.com/mercurious/aps3e/releases/) | [repo](https://github.com/mercurious/aps3e) | Shader Manager, Claude [Cockpit Skill](Claude-Cockpit-Skill) support |
| Android | arm64 | Adreno 650 / Mesa Turnip | RPCSX | ETK-tuned fork of a fork | UI [.apk](https://github.com/mercurious/rpcsx-ui-android/releases) · core [.so](https://github.com/mercurious/rpcsx/releases) | [UI](https://github.com/mercurious/rpcsx-ui-android/) · [core](https://github.com/mercurious/rpcsx/) | overlay fixes, GT bug fixes; road surface renders as a checkerboard (needs fixing) |
| macOS | arm64 | Apple M1 Metal / MoltenVK | RPCS3 | ETK-tuned fork | [.app](https://github.com/mercurious/etk-rpcs3-gtk/releases/tag/gtk-edition-0.6.0-macos) | [repo](https://github.com/mercurious/etk-rpcs3-gtk) | none, just the GT bug fixes |
| Windows | x64 | AMD Radeon RDNA/2 / native Vulkan | RPCS3 | ETK-tuned fork | [.exe](https://github.com/mercurious/etk-rpcs3-gtk/releases/tag/gtk-edition-0.6.0-windows) | [repo](https://github.com/mercurious/etk-rpcs3-gtk) | none, just the GT bug fixes |
| Asahi Linux | arm64 (M1) | Apple M1 Honeykrisp / Mesa | RPCS3 | native ETK build (validation surface) | [.tar.gz](https://github.com/mercurious/rpcs3-asahi-M1/releases) | [repo](https://github.com/mercurious/rpcs3-asahi-M1) | a bench oracle, not a shipping target: reproduced and fixed a compiler miscompile on a second open driver; needs overcommit and VRAM tuning on 8 GB unified memory |

The macOS and Windows desktop builds are at the GTK Edition 0.6.0 tag; the GT bug fixes they carry are the ones that mattered for desktop play and they have not been re-cut since.

## Windows as the host for a ROCKNIX handheld
A Windows PC can install and maintain the ROCKNIX kit over SSH, with limits (no kernel lane, no Pitlink). See [Windows Host](Windows-Host).

## Android-only support
No ETK or GTK features — a house-tuned Android fork. Stable but lower frame rates than the ROCKNIX+GTK rig.
- Use [aPS3e ETK-tuned](https://github.com/mercurious/aps3e/releases) for more ETK features, or [RPCSX ETK-tuned](https://github.com/mercurious/rpcsx-ui-android/releases) for a more recent core. Both backport the fixes for GT-related bugs in RPCS3.
- Use the ETK MESA Turnip driver for Android from the [aPS3e releases](https://github.com/mercurious/aps3e/releases) during the aPS3e setup wizard or configuration. Android (bionic/kgsl) and ROCKNIX (glibc/msm) driver builds cannot cross; the ROCKNIX catalog never loads an Android package.
- Use an ETK config tuning from [Tested Games](Tested-Games).
- Try the [Claude Cockpit Skill](Claude-Cockpit-Skill) for real-time pit-engineering advice, crash forensics, tuning suggestions and track-photography analysis. Works over USB with any Android device, and over USB or `ssh` on ROCKNIX.

See also: [Kit Map and Building](Kit-Map-and-Building)
