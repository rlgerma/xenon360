# Multi-device wired support (untested)

Branch: `multi-wired-controllers` (PR #1). Written on Linux, **not yet compiled or run on macOS**.

## Why

Clone Hero with two wired Xbox 360 controllers didn't work: only the first matching USB device was opened, and keyboard mode sends the same fixed keys for every controller.

## What changed (`xenon360.c`)

- New `run_wired()` opens and claims up to 4 matching wired controllers (`MAX_WIRED`).
- One async libusb transfer per controller (`wired_cb`), all on a single event loop.
- Gamepad mode (`-g`): one virtual gamepad per controller via `vhid_create_slot(i)`, named "Xenon360 Virtual Guitar Slot N".
- Keyboard mode: keys are shared, so only controller 1 types. A warning is printed if more are detected.
- `main()` now calls `run_wired()` after detecting a wired device. Wireless receiver handling is unchanged.

## Build and test (macOS, Apple Silicon, Xcode CLT)

```sh
git fetch && git checkout multi-wired-controllers
make              # builds ./xenon360
make test         # existing wireless tests, checks for regressions
```

Plug in both controllers, then:

```sh
./xenon360 -v     # keyboard mode: warning shown, only controller 1 types
./xenon360 -g -v  # gamepad mode: two virtual gamepads, Slot 1 and Slot 2
```

Expected output:
- Two "Detecte : ... -> manette N" lines, then "Connecte (2 manettes)".
- With `-g`: "Gamepad virtuel cree" for Slot 1 and Slot 2; verbose mode prints state changes from either controller.

In Clone Hero: Settings > Controls, add each virtual guitar as a separate device for its own player.

## Requirements and troubleshooting

- Two players need `-g`, which requires SIP and AMFI disabled (see README).
- Keyboard mode needs the Accessibility permission for Terminal.
- `claim_interface` failure: unplug and replug, or quit any other running Xenon360 instance.
- Menu-bar app: `make app && open Xenon360.app`.
