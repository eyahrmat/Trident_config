# Agent Notes for Trident_config

Kalico (a Klipper fork) configuration for a Voron Trident with a single A4T
toolhead (Dragon ACE, Orbiter v2.5 with Smart Sensor, Nitehawk 36), Beacon, and
Panda Breath. The MadMax toolchanger was removed on branch `a4t`; its config
lives on in `madmax_orbiter`. The printer deploys this repository by Git pull, so every committed
change can reach the machine.

Full history, rationale, and failure shields live in the owner's shared memory
repository (`llmContext`, `projects/voron-trident.md`). Read it when available.
This file holds only the rules that must never be missed.

## Before editing

- Check the current branch, working-tree status, the active include graph, and
  saved `#*#` sections at the end of `printer.cfg`.
- Inspect the installed extra source on the printer host rather than adapting
  upstream examples.
- Pins, offsets, travel limits, and tuning values are machine- and
  branch-specific. Never copy them from old examples or other branches.

## Owner decisions — ask before changing

- The toolhead Nitehawk (`[mcu nhk]`) is the board formerly used as the
  toolchanger's T1, wired with the former T0 pin mapping.
- Beacon owns Klipper's probe commands; `PRINT_START` calibrates its Z offset by
  contact with the hot (150 C) nozzle.
- Keep classic `z_tilt`, not `z_tilt_ng`.
- X homes sensorless (StallGuard); its endstop switch is physically removed. Y
  keeps its physical switch. Bare `G28 Z` uses Beacon proximity, not contact.
- Ask before changing board mapping, homing behavior, probing ownership, or
  reintroducing a toolchanger.

## Known failures

- Orbiter v2.5 `rotation_distance: 4.69` already includes its reduction. Adding
  `gear_ratio: 7.5:1` caused severe over-extrusion.
- Later duplicate sections override earlier includes; an inline `[beacon]` in
  `printer.cfg` once overrode `beacon.cfg`. Saved `#*#` sections still parse
  when an include is commented out.
- In macros, read `printer.beacon.last_z_result`, not `printer.probe`.
- Klipper's config parser strips ` #` inline comments, which breaks Jinja
  `{# #}` comments inside macros and halts Klipper. Use `;` or no comment.
- Kalico add-ons (Beacon, `panda_breath`) must live in
  `klippy/extras/`, not `klippy/plugins/`; their relative imports fail there.
- Mainline MCU firmware fails on Kalico with an MCU protocol error. Before
  flashing any MCU, check whether it has Katapult (`flashtool.py -r`); a
  Katapult-layout image on a board without it will not boot. `tinyfan` has none.
  Confirm the resolved crystal and bootloader offset in the build config.
- CoreXY: an X move drives both motors, so `home_current` must match on both
  drivers. With only X reduced, Y dragged the gantry toward Y0 after the stall.
- Sensorless `driver_SGT` depends on homing speed and current. Retune after
  changing either, and pick a value biased away from an early stop, which
  silently sets a wrong X origin.
- `driver_SGT` must be validated with warm motors, not just cold. At SGT 1 cold
  homing repeated exactly, but after hard moves X homed late (motor skipped
  against the frame, origin ~0.6 mm off) and invalidated a `TEST_SPEED` run. SGT
  0 stayed exact. In `TEST_SPEED`, an equal shift on both CoreXY motors is an X
  shift, which sensorless homing can fake; check cold homing repeatability first.
- A temporary test configuration (such as the Beacon Contact accuracy test) must
  be reverted afterward; it once left contact homing and prefixed probe commands
  active.

## Done means physically verified

Local validation, commit, push, host installation of Klipper extras, MCU
flashing, Klipper restart, and visible behavior on the printer are separate
milestones. Report which ones actually happened. A pushed branch is not a
deployment, and a static patch check is not a printer fix.

As of 2026-12-08 the `a4t` single-toolhead config is written but not yet
verified on the printer: the toolhead Nitehawk's Kalico firmware, X travel to
300 with sensorless homing, the Beacon Y 22 offset, brush and prime-line
positions, PID, and a real print all need checking. `tinyfan` is still bypassed.
