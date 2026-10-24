# Claude Cockpit Skill for the Emulation Tuning Kit

Claude acts as your pit engineer on the radio. Connect your handheld to the computer running Claude Code, trigger the skill with `/cockpit`, and Claude will watch a run live, read the telemetry, catch a freeze with its evidence, and — only when you ask — take the wheel. The skill is an ETK add-on that lives in the repo (`.claude/skills/cockpit/`); it reuses ETK's telemetry, thermal awareness and pit-wall voice on the *host* side.

## Three tiers
| Tier | What Claude does | Mutates the device? |
|---|---|---|
| **Spotter** (default) | watches a run: frames, GPU/CPU/thermal/memory telemetry, auto-catches a GPU fault or a silent freeze and grabs status, frame and state before you hit recovery | never |
| **Engineer** | tunes against the live telemetry — says whether you are GPU-bound or CPU-bound, proposes one dial per soak, reads the ledger | writes a tune only when asked |
| **Driver** | presses the pad | only on explicit request |

## Targets
The skill is target-agnostic and detects the transport at preflight:
- **Android (aPS3e fork)** — `adb` over USB. Vision by `screencap`; Android/KGSL telemetry. [Guide A](https://github.com/mercurious/etk/blob/main/docs/guides/A_Cockpit_Quickstart_Android.md).
- **ROCKNIX rig** — `ssh` over the USB network link (preferred) or WiFi; standard Linux telemetry plus the kit's live-stat bridge. [Guide B](https://github.com/mercurious/etk/blob/main/docs/guides/B_Cockpit_ROCKNIX_Addon.md). With no ssh rig present this path stays dormant — nothing to install.

## What's new on ROCKNIX in 0.10.0: real eyes and hands
Until now the ROCKNIX path was telemetry-first: no `screencap`, so vision meant a capture card, and driving was Android-only (the native pad hook lived in the aPS3e APK). **[Pitlink](Pitlink)** changes that. With Pitstop **TOOLS → Pitlink (Engineer link)** on and a core ≥ 0.10.0:
- Claude sees the game's frames tapped at the flip, each stamped with its flip number and frame rate — no capture card;
- Claude presses the pad *inside* the emulator, buttons and pressure, counted in flips on the car — the Driver tier works on ROCKNIX;
- the spotter's crash evidence (thread dumps, the log since launch, the last frame) comes over the same cable;
- `tools/autopilot/gtdrive.py` is a closed-loop driver (GT5P's driving line as the eyes) for a full-lap stint.

The MCP server is one line: `claude mcp add pitlink -- python3 tools/pitlink/mcp_server.py`. Everything is off until you switch it on in TOOLS, and nothing leaves the handheld except over the cable to your computer.

Overnight, unattended crash hunts are a separate page: [Engineer Autonomy](Engineer-Autonomy).

## ROCKNIX caveats
- **Prefer the USB network link.** ROCKNIX WiFi can churn and can take 25–70 s to join after boot on some access points; the USB link is stable and sub-millisecond. USB-net uses the USB-C port, so it is mutually exclusive with USB-C video capture.
- **The crash class to watch is a GPU-driver lockup** — the game freezes with no core dump and nothing fatal in the emulator log; the spotter watches `dmesg`, not just the log. Let it freeze and capture before you hit `L1`+`R3`.
- The Windows PowerShell port of the installer has shipped (Guide B's "forthcoming" note is out of date); the cockpit skill itself runs from Claude Code on macOS or Linux, and Pitlink needs a macOS/Linux host.

## Experimental: pad movies (Android only)
Claude can be trained with recordings by marking sections with gamepad chord combos and then attempts to replay them as synthetic gamepad movies. Barely works, on Android with the aPS3e Shader Patch fork v4 and up — [Guide C](https://github.com/mercurious/etk/blob/main/docs/guides/C_aPS3e_Fork_v4_Install.md). On ROCKNIX, Pitlink's flip-counted sequences replace this.

See also: [Pitlink](Pitlink) · [Engineer Autonomy](Engineer-Autonomy) · [Platforms](Platforms)
