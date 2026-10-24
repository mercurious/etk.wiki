# Pitlink — the Engineer's link into the car

The pit wall is where the engineer sits: a live feed from the car and the authority to call strategy while the driver drives. **Pitlink** is that link for the Claude Code [cockpit skill](Claude-Cockpit-Skill): it lets an agent on your computer see the game's frames and press the pad *inside* the emulator, over the USB cable, with no capture card and no screen-scraping. It ships **off**. A handheld that never switches it on runs exactly as before.

Needs: RPCS3 GTK Edition **0.10.0 or newer** (a core without the feature ignores the switch), a macOS or Linux computer, and the handheld on the **USB cable** (WiFi is not enough).

## What it does for you
- **Eyes.** Every frame the game flips is tapped right at the flip (game pixels only, 640×360 at 30 fps by default; a full-size snap on demand) and carries its identity: flip number, guest time, frame rate, anti-lock rescue flags. A frame is never "a picture from around then".
- **Hands.** Pad input is written at the point the game reads it — buttons *and* pressure, like a real DualShock 3 — merged with your own pad (you can always take the wheel back) or exclusive. Taps and holds are counted in flips on the car, so link jitter never changes a lap.
- **The car as an instrument.** Pause, step N frames, read guest memory lined up with the frame that produced it, exit cleanly. The spotter's crash evidence (thread dumps, the log since launch, the last frame) comes over the same link.
- **Garage ops without a game running:** launch a title, read the log, dump threads — the same channel the [hunt](Engineer-Autonomy) uses.

## Switching it on
Pitstop **TOOLS → Pitlink (Engineer link)**: on/off. The footer says what happens: *USB now, game at next game launch* — the USB channel starts at once; the core picks the feature up when the next game launches. The setting survives a cold boot. Off again, the core behaves exactly like a core without the feature.

On your computer, once (operator): copy `tools/pitlink/71-etk-pitlink.rules` into `/etc/udev/rules.d` so a normal user can claim the device (Linux). Then:

```sh
python3 tools/pitlink/pitlink.py status           # HELLO, round-trip time, the latest frame's identity
python3 tools/pitlink/pitlink.py frame out.png    # the next frame
python3 tools/pitlink/pitlink.py press cross      # a tap, counted in flips on the car
claude mcp add pitlink -- python3 tools/pitlink/mcp_server.py   # Claude's eyes and hands
```

The cockpit skill's ROCKNIX path uses the link automatically when it is on; `tools/autopilot/gtdrive.py` is a closed-loop driver (GT5P's own driving line as the eyes) that keeps a hunt on the live race.

## What it never does
- **Nothing leaves the handheld except over the cable to your own computer.** The core binds the link to the USB network address only, never to WiFi or `0.0.0.0`; the raw-USB channel ("ETK Pitlink", next to the USB network link) is a dedicated USB function with a sub-millisecond round trip.
- **One controlling client.** The first client to connect holds the wheel; every further client is an observer (status, frames, memory reads — no control). A second pair of eyes never steals the car.
- **A dead-man.** If the agent stops heartbeating, its pad goes neutral within half a second. The kit's `L1`+`R3` panic chord is untouched.
- **Default off.** Nothing listens on the channel until you turn the switch on.

## Kill-switches
- Pitstop **TOOLS → Pitlink** off: the setting, at the car.
- `ETK_PITLINK_USB=0` in `etk.conf`: the installer removes the USB channel at the next install (a running one leaves at the next boot).
- `uninstall.sh` removes all of it.

## Known cost
Turning Pitlink on or off reconnects the USB link, which re-arms the USB port's ability to wake the handheld from sleep. The kit disarms it again just before every sleep (see [Sleep and Battery](Sleep-and-Battery)), so a sleep that follows a toggle still holds.

## Under the hood
A server thread inside RPCS3 (runtime flag `GTK_PITLINK`, one of the fork's GTK_* nets), a small binary protocol (PLNK v1), a host-side Python client with no build step (`tools/pitlink/`: client, CLI, MCP server, fake car for tests, raw-USB broker). Design and wire protocol: [`docs/PITLINK_SPEC.md`](https://github.com/mercurious/etk/blob/main/docs/PITLINK_SPEC.md). Runtime knobs for the garage: `GTK_PITLINK_TCP=<addr>:<port>` (an optional TCP listener), `GTK_PITLINK_TOKEN` (shared secret), `GTK_PITLINK_VIDEO=640x360@30` (tap size and rate), `GTK_PITLINK_TTL_MS=500` (the dead-man).

See also: [Engineer Autonomy](Engineer-Autonomy) · [Claude Cockpit Skill](Claude-Cockpit-Skill) · [ETK Pitstop App](ETK-Pitstop-App)
