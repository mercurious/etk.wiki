# The ETK Pitstop ROCKNIX App

The pit wall screen, on the device. Found in the ROCKNIX EmulationStation **Tools** carousel after `install.sh` (reboot once after the first install). Six tabs — `L1`/`R1` cycle them: **TELEMETRY · TUNING · TOOLS · DRIVER · POWER · PADDOCK** (PADDOCK appears only once a Private Paddock token is configured). The title bar shows the Pitstop version, the live driver build and the core the next launch will run.

## TELEMETRY
- **Career** — total playtime, number of sessions, percent clean (no crashes), crash stats (recovery/panic), shaders banked, average shaders per session, best clean streak.
- **Ledger** — the session history at a glance: `TIME | STATUS | DURATION | RAM | LOAD | TEMP | BATTERY DRAIN | SHADERS HARVESTED`. Every session, every crash and every tuning change from the TUNING tab is recorded, so you can correlate experiments with outcomes. New in 0.10.0: the black box records the chip's **reset reason** at every boot, so a silent death reads differently from a power cut, an overheat cutoff or a plain reboot; the audio line carries a **drop counter** (`drop=`, whole blocks the game fell behind on — old sessions read "unknown", never zero).
- **Session detail** — move the cursor with the D-pad and press confirm. A clean run shows duration, shaders harvested and gauges for temp / load / RAM / battery drain; a crash shows what failed, where it died, the driver dial and power map it ran under, and the **suggested tuning fix** from the crash-signature catalog. If a frame was captured at the freeze, press **up** to view it full-screen.

The TELEMETRY tab shows the last game launched. To switch, launch a different game, quit back to ROCKNIX, reopen the Pitstop.

![ETK Pitstop TELEMETRY tab showing GT5 career](https://github.com/mercurious/etk/blob/main/docs/screenshots/etk_ROCKNIX_20260526_132108.png)
![ETK Pitstop App Clean Detail View](https://github.com/mercurious/etk/blob/main/docs/screenshots/etk_ROCKNIX_20260531_191734.png)
![ETK Pitstop App Crash Detail View](https://github.com/mercurious/etk/blob/main/docs/screenshots/etk_ROCKNIX_20260531_191740.png)

## TUNING
Tweak emulation settings on the device with the gamepad. The on-board subset of RPCS3 settings is defined in `config/pitstop_fields.json` — extend or trim per device. `B` saves to the per-game config. Three sections:
- **CORE** — pin this title to a specific RPCS3 core build from the catalog (behaviour-neutral until you pin; with no pins every launch runs the certified core). Takes effect at the next launch; each core keeps its own PPU cache, so pin, don't flap. `ETK_CORE_SWAP=0` hides it.
- **CONFIG** — the per-title RPCS3 fields.
- **PATCH** — RPCS3's own community patches for the selected title as switches (MLAA off, deltatime, frame caps…). Nothing is enabled until you flip one; the active set is recorded in the ledger (`patches=`) because a patch *is* a tune.

New titles never start on bare defaults: a PKG install or an `.iso` dropped into `roms/ps3` is seeded from the kit's shipped per-title tune when one exists, or from the golden default (`ETK_GOLDEN_SEED`, `ETK_NOTEBOOK_SEED`, `ETK_ISO_ONBOARD`).

![ETK Pitstop TUNING tab for GT5P](https://github.com/mercurious/etk/blob/main/docs/screenshots/etk_ROCKNIX_20260526_132607.png)

## TOOLS
The ten rows, in order:
1. **Manage Shaders & Caches** — a per-game fresh/stale graph of the shader vault (a new driver build strands old shaders as dead weight); **Sweep** the stale orphans, **Delete** a game's vault, or **Clear** RPCS3's caches — each behind a confirm.
2. **Install a staged PS3 Package** — drop one `.pkg` (and a `.rap` if needed) into `/storage/roms/etk/pkg_install_drop/`, select this, and the install runs in the **background** with on-screen progress; a game launch pauses it and it resumes after. Run **Update Gamelists** in ROCKNIX afterwards so the title appears. The config seed is recorded in the ledger.
3. **Uninstall a Game.**
4. **Trigger Calibration** — per-stick calibration for the top end of L2/R2. New in 0.10.0: the screen seeds from where the trigger really rests, shows the rest value, tags a dragging trigger **DRAG** in red, and **SAVE refuses** a threshold at or below the floor (three saves on a 12 GB unit had written 0 while L2 rested at 13–20, so every launch braked). Never copy one handheld's numbers to another.
5. **Screenshot on L1+L2** — `in-game` (default), `always`, or `disabled`. `L1`+`L2` together takes an ETK screenshot with the overlay included; screenshots land in `/storage/roms/etk/screenshots` and `install.sh` syncs them home.
6. **Bog Sampler** — a chord-triggered perf sampler for a sluggish moment.
7. **Pitlink (Engineer link)** — on/off; ships off. The USB channel starts at once, the core picks it up at the next game launch. [Pitlink](Pitlink).
8. **Autonomy (Engineer hunts)** — on/off; ships off and inert. The kill switch at the car for a signed crash hunt. [Engineer Autonomy](Engineer-Autonomy).
9. **Install PS3 Firmware** — drop the `.pup` into `/storage/roms/etk/firmware_drop/` first; install firmware before launching any game.
10. **Check for ETK Updates** — updates the kit, and the whole certified stack (core, driver, kernel) from the release manifest, in place from GitHub — no computer needed (`ETK_SELF_UPDATE=0` hides it).

![ETK Pitstop TOOLS tab](https://github.com/mercurious/etk/blob/main/docs/screenshots/etk_ROCKNIX_20260526_132606.png)

## DRIVER
Tune the graphics driver itself, not just the emulator. The **DRIVER BUILD** selector lists the catalog — `stock` (ROCKNIX's own Turnip) and the certified GTK builds (nine in 0.10.0, `26.2.2_gtk_0.7` certified) — reboot-gated: the pick is *selected* now and *loaded* after a cold boot. The **dial ladder** below it tunes the loaded driver at the next game launch (no reboot): the LSD gears from **Max Stability** (`zlatez`, the shipping default since 0.9.0) down, plus the isolation flags. **APPLY** injects them via `profile.d`; **Reset** returns to Turnip's stock autotune. Every APPLY tags the ledger with the active dial set, so a session is attributable to the exact driver tune it ran under. *One knob per soak.* Full page: [Using MESA Turnip GTK](Using-MESA-Turnip-GTK).

## POWER
Clocks and governors, as presets (**BALANCED / RACE / COOL**) or knobs: GPU ceiling (new — cap the 925 MHz overclock), GPU governor and floor, CPU governor (now really applied to the game — the footer reads `+ games: <gov>`), CPU prime and gold floors, CPU deep idle (new), UFS clock scaling (new, pinned by default) and GRID affinity. Re-applied at boot; `uninstall.sh` restores stock. Full page: [POWER Tab](POWER-Tab).

## HUD modes and chords
The ETK DDU overlay (MangoHUD with ETK gauges) has three instrument sets, chosen in `etk.conf` (`ETK_HUD_MODE`): **GINSTR** (default — the jitter and slip gauges), **BASIC** (temp, load, RAM, shaders) and **LEAN** (new — temp, anti-lock and vault only). Hold `R1`+`L3` to cycle the HUD's position (top, bottom, default, off). `L1`+`R3` is panic recovery back to the ES frontend. The full punch box: [Track Manual](Track-Manual).

## The Private Paddock
Your own personal cloud backup for shaders, settings and saves — pushed and pulled straight from the rig to **your own private GitHub repo** over WiFi, with no host computer in the loop. ETK ships the tooling; the bytes are yours and are never shared. The **PADDOCK** tab appears only once a token is configured.

### 1. Create a GitHub token (and repo)
- **Classic PAT (easiest — lets ETK create the repo for you).** GitHub: *Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token*, tick the **`repo`** scope. `install.sh` creates a private `etk-paddock` repo on the first run.
- **Fine-grained PAT (most locked-down).** Create the private repo yourself first (e.g. `etk-paddock`, **Private**), then *Fine-grained tokens → Generate new token*, scoped to **only that repo**, **Contents: Read and write**.

> ⚠️ The repo **must be private**. ETK refuses a public repo — a public paddock would publicly *distribute* your vault, which is exactly what ETK is designed not to do.

### 2. Configure `etk.conf`
```sh
PADDOCK_TOKEN="ghp_your_token_here"
PADDOCK_REPO=""      # optional — defaults to <your-github-username>/etk-paddock
```
`etk.conf` is gitignored, so your token never leaves your machine.

### 3. Run the installer
`./install.sh` — the **PADDOCK LINK** step verifies the token, finds or creates the repo, refuses a public one, seeds an initial commit if the repo is empty, and writes the credential to the rig (root-only, `chmod 600`). If something is wrong it prints exactly what to fix.

### 4. Use it on the rig
Open the **PADDOCK** tab. Each game row shows where its data lives — `LOCAL-ONLY`, `REMOTE-ONLY`, `BOTH`, or `EPOCH-OLD` (a bundle built against a different driver build). **PUSH** uploads that game's vault + config + saves, tagged to your current driver build; **PULL** brings it back after an SD swap, a reflash, or onto a second SM8250 device on the same driver build. Pulled shaders are checked against your live driver (the *homologation gate*): a mismatched bundle installs the config only.

> 💡 **TOOLS → Manage Shaders & Caches → Sweep** before a PUSH, so you bank a lean bundle.

To disconnect, clear `PADDOCK_TOKEN` and re-run `./install.sh`, or run `uninstall.sh`. Your remote repo is never touched.

See also: [Track Manual](Track-Manual) · [Kill-Switch Index](Kill-Switch-Index) · [Tested Games](Tested-Games)
