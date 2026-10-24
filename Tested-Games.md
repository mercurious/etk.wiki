## Tested Games (RPCS3)
Snapshot of per-game status from on-device testing with links to tuned RPCS3 configurations.

<!-- AT THE CUT: re-run `python3 tools/tested_games.py --names names.tsv` against the ledger and replace the table and the snapshot line below; the 0.10.0 notes stay. -->
*Ledger snapshot: 2026-08-10 · 1,571 scored sessions · ETK v0.8.4 · RPCS3 GTK Edition 0.8.5 · Turnip 26.1.6_gtk_0.7. The 0.10.0 notes below are from the October 2026 hunts on the certified v0.10.0 stack (RPCS3 GTK Edition 0.10.0 · Turnip 26.2.2_gtk_0.7 · ROCKNIX 20261001) and override the row notes where they differ.*

### What changed on v0.10.0
- **Gran Turismo 6 boots to My Home** on the 0.10.0 core, on both garage handhelds. GT6 never booted on the new emulator base: two upstream changes, each made for another game, broke it — a startup memory mapping moved by a wholesale revert (made for Mortal Kombat Komplete Edition) deadlocked it at boot, and a guard added for Killzone 3 dropped a write to a page GT6 maps on demand, so it read a null pointer three seconds later. Both were found by bisecting with the new [hunt tooling](Engineer-Autonomy) and both are fixed in the fork. GT6 ships with its bundled MLAA, motion-blur and colour-buffer patches enabled. Still open: a rare interrupt-handler race (a null read in the game's own handler). **The garage owns neither Killzone 3 nor Mortal Kombat KE** — if you do, please tell us whether they still boot on 0.10.0.
- **Ridge Racer 7** stays `regression`, and now we know why: a **base RSX command-stream desync race** — the emulator fetches float data as commands during guest memory churn — not a toolchain or ETK regression. The fork's semaphore park (a GT pack-racing CPU saver) makes it about 8× more frequent but does not cause it; with the park off RR7 still dies at a median ~8 min. Upstream RPCS3 [#19820](https://github.com/RPCS3/rpcs3/pull/19820) is the candidate fix, targeted for ETK 0.11.0.
- **Gran Turismo 5** (the full game) is still `in-game` and *pending*: it freezes the whole chip mid-race with nothing in the log — a firmware reset, not an emulator crash. Two fixes shipped in 0.10.0 lengthened the runs: the CPU governor now really reaches the game (see [POWER Tab](POWER-Tab)) and the UFS clock pin got GT5 through the track load that had killed every run before it. The silent load-stall remains the boss.
- The GT5P titles remain the tuning target and the best-evidenced rows; every new title still starts on the shipped per-title tune or the golden default.

*Rows are ordered by Status — `playable` first, then `in-game`, `menus`, `regression`, `none` — and within each status by session count, so the titles that work best and are best evidenced rise to the top. Every game name links to the tuned RPCS3 config the reference rig actually ran.*

| ID | Game Config | Status | FPS (mean) | N | Audio | Notes | Vault Size |
|---|---|---|---|---|---|---|---|
| `NPEA00050` | [Gran Turismo Prologue Spec III](https://github.com/mercurious/etk/blob/main/config/config_NPEA00050.yml) | `playable` | 25.0 | 675 | Race stutter | Primary ETK target. Very good performance. Better than Spec II | 423 MB |
| `NPUA80075` | [Gran Turismo Prologue Spec II](https://github.com/mercurious/etk/blob/main/config/config_NPUA80075.yml) PKG | `playable` | 25.6 | 191 | Race stutter | Primary ETK target. Good performance. | 76 MB |
| `BCUS98158` | [Gran Turismo 5 Prologue Spec II (disc ISO)](https://github.com/mercurious/etk/blob/main/config/config_BCUS98158.yml) | `playable` | 27.3 | 140 | Race stutter | Disc image of the same title as NPUA80075; some variations with PKG. Deterministic SPU crash on non-certified cores — see release notes. | 490 MB |
| `NPEA90002` | [Gran Turismo HD Concept](https://github.com/mercurious/etk/blob/main/config/config_NPEA90002.yml) | `playable` | 30.3 | 83 | Good (some race stutter) | Some race slog despite teases of console-quality. Ideal baseline: small, fast, durable. Black sky artifacting; menus SPU-sensitive. | 24 MB |
| `NPEA00502` | [Gran Turismo 6](https://github.com/mercurious/etk/blob/main/config/config_NPEA00502.yml) | `playable` | 21.3 | 78 | Race stutter | Boots to My Home on 0.10.0 (see above). Rear-view mirror does not render and other glitches. | 343 MB |
| `BCUS98296` | [Gran Turismo 6](https://github.com/mercurious/etk/blob/main/config/config_BCUS98296.yml) | `playable` | 22.2 | 37 | Race stutter | Boots to My Home on 0.10.0 (see above). Race smooth but low FPS. Rear-view mirror does not render and other glitches. Second-largest vault on the rig. | 129 MB |
| `NPUA80105` | [WipEout HD](https://github.com/mercurious/etk/blob/main/config/config_NPUA80105.yml) | `playable` | 29.1 | 24 | Good | Very good performance. | 55 MB |
| `NPUA80499` | [Motorstorm 3D Rift](https://github.com/mercurious/etk/blob/main/config/config_NPUA80499.yml) | `playable` | 31.5 | 23 | Good | Can get stuck at course load, race-able if not sluggish when it loads | 13 MB |
| `NPUB30899` | [Tekken Tag Tournament 2](https://github.com/mercurious/etk/blob/main/config/config_NPUB30899.yml) | `playable` | 30.3 | 16 | Good | Very good performance. Large vault for its session count. | 135 MB |
| `NPUB31790` | [Grand Theft Auto: San Andreas](https://github.com/mercurious/etk/blob/main/config/config_NPUB31790.yml) | `playable` | 29.6 | 12 | Good | Plays remarkably well. | 20 MB |
| `NPUB30151` | [After Burner Climax](https://github.com/mercurious/etk/blob/main/config/config_NPUB30151.yml) | `playable` | 31.4 | 11 | Good | Very good performance. | 30 MB |
| `NPUB31195` | [SoulCalibur V](https://github.com/mercurious/etk/blob/main/config/config_NPUB31195.yml) | `playable` | 27.3 | 10 | Stutter | Very good performance. Hangs on quit (plays fine; only wedges when you exit — recover with `L1`+`R3`). | 13 MB |
| `NPUB31245` | [Armored Core: Verdict Day](https://github.com/mercurious/etk/blob/main/config/config_NPUB31245.yml) | `playable` | 26.8 | 9 | Good | Not well tested. | 12 MB |
| `NPUB30625` | [Virtua Fighter 5 Final Showdown](https://github.com/mercurious/etk/blob/main/config/config_NPUB30625.yml) | `playable` | 31.1 | 2 | Good | Good performance. | 6 MB |
| `NPUB31698` | [Metal Slug 3](https://github.com/mercurious/etk/blob/main/config/config_NPUB31698.yml) | `playable` | 31.1 | 2 | Good | Not well tested. Low N. | 2 MB |
| `BCUS98114` | [Gran Turismo 5](https://github.com/mercurious/etk/blob/main/config/config_BCUS98114.yml) | `in-game` | 28.4 | 66 | Menus and brief 30FPS track | Menus stable, races, then a mid-race chip freeze (firmware reset, not a crash). Longer runs on 0.10.0; still *pending* (see above). | 33 MB |
| `NPUB30471` | [Midnight Club: Los Angeles](https://github.com/mercurious/etk/blob/main/config/config_NPUB30471.yml) | `in-game` | 19.0 | 13 | Good | Deltatime, motion-blur and skip-intro patches applied. Drivable but sluggish. | 28 MB |
| `NPUA80275` | [Journey](https://github.com/mercurious/etk/blob/main/config/config_NPUA80275.yml) | `in-game` | 26.8 | 13 | Good | Square artifacts make unplayable | 12 MB |
| `NPUA80491` | [God of War II HD](https://github.com/mercurious/etk/blob/main/config/config_NPUA80491.yml) | `in-game` | 30.1 | 11 | Good | Plays remarkably well but crashes into combat | 5 MB |
| `NPUB30393` | [BioShock](https://github.com/mercurious/etk/blob/main/config/config_NPUB30393.yml) | `in-game` | 28.5 | 7 | Good | Serious object flicker issue. | 12 MB |
| `NPUB30704` | [GTA: Episodes from Liberty City](https://github.com/mercurious/etk/blob/main/config/config_NPUB30704.yml) | `in-game` | 26.3 | 5 | Good | Not well tested. | 10 MB |
| `NPUA80637` | [God of War: Chains of Olympus](https://github.com/mercurious/etk/blob/main/config/config_NPUA80637.yml) | `in-game` | 33.6 | 4 | Good | Not well tested. Low N. | 4 MB |
| `BCUS98148` | [LittleBigPlanet (disc)](https://github.com/mercurious/etk/blob/main/config/config_BCUS98148.yml) | `in-game` | 30.3 | 4 | Good (some stutter) | Disc image; the PKG entry has no scoreable sessions. | 3 MB |
| `BLUS30019` | [EA Sports Fight Night Round 3](https://github.com/mercurious/etk/blob/main/config/config_BLUS30019.yml) | `in-game` | 29.9 | 3 | Good | Not well tested. Low N. | 5 MB |
| `NPUB30638` | [Red Dead Redemption (PSN)](https://github.com/mercurious/etk/blob/main/config/config_NPUB30638.yml) | `menus` | 25.5 | 22 | Good | Aspect-ratio and motion-blur patches applied. Too sluggish to be playable. | 24 MB |
| `NPUB30892` | [SSX](https://github.com/mercurious/etk/blob/main/config/config_NPUB30892.yml) | `menus` | 30.7 | 21 | Good | Reaches the sky-jump tutorial, then dies before the player gets control. | 9 MB |
| `NPUB30521` | [Need for Speed: Hot Pursuit](https://github.com/mercurious/etk/blob/main/config/config_NPUB30521.yml) | `menus` | 30.6 | 13 | Good | Kernel Panic in menus | 7 MB |
| `NPUA80643` | [Ratchet & Clank](https://github.com/mercurious/etk/blob/main/config/config_NPUA80643.yml) | `menus` | 27.6 | 11 | Good | Crashes shortly after the player gets control. | 3 MB |
| `BLUS30185` | [Fallout 3](https://github.com/mercurious/etk/blob/main/config/config_BLUS30185.yml) | `menus` | 27.2 | 9 | Good | Not well tested. | 5 MB |
| `BLUS31156` | [Grand Theft Auto V](https://github.com/mercurious/etk/blob/main/config/config_BLUS31156.yml) | `menus` | 30.1 | 5 | Good | Not well tested. Highest measured audio skip rate on the rig. | 4 MB |
| `NPUB30457` | [Ridge Racer 7](https://github.com/mercurious/etk/blob/main/config/config_NPUB30457.yml) | `regression` | 29.7 | 21 | Good (some race stutter) | Was playable; dies within minutes on every core since 2026-08. Root cause found 2026-10: a base RSX desync race (see above); upstream fix pending for 0.11.0. | 9 MB |
| `BLUS30443` | [Demon's Souls](https://github.com/mercurious/etk/blob/main/config/config_BLUS30443.yml) | `none` | 31.1 | 3 | Good | Does not boot. Works well on Android RPCSX-Clanker | 3 MB |
| `NPUB30789` | [Need for Speed: Most Wanted](https://github.com/mercurious/etk/blob/main/config/config_NPUB30789.yml) | `none` | 31.0 | 3 | Good | Kernel Panic | 3 MB |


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

**The GT5P titles are the ETK's tuning target.** They carry the largest vaults and the most
sessions, and their numbers are correspondingly the most trustworthy on this page. Everything
else is incidental support — useful as a comparison, not as a promise.

See also: [Using MESA Turnip GTK](Using-MESA-Turnip-GTK) · [ETK Pitstop App](ETK-Pitstop-App) · [Engineer Autonomy](Engineer-Autonomy)
