# Keymap Todo

Ergonomics and usability improvements for `config/corne.keymap`, to work through one at a time.

## 1. Fix Ctrl/Shift/Tab stacked on the same finger

`TAB`, `LCTRL`, and `LSHFT` all sit in column 0 (left pinky) on every layer.
This makes Shift+Tab and Ctrl+Shift+X (e.g. kitty's Ctrl+Shift+Right for tab-switching) awkward or impossible, since Ctrl and Shift are two different keys on the same finger.

Rejected fix: swap `ESC` (bottom-right corner) for `RSHFT`.
`ESC` and `'` share the same column (right pinky), so this would recreate the exact same same-finger problem for `Shift+'` (`"`), which is used constantly in neovim for register access (`"ayy`, `"+y`, `"0p`).

Implemented fix: `F` is now a mod-tap key (`&mt LSHFT F`), tap sends `F`, hold sends Shift.
The existing dedicated `LSHFT` key stays exactly as it was, unchanged, this only adds a second path to Shift, and is still required to type a capital `F` itself.
Deliberately left-hand only, not mirrored onto `J`, since `J` is vim's down-motion key and holding it for OS key-repeat (scrolling) would be silently swallowed by a mod-tap instead of repeating `j`.
With Ctrl on the left pinky and Shift available via left index (hold-F), both mods can come from one hand while the other hand hits the letter or arrow, fixing Shift+Tab and Ctrl+Shift+X without touching the `'`/`;` column at all.
Known remaining gap: plain Ctrl+Tab (no Shift) is still awkward, since Ctrl and Tab are both left pinky, that would need Ctrl to also move off the pinky (see #3).

- [x] Done

## 2. Move Backspace off a pinky top-row reach

`BSPC` is a very high-frequency key sitting in the outer column, top row, right pinky.

Proposed fix: add a combo (e.g. `J`+`K`) that fires Backspace, without giving up a layer slot or thumb key.

- [ ] Not started

## 3. Consider home row mods

Move Ctrl/Shift/GUI/Alt onto mod-tap home row keys (e.g. `A`/`S`/`D`/`F` and mirrored on the right hand) instead of dedicated keys.
Spreads modifier use across all fingers instead of the pinkies.
`F` already carries a Shift mod-tap from #1, this item would extend the same pattern to the rest of the home row and fix the remaining Ctrl+Tab same-finger gap noted in #1.
Bigger change: requires tap-term tuning and an adjustment period.

- [ ] Not started

## 4. Move BT/destructive actions off Lower onto a dedicated Adjust layer

`LCTRL` on Base and `BT_CLR` on Lower share the same physical key (row2/col0).
ZMK resolves a keypress by whichever layer is active at the moment of the press, so pressing Lower before Ctrl sends `BT_CLR` (clearing a Bluetooth bond) instead of Ctrl.
This is especially likely when chording Ctrl+Shift+Arrow (e.g. Ctrl+Shift+Right for tab-switching in kitty), since it requires holding Lower for the arrow key at the same time as Ctrl.

Implemented fix: added a `conditional_layers` tri-layer (`if-layers = <1 2>; then-layer = <3>;`), entered only by holding Lower and Raise together.
`BT_CLR` and `BT_SEL 0-4` moved to the new `adjust_layer`, off the Lower layer entirely (replaced with `&trans` there), so a mistimed single-layer chord can never trigger them.

- [x] Done
