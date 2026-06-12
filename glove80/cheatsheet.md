---
id: glove80-cheatsheet
aliases:
  - Glove80 Cheatsheet
tags:
  - keyboard
  - glove80
  - zmk
  - neovim
  - tmux
---

# Glove80 — Cheatsheet (built firmware)

This is the layout that was actually built and is in `~/projects/glove80-zmk-config/firmware/glove80.uf2`. See the config at `~/projects/glove80-zmk-config/config/glove80.keymap`.

Related: [[layout]] (design notes), [[backtick-tilde-fix]]

## Layers

| # | Name | Trigger | Purpose |
|---|---|---|---|
| 0 | DEFAULT | default | QWERTY + home-row mods |
| 1 | NAV | hold right inner SPACE | Vim arrows, Home/End, PgUp/PgDn, word jumps |
| 2 | SYM | hold right inner RET | brackets, operators, `=>`, `->`, `~` |
| 3 | SYS | hold center ESC (was LOWER) | tmux macros, media, BT, bootloader, sys_reset |
| 4 | MAGIC | Magic key (bottom-left corner) | RGB, BT, factory toggle |
| 5 | FACTORY_TEST | Magic layer → bottom-right | factory pattern |

## Home-row mods (GACS, Linux order)

Hold = modifier · Tap = letter · **Bilateral**: modifier only fires when a key on the opposite hand or thumb is pressed.

- **Left**:  `A`=LGUI · `S`=LALT · `D`=LCTRL · `F`=LSHIFT
- **Right**: `J`=RSHIFT · `K`=RCTRL · `L`=RALT · `;`=RGUI

Timing: tapping-term 220ms, quick-tap 175ms, require-prior-idle 125ms, flavor `tap-preferred`.

## Combos

- `j + k` → `Esc`
- `w + q` → `:wq<CR>`

Both only active on the DEFAULT layer, with a 125–150ms prior-idle guard so they don't misfire during fast typing.

## DEFAULT layer — bottom thumb row (from outside in)

Left thumb: `LSHFT` · `LCTRL` · `ESC/SYS` (hold = SYS) · | · `LGUI` · `RCTRL` · `RSHFT`
Left inner:  `BSPC` · `DEL` · `LALT`
Right inner: `RALT` · `RET/SYM` (hold = SYM) · `SPACE/NAV` (hold = NAV)

## NAV layer (hold right inner SPACE)

Right hand:

- `u i o p` row: `Home · PgDn · PgUp · End`
- `h j k l` row: `← ↓ ↑ →`
- `n m , .` row: `Ctrl-← · Ctrl-↓ · Ctrl-↑ · Ctrl-→` (word jumps)
- `;` → `Del`

Left hand (while NAV is held) is reserved for plain mods `LGUI LALT LCTRL LSHFT` on the home row so you can still chord with the nav arrows.

## SYM layer (hold right inner RET)

Left hand:

- Row 3: `! @ # $ %`
- Row 4: `` ` `` · `{` · `(` · `[` · `|`
- Row 5:  `    · `}` · `)` · `]` · `<`

Right hand:

- Row 3: `^ & * ( ) ~`
- Row 4: `- = + =>  -> \`
- Row 5: `_ : ; " '`

Dedicated duplicates for `` ` `` and `~` so you never fight the OS layout again.

## SYS layer (hold center ESC)

Left hand (tmux):

- `Q` = tmux prefix (`Ctrl-B`)
- `W` = tmux new window (`Ctrl-B c`)
- `E` = tmux prev window (`Ctrl-B p`)
- `R` = tmux next window (`Ctrl-B n`)
- `A` = tmux zoom (`Ctrl-B z`)
- `S` = tmux split vertical (`Ctrl-B "`)
- `D` = tmux split horizontal (`Ctrl-B %`)

Right hand (media / system):

- Row 3: `VOL-` · `Mute` · `VOL+` · `BRI-` · `BRI+`
- Row 4: `Prev` · `Play/Pause` · `Next` · `CapsLock`
- Row 5: BT profiles `BT0 BT1 BT2 BT3 BT_CLR`
- Row 6: `OUT_USB` · `OUT_BLE` · `bootloader`
- Bottom-left corner: `sys_reset`
- Center thumb tap on SYS returns to DEFAULT (via `&to DEFAULT`)

## Tilde / grave

- Top-left corner key is `&kp GRAVE` → tap `` ` ``, `Shift +` → `~`.
- If `Shift + ~` doesn't type `~`, the OS keymap is not US. Fix:

```bash path=null start=null
sudo localectl set-keymap us                 # TTY
setxkbmap us                                 # Wayland one-shot
```

Hyprland (persistent):

```conf path=null start=null
input {
    kb_layout = us
}
```

Verify:

```bash path=null start=null
showkey -a   # press key then Shift+key; expect 0x60 and 0x7e
```

The SYM layer also has dedicated `` ` `` and `~` keys as backup.

## Flashing (do this once per half)

1. Unplug USB and turn **both** halves off.
2. Reset one half into bootloader: double-tap the reset button (the physical button on the top edge of the half) within about a second.
3. A USB mass storage device named `GLV80LHBOOT` (or `GLV80RHBOOT`) will appear.
4. Copy `~/projects/glove80-zmk-config/firmware/glove80.uf2` onto it. It will auto-eject and reboot.
5. Repeat for the other half.

Command-line flash once the drive shows up:

```bash path=null start=null
UF2=~/projects/glove80-zmk-config/firmware/glove80.uf2
# after double-tap reset, the drive mounts somewhere under /run/media/$USER/
cp "$UF2" /run/media/$USER/GLV80LHBOOT/
sync
# then do the same for GLV80RHBOOT
```

## Sanity checks after flashing

- Type `` ` `` and Shift + `` ` `` → `~` works.
- Hold SPACE, press `h/j/k/l` → arrow keys; release SPACE, SPACE types a space.
- Hold RET, press `a` → `!`; `p` → `~`; `k` → `=`; `o` → `=>`; `y` → `^`.
- Hold center ESC, press `q` → Ctrl-B (nothing visible but next tmux key should work).
- Type fast: `asdf`, `jkl;` should produce letters, not modifiers.
- `j+k` tapped together → Esc.

## Rebuild / iterate

```bash path=null start=null
cd ~/projects/glove80-zmk-config
$EDITOR config/glove80.keymap
git add -A && git commit -m "tweak: ..."
git push
gh run watch $(gh run list --limit 1 --json databaseId -q '.[0].databaseId') --exit-status
gh run download -D firmware   # grabs newest artifact
```

## Next tuning ideas

- If HRM fires accidentally during fast typing: raise `tapping-term-ms` to 240 or `require-prior-idle-ms` to 150.
- If NAV feels sluggish when tap-typing space: drop `ltb.tapping-term-ms` to 180.
- Add `caps_word` behavior for one-shot CAPS (`CAPS_WORD` in ZMK behaviors).
- Add a MOUSE layer via `input-listener` / `zmk,mouse-tp` if desired.
