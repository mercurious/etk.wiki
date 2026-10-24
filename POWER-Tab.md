# The POWER Tab

The Pitstop **POWER** tab sets the chip's clocks and governors, the way an engineer sets engine maps: a preset for the session, individual knobs when you know what you are doing. In v0.10.0 the governor you pick finally reaches the game, and three knobs join the panel. Everything here is a runtime setting re-applied at boot; `uninstall.sh` puts ROCKNIX's defaults back.

## The fix: the governor reaches the game
Before 0.10.0 the POWER tab wrote `performance` to every CPU at boot and on APPLY, but ROCKNIX re-applies its own per-platform governor at every launch — *after* the kit, and defaulting to `ondemand`. **Every RACE session on every release so far ran `ondemand`.** On this chip the small cluster, which carries every device interrupt, then changed speed with a bus-bandwidth vote at each step; GT5's mid-race freeze died on exactly that path and vanished once the governor really pinned.

Now **APPLY hands the profile's governor to ROCKNIX's own setting** — the footer reads `+ games: <gov>` — and the boot applier does the same from the saved profile, so an existing RACE profile is fixed at the next boot. Verdict rule: judge the governor *in the game*, not at the boot prompt.

## Presets
| Preset | What it is |
|---|---|
| **BALANCED** | stock `ondemand` — the validated baseline |
| **RACE** | GPU pinned to the ceiling (default: the table's top) · CPU `performance` with the prime and gold cores floored high · max heat · thermal-guarded |
| **COOL** | capped for thermal / battery: `powersave` CPUs, GPU on demand |

Presets deliberately leave the three new knobs alone, so no saved profile changes under you and the ledger's `pwr=` tag still names the preset.

## Knobs
| Knob | Options | Why you'd touch it |
|---|---|---|
| **GPU clock ceiling** *(new)* | 925 MHz (table top, no cap — the default) · 800 · 670 (870-bin spec) · 587 (Qualcomm spec) | ROCKNIX 20261001's device tree overclocks the Adreno 650 to 925 MHz; Qualcomm's spec is 587. RACE rode to the top, and every GT5 freeze the flight recorder caught ran at 925. Cap it if a title dies hot; the ledger's `pwr=` tag records the cap so sessions attribute. |
| GPU governor | `simple_ondemand` · `performance` · `powersave` | |
| GPU clock floor | 305 MHz (auto) · 650 · 800 (pin) | a floor above the ceiling clamps to the ceiling |
| CPU governor | `ondemand` · `performance` · `schedutil` · `powersave` | now applied to the game, not just the boot |
| CPU prime floor | 0.84 GHz (auto) · 1.63 · 2.84 (pin) | the `rsx::thread` lever |
| CPU gold floor | 0.71 GHz (auto) · 2.42 (pin) | |
| **CPU deep idle** *(new)* | on (stock) · off (light idle only) | off = the CPUs stay in a light idle instead of a firmware power collapse; stock by default |
| **UFS clock scaling** *(new)* | pinned (ETK default) · scaling (stock) | the storage controller's clocks stepped between 37.5 and 300 MHz during track loads; the kit pins them at full speed from boot (install STEP 6.74, `ETK_UFS_PIN=0` to undo). With the pin, GT5 got through the track load that had killed every run before it — a mitigation of that trigger, not the whole fix. The knob's first option matches the boot setting, so applying a profile never undoes it. |
| GRID affinity | off · A · B · C | big.LITTLE thread pinning for the live emulator (an experiment; the `pwr=` tag gains a `+g<rung>` suffix, the preset name is untouched) |

## Reading the ledger
Every session row carries `pwr=<preset or knobs>` so a result is attributable to the exact power map it ran under. The no-crowns rule applies: the crash noise floor on GT5P is huge, so trust a few consistent runs, not one clean one.

## Kill-switches and undo
- `ETK_UFS_PIN=0` in `etk.conf` removes the boot-time UFS pin.
- Pick BALANCED and APPLY to return to stock behaviour without uninstalling.
- `uninstall.sh` restores ROCKNIX's default governor and `simple_ondemand` on the GPU.

See also: [ETK Pitstop App](ETK-Pitstop-App) · [Sleep and Battery](Sleep-and-Battery) · [Kill-Switch Index](Kill-Switch-Index)
