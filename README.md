# HVAC Condensate Line Vinegar Doser

![DrainFlo vinegar doser: printed box with the peristaltic pump on the lid](images/cover.jpg)

Stop climbing into the attic with a measuring cup. This small 12 V box pumps one cup of vinegar into your air conditioner's condensate drain line once a month to keep it from clogging. A Shelly 1 Gen4 relay switches a peristaltic pump; Home Assistant runs the schedule, checks that each dose really happened, counts how much vinegar is left and warns you before the jug runs dry. Everything stays on your own network: no cloud account, no app, no subscription cartridges.

Remix of [DrainFlo](https://github.com/criterion67/drainflo) by criterion67 (Tech Home), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Files of the original project that this guide mentions (Home Assistant package, ESPHome configuration, CAD, pictures) are in `source/upstream/` of this repository, under the same folder names; the print files are in `print-files/`.

### What you are building

A small 12 V box that sits next to your air handler and, once a month, pumps one cup of vinegar into the condensate drain line so it does not clog with slime. A Shelly 1 Gen4 relay switches a 12 V peristaltic pump. Home Assistant decides when to dose, checks that the pump really ran and counts how much vinegar is left in the jug. There is no cloud account and no app: everything stays on your own network.

Everything in this build runs on 12 V DC. There is no mains wiring anywhere, and this guide does not cover a mains-switched relay.

The parts to buy are in the Bill of Material PDF. You also need a 3D printer, a small screwdriver, a 3/16 inch drill bit, a multimeter, a gallon jug of white vinegar, a spare cleanout cap that fits your drain line riser (3/4 inch Schedule 40 is common) and a zip tie. You need a working Home Assistant install.

### 1. Read this first: safety

This is a pump moving liquid above your ceiling, and software decides when it stops. The failure that matters is a relay that closes and does not open: the pump then empties the whole jug into the drain line, the line backs up and the pan overflows into the ceiling. The build therefore uses several layers of protection, and you should not leave any of them out:

1. The dose script turns the pump off after the dose.
2. A safety automation forces the pump off if it has been on for 6 minutes, and sends an urgent notification.
3. On every Home Assistant start the pump is commanded off.
4. The relay's own **Auto OFF timer (300 s)** stops the pump even if Home Assistant or the network is down. This only works when the relay is on Wi-Fi; in Zigbee mode the relay silently ignores the timer.
5. The jug stands in a **bucket that holds more than the jug**, with a **water leak sensor** in the bottom of the bucket.

Use vinegar only (5 % distilled white or 6 % cleaning vinegar). **Never use bleach** in a condensate line: it corrodes the evaporator coil and the drain pan. If you reuse a jug that once held bleach, rinse it well and let it dry open first; bleach residue and vinegar together release chlorine gas.

This is not a certified product. You build and install it at your own risk.

### 2. Print the box and the lid

| File | Part |
|---|---|
| Vinegar_Doser_Box_80x80x53.stl | 80 x 80 x 53 mm box with the relay pocket and the barrel-jack hole |
| Vinegar_Doser_Lid_pump_mount.stl | Lid with the 31 mm pump bore, a reinforcing boss and two M3 slots |

STEP files of both parts are included if you want to change dimensions.

Upstream settings: 0.4 mm nozzle, 0.20 mm layers, **4 walls** (the lid boss carries the motor), 30 % infill, no supports. Print the box opening up with the floor on the plate. Print the lid **flat face down with the boss pointing up**; the other way round needs supports under the whole boss. Use PLA or PETG; choose PETG if your attic gets hotter than about 55 °C.

### 3. Check the parts

- **Relay:** it must be the **Shelly 1 Gen4**. The Shelly 1 Mini Gen4 is AC-only and will not work.
- **Pump:** 12 V DC peristaltic pump for 3 mm ID x 5 mm OD tubing with a 29 mm motor and a two-screw flange. The lid slots cover flange screw spacings of about 46 to 49 mm. Check your pump's flange before you print if you bought a different model.
- **Power supply:** 12 V, 2 A, 5.5 x 2.1 mm plug. A 2.5 mm plug sits loose in the 2.1 mm jack.

### 4. Set up the relay on the bench (before it goes in the box)

Do the relay setup first, while you can still reach it.

1. **Temporary power.** Connect only the supply: barrel-jack **+** to the Shelly **12V** terminal and barrel-jack **-** to the Shelly **L** terminal. On the Shelly 1 Gen4 **L is the DC negative**. Check this against the printed guide that came with your relay before you power up; reversing it destroys the device.
2. **Meter the supply.** Plug in, probe the jack centre against the sleeve and confirm **+12 V** (not -12 V). Unloaded it should read close to 12.0 V. An old unregulated adapter that reads 16-18 V is not suitable.
3. **Wi-Fi.** The relay starts its own access point. Join it, browse to **http://192.168.33.1**, open Settings > Wi-Fi and enter your network. Give the relay a fixed address (DHCP reservation) in your router.
4. **Firmware.** Update to firmware **2.0.0 or newer** from the relay's settings page. Do not cut the power during the update.
5. **Cloud off.** Settings > Cloud > disable. Nothing in this build needs it.
6. **If you also want Zigbee**, switch to Zigbee now. Switching the profile **wipes every setting except Wi-Fi**, so do it before step 7.
7. **The three protective settings:**
   - **Auto OFF = 300 s** (output > Timers), Auto ON left at 0.
   - **Output type = Detached** (output > Input/Output settings). Nothing is wired to SW, and a floating input must not be able to switch the pump.
   - **Action on power on = Turn OFF**. Do not use "Restore last known state": after a power blip mid-dose the relay would come back on with no timer running.
8. **Verify:** Auto OFF reads 300 and is enabled, output type is Detached, power-on action is Turn OFF.

### 5. Assemble the box

1. **Test-fit the relay** in the box pocket. The pocket is 42.05 mm and the relay 42.0 mm, so it is a press fit. If it will not seat, file the inner faces of the two rails a little.
2. **Fit the barrel jack** through the 11 mm hole: gasket outside, nut inside against the boss, hand-tight plus a little. If the hole is tight, run a 7/16 inch drill bit through it slowly.
3. **Mount the pump to the lid** with the lid off the box, flat on the bench: flange on the outside of the lid, motor hanging through the bore, two **M3 x 16** screws down through the flange with washers and nuts on the inside.
4. **Wire it** (next section), still with the lid off.
5. **Close the lid** with four **M3 x 10** screws into the corner posts. Do not use longer screws: past 10 mm the screw leaves the pilot hole and can split the post.

### 6. Wiring

The Shelly 1 Gen4 has six terminals: **O, I, SW, 12V, L, N**. Make these five connections:

| From | To |
|---|---|
| Barrel jack + | Shelly 12V |
| Barrel jack + | Shelly I |
| Barrel jack - | Shelly L |
| Barrel jack - | Pump lead 1 |
| Shelly O | Pump lead 2 |

**SW and N stay empty.**

The positive rail splits two ways and the negative rail splits two ways, so use one WAGO 221-413 lever connector for each rail. Do not force two wires under one Shelly screw terminal. Use 18 AWG wire.

I and O are the two sides of the relay's dry contact. Feeding I from the positive rail means the pump only gets 12 V while the relay is closed; the relay itself stays powered all the time.

Pump polarity does not matter for safety: a brushed DC motor runs the other way if you swap its leads, and a peristaltic pump pumps in either direction. Section 8 shows how to find the inlet.

### 7. Home Assistant

1. **Add the relay** to Home Assistant through the Shelly integration (Wi-Fi). If you also run it on Zigbee2MQTT, name the device `DrainFlo` so the entity becomes `switch.drainflo`.
2. **Enable packages** in `configuration.yaml` if you have not already (see the snippet below).
3. **Copy the package** `homeassistant/packages/drainflo.yaml` from this repository (under `source/upstream/`) into `config/packages/`.
4. **Change three things** in that file before you restart:
   - every `notify.mobile_app_pixel_9` to your own notify target (use search and replace; it appears about ten times, comments included);
   - every `switch.drainflo` to your relay's entity id, if yours is different;
   - the run delay `delay: seconds: 105` in `script.drainflo_run_dose` to your calibrated dose time minus 5 seconds (section 9). Leave the 5 second settle delay in the same script alone.
   - On iOS, remove the `channel` and `importance` keys from the notification data blocks; they are Android-only.
5. **Restart Home Assistant**, then set `input_number.drainflo_doses_remaining` to **16** (a full gallon) and `input_datetime.drainflo_next_dose` to the 15th of next month.

The packages snippet for `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

The package doses at **05:00 on the 15th of each month** (the coolest hour of the day in an attic), checks 5 seconds after switching on that the relay reports on, counts down the doses left in the jug, forces the pump off after 6 minutes on, and forces it off when Home Assistant starts.

An ESPHome controller with its own on-board runtime limit is also in the upstream repository, as an alternative to the Shelly.

### 8. Plumbing

There are no fittings in the liquid path: the pump's own silicone tube runs unbroken from the jug to the drain line.

**Find the inlet.** Run the pump briefly and feel both tube ends. The end that sucks is the inlet; it goes to the jug. Mark both tubes. If you want them the other way round, swap the two pump leads.

**Drain line cap.** Use a **spare** cleanout cap and keep the original.

1. Drill a **3/16 inch** hole in the top of the spare cap. This is slightly smaller than the 5 mm tube, so the tube grips.
2. Push the tube through (wet or warm the end and twist).
3. Cut it so it hangs about **3 inches (75 mm) into the riser**, ending in open air. **The tube end must never sit in standing water.**
4. Put a zip tie round the tube just above the cap as a stop so it cannot creep down.

**Jug cap.** Drill two holes in the cap of the vinegar jug:

- **Pickup:** 3/16 inch, press-fit for the tube. Cut the tube so it ends about **5 mm above the bottom** of the jug.
- **Vent:** about **3 mm**, and it must stay in the air above the liquid. A vent tube that reaches into the vinegar makes a siphon and the jug empties itself. Without a vent the jug collapses and the pump starves.

**Layout.**

- The jug stands **lower than the drain line cap**.
- The jug stands inside the **2 gallon bucket**, with the **leak sensor on the bottom of the bucket** beside it. Add the leak sensor to Home Assistant with a notification.
- Route the tube so nothing can pull on the jug and tip it.

### 9. Calibrate with water, on the bench

The dose is a time, not a measured volume, so you need to know how long your pump takes to move one US cup (237 mL). Do this over a sink with water, not in the attic with vinegar.

1. Inlet in a bowl with at least a quart (about 1 L) of water, outlet in a container.
2. **Prime:** run the pump until water flows steadily, stop, and empty the container. Otherwise the priming time ends up in your number and every dose comes out short.
3. Run for exactly **60 seconds** and measure what you collected. Scale to one cup: 80 mL in a minute means about 178 seconds per cup.
4. Add about **5 seconds** of margin. That is your dose time.
5. Put dose time minus 5 seconds into the run delay of `script.drainflo_run_dose` (section 7).

The upstream reference build measured 105 seconds per cup (about 135 mL/min) and uses a 110 second dose. Vinegar flows like water, so the number transfers.

### 10. Test before you trust it

1. **Auto OFF test, with water.** Inlet in a container of water, outlet into a bucket. Turn the relay on from Home Assistant and walk away. It must switch off by itself after 300 seconds (about 680 mL at 135 mL/min). For a quicker test set Auto OFF to 30 s, test, and set it back to 300.
2. **Manual dose.** Run `script.drainflo_run_dose` once with water and check the volume.
3. **Leak sensor.** Wet the sensor and check that the notification arrives.

### 11. Install

1. Put the box beside the air handler and the jug in its bucket, lower than the drain line cap.
2. Fill the jug with vinegar, fit the drilled cap and the drilled cleanout cap, and run one manual dose.
3. Measure the dose time again about once a year. Peristaltic tubing takes a set and flow drops over time, faster in a hot attic. If a cup starts taking clearly longer, **replace the pump tube** rather than just raising the dose time.

### 12. Troubleshooting

| Symptom | Check |
|---|---|
| Relay will not seat in the pocket | File the inner faces of the two rails (about 0.2 mm each). |
| Barrel jack will not fit | Run a 7/16 inch bit through the 11 mm hole. |
| Pump runs, nothing comes out | Not primed yet; pickup tube above the liquid or jug nearly empty; vent missing or blocked; pump running backwards (swap the leads). |
| Jug collapses | Vent missing, too small or plugged (3 mm minimum). |
| Vinegar siphons out by itself | Vent tube reaches into the liquid: shorten it. |
| Doses come out short | Calibrated without priming, or the pump tube has taken a set: calibrate again, replace the tube if the time moved a lot. |
| "Pump did not start" message but the relay seems fine | The relay did not report on within 5 seconds (slow network). Improve the signal or lengthen the settle delay in `script.drainflo_run_dose`. |
| Pump fault warning does not clear | By design: dose by hand if needed, then run `script.drainflo_clear_fault` or tap Dismiss. |
| Dose counter wrong | It is open loop. Set `input_number.drainflo_doses_remaining` back to 16 after a refill. |
| Nothing dosed on the 15th | Was `switch.drainflo` available at 05:00? Is `automation.drainflo_dosing` enabled? Check `input_boolean.drainflo_pump_fault`, and open the trace of `script.drainflo_run_dose` as well as the automation's trace. |
| Relay stays on after a Zigbee "on_time" command | Expected: in Zigbee mode the relay ignores on_time. Keep the relay on Wi-Fi with Auto OFF 300 s. |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-drainflo-condensate-line-doser/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=drainflo-condensate-line-doser)
- [Bill of Material (PDF)](docs/HVAC%20Condensate%20Line%20Vinegar%20Doser%20-%20remix%20of%20DrainFlo%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/HVAC%20Condensate%20Line%20Vinegar%20Doser%20-%20remix%20of%20DrainFlo%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the box and the pump-mount lid (STL and STEP), unchanged from the original.
- `source/upstream/` - the original DrainFlo repository at commit `be93ab7e`: CAD under `cad/`, the Home Assistant package under `homeassistant/`, ESPHome configurations under `esphome/`, documentation under `docs/`, pictures under `images/`, README and the MIT `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, and the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: criterion67 (Tech Home), DrainFlo - https://github.com/criterion67/drainflo (commit `be93ab7e`).

Based on DrainFlo by criterion67 (https://github.com/criterion67/drainflo), released under the MIT License (Copyright (c) 2026 criterion67). This guide is new text written for this remix; the print files are unchanged. The original author is not affiliated with this remix and does not endorse it. Shelly is a trademark of its owner and is named only to identify the compatible relay.

Licensed under the MIT License - see `LICENSE` (the upstream licence text, (c) 2026 criterion67 (Tech Home), also kept at `source/upstream/LICENSE`).

Changes in this repository: a new build guide and Bill of Material, and the print files collected in `print-files/`. The CAD, Home Assistant and ESPHome files are unchanged.
