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
- X and Y home on physical switches (X on `nhk:gpio13`, Y on `PC2`); sensorless
  X was abandoned on 2026-12-08 (see Known failures). Bare `G28 Z` uses Beacon
  proximity, not contact.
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
- Sensorless X on this gantry was unreliable and was replaced by a switch.
  `driver_SGT` homed cleanly cold but late once the motors were warm: the motor
  skipped against the frame and X origin was ~0.6 mm off, which also spoiled
  `TEST_SPEED` (an equal shift on both CoreXY motors looks like an X shift).
  Homing at higher run current also skipped. If it is ever retried: a CoreXY X
  move drives both motors, so `home_current` must match on both drivers, and
  `driver_SGT` must be validated with warm motors.
- `SAVE_CONFIG` refuses to save values that are also set in an included file
  (a PID calibration failed with "conflicts with included value"). Copy PID
  results into `toolhead.cfg` by hand.
- Klipper's `TEST_SPEED` compares MCU step counts after re-homing, so it is only
  as trustworthy as homing. Check homing repeatability first. An emergency stop
  leaves Klipper in shutdown until `FIRMWARE_RESTART`, which also reverts any
  live `SET_TMC_CURRENT`/`SET_TMC_FIELD` change.
- A temporary test configuration (such as the Beacon Contact accuracy test) must
  be reverted afterward; it once left contact homing and prefixed probe commands
  active.

## Done means physically verified

Local validation, commit, push, host installation of Klipper extras, MCU
flashing, Klipper restart, and visible behavior on the printer are separate
milestones. Report which ones actually happened. A pushed branch is not a
deployment, and a static patch check is not a printer fix.

## Measured motion limits (2026-12-11, A4T gantry)

- Y resonance is a single 47-49 Hz mode, independent of belts (it does not move
  with gantry or toolhead position), side panels, the table, and the toolhead.
  Frame braces raised it from 47.1 to 48.7 Hz, so it is partly frame flex.
  X resonates at ~71 Hz.
- Input shaper (saved): X MZV 75.0 Hz, Y MZV 50.8 Hz. `max_accel: 10000` comes from
  ringing-tower prints (below), above Kalico's conservative MZV suggestion
  (<= 7600). The XY motors (LDO-42STH48-2004MAH, 0.9 deg) held 20000 mm/s^2 in
  short tests.
- `max_velocity: 450`. X/Y at 0.8 A stay clean at 500 mm/s (including warm,
  15 rounds) and skip at 600. 1.2 A passed short 550 and 600 runs but skipped
  a 15-round run at 600, so higher current was not adopted.
- Residual Y ringing measured with the Beacon accelerometer after 100 mm moves:
  MZV 50.8 Hz leaves 27% of unshaped ringing at 7500 mm/s^2 (4-5 um peak), 36% at
  9000; ZV 50.0 Hz at 9000 leaves 45% (9 um peak). ZV only reduces corner
  rounding, so keep MZV. Kalico's suggested max accel (7600) is a conservative
  smoothing estimate; raising to ~9000 costs ~7 um ringing and ~0.16 mm
  rounding. Ringing towers (ASA,
  0.4 CHT) then looked clean at 120 mm/s from 5000 to 11000 and at 300 mm/s from
  7500 to 13500 mm/s^2, so the owner set `max_accel: 10000` (2026-12-12). 13500
  was not adopted: it has no long skip test.
- Belts were matched at ~120 Hz plucked on a 150 mm span; further tension does
  not raise the Y mode because belt stretch stiffness barely depends on tension.

## Max volumetric flow (owner-tested 2026-12-12, ASA at 265 C)

- 0.4 mm CHT nozzle: 45 mm^3/s. Standard 0.4 mm nozzle: 33 mm^3/s.
- Both figures already include margin; use them directly as the slicer's max
  volumetric speed. They apply to ASA at 265 C only.

## Calibration results (2026-12-13)

- Pressure advance, read by eye from pattern-print photos (about +/-0.005):
  0.040 falling to 0.023 as flow and acceleration rise. The table is in
  `llmContext`.
- Ringing tower at 300 mm/s, 10000-20000 mm/s^2, PA fixed at 0.03: no layer
  shifts seen, but the seam notch tore open from about 13000-15000. The cause is
  unknown; PA calibration did not point to PA. `max_accel` stays 10000.
- Beacon contact repeatability is poor: 14 um range over 10 taps after a nozzle
  wipe (26 um with ooze), against the 8 um default sample tolerance.
  `PROBE_ACCURACY` ignores `PROBE_METHOD=contact`; test with `PROBE`.
- Orca clamps acceleration to its machine limits. Check a calibration file's
  `SET_VELOCITY_LIMIT` lines before trusting a result above them.

## Status

As of 2026-12-12 the `a4t` config is deployed with matching MCU firmware. X and
Y home on switches (repeatable to 0.003 mm), and `TEST_SPEED` and resonance
tuning are done. The umbilical hangs from a badge retractor (it snagged at the
rear without it); 500 mm/s sweeps then lost no steps. The brush is on the bed
frame at the rear (moves with Z); wipe position was set by eye. Prints have run
on this config and Panda Breath heats. `PRINT_START` waits for the chamber only
to within 10 C of target. Not yet verified: prime-line Z height, the purge and
filament-park positions. `tinyfan` is still
bypassed. A restart of the Klipper service once left the main MCU in "Missed
scheduling of next digital out event"; `FIRMWARE_RESTART` cleared it.
