# Kit Map and Building

A map of the garage — what lives where in the `etk` repo — and where to build the forks yourself. Entries marked *(local)* are operator-side lanes, gitignored by design because they dangle in a public clone.

## Kit map (file layout)

```
etk/
├── install.sh                  # THE deploy engine: TUI install/repair/sync to the rig (STEP 0–7, 6.x rig steps)
├── uninstall.sh                # mirror-image teardown (authoritative list of every artifact; restores the boot slot)
├── get-etk.sh                  # curl-to-bash bootstrap (fetches the kit to ~/etk, runs the installer)
├── forge.sh                    # the mint: builds kernel / core / driver / card image on the build node (operator-run)
├── hunt                        # the operator's front door to a crash hunt: start | status | stop | games
├── etk.conf.example            # operator config template -> etk.conf (gitignored, yours)
├── README.md · TRACK_MANUAL.md · CHANGELOG.md · CLAUDE.md · AGENTS.md · SECURITY.md · LICENSE
│                               # on-ramp, the system manual, history, agent operating context, identity rules
├── bin/                        # rig-side daemons & apps (pushed wholesale to $ETK_ROOT/bin)
│   ├── etk_pitstop.py          #   the Pitstop: curses cockpit (telemetry/tuning/tools/driver/power/paddock)
│   ├── etk_pitlink_usbd.py     #   the car end of Pitlink over raw USB + garage ops (launch, log, hunt put/pin)
│   ├── osguard.sh · kernel_stage.sh · etk_dtb_mic.py
│   │                           #   OS-update guard (ABL re-stage) · kernel staging · the Flip 2 mic device-tree splice
│   ├── etk_chiaki_menu.py · etk_chiaki_notify.sh · etk_notify.sh
│   │                           #   Chiaki Remote Play menu + pairing wizard · on-screen toasts
│   ├── etk_modules_inject.py   #   ES Tools-menu registrar (Pitstop + Chiaki; tripwire-driven)
│   ├── etk_install_worker.py · etk_patchlib.py
│   │                           #   background PKG/firmware installs · RPCS3 community-patch access
│   ├── input_d.py              #   gamepad chord daemon (screenshots, punchbox, recovery, bog sampler)
│   ├── thermal_d.sh · vault_d.sh · mango_bridge.sh · dpmirror_d.sh · blackbox_d.py
│   │                           #   thermal guard · shader vault · HUD feed · DP mirror · panic recorder / flight recorder
│   ├── session_postmortem.sh · bog_profile.sh · hud_apply.sh · grid_apply.sh
│   │                           #   telemetry ledger · perf sampler · HUD / big.LITTLE affinity appliers
│   └── paddock_sync.sh · recovery.sh · screenshot.sh · gamepad_probe.py
├── scripts/                    # rig+host shared plumbing
│   ├── env.sh                  #   the ONLY definer of env/paths — everything sources it
│   ├── profiles/SM8250.sh      #   per-SoC values (thermal zones, CPU policies, fonts)
│   ├── etk_pair.sh · etk_car.sh
│   │                           #   idempotent SSH pairing (WiFi + USB routes) · which car is on the other end (car8/car12)
│   ├── commander.sh · probe.sh · etk_probe.sh · arm_blackbox.sh · career_aggregate.sh
│   └── turnip/                 #   GPU forensics (rd_inspect/rd_repair for cffdump captures)
├── tools/                      # host-side probes, gates & rig-native binaries
│   ├── pitlink/                #   the Engineer's link: client, CLI (pitlink.py), MCP server, raw-USB broker, fake car
│   ├── hunt/                   #   hunt grants: grant.sh (the operator's signature), hunt.py, the guard hook, harnesses
│   ├── autopilot/              #   unattended trials over Pitlink (gt5/gt6/rr7_trial.py), gtdrive.py (closed-loop driver), park_ab.py
│   ├── forge/                  #   the mint lanes: lane_kernel / lane_rpcs3 / lane_turnip / lane_image · provision_node.sh
│   ├── crashdump/              #   host end of a firmware crash dump (Sahara) for deaths Linux never sees
│   ├── abl_slot.sh             #   ABL era: status / verify the kernel slot (read-only) · restore --card for a unit that did not boot
│   ├── sleep_probe.py · battery_guard.py · usbnet_heal.sh · refresh_probe.sh
│   │                           #   name a sleep's waker · trial the battery guard · USB-net heal instruments · a panel's real refresh rate
│   ├── card_doctor.py          #   TREADWEAR: SD-card wear (the rig's tyres) — survey/files (no root) · scan/quick/write (sudo) -> verdict, report, wear table
│   ├── etk_dyno.py · etk_drift.py · vault_doctor.sh · vault_sweep.sh · tested_games.py · chart_library.py
│   │                           #   dyno analytics · OS-drift detector · shader-vault surgeons · the wiki table · the README charts
│   ├── release_sanity.sh · test_*.py · test_*.sh
│   │                           #   the release gates and the harnesses (every rig step runs under the rig's own BusyBox)
│   ├── rocknix-bin/            #   Tier-P builds (chiaki, wl-mirror): stagers build on the node, binaries committed with provenance
│   └── tui.sh                  #   shared install/uninstall TUI engine
├── config/                     # rig-deployed configuration masters
│   ├── gtk_stack.json          #   the certified stack manifest (kernel / core / driver pins + hashes; Pitstop self-update reads it)
│   ├── config_<GAMEID>.yml     #   per-game RPCS3 reference tunes (the golden lab notebook)
│   ├── etk_template.yml        #   golden default seeded for newly installed games
│   ├── game_status.tsv         #   per-title playability (the human layer the ledger cannot see)
│   ├── power_profiles.json · pitstop_fields.json · crash_signatures.json · paddock_repos.json.example
│   ├── MangoHud.conf/.default  #   HUD punchbox masters
│   ├── ucm/ · etk-ucm.service · etk-ucm-bind.sh · wireplumber-*.conf
│   │                           #   the Flip 2 internal-mic overlay and the 16-bit capture pins
│   └── etk_pitstop.sh/.svg · etk_chiaki.sh/.svg   # Tools-menu launchers + icons
├── drivers/                    # Turnip .so catalog (binaries local; README documents the family and the naming)
├── windows_installer/          # PowerShell host lane (get-etk.ps1 / etk-install.ps1 / etk-uninstall.ps1 / etk-pair.ps1)
├── docs/                       # guides (cockpit A/B/C), PITLINK_SPEC.md, AUTONOMY_SPEC.md, dyno charts, screenshots
├── .claude/skills/cockpit/     # the live-rig cockpit skill (spotter, engineer, driver)
├── pro-tuning/                 # Private Paddock lanes: export.sh (host) · install-protune.sh (rig)
├── os-install/                 # (local) the card-image lane: build recipe + relabel_bootimg.py
├── emulators/ · vault/         # (local) fetched AppImages · harvested shader vault
├── state/                      # (local) hunt audit chains, card-doctor runs, probe logs
└── log/                        # sample probe output
```

## The companion repos
Every component of the kit is a public fork. You can build all of it yourself:
- [rocknix-gtk](https://github.com/mercurious/rocknix-gtk) — the OS and kernel (the anti-lock boot settings, the audio-boot fix, the Flip 2 device-tree fixes, the boot logo, USB-C charging; a raw PE Image for ROCKNIX 20261101+, a `boot.img` on 20261001)
- [etk-rpcs3-gtk](https://github.com/mercurious/etk-rpcs3-gtk) — RPCS3 GTK Edition (the road-flicker fix, the GTK nets, Pitlink, the GT6 boot fixes)
- [etk-turnip-gtk](https://github.com/mercurious/etk-turnip-gtk) — the Mesa Turnip GTK driver (the LSD dials)
- [chiaki-rocknix](https://github.com/mercurious/chiaki-rocknix) — the Remote Play client
- [wl-mirror-rocknix](https://github.com/mercurious/wl-mirror-rocknix) — the screen mirror for DP capture (an unpatched build at a pinned ref)
- [rpcs3-asahi-M1](https://github.com/mercurious/rpcs3-asahi-M1) — the Asahi bench build (a validation surface, not a shipping target)

## Building
The kit's binaries are minted on a build node, never on the operator's laptop, through `forge.sh` and the lanes in `tools/forge/`:
- `./forge.sh kernel` — a ROCKNIX-GTK kernel: on 20261101+ bases (`FORGE_KERNEL_BASEDATE=20261101`) a raw PE Image, with the device trees derived on the handheld at deploy; on 20261001 the lane mints a `boot.img` with both Flip 2 device trees and the kit's mic/USB-C fixes spliced in at mint (`ETK_KIT_DTB`, `ETK_INTERNAL_MIC`), the USB-C mux driver built in for the boot logo (`ETK_GPIO_SBU_BUILTIN`).
- `./forge.sh rpcs3` / `./forge.sh turnip` — the core and the driver; `--hunt <id>` builds a grant-gated trial core in its own tree (see [Engineer Autonomy](Engineer-Autonomy)).
- `./forge.sh image` — the flashable card image on the 20261101 base, with the GTK kernel in its own boot entry beside stock.
- `tools/forge/provision_node.sh` rebuilds a destroyed build node from the repos alone.

Every mint is an operator action (it is someone else's computer and can brick a rig). The release gates — `tools/release_sanity.sh`, the `test_installers.py` / `test_paddock.py` / `test_notify.py` / `test_install_queue.py` / `test_stack_tag.sh` harnesses, asset hashes and the pseudonym sweep — run at every cut, and the driver pins must agree in five places (`install.sh` `CERTIFIED_BUILDS` and `driver_sha()`, `config/gtk_stack.json`, the image-build default and the PowerShell `$certified` block) or the gate fails.

Developers building on ROCKNIX with Claude: the portable [CLAUDE.md Bootstrap for ROCKNIX Development](CLAUDE.md-Bootstrap-for-ROCKNIX-Development) carries the platform's hard-won nuances (note: its GRUB-era boot notes predate 20261001 — the ABL era is one `boot.img` in `/flash/KERNEL`, cmdline baked in, `/flash/EFI` gone).

See also: [Platforms](Platforms) · [Kill-Switch Index](Kill-Switch-Index)
