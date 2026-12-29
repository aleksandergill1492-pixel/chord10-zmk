# Chord10 wireless split keyboard, option B

Two nice!nano V2 controllers, one per half, using ZMK BLE split.

## Physical wiring

Each switch connects between the assigned GPIO and GND. Internal pull-ups are enabled.
Do not connect switches to VCC. Both halves use the same GPIO sequence:

| Local switch | nice!nano nRF pin | Left button | Right button |
|---|---|---|---|
| 1 | P0.06 | 1 | 5 |
| 2 | P0.08 | 2 | 6 |
| 3 | P0.17 | 3 | 7 |
| 4 | P0.20 | 4 | 8 |
| 5 | P0.22 | 9 (Shift) | 10 (Backspace) |

Use one suitable 3.7V LiPo battery per controller, respecting polarity and charging specifications. Add a power switch for each half. Verify the pinout on your exact board.

## Build

1. Create a GitHub repository and upload the **contents** of this folder, including hidden `.github`.
2. In GitHub Actions, run **Build ZMK firmware** (or push a commit).
3. Download the build artifact. It should contain separate UF2 firmware images for `chord10_left` and `chord10_right`.
4. Double-tap RESET on each nice!nano to mount its bootloader drive; copy the matching UF2 to each half.
5. Power both halves, then pair the **left (central)** with the computer via Bluetooth. The right peripheral does not pair directly to the host.
6. If pairing fails after changing firmware, use the `settings_reset` UF2 on **both** controllers, then reflash their normal UF2 files.

## Key behavior

- Buttons 1–8 and their 28 two-key combos match the supplied Python map, including all five `N5` chords.
- Button 9 is a **held** Shift modifier, not a one-shot press.
- Button 10 is Backspace. Backspace hold-repeat depends on host OS key repeat settings, **not** the Python 350ms/60ms timing.
- The 80ms ZMK combo timeout is not identical to the Python chord-capture window. ZMK normally releases a combo when either button is released, not when all buttons are released.
- No chords are assigned to buttons 9 or 10.

## Caveat

This is a source configuration intended for ZMK's GitHub Actions build. Firmware has not been compiled or hardware-tested here. If you need the exact Python chord-state-machine semantics (especially hold/release and repeat), custom ZMK behavior code would be necessary.

## References

- https://zmk.dev/docs/development/hardware-integration/new-shield
- https://zmk.dev/docs/config/kscan
- https://zmk.dev/docs/config/combos
- https://zmk.dev/docs/features/split-keyboards
