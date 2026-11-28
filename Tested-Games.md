## Tested Games (RPCS3)
Snapshot of per-game status from on-device testing with links to tuned RPCS3 configurations.
| ID | Game Config | Status | FPS (mean) | N | Audio | Notes | Vault Size |
|---|---|---|---|---|---|---|---|
| `NPEA00050` | [Gran Turismo Prologue Spec III](https://github.com/mercurious/etk/blob/main/config/config_NPEA00050.yml) | `playable` | — | 0 | Race stutter | Primary ETK target. Very good performance. Better than Spec II | 423 MB |
| `NPUA80075` | [Gran Turismo Prologue Spec II](https://github.com/mercurious/etk/blob/main/config/config_NPUA80075.yml) PKG | `playable` | — | 0 | Race stutter | Primary ETK target. Good performance. | 76 MB |
| `BCUS98158` | [Gran Turismo 5 Prologue Spec II (disc ISO)](https://github.com/mercurious/etk/blob/main/config/config_BCUS98158.yml) | `playable` | 27.5 | 6 | Race stutter | Disc image of the same title as NPUA80075; some variations with PKG. Deterministic SPU crash on non-certified cores — see release notes. | 490 MB |
| `NPEA90002` | [Gran Turismo HD Concept](https://github.com/mercurious/etk/blob/main/config/config_NPEA90002.yml) | `playable` | 33.2 | 7 | Good (some race stutter) | Some race slog despite teases of console-quality. Ideal baseline: small, fast, durable. Black sky artifacting; menus SPU-sensitive. | 24 MB |
| `NPEA00502` | [Gran Turismo 6](https://github.com/mercurious/etk/blob/main/config/config_NPEA00502.yml) | `playable` | — | 0 | Race stutter | Boots to My Home on 0.10.0 (see above). Rear-view mirror does not render and other glitches. Not in the Oct-Nov ledger (no rows). | 343 MB |
| `BCUS98296` | [Gran Turismo 6](https://github.com/mercurious/etk/blob/main/config/config_BCUS98296.yml) | `playable` | 34.3 | 2 | Race stutter | Playable (operator verdict). Oct-Nov ledger: 46 sessions, 16 CLEAN; Adreno GPU fence faults through Nov 9; last run CLEAN 10,489 s on Nov 18. Rear-view mirror does not render and other glitches. Second-largest vault on the rig. | 129 MB |
| `NPUA80105` | [WipEout HD](https://github.com/mercurious/etk/blob/main/config/config_NPUA80105.yml) | `playable` | — | 0 | Good | Very good performance. | 55 MB |
| `NPUA80499` | [Motorstorm 3D Rift](https://github.com/mercurious/etk/blob/main/config/config_NPUA80499.yml) | `playable` | 30.8 | 1 | Good | Can get stuck at course load, race-able if not sluggish when it loads | 13 MB |
| `NPUB30899` | [Tekken Tag Tournament 2](https://github.com/mercurious/etk/blob/main/config/config_NPUB30899.yml) | `playable` | — | 0 | Good | Very good performance. Large vault for its session count. | 135 MB |
| `NPUB31790` | [Grand Theft Auto: San Andreas](https://github.com/mercurious/etk/blob/main/config/config_NPUB31790.yml) | `playable` | — | 0 | Good | Plays remarkably well. | 20 MB |
| `NPUB30151` | [After Burner Climax](https://github.com/mercurious/etk/blob/main/config/config_NPUB30151.yml) | `playable` | — | 0 | Good | Very good performance. | 30 MB |
| `NPUB31195` | [SoulCalibur V](https://github.com/mercurious/etk/blob/main/config/config_NPUB31195.yml) | `playable` | 21.2 | 2 | Stutter | Very good performance. Hangs on quit (plays fine; only wedges when you exit — recover with `L1`+`R3`). | 13 MB |
| `NPUB31245` | [Armored Core: Verdict Day](https://github.com/mercurious/etk/blob/main/config/config_NPUB31245.yml) | `playable` | — | 0 | Good | Not well tested. | 12 MB |
| `NPUB30625` | [Virtua Fighter 5 Final Showdown](https://github.com/mercurious/etk/blob/main/config/config_NPUB30625.yml) | `playable` | — | 0 | Good | Good performance. | 6 MB |
| `NPUB31698` | [Metal Slug 3](https://github.com/mercurious/etk/blob/main/config/config_NPUB31698.yml) | `playable` | — | 0 | Good | Not well tested. Low N. | 2 MB |
| `BCUS98114` | [Gran Turismo 5](https://github.com/mercurious/etk/blob/main/config/config_BCUS98114.yml) | `in-game` | — | 0 | Menus and brief 30FPS track | Menus stable, races, then a mid-race chip freeze (firmware reset, not a crash). Longer runs on 0.10.0; still *pending* (see above). | 33 MB |
| `NPUB30471` | [Midnight Club: Los Angeles](https://github.com/mercurious/etk/blob/main/config/config_NPUB30471.yml) | `in-game` | 29.8 | 1 | Good | Deltatime, motion-blur and skip-intro patches applied. Drivable but sluggish. | 28 MB |
| `NPUA80275` | [Journey](https://github.com/mercurious/etk/blob/main/config/config_NPUA80275.yml) | `playable` | — | 0 | Good | Playable (operator verdict, 2026-11). Earlier square artifacts. Ledger Nov 2: a run survived an Adreno GPU fence timeout; Nov 4 CLEAN 220 s on core 0.11.0. | 12 MB |
| `NPUA80491` | [God of War II HD](https://github.com/mercurious/etk/blob/main/config/config_NPUA80491.yml) | `in-game` | — | 0 | Good | Plays remarkably well but crashes into combat | 5 MB |
| `NPUB30393` | [BioShock](https://github.com/mercurious/etk/blob/main/config/config_NPUB30393.yml) | `in-game` | — | 0 | Good | Serious object flicker issue. | 12 MB |
| `NPUB30704` | [GTA: Episodes from Liberty City](https://github.com/mercurious/etk/blob/main/config/config_NPUB30704.yml) | `in-game` | — | 0 | Good | Not well tested. | 10 MB |
| `NPUA80637` | [God of War: Chains of Olympus](https://github.com/mercurious/etk/blob/main/config/config_NPUA80637.yml) | `in-game` | — | 0 | Good | Not well tested. Low N. | 4 MB |
| `BCUS98148` | [LittleBigPlanet (disc)](https://github.com/mercurious/etk/blob/main/config/config_BCUS98148.yml) | `in-game` | — | 0 | Good (some stutter) | Disc image; the PKG entry has no scoreable sessions. | 3 MB |
| `BLUS30019` | [EA Sports Fight Night Round 3](https://github.com/mercurious/etk/blob/main/config/config_BLUS30019.yml) | `in-game` | — | 0 | Good | Not well tested. Low N. | 5 MB |
| `NPUB30638` | [Red Dead Redemption (PSN)](https://github.com/mercurious/etk/blob/main/config/config_NPUB30638.yml) | `menus` | — | 0 | Good | Aspect-ratio and motion-blur patches applied. Too sluggish to be playable. | 24 MB |
| `NPUB30892` | [SSX](https://github.com/mercurious/etk/blob/main/config/config_NPUB30892.yml) | `menus` | — | 0 | Good | Reaches the sky-jump tutorial, then dies before the player gets control. | 9 MB |
| `NPUB30521` | [Need for Speed: Hot Pursuit](https://github.com/mercurious/etk/blob/main/config/config_NPUB30521.yml) | `menus` | — | 0 | Good | Kernel Panic in menus | 7 MB |
| `NPUA80643` | [Ratchet & Clank](https://github.com/mercurious/etk/blob/main/config/config_NPUA80643.yml) | `playable` | 31.0 | 1 | Good | Playable (operator verdict, 2026-11). Ledger Nov 4: one CLEAN 193 s run, one R3 recovery at 318 s. | 3 MB |
| `BLUS30185` | [Fallout 3](https://github.com/mercurious/etk/blob/main/config/config_BLUS30185.yml) | `menus` | — | 0 | Good | Not well tested. | 5 MB |
| `BLUS31156` | [Grand Theft Auto V](https://github.com/mercurious/etk/blob/main/config/config_BLUS31156.yml) | `menus` | — | 0 | Good | Not well tested. Highest measured audio skip rate on the rig. | 4 MB |
| `NPUB30457` | [Ridge Racer 7](https://github.com/mercurious/etk/blob/main/config/config_NPUB30457.yml) | `playable` | 30.8 | 1 | Good (some race stutter) | Playable (operator verdict, 2026-11) on core 0.11.0. Ledger: no CLEAN run; Nov 9 sessions end in an R3 recovery and a kernel panic (PANIC_REBOOT). Earlier regression was a base RSX desync (2026-10). | 9 MB |
| `BLUS30443` | [Demon's Souls](https://github.com/mercurious/etk/blob/main/config/config_BLUS30443.yml) | `playable` | — | 0 | Good | Playable (operator verdict, 2026-11). Ledger: one CLEAN 811 s run on core 0.10.1, but it compiled 876 shaders, so it is excluded from FPS. Works well on Android RPCSX-Clanker. | 3 MB |
| `NPUB30789` | [Need for Speed: Most Wanted](https://github.com/mercurious/etk/blob/main/config/config_NPUB30789.yml) | `none` | — | 0 | Good | Kernel Panic | 3 MB |


**FPS** and **N** are recomputed from the ETK telemetry ledger for **2026-10-08 to 2026-11-18** only (181 sessions on the rig). The earlier, longer-history figures are withdrawn; a title with no scoreable session in that window shows `—` and `0`. Vault Size is not in the ledger and is unchanged.

**FPS** is the **mean of per-session median FPS** across scoreable sessions on the reference
Retroid Pocket Flip 2 (SM8250 / Adreno 650), taken from the ETK telemetry ledger. Bake runs
(sessions compiling >5 new shaders) and sub-60-second aborts are excluded, so these are warm
playing-condition numbers rather than first-launch ones. **N** is the session count behind each
figure — treat a single-digit N as indicative, not settled.

**Vault Size** is the on-device shader vault for that title. It grows as you play and is the
best proxy for how saturated a game's cache is: a large vault means most shaders are already
compiled and stutter has largely been paid off.

### Coverage

A curated set of titles was verified by hand; the remainder were added from the telemetry
ledger and **their Status values are inferred, not observed** — assume they need correcting.
An inferred `in-game` mostly means "has ledger rows, playability unverified", not "confirmed
broken". Rows are sorted by status and session count, so position no longer identifies the
curated set.

Two IDs (`NPUB30910`, `NPUB31250`) have ledger rows but no launcher on the rig — probably
uninstalled since. They are listed for completeness rather than as recommendations.

### Reading this table

**`playable` is an operator verdict, not a frame rate.** RPCS3's own `in-game` state only means
the title renders past its menus — several titles here reach `in-game` and then crash the moment
you take control, and at least one was previously scored as working because its *cut-scenes* ran
smoothly. Frame rate alone will not tell you which is which, which is why Status is judged from
the screen rather than derived from the numbers beside it.

**High FPS with a small vault is not the same as high FPS with a large one.** A title with a
sparse vault is still compiling shaders as you play; the mean will improve, and the stutter you
feel early is mostly compile stall rather than a frame-rate ceiling.

**The GT5P titles are the ETK's tuning target.** Their vaults are the largest on the rig. In the
2026-10 to 2026-11 window they are thinly sampled (GT5P Spec III and Spec II have no scoreable
sessions), so treat the table as a snapshot, not a ranking. Everything else is incidental support.

See also: [Using MESA Turnip GTK](Using-MESA-Turnip-GTK) · [ETK Pitstop App](ETK-Pitstop-App) · [Engineer Autonomy](Engineer-Autonomy)
