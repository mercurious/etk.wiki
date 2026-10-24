# Treadwear — the card doctor

SD cards are the tyres of a racing emulation rig: the one consumable, worn by every session, and replaced on evidence rather than on feel. **Treadwear** is the objective wear check — `tools/card_doctor.py`, run from your computer with the card in a USB reader. It never writes to the raw device.

## Why
Over a USB reader a card is a plain disk: no SMART, no SD health registers, no life-time counters. "Health" has to be *measured* from behaviour — does every sector read back? twice, identically? how long do reads take, and where? does it still take writes at the class it was sold at? This tool does exactly that and nothing clever.

## The tiers
| Tier | Rights | Time | What it measures |
|---|---|---|---|
| `survey` | none | seconds | identity, capacity, partitions, USB link speed, the kernel log's history for this device since boot |
| `files` | none | minutes | reads every readable file on the mounted card, per-file timing and errors; verifies ROCKNIX's own `KERNEL.md5` / `SYSTEM.md5` — a known-good reference for 1.5 GB of the card |
| `scan` | sudo (operator) | ~75 min / 256 GB | full-surface raw read: per-chunk latency and hash map, unreadable sectors localised to 4 KiB, a second pass over the outliers compared by hash (silent-corruption check), random-read latency percentiles, read-only fsck. `--range A-B` (GiB) re-checks one region in minutes |
| `quick` | sudo (operator) | ~3 min | random-read probe + filesystem check, no surface pass |
| `write` | sudo (operator) | ~10 min | writes test files into **free space** only, verifies them, measures sequential write speed and small-write behaviour (uses `f3` and `fio` when installed), then deletes them |

Every run ends in a plain **HEALTHY / DEGRADED / FAIL** verdict with the evidence behind it and a report you can keep (`state/card_doctor/<runid>/report.md`). A stopped run still leaves its report; statistics below a fair sample size say so instead of convicting.

```sh
python3 tools/card_doctor.py survey                         # no admin rights
python3 tools/card_doctor.py files                          # no admin rights
sudo python3 tools/card_doctor.py scan                      # the operator runs the sudo tiers
python3 tools/card_doctor.py treadwear [--vs LABEL]         # the wear table
python3 tools/card_doctor.py report RUN_JSON [--baseline RUN_JSON]
```

## Reading the trend
`treadwear` prints one row per run per card, oldest first, so wear reads as a trend instead of a verdict from one afternoon. Card identity is a hash of the filesystem UUIDs (it changes on a reflash; the label carries the name across).

**Rule out the reader before you blame the card.** Put a known-good card in the same reader and pass its run as `--baseline` (or `--vs LABEL` in the wear table): a slow or flaky reader shows up on both cards; a worn card shows up on one.

## Three tyres, as examples
The garage calibrated the tool on three cards: a worn SanDisk 256 GB that had been the rig's daily card (now the spare), a SanDisk 64 GB that serves as the reference, and the Lexar 1 TB A2 that the rig runs on now. A monthly `files` pass and a `scan` when something feels off is the cadence.

## What it will never do
- Write to the raw device — no file descriptor is ever opened for writing on it.
- Touch existing data: the write tier uses free space and cleans up after itself.
- Convict on a small sample.

See also: [Using ROCKNIX](Using-ROCKNIX-Guide#internal-storage-advanced--optional) (moving the vault off the card) · [Kit Map and Building](Kit-Map-and-Building)
