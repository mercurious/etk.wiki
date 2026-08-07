## Tested Games (RPCS3)
Snapshot of per-game status from on-device testing with links to tuned RPCS3 configurations.

**FPS** is the **mean of per-session median FPS** across scoreable sessions on the reference
Retroid Pocket Flip 2 (SM8250 / Adreno 650), taken from the ETK telemetry ledger. Bake runs
(sessions compiling >5 new shaders) and sub-60-second aborts are excluded, so these are warm
playing-condition numbers rather than first-launch ones. **N** is the session count behind each
figure — treat a single-digit N as indicative, not settled.

**Vault Size** is the on-device shader vault for that title. It grows as you play and is the
best proxy for how saturated a game's cache is: a large vault means most shaders are already
compiled and stutter has largely been paid off.

*Ledger snapshot: 2026-08-07 · ETK v0.8.4 · RPCS3 GTK Edition 0.8.5 · Turnip 26.1.6_gtk_0.7*

| ID | Game Config | Status | FPS (mean) | N | Audio | Notes | Vault Size |
|---|---|---|---|---|---|---|---|
| `NPUB31245` | [Armored Core: Verdict Day](https://github.com/mercurious/etk/blob/main/config/config_NPUB31245.yml) | `playable` | 27.3 | 3 | Good | Not well tested. | 11 MB |
| `NPUA80491` | [God of War II HD](https://github.com/mercurious/etk/blob/main/config/config_NPUA80491.yml) | `in-game` | 30.1 | 5 | Good | Plays remarkably well but crashes into combat | 5 MB |
| `NPEA90002` | [Gran Turismo HD Concept](https://github.com/mercurious/etk/blob/main/config/config_NPEA90002.yml) | `playable` | 31.2 | 48 | Good (some race stutter) | Ideal baseline — small, fast, durable. Black sky artifacting; menus SPU-sensitive. | 17 MB |
| `NPEA00050` | [Gran Turismo Prologue Spec III](https://github.com/mercurious/etk/blob/main/config/config_NPEA00050.yml) | `playable` | 25.3 | 324 | Race stutter | Primary ETK target | 235 MB |
| `NPUA80075` | [Gran Turismo Prologue Spec II](https://github.com/mercurious/etk/blob/main/config/config_NPUA80075.yml) PKG | `playable` | 23.9 | 12 | Race stutter | Primary ETK target | 58 MB |
| `BCUS98114` | [Gran Turismo 5](https://github.com/mercurious/etk/blob/main/config/config_BCUS98114.yml) | `in-game` | 30.7 | 5 | Menus and brief 30FPS track | Tracks often kernel-panic. Menus stable, eventual freeze. | 24 MB |
| `NPEA00502` | [Gran Turismo 6](https://github.com/mercurious/etk/blob/main/config/config_NPEA00502.yml) | `playable` | 24.3 | 7 | Race stutter | Rear-view mirror does not render and other glitches. | 344 MB |
| `NPUB31790` | [Grand Theft Auto: San Andreas](https://github.com/mercurious/etk/blob/main/config/config_NPUB31790.yml) | `playable` | 28.5 | 4 | Good | Plays remarkably well. | 18 MB |
| `NPUB30457` | [Ridge Racer 7](https://github.com/mercurious/etk/blob/main/config/config_NPUB30457.yml) | `regression` | 30.5 | 7 | Good (some race stutter) | Was playable; now ends in a short silent recovery. Reproduces on **both** emulator cores and **both** Turnip builds, so it is not a toolchain regression — cause still unknown, possibly driver sensitivity. | 8 MB |
| `NPUA80472` | [LittleBigPlanet](https://github.com/mercurious/etk/blob/main/config/config_NPUA80472.yml) | `in-game` | — | 0 | Good (some stutter) | Not well tested — no scoreable sessions in the ledger yet (vault is essentially empty at 2 files). | 4 MB |
| `BCUS98158` | [Gran Turismo 5 Prologue Spec II (disc ISO)](https://github.com/mercurious/etk/blob/main/config/config_BCUS98158.yml) | `playable` | 27.4 | 81 | Race stutter | Disc image of the same title as NPUA80075; plays noticeably better than the PKG. Deterministic SPU crash on non-certified cores — see release notes. | 454 MB |
| `BCUS98296` | [Gran Turismo 6](https://github.com/mercurious/etk/blob/main/config/config_BCUS98296.yml) | `playable` | 31.0 | 8 | Race stutter | Disc ISO. Second-largest vault on the rig. | 105 MB |
| `NPUA80105` | WipEout HD | `playable` | 27.9 | 3 | Good | Performs at or above GT5P. Community patches (extended FOV, high-FPS fixes) applied. | 26 MB |
| `NPUA80499` | Motorstorm 3D Rift | `playable` | 31.8 | 16 | Good | Performs at or above GT5P — the cleanest racing comparator on the rig. | 13 MB |
| `NPUB30892` | [SSX](https://github.com/mercurious/etk/blob/main/config/config_NPUB30892.yml) | `in-game` | 30.9 | 10 | Good | Reaches the sky-jump tutorial, then dies before the player gets control. | 7 MB |
| `NPUB30151` | [After Burner Climax](https://github.com/mercurious/etk/blob/main/config/config_NPUB30151.yml) | `playable` | 30.9 | 5 | Good | Performs at or above GT5P. | 26 MB |
| `NPUB30899` | [Tekken Tag Tournament 2](https://github.com/mercurious/etk/blob/main/config/config_NPUB30899.yml) | `playable` | 31.1 | 3 | Good | Performs at or above GT5P. Large vault for its session count. | 73 MB |
| `NPUB30625` | Virtua Fighter 5 Final Showdown | `playable` | 31.1 | 2 | Good | Performs at or above GT5P. Low N. | 6 MB |
| `NPUB31195` | SoulCalibur V | `playable` | 27.2 | 6 | Good | Performs at or above GT5P. Disable-MLAA patch applied. | 6 MB |
| `NPUA80643` | Ratchet & Clank | `in-game` | 26.8 | 7 | Good | Never playable — crashes shortly after the player gets control. Earlier readings were misled by cut-scene frame rates. | 3 MB |
| `BLUS30443` | [Demon's Souls](https://github.com/mercurious/etk/blob/main/config/config_BLUS30443.yml) | `in-game` | 31.1 | 3 | Good | Installs and boots; does not reach gameplay. Disc EBOOT hardcodes an HDD path; ISO route under test. | 3 MB |
| `NPUB30638` | [Red Dead Redemption (PSN)](https://github.com/mercurious/etk/blob/main/config/config_NPUB30638.yml) | `in-game` | 24.0 | 9 | Good | Aspect-ratio and motion-blur patches applied. | 24 MB |
| `BLUS30418` | [Red Dead Redemption (disc)](https://github.com/mercurious/etk/blob/main/config/config_BLUS30418.yml) | `in-game` | 30.8 | 5 | Good | Disc image of the above. | 6 MB |
| `NPUB30471` | [Midnight Club: Los Angeles](https://github.com/mercurious/etk/blob/main/config/config_NPUB30471.yml) | `in-game` | 24.4 | 4 | Good | Deltatime, motion-blur and skip-intro patches applied. | 22 MB |
| `NPUB30521` | [Need for Speed: Hot Pursuit](https://github.com/mercurious/etk/blob/main/config/config_NPUB30521.yml) | `in-game` | 30.7 | 3 | Good | Not well tested. | 7 MB |
| `NPUB30789` | [Need for Speed: Most Wanted](https://github.com/mercurious/etk/blob/main/config/config_NPUB30789.yml) | `in-game` | 31.0 | 3 | Good | Not well tested. | 3 MB |
| `NPUA80275` | Journey | `in-game` | 28.2 | 3 | Good | Not well tested. | 12 MB |
| `NPUB30393` | BioShock | `in-game` | 28.2 | 6 | Good | Not well tested. | 8 MB |
| `BLUS30185` | [Fallout 3](https://github.com/mercurious/etk/blob/main/config/config_BLUS30185.yml) | `in-game` | 26.7 | 3 | Good | Not well tested. | 6 MB |
| `BLUS31156` | [Grand Theft Auto V](https://github.com/mercurious/etk/blob/main/config/config_BLUS31156.yml) | `in-game` | 30.1 | 4 | Good | Not well tested. Highest measured audio skip rate on the rig. | 5 MB |
| `NPUB30704` | GTA: Episodes from Liberty City | `in-game` | 30.7 | 3 | Good | Not well tested. | 11 MB |
| `BLUS30019` | [EA Sports Fight Night Round 3](https://github.com/mercurious/etk/blob/main/config/config_BLUS30019.yml) | `in-game` | 29.9 | 2 | Good | Not well tested. Low N. | 5 MB |
| `NPUA80637` | God of War: Chains of Olympus | `in-game` | 34.9 | 2 | Good | Not well tested. Low N. | 4 MB |
| `NPUB31698` | Metal Slug 3 | `in-game` | 31.1 | 2 | Good | Not well tested. Low N. | 3 MB |
| `NPUA70095` | Motorstorm: Pacific Rift (3D demo) | `in-game` | 30.5 | 3 | Good | Demo. Uninstalled from the rig to disambiguate from NPUA80499. | 10 MB |
| `BCUS98148` | [LittleBigPlanet (disc)](https://github.com/mercurious/etk/blob/main/config/config_BCUS98148.yml) | `in-game` | 30.3 | 1 | Good (some stutter) | Disc image; the PKG entry above has no scoreable sessions. | 3 MB |
| `NPUB30040` | Burnout Paradise | `in-game` | — | 0 | Good | No scoreable sessions in the ledger. | 3 MB |
| `NPUB30910` | [unidentified](https://github.com/mercurious/etk/blob/main/config/config_NPUB30910.yml) | `in-game` | 31.0 | 3 | Good | Ledger rows only — no launcher on the rig; title not resolved. | 4 MB |
| `NPUB31250` | [unidentified](https://github.com/mercurious/etk/blob/main/config/config_NPUB31250.yml) | `in-game` | 23.7 | 2 | Good | Ledger rows only — no launcher on the rig; title not resolved. | 3 MB |

### Coverage

The first ten rows are the curated set; the rest were added from the telemetry ledger and
**their Status values are inferred, not observed** — assume they need correcting. Titles marked
`in-game` there mostly mean "has ledger rows, playability unverified", not "confirmed broken".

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
