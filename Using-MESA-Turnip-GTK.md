# Introducing the ETK Turnip GTK Driver for ROCKNIX

- [ETK Turnip GTK Repository](https://github.com/mercurious/etk-turnip-gtk)

ETK ships its own [build](https://github.com/mercurious/etk-turnip-gtk) of the **Mesa "Turnip" Vulkan driver** for the Adreno 650 — the **GTK** (Gran-Turismo-tuned) fork — alongside ROCKNIX's stock driver. It is a small, surgical patch set on Mesa Turnip (the v0.10.0 certified build is **26.2.2 `gtk_0.7`**; the catalog carries nine builds back to 26.1.3) aimed at exactly one job: making **PS3 emulation (RPCS3) on the SM8250** hold together longer and feel smoother. On the rig it roughly **doubles how long a Gran Turismo session runs** before it crashes — without claiming to *stop* the crashes (it doesn't; see [Limitations](#limitations)).

It's a real driver swap, not a config tweak: the on-device **DRIVER tab** binds the GTK `.so` over the stock one at boot, and you can flip back to stock anytime.

## Simple explanation

Stock Turnip is a **general-purpose** GPU driver — it has to be correct and fast for every app. RPCS3 driving an Adreno 650 hits the GPU in an unusual, punishing pattern (a tiled renderer doing depth-heavy resolves the chip wasn't built around), and stock Turnip eventually wedges on it — the infamous **a6xx GPU hang**.

The GTK fork is **specialized** for that pattern. It adds throttles and barriers that keep the GPU's command flow orderly through the moments that would otherwise wedge it. Measured on the live race ledger when the fork first shipped (Turnip 26.1.3 era, mid-2026):

- **Median session roughly doubled** (≈204 s → ≈394 s); the long-run ceiling (p90) **more than doubled**.
- **Time-to-crash +42 %** — when a crash does come, it comes much later.
- **Crash-rate dropped** (~73 % → ~50 % of sessions), and compile-storm "silent" crashes fade as your shader vault saturates.

Since then the kernel-side **anti-lock** net absorbs most wedges outright (69 % absorbed automatically — the README's flagship chart), so a GPU hang today usually reads as a `SURVIVED` row in the ledger rather than a crash.

Bonus: because the bound driver is *ours* (a fixed build), your **shader vault survives ROCKNIX updates**. On stock, every nightly re-fingerprints the driver and forces a full shader recompile ("spoilage"); the GTK fork's stable build-id keeps the cache valid across OS bumps.

## Racing metaphor: the limited-slip differential

A limited-slip differential doesn't *stop* a drive wheel from losing grip — it **meters torque** between the wheels so you keep traction and put power down through the corner instead of lighting up one tire and spinning off.

The GTK driver works the same way on the GPU's command pipeline. Its tuning dials — the **"LSD gears"** — control how aggressively the GPU serializes work and resolves depth. They don't *cure* the a6xx hang (the "wheelspin"); they keep the frame pipeline **gripping far longer** before it breaks loose. Heavier gear = more grip, a little less speed (FPS). You pick the gear for the track.

# How to use Turnip GTK

## ETK Pitstop

Everything lives in the **DRIVER tab** of the on-device ETK Pitstop app:

1. **Pick the build.** The `DRIVER BUILD` selector lists the catalog — `stock` (ROCKNIX's own Turnip) and the certified ETK builds (`etk_turnip_rocknix_26.2.2_gtk_0.7` is the certified default). Highlight one and confirm.
2. **Reboot to load.** A Vulkan driver binds at boot, so the swap is **reboot-gated** — the selector marks your pick as *selected*; it becomes *loaded* after a cold boot. The Pitstop title bar shows the live driver so you can confirm what's actually running.
3. **Flip back anytime.** Select `stock` and reboot to return to the OS driver — your safety rollback if a game misbehaves.

Fresh installs don't have to hunt for the driver: `install.sh` **fetches the certified builds from the GitHub release and SHA-256-verifies them** before staging. The catalog is cumulative — every build ever certified stays available, so a session from any release can be reproduced.

## Turnip dials

The same DRIVER tab exposes the **dial ladder** — these tune the *loaded* driver and take effect on the next game launch (no reboot). You don't need multiple driver builds to experiment; the dials are the tuning axis on the one build.

- **Max Stability (`zlatez`)** — the top stop and the shipping default since 0.9.0 (a rig with no dial yet is seeded with it; `ETK_TURNIP_DIAL_SEED=0` leaves it at "no barrier"). The heaviest gear: most grip, a small FPS cost.
- **`syncdraw`** — serialize draw submission; the previous top stop (0.8.x), still available.
- **`sddepth`** — route depth passes to system memory (the depth-resolve hazard is where the hang lives); roughly matches `syncdraw` on stability.
- **Isolation flags** (`nolrz`, `noubwc`, `sysmem`, `gmem`) — diagnostic levers for narrowing a new symptom.

**One change per soak.** Swap a single dial, drive real laps, then read the ledger — every race is stamped with the exact dial set it ran under (TELEMETRY tab), so you get *attributable* data instead of one-run guesses. The crash noise floor on this title is huge; trust a few consistent runs, not a single clean one.

## Dyno
The two charts that moved here from the README, same ledger (1,400+ instrumented sessions on the reference rig, through 2026-08-30):

<img src="https://raw.githubusercontent.com/mercurious/etk/main/docs/charts/kers.png" width="720" alt="Two equal bars comparing stock ROCKNIX and ROCKNIX-GTK on the same hardware: stock burns 38% of CPU cycles as hatched waste; GTK shows the same span as four colored segments recovered by the four KERS units." />

*GTK KERS (Kinetic Emulation Recovery System): the in-race profiler found ≈38 % of all CPU cycles burning in spins, polls and fault storms — four named thieves, four shipped fixes, same hardware.*

<img src="https://raw.githubusercontent.com/mercurious/etk/main/docs/charts/library.png" width="720" alt="Bars of distinct PS3 titles raced per week rising from 7 to 35, with an orange line showing the share of sessions outside the Gran Turismo family climbing from near zero to 64 percent." />

*The kit was built for one series and the library outgrew it — 35 distinct titles in the peak week, most of them outside Gran Turismo. That is why v0.8.5 moved the ETK button chords off the controls those games use.*

# Technical narrative

## Features

- **Surgical fork of Mesa Turnip** for ROCKNIX (glibc/msm), certified at 26.2.2 for v0.10.0. One source, two non-interchangeable builds — this ROCKNIX build and a separate Android/kgsl build for the aPS3e fork (they can't cross; different ABIs).
- **DRIVER-tab build selector + dial ladder**, reboot-gated, every session ledger-stamped with its `tune_tag`.
- **Roughly doubled GT playtime** and pushed **time-to-crash +42 %** later when it shipped (idle-proof, crash-rows-only — the cleanly driver-attributable stat).
- **Vault longevity** — decouples the shader-cache fingerprint from ROCKNIX nightlies, so OS updates stop spoiling the vault.
- **Certified catalog** — only `stock` and the proven forks ship to the selector; experimental builds stay out of the user-facing list. Devel builds are named date-first (`26.3.0-devel-YYYYMMDD-<sha>_gtk_0.7`) so the selector sorts them in order.

## Limitations

ETK is honest about what this is: **a managed mitigation, not a cure.**

- **The a6xx GPU hang is reduced, not prevented.** The dials push it far later and cut its frequency; the anti-lock net in the kernel then absorbs most of what remains — but a wedge can still end a session. The README hero chart shows the hang persisting on purpose.
- **GT5P "road flicker" is fixed in the emulator fork, not the driver.** The track-surface flicker is an upstream RPCS3 bug ([#11912](https://github.com/RPCS3/rpcs3/issues/11912)) that reproduces on desktop RPCS3 too; the GTK Edition core carries the fix (`GTK_REMAP0_ONE=0` reverts it).
- **A black screen at launch** is an emulation-side teardown deadlock, not a driver fault — clear it with `L1`+`R3` and relaunch.
- **No overclock from the driver.** The POWER tab pins governors and clocks within the device tree's table (and, on 20261001, caps the 925 MHz overclock the OS added); the driver cannot raise them.

## Forensic discovery

The fork is the end of a long instrument-then-fix hunt, not a guess. The a6xx hang was decoded from on-rig GPU **redumps** (`hangrd` → `cffdump`) down to a specific **depth/CCU-resolve wedge** in the tiled renderer — a hardware-shaped hazard, not memory pressure or a config error (every RPCS3 render setting was ruled out first). The dial ladder was built and A/B-tested against that exact mechanism on the ledger, and the **G-INSTR** instruments (the in-game JITTER/SLIP gauges and the frametime-jitter ledger metric) were added so the driver's effect could be *seen and measured* live rather than asserted.

The verdict was deliberately modest: across several attack axes, no accessible driver lever **cured** the hang — but several pushed it dramatically later. So ETK productized the **mitigation** (delay + reduce) and shipped it honestly, with the residual hang shown in the data rather than hidden. That's the ETK ethos: ship the tooling and the truth.

---

See also: [Using ROCKNIX](Using-ROCKNIX-Guide) · [ETK Pitstop App](ETK-Pitstop-App) · [Tested Games](Tested-Games) · [ETK Screenshot Gallery](ETK-Screenshot-Gallery)
