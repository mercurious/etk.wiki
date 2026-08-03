# CLAUDE.md — ROCKNIX development (SM8250 / Adreno / RPCS3 / Mesa Turnip)

A bootstrap for AI-assisted development on ROCKNIX handhelds. ROCKNIX looks like desktop
Linux and is not: read-only root, BusyBox userland, boot-volatile directories, and a Wayland
stack with parts deliberately stripped out. Every rule below was learned the expensive way on
real hardware (Snapdragon 865 / Adreno 650 class). Front-load them; don't re-derive them.

## THE THREE LAWS
1. **Only `/storage` persists.** Root is read-only squashfs; `/dev/shm` and `/tmp` are wiped
   every boot; some `/storage/.config` subtrees are wiped every boot too (see Volatile dirs).
   **A cold boot is the only honest validation** of any change — if it didn't survive one, it
   isn't done.
2. **BusyBox, not GNU.** Assume every long option is missing. Known traps below.
3. **Never hand-`scp` a "temporary" tool twice.** Anything that watches, measures, or toggles
   should live in your project and deploy through your install script — reboots and OS updates
   silently delete hand-pushed files, and you will re-push them forever.

## PERSISTENCE VECTORS (the only ones that survive a cold boot)
- **Services:** write units to `/storage/.config/system.d/` (note the dot — NOT /etc/systemd);
  enable with the absolute path: `systemctl enable /storage/.config/system.d/foo.service`.
  Never `mount -o remount,rw /` — the OS rejects it.
- **Boot scripts:** `/storage/.config/custom_scripts/*.sh`.
- **Autostart caveat:** `/storage/.config/autostart/` scripts run **synchronously before the UI**
  — a long-running script there stalls UI bring-up. Daemons belong in their own system.d unit.
- **Env injection into emulators:** `export VAR=value` files in `/storage/.config/profile.d/`
  — the launch scripts (e.g. `start_rpcs3.sh`) source `/etc/profile` → `profile.d` at **every
  game launch**, so this reaches the emulator process. ROCKNIX regenerates only its OWN
  profile.d entries and leaves foreign ones intact — this vector persists across updates.
  Verify delivery via `/proc/<pid>/environ`, never by assumption.

## VOLATILE DIRS + THE TOOLS MENU
- `/storage/.config/modules/` (the ES "Tools" menu) is **wiped and regenerated every boot**,
  asynchronously — often AFTER your boot service already ran. A one-shot copy is not enough:
  keep a master copy in persistent storage and **re-inject from a polling loop** (check
  file-exists each tick, re-copy + `chmod +x`).
- Tools entries are `.sh` files launched as `/usr/bin/foot %ROM%`. To control font size on a
  high-DPI panel, re-exec inside: `foot -F -o font="monospace:size=XX" <target>` (foot takes
  `-F`, not `-f`).
- ES reads the Tools `gamelist.xml` at startup only; it is also regenerated at boot.

## BUSYBOX TRAPS (each of these cost a real bug)
- `cp -rn src/. dst/` is a **silent no-op** (rc=0, nothing copied).
- `tar -xkf` does NOT skip-and-continue — it **aborts the whole extraction at the first
  existing file**. For content-addressed merges use plain `tar -xf` and verify counts.
- No `grep -P`, no `find -printf`, no `stat --format` (use `stat -c`, `readlink`), `du -k`/`-m`
  not `-h`. Float math via `awk` (no `bc`, shell is integer-only).
- `pgrep -f "pattern"` **matches its own shell** when invoked over ssh (the pattern is in the
  cmdline). Use a character-class to defeat self-match: `pgrep -f "AppRun.wrappe[d]"`.

## WAYLAND / SWAY / MAKO (stock-Linux intuition fails here)
- sway is a **tiling** compositor: launching any second window (an emulator dialog, an image
  viewer) splits your fullscreen app. Fix: poll `swaymsg -t get_tree` for the new `app_id`,
  `swaymsg '[app_id="X"] fullscreen enable'`, and **re-fullscreen your own window on close**.
- `swaymsg`/`grim`/any Wayland tool launched from a service needs the ambient env set
  explicitly: `XDG_RUNTIME_DIR=/var/run/0-runtime-dir WAYLAND_DISPLAY=wayland-1`, and
  `SWAYSOCK` derived by globbing `$XDG_RUNTIME_DIR/sway-ipc.*.sock`.
- **mako renders text only** — the gdk-pixbuf loader `.so`s are stripped from the image, so
  icons/`image-path` silently render blank. Show images with `swayimg` (decodes PNG itself);
  note a gamepad cannot close a swayimg window — the launcher must trap a pad event and
  `pkill` it, with a `timeout` backstop.
- There is **no `notify-send`** — send notifications via `dbus-send … Notify`. mako styling is
  keyed on the notification's **app_name**; a mismatch silently falls to the default style.
- `grim` screenshots the full surface (overlays included) and still works even after a GPU
  hang recovery — the compositor is a separate GPU client from your wedged app.

## INPUT
- Pads are virtualized by **InputPlumber** (recent builds expose a DualSense profile). Event
  node numbers (`/dev/input/eventN`) **shuffle between OS releases and even boots** — always
  match input devices **by name**, never by node index.
- The D-pad is a **HAT axis** (`ABS_HAT0X/Y`), not `EV_KEY` — "any button" logic must handle
  both, and gate on press (`value != 0`) because the release event follows immediately.
- In frontend menus, EmulationStation owns the pad; your evdev reader only sees events when
  something else (a game) holds focus — or read raw evdev yourself (focus-independent).
- Per-game settings via `get_setting` build an awk regex from the ROM filename and (as of
  20260801) escape `' ( ) &` but **not `[ ]`** — square brackets in a ROM filename silently
  break ALL per-game settings for that title. Rename `[TAG]` → `(TAG)`.

## OS UPDATES (the biggest trap in this document)
- **A kernel and its OS image are a matched pair**: modules ship in the OS squashfs keyed to
  one exact `uname -r` (via kernel-overlays). Old kernel + new OS = ZERO modules load — WiFi,
  sound, and loop mounts all vanish while the screen works fine. If a rig comes up "broken"
  after an update, check `uname -r` against `/usr/lib/kernel-overlays/base/lib/modules/`.
- **The in-place updater writes the new kernel over whichever `/flash` file the RUNNING boot
  used** (`BOOT_IMAGE=` in `/proc/cmdline`) — if you boot a custom kernel from your own slot,
  the update lands there and clobbers it, while the standard slot keeps the old kernel.
- The updater also **regenerates both grub configs** (`/flash/EFI/BOOT/grub.cfg` AND
  `/flash/boot/grub/grub.cfg` — always edit BOTH "twins") and reseeds `grubenv` — custom menu
  entries are stripped. grubenv is a fixed 1024-byte block, `#`-padded; write it whole.
- Since release 20260801 the shipped images use **GPT** (previously MBR). If you repack
  images: after resizing the file, drop `first-lba`/`last-lba` from the `sfdisk -d` dump so
  bounds are recomputed, and leave ≥33 sectors after the last partition for the backup GPT.
- Verify what's actually in a kernel slot with `strings KERNEL | grep -m1 "Linux version"`.

## RPCS3 ON ROCKNIX
- The live emulator process is **`AppRun.wrapped`** (AppImage), not `rpcs3-sa` (a stub). Even
  `pgrep -x AppRun.wrapped` is unreliable mid-session — for "is a game running?", walk
  `/proc/*/cmdline` or gate on an activity signal you control.
- **RPCS3 rewrites its config files on exit** — any edit to `config.yml`, pad configs, or
  `custom_configs/` made while it runs is silently clobbered. Edit with the emulator closed.
- `start_rpcs3.sh` symlinks RPCS3's data dirs (`dev_hdd0`, `dev_flash`, `custom_configs`…)
  into the games tree **only at first game launch**. If you install firmware/PKGs headlessly
  on a fresh rig *before* any launch, RPCS3 creates real dirs that the first launch then
  `rm -rf`s — pre-create the symlinks yourself.
- Headless installs work: `--installfw` and `--installpkg` (note `--no-gui` ≠ headless).
  Read the **log** for the verdict, not the filesystem: RPCS3 logs authoritative per-package
  `Successfully installed … (title_id=…, version=…)` lines; a PKG install exits **143 on
  success**. Update PKGs must be applied **in sequence**; a wrong-order update logs the terse
  `Cannot install <path>.` (an app_version mismatch that the GUI would explain in a dialog).
- PS3 titles have TWO runtime models — treat as separate test classes: **PKG/digital** =
  DRM-spawn (`EBOOT.BIN` launcher spawns the real executable; two `ppu-<hash>` caches, never a
  clean teardown) vs **disc/ISO** = direct boot, one cache, streaming I/O. Any cache/install
  fix must be validated on BOTH — the format axis hides bugs.
- EmulationStation's ps3 extension list is exactly `.ps3 .psn .m3u` — a bare `.iso` in
  `roms/ps3/` never appears. Generate a one-line `.m3u` containing just the iso filename.
- The AppImage payload is **dwarfs** — `strings` on the outer file finds nothing; use
  `--appimage-extract`. Corollary: the mount dies with the process, so symbolize any `perf`
  capture **at capture time**, not later.
- Audio underruns are forensically invisible (silent zero-fill, no log at any level) — if you
  need stutter data, you need your own counters.

## MESA TURNIP / ADRENO GPU
- To replace the driver on read-only root: **bind-mount** your `.so` over
  `/usr/lib/libvulkan_freedreno.so` from a boot service. Binds are runtime-only (redo each
  boot) and they **stack** — unmount in a loop before re-binding.
- **`vulkaninfo` cannot verify a swapped driver** (your build reports the same version string
  as stock). Verify by file size or hash of the bound target.
- Mesa's shader disk cache is keyed on each build's **GNU build-id**: swapping driver builds
  never invalidates the cache (entries coexist; dead ones are just disk weight). Only a real
  Mesa **version** change invalidates. The cache has a **silent 1 GB LRU default** — raise
  `MESA_SHADER_CACHE_MAX_SIZE` if your cache legitimately exceeds it.
- After any driver swap, the first launch does a long **cold-start recompile before the menu**
  — that's cache rebuilding, not an in-game shader storm. A/B methodology: launch once, exit
  cleanly to bank the warm cache, then measure warm-vs-warm.
- **GPU hangs are dmesg-only soft-freezes**: `a6xx … gpu fault` → kernel `hangcheck recover`
  → the app parks in a poll loop. No core dump, no exit, often no `VK_ERROR_DEVICE_LOST`.
  Process-death watchers see nothing; only a dmesg watch catches it.
- GPU forensics: `/sys/kernel/debug/dri/0/hangrd` must be **armed before the hang** (a `cat`
  started after recovery reads 0 bytes); wait for the output file to go **size-stable** (~10s
  of no growth) before finalizing — fixed timers truncate captures. Decode redumps with
  `cffdump --once` (default per-tile decode explodes to hundreds of MB); kernel
  **devcoredumps auto-expire in ~5 minutes** and decode with `crashdec`, not cffdump.
- Turnip 26.x sources are C++ (`.cc`); `struct tu_cache_state x = {};` fails to compile
  (BitmaskEnum member rejects brace-init) — copy-construct from an existing instance instead.
- Never gate a build on `ninja … | tail` — the pipe **masks ninja's exit code** and you'll
  deploy a stale binary believing it fresh. `if ninja > log 2>&1; then …`.

## KERNEL WORK (Snapdragon specifics)
- Build from the **release tarball, never a git checkout**: ROCKNIX configs set
  `CONFIG_LOCALVERSION_AUTO=y`, and a git tree appends `+g<hash>` to `uname -r`, breaking the
  module-directory match (see OS UPDATES law #1).
- Ground truth the config from the live rig's `/proc/config.gz`, not the distro repo's file.
  Carve the initramfs out of the shipped `/flash/KERNEL` (gzip'd newc cpio inside the Image)
  rather than rebuilding it — rebuilding requires a full distro world-build.
- **This class of kernel is boot-sensitive to the toolchain**: an image that builds and
  verifies perfectly can still black-screen pre-userspace with nothing recoverable. Match the
  distro's compiler generation (observed: gcc 15.x + binutils ≥ 2.44 boots where gcc 14
  black-screens, SM8250). Newer binutils can also silently enable kernel features the release
  toolchain couldn't (e.g. 7.1's `ARM64_LSUI`) — diff your `.config` against stock and force
  such probes off for parity.
- Always keep a **pristine stock kernel copy and a grub fallback entry** before touching any
  kernel slot, and set `panic=N` on the cmdline — the default hangs frozen on panic.
- **ramoops/pstore is dead on Snapdragon**: DDR scrambling re-keys RAM every reset, so
  RAM-backed panic capture is unrecoverable, and efi_pstore persists nothing. Panic forensics
  = a userspace `/dev/kmsg` flight recorder fsync'ing to /storage (≤1s cadence) + `panic=N`.
- dmesg timestamps are **monotonic**, `/proc/uptime` is **boottime** — after any suspend, epoch
  math between them skews by the suspended hours. Convert through the monotonic clock.

## NETWORK / ACCESS
- Rigs self-publish over mDNS as `<SOC>.local` (e.g. `SM8250.local`); USB-C gadget networking
  gives a stable side-channel (link-local 169.254.x.x) that keeps working when WiFi drops —
  but the gadget link can starve under heavy system load while WiFi stays clean; have both.

## METHOD (what actually kept this manageable)
- **Cross-build on a host, deploy binaries** — never build a distro package on-device.
- Ship every experimental behavior behind a **runtime flag (env var / module param),
  default-off, or default-on with a `=0` kill-switch** — A/B needs no rebuild, and a bad idea
  is one variable away from stock.
- **Verify the live artifact, not your intent**: `/proc/<pid>/environ` for env delivery,
  size/hash for binaries, `/proc/cmdline` for boot params. Two different builds can collide
  at the same byte size; deploys fail soft and keep the old binary without telling you.
- One idempotent install script owns every file that lands on the rig, and an uninstall
  script is the authoritative artifact inventory. Reinstall must equal repair.
- Never trust a single clean run on a crash-prone workload — session lifetimes are
  wildly noisy; demand N≥3 before believing any fix.

---
*Distilled from three months of AI-assisted development of a ROCKNIX-based emulation project
(SM8250 / Retroid Pocket class hardware). Versions cited were current at ROCKNIX official
20260801; verify moving targets (get_setting, InputPlumber, partition layout) against your
release. Corrections welcome — edit this page or open an issue on the ETK repo.*
