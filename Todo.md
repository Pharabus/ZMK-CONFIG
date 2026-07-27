# Keymap Todo

Ergonomics and usability improvements for `config/corne.keymap`, to work through one at a time.

## 1. Fix Ctrl/Shift/Tab stacked on the same finger

`TAB`, `LCTRL`, and `LSHFT` all sit in column 0 (left pinky) on every layer.
This makes Shift+Tab, Ctrl+Tab, and Ctrl+Shift+X awkward or impossible, since two of the three keys needed are on the same finger.
There is also no right-hand Shift, so left-hand keys can never be shifted comfortably.

Proposed fix: swap `ESC` (bottom-right corner) for `RSHFT`.
Relocate `ESC` to the Lower or Raise layer (both have free `trans` slots), or bind it as a tap-Ctrl-for-Esc mod-morph.

- [ ] Not started

## 2. Move Backspace off a pinky top-row reach

`BSPC` is a very high-frequency key sitting in the outer column, top row, right pinky.

Proposed fix: add a combo (e.g. `J`+`K`) that fires Backspace, without giving up a layer slot or thumb key.

- [ ] Not started

## 3. Consider home row mods

Move Ctrl/Shift/GUI/Alt onto mod-tap home row keys (e.g. `A`/`S`/`D`/`F` and mirrored on the right hand) instead of dedicated keys.
Spreads modifier use across all fingers instead of the pinkies, and incidentally fixes #1.
Bigger change: requires tap-term tuning and an adjustment period.

- [ ] Not started

## 4. Move BT/destructive actions off Lower onto a dedicated Adjust layer

`LCTRL` on Base and `BT_CLR` on Lower share the same physical key (row2/col0).
ZMK resolves a keypress by whichever layer is active at the moment of the press, so pressing Lower before Ctrl sends `BT_CLR` (clearing a Bluetooth bond) instead of Ctrl.
This is especially likely when chording Ctrl+Shift+Arrow (e.g. Ctrl+Shift+Right for tab-switching in kitty), since it requires holding Lower for the arrow key at the same time as Ctrl.

Proposed fix: introduce a tri-layer Adjust layer, entered only by holding Lower and Raise together.
Move `BT_CLR`, `BT_SEL`, and other rare/destructive actions there, off the Lower layer entirely, so a mistimed single-layer chord can never trigger them.

- [ ] Not started
