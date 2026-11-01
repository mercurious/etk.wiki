# ETK on a Windows Host

A Windows PC can be the ETK **host** — the machine that installs, repairs, updates and removes the kit on your ROCKNIX handheld over SSH — through the PowerShell port in `windows_installer/`. The kit itself still runs on the handheld; only the host tooling changes. This page says plainly what the port does and does not do.

## The short version
```powershell
irm https://raw.githubusercontent.com/mercurious/etk/main/windows_installer/get-etk.ps1 | iex
```
That fetches the kit to `~\etk` (updating it in place on re-runs), pairs the handheld once (you type the `rocknix` password one time), and runs the installer. Reboot the handheld afterwards so the ETK Pitstop entry appears in the Tools menu. Already have a checkout? From the repo root: `powershell -ExecutionPolicy Bypass -File .\windows_installer\etk-install.ps1`.

**For the full stack on Windows, flash the card image.** The PowerShell installer cannot deliver the kernel, and the kernel is where several of this release's features live.

## What you get on Windows
The PowerShell port reads its rig-side step bodies verbatim out of `install.sh` at runtime, so both installers do the same thing on the same handheld. On a handheld already running ROCKNIX 20261101 it installs:
- the kit (daemons, HUD, Pitstop, the Sentry, panic black box, DP-mirror daemon, crash-card rebind, SD game-tree rebind);
- the certified RPCS3 GTK Edition core and the Turnip GTK driver catalog (fetched from the release and sha256-verified);
- this release's rig steps, each run from `install.sh`'s own body by marker: the **UFS clock pin** (STEP 6.74), **USB and thermal wake off** (6.77), the **mDNS name heal** (6.78), the **battery guard** (6.79; `$EtkBatteryGuard` / `$EtkBatteryFloor` / `$EtkBatteryCheckMin` in `etk-env.ps1`), the **USB-net heal** (6.72), the crash-card preflight and the boot-slot restore on uninstall.

## What you don't get on Windows
| Not ported | Why | How to get it |
|---|---|---|
| **The GTK kernel** (STEP 6.4) and the **OS Guard** re-stage (6.45) | gated on a locally built kernel artifact Windows hosts don't have | the **card image** |
| **Built-in microphone**, **USB-C video/power device tree**, **boot logo**, **120 Hz device-tree fixes** | they ride inside the GTK kernel's `boot.img` | the card image |
| **Pitlink** USB channel (6.73) | the Engineer's link is driven from a macOS/Linux host (`tools/pitlink/`, raw USB) | a macOS/Linux host |
| Per-title **core pins** and the **community patch** fetch (6.552–6.554) | host-side catalog steps | a macOS/Linux host |
| **Host shader-vault sync** (STEPS 2 and 4) | rsync semantics over tens of thousands of tiny files have no clean native-Windows equivalent | the handheld still vaults locally; back up over SMB (below), or use the [Private Paddock](ETK-Pitstop-App#the-private-paddock) |
| `etk.conf` push and mDNS auto-discovery | host config lives in `etk-env.ps1`; Windows mDNS is not reliable | set `$RigSsh` to a literal IP if `SM8250.local` won't resolve |

So a Windows-installed handheld on stock 20261101 runs the core, the driver and the kit on the **stock kernel** until the GTK kernel reaches it: no anti-lock, no mic, no USB-C video. Pitstop `TOOLS` → **Check for ETK Updates** fetches the kernel on the handheld itself, or flash the card image for the full stack; the PowerShell installer can then keep that card's kit up to date (it never touches the kernel slot).

## Uninstall
```powershell
powershell -ExecutionPolicy Bypass -File .\windows_installer\etk-uninstall.ps1            # keeps the rig vault
powershell -ExecutionPolicy Bypass -File .\windows_installer\etk-uninstall.ps1 -ZapVault  # destroys it (asks you to type a confirmation)
```
The uninstaller runs `uninstall.sh`'s own teardown blocks, including the boot-slot restore for the ABL era (the parked stock `boot.img` back into the slot) and the GRUB-era boot-menu restore on older systems.

## Protecting your vault over SMB
ROCKNIX shares `/storage` over SMB. Before a reflash or an uninstall with `-ZapVault`: in Explorer open `\\<rig-ip>\`, browse to the `etk\vault` folder, copy it to the PC; copy it back to the same place before reinstalling. A normal uninstall → reinstall keeps the vault on the handheld anyway.

## Prerequisites and troubleshooting
- Windows 10 (1809+) or 11 with the **OpenSSH Client** (Settings → Apps → Optional Features if missing). Git for Windows' bundled SSH works too.
- Every ssh/scp call is wall-clock-bounded; a step that says *did not finish within NNs — killed* usually means the handheld's WiFi napped. The installer is idempotent — re-run it.
- After a card reflash the handheld's ssh host key changes: `ssh-keygen -R <rig-host>` (and `-R <rig-ip>`), then re-run `etk-pair.ps1`.
- `scp` fails with an sftp error → `$EtkScpLegacy = "1"` in `etk-env.ps1`.
- The installer refuses to deploy while a game is running on the handheld (a mid-race deploy kills live telemetry). Quit to the menu first.

Full detail, fallbacks and the manual pairing recipe: [`windows_installer/WINDOWS_HOST_README.md`](https://github.com/mercurious/etk/blob/main/windows_installer/WINDOWS_HOST_README.md).

See also: [Migrating to ROCKNIX 20261101](Migrating-to-ROCKNIX-20261101) · [Platforms](Platforms)
