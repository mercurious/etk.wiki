# Engineer Autonomy — hunt grants

An overnight stint: the engineer watches the telemetry while the car runs lap after lap through the night. A **hunt grant** lets the Engineer (Claude Code on your computer) do that with a crash — build trial cores, try them on the handheld, read the evidence, try again — without a human at the keyboard for every step. You sign once, for a bounded envelope; the car carries its own kill switch.

**For most users: leave it off.** Pitstop **TOOLS → Autonomy (Engineer hunts)** ships **off and inert** — on alone changes nothing, and no grant is honoured while it is off. It exists so a core regression can be bisected while you sleep.

## What a grant is
A grant is the operator's signature on an envelope: **one game, one handheld, so many hours** (default 12, hard cap 12), an optional budget of kernel panics to ride through, and the build lanes allowed (the emulator core by default; the Turnip driver when named). It is a root-owned file created with `sudo` at a real terminal — the password *is* the signature — so the Engineer can read it but never create, extend or widen one. It expires by the car's own clock, and revoking it needs no password.

```sh
./hunt start gt6 10       # sign a grant: that game, that many hours (sudo asks — that is the signature)
./hunt status             # the grant, time left, the car, the audit chain
./hunt stop               # the car back to certified, then revoke the grant (no sudo; works from anywhere)
./hunt games              # the names start takes
```

A game is a short name (`rr7 gt5p gthd gt5 gt6`), a serial (`NPUB30457`), or any unique piece of a title in `config/game_status.tsv`. `start` prints the whole underlying `grant.sh issue` line before it runs it — nothing hidden. The handheld must be on the **USB cable** (the [Pitlink](Pitlink) garage); WiFi is not enough.

## What the car does with it
While a grant is valid **and** the Autonomy switch is on, the Engineer may:
- build a trial core on the build node and copy it to the handheld (into `emulators/hunt/` only, sha-verified, chunked over the USB link);
- pin the grant's game to that trial core for its next launch;
- launch it, drive it, read the evidence, recover the car with the kit's own `L1`+`R3` path, and relaunch;
- undo any of it (unpinning and ending a hunt are always allowed, grant or no grant).

Every attempt is audited in a hash-chained log whose first link is the grant itself. The car checks its own copy of the grant — expiry, the USB serial of the handheld it names, the game — so expiry and revocation hold even if the host is wrong.

## What a grant can never cover
Publishing a release, cutting or moving a tag, rebooting the handheld, the kernel or OS image lanes, the certified pins, `install.sh` and `uninstall.sh`. These are fixed, not configurable. A guard hook on the Engineer's side denies them outright, grant or not; the root-owned grant is the real lock. Nothing a grant covers reaches another human's machine.

## Two more rules the garage lives by
- **A second handheld must be verified bootable before an unattended grant is issued.** Losing the hunt car is survivable only if the reserve can carry the project; with one handheld, grants are supervised-only.
- **The build node stays inside its always-free sizing.** The grant records the node's shape; a mint refuses if it changed. That is what makes an unattended mint cost nothing.

## Switching it off
Pitstop **TOOLS → Autonomy** off: *hunts stopped at this car, now*. Nothing further is accepted; the next launch runs the normal certified core. `./hunt stop` from the computer does the same and revokes the grant.

## What the hunts found so far
The first hunts (October 2026) bisected and fixed the two upstream changes that kept Gran Turismo 6 from booting on the new base, found that every RACE session had been running the wrong CPU governor (fixed — see [POWER Tab](POWER-Tab)), and showed that Ridge Racer 7's deaths are a base RSX race rather than anything the kit does. See [Tested Games](Tested-Games).

Spec and mechanism: [`docs/AUTONOMY_SPEC.md`](https://github.com/mercurious/etk/blob/main/docs/AUTONOMY_SPEC.md). Tooling: `tools/hunt/` (`grant.sh`, `hunt.py`, the guard hook) and `./hunt` at the repo root; trials in `tools/autopilot/` (`gt5_trial.py`, `gt6_trial.py`, `rr7_trial.py`, `park_ab.py`).

See also: [Pitlink](Pitlink) · [Claude Cockpit Skill](Claude-Cockpit-Skill)
