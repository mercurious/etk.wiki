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
