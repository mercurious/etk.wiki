# Kill-Switch Index

Expertise ships as defaults, with a switch. Every feature the kit turns on has a knob in `etk.conf` (generated from `etk.conf.example` on your first `./install.sh`; Windows hosts use `etk-env.ps1`), and most of them read `0` = off. Re-run `./install.sh` after an edit to push it to the handheld; a few are read live by a daemon and say so.

## Features added or changed in 0.10.0
| Knob | Default | What `0` turns off | Since |
|---|---|---|---|
| `ETK_OSGUARD_ABL_RESTAGE` | `1` | ROCKNIX 20261001 only: the OS Guard's re-stage after a ROCKNIX update (it then only reports; stock stays in the slot) | 0.10.0 |
| `ETK_KERNEL_FETCH` | `1` | `install.sh` fetching the certified GTK kernel from the release on ROCKNIX 20261101 (a `KERNEL_IMAGE` you name always wins) | 0.11.0 |
| `ETK_USBNET_HEAL` | `1` | the boot check that re-runs the OS's USB network start when it came up half-done | 0.10.0 |
| `ETK_PITLINK_USB` | `1` | the Pitlink raw-USB channel at install (the Pitstop TOOLS switch is the runtime off; both ship off) | 0.10.0 |
| `ETK_UFS_PIN` | `1` | the boot-time UFS clock pin (the GT5 load-freeze mitigation) | 0.10.0 |
| `ETK_USB_NOWAKE` | `1` | the USB-port and temperature-sensor wake disarm at boot and before every sleep | 0.10.0 |
| `ETK_MDNS_HEAL` | `1` | the 30-second check that takes the `.local` name back after a WiFi reconnect | 0.10.0 |
| `ETK_BATTERY_GUARD` | `1` | the battery guard (power off at the floor, awake or asleep) | 0.10.0 |
| `ETK_BATTERY_FLOOR` | `10` | the % to power off at (3–50) — a value, not a switch | 0.10.0 |
| `ETK_BATTERY_CHECK_MIN` | `30` | minutes between asleep battery checks (5–240) | 0.10.0 |
| `ETK_INTERNAL_MIC` | `1` | the Flip 2 built-in microphone (device-tree routes + "Internal Microphone" input); the USB-C power fix stays | 0.10.0 (kernel) |
| `ETK_CAPTURE_S16` | `1` | the 16-bit pin on every microphone input (the headset-mic white-noise fix) | 0.10.0 |
| `ETK_DP_ESFOCUS` | `1` | giving the menu focus back on the TV after the adapter is plugged in (read live) | 0.10.0 |
| `ETK_DP_MIRROR` | `1` | **a mode, not a kill-switch:** `1` mirrors the game to the TV, `0` renders it natively on the external output (read live) | 0.8.x, meaning restored 0.10.0 |
| `ETK_DP_MIRROR_DAEMON` | `1` | the DP-mirror daemon itself (removed at the next install; never use `ETK_DP_MIRROR=0` for this) | 0.10.0 |
| `ETK_HUD_MODE` | `GINSTR` | **a choice:** `GINSTR` (jitter and slip gauges) · `BASIC` (temp, load, RAM, shaders) · `LEAN` (temp, anti-lock, vault only) | LEAN new in 0.10.0 |
| `CAR` | unset | **a name, not a switch:** `car8` / `car12` makes `install.sh` refuse a handheld whose RAM and recorded name don't match; unset = report only | 0.10.0 |

## Features from earlier releases
| Knob | Default | What `0` turns off | Since |
|---|---|---|---|
| `ETK_OS_GUARD` | `1` | the OS Guard entirely (it then does nothing after a ROCKNIX update) | 0.8.3 |
| `ETK_SELF_UPDATE` | `1` | Pitstop TOOLS → Check for ETK Updates | 0.8.x |
| `ETK_GOLDEN_SEED` | `1` | seeding a new title with the golden tune (it then starts on RPCS3 defaults) | 0.7.1 |
| `ETK_NOTEBOOK_SEED` | `1` | seeding a title from the kit's shipped per-title tune (template-only seeding instead) | 0.9.0 |
| `ETK_TURNIP_DIAL_SEED` | `1` | giving a rig with no Turnip dial the shipped one (`TU_DEBUG=zlatez`); never overwrites a dial the DRIVER tab wrote | 0.9.0 |
| `ETK_ISO_ONBOARD` | `1` | turning a dropped `.iso` into a real ES game (launcher, overlay, tune) | 0.7.2 |
| `ETK_BG_INSTALL` | `1` | background PKG/firmware installs (installs then block the Pitstop, as in 0.8.3) | 0.8.4 |
| `ETK_PAD_BIND` | `1` | correcting RPCS3's pad-config device line to the pad the rig actually has | 0.8.1 |
| `ETK_CORE_SWAP` | `1` | the per-title core pin in TUNING → CORE (the certified core binds directly) | 0.9.0 |
| `ETK_PATCH_FETCH` | `1` | refreshing RPCS3's community patch file at install (a previously fetched file still shows) | 0.9.0 |
| `ETK_CHIAKI` | `1` | deploying the Chiaki Remote Play client and its Tools entry | 0.7.x |
| `ETK_DP_PADHEAL` | `1` | the pad self-heal after a display unplug (`force` = heal on every unplug; read live) | 0.8.x |
| `ETK_DP_AUDIO_S16` | `1` | the 16-bit pin on the DP capture-audio path | 0.8.x |
| `ETK_DP_AUDIO` | `0` | experimental direct audio tap to the DP output — **leave off** (breaks game launch on this kernel) | 0.8.x |
| `ETK_BUILD_TYPE` | `FULL` | **a tier:** `FULL` (vault + thermal + HUD) · `LITE` (thermal + HUD) · `RAW` (HUD only) | 0.1 |
| `VAULT_SYNC` | `full` | **a mode:** `full` (two-way host vault mirror) · `backup` (pull only) · `off` | 0.8.x |
| `DEFAULT_MODE` | `RACE` | the thermal intent at boot (`PIT` = throttled until you lift it) | 0.1 |
| `HUD_HEADER_HOLD_S` | `15` | seconds the HUD launch banner stays before collapsing to gauges | 0.1 |
| `ETK_VERBOSE` | `0` | `1` = raw rsync output instead of the Pit Wall TUI (`--verbose` on the CLI does the same for one run) | 0.5 |
| `RPCS3_ENV_FLAGS` | empty | space-separated `VAR=value` pairs exported into RPCS3 at every launch (diagnostics only; the GTK Edition needs nothing here) | 0.6 |
| `PADDOCK_TOKEN` / `PADDOCK_REPO` | empty | the Private Paddock (the PADDOCK tab appears only when a token is set) | 0.3.0 |

## Runtime flags inside the fork (via `RPCS3_ENV_FLAGS`, diagnostics)
| Flag | Default | What it does |
|---|---|---|
| `GTK_PITLINK` | off | the Pitlink server inside RPCS3 — set by the Pitstop TOOLS switch, not by hand |
| `GTK_PITLINK_TCP`, `GTK_PITLINK_TOKEN`, `GTK_PITLINK_VIDEO`, `GTK_PITLINK_TTL_MS` | unset / 640x360@30 / 500 | optional TCP listener, shared secret, tap size and rate, the pad dead-man |
| `GTK_SEMA_PARK=0` | on | turns off the semaphore park (a GT pack-racing CPU saver); lengthens Ridge Racer 7 runs but does not cure its base RSX race |
| `GTK_REMAP0_ONE=0` | on | reverts the GT5P road-flicker fix to stock decode (the flicker returns) |

## Not knobs
`install.sh` also reads `ETK_ROOT`, `ETK_POWER_PROFILE`, `ETK_ROCKNIX_FUNCS`, `ETK_SYSFS_ROOT`, `ETK_BUSCTL`, `ETK_AVAHI_SET_HOST_NAME`, `ETK_HOSTNAME`, `ETK_BATTERY_FLOOR_MV` (`3400`), `ETK_BATTERY_POLL_S` (`60`), the `ETK_*_LOG` / `ETK_BATTERY_GUARD_CONF|RUN|MARK` paths and `ETK_TOAST_*`. They are internal paths, test seams and the installer's own notification plumbing with sensible defaults; leave them alone.

See also: [Sleep and Battery](Sleep-and-Battery) · [POWER Tab](POWER-Tab) · [Flip 2 Mic and USB-C Video](Flip-2-Mic-and-USB-C-Video) · [Pitlink](Pitlink)
