# Sleep and Battery

A rig that minds its own sleep and battery. v0.10.0 fixes two wakers that kept the Flip 2 from staying asleep, adds a battery guard so a sleeping rig never drains itself into the charger's recovery mode, and (kernel 0.6.4) charges properly from a USB-C power source.

## Sleep that holds
Closing the lid or tapping the power key now sleeps the handheld and it **stays** asleep:
- **With a USB-C cable plugged in.** Sleep used to last a second or two, then the handheld woke right back up, over and over. Nothing running on it was keeping it awake: the USB port itself was. The kit now stops the USB port from waking the handheld, at boot and again just before every sleep (reconnecting the USB link turns that wake back on — a [Pitlink](Pitlink) toggle does exactly that). The power key and the lid still wake it.
- **On a warm handheld, right after playing.** With the fan still on, sleep bounced within a second and the lid seemed to do nothing. The chip's temperature sensor was the waker: the fan's off-switch sits at 40 °C, right at the idle temperature, and a handheld cooling in its sleep crossed it within seconds. The kit now stops the temperature sensors from waking the handheld too; the chip's own overheat cutoff does not depend on that wake.

Kill-switch for both: `ETK_USB_NOWAKE=0` in `etk.conf`.

## The battery guard
On ROCKNIX the Flip 2 only has a **light** sleep, so a rig left asleep with the lid shut drained until the battery went into the charger chip's recovery mode, and only a good wall charger could bring it back. Now, **at 10 %, the rig shuts down cleanly**:
- **Awake:** you get a warning first, and plugging in a charger cancels it.
- **Asleep:** it wakes briefly every 30 minutes to check the battery, then goes back to sleep.
- **The next boot tells you why it was off.**

| Knob | Default | What it does |
|---|---|---|
| `ETK_BATTERY_GUARD` | `1` | `0` removes the guard |
| `ETK_BATTERY_FLOOR` | `10` | the % to power off at (3–50) |
| `ETK_BATTERY_CHECK_MIN` | `30` | minutes between asleep checks (5–240) |

(Windows hosts: `$EtkBatteryGuard`, `$EtkBatteryFloor`, `$EtkBatteryCheckMin` in `etk-env.ps1`.) Log: `/storage/etk_battery_guard.log`.

## USB-C charging (kernel 0.6.4)
Tethered to a computer's USB-C port, the handheld used to sit at a 500 mA input and drain while it played. Kernel 0.6.4 fixes the charger driver's handling of a USB-C power source: the handheld now draws **up to ~3 A** and charges at **~1.9 A** from a USB-C PD source, so it charges on the same cable that carries the Engineer's link.
- Use a **direct USB-C to USB-C cable**. An A-to-C cable, or a USB-A port on an adapter, still means 500 mA.
- The battery gauge's "current now" reading under-reports the USB input several times over; judge charging by the battery percentage and the charging status, not that number.

## Honest limits
- **Sleep is still a light sleep.** The chip never reaches its deep-sleep states on this OS (the open sleep hunt), which is why the battery guard exists; lid sleep now holds, but a sleeping handheld still drains over a day or two. Leave it on the charger, or power it off, for anything longer.
- **A weak USB port may not hold the charge** — a hub without its own power, or an adapter's USB-A port, can drain the rig while it plays.
- **The lid is ignored for 30 seconds after every wake.** That is the OS; close it again after half a minute.

## For the garage
`tools/sleep_probe.py` names each suspend's waker (IRQ and wakeup-source deltas across the sleep), records drain in %/h and the chip's own low-power counters, and can take a suspect out of a sleep (`isolate`) and put it back (`restore`). `tools/battery_guard.py trial` stages the guard disposably on a rig before integration. Neither changes a handheld unless you run it.

See also: [Kill-Switch Index](Kill-Switch-Index) · [POWER Tab](POWER-Tab)
