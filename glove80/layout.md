---
id: glove80-layout
aliases:
  - Glove80 Layout
  - Glove80 Shortcuts
tags:
  - keyboard
  - glove80
  - zmk
  - ergonomics
  - neovim
  - tmux
  - qutebrowser
---

# Glove80 Layout — Neovim / tmux / qutebrowser

A ZMK-based layout for the **MoErgo Glove80** tuned for a backend / Neovim workflow. Includes a fix for the `` ` `` / `~` problem, home-row mods, Vim-style navigation, a coding layer, a tmux / system layer, combos, and thumb layer-taps.

Related: [[backtick-tilde-fix]] · [[zmk-build]]

## TL;DR

- Fix `~`: use `&kp GRAVE` in ZMK and make sure the host keymap is **US** (`localectl set-keymap us`). `~` is produced by **Shift + ` ** — ZMK sends the US keycode, the OS decides the glyph.
- Home-row mods on both hands (Ctrl/Alt/Gui/Shift on hold, letter on tap).
- 4 layers: **Base**, **Nav** (Vim), **Sym** (coding), **Sys** (tmux + media).
- Thumbs hold layers, tap Space / Enter / Tab.
- Combo `j+k` → `ESC`.

## Fix the `~` / `` ` `` issue

### Symptom
The physical key where `~` is printed only produces `` ` ``; pressing `Shift + key` does not produce `~`.

### Root cause
In ZMK, the key must be bound to the **grave** keycode:

```dts path=null start=null
&kp GRAVE   // tap = ` · Shift + tap = ~
```

`~` is not a standalone keycode — it's `Shift + GRAVE`. If your host OS keymap is not US, the OS will remap what the keyboard sends and the glyph ends up elsewhere (or disappears).

### Fix on Arch / Omarchy

TTY / console:

```bash path=null start=null
sudo localectl set-keymap us
```

Wayland (Hyprland / Omarchy):

```bash path=null start=null
setxkbmap us
```

Persist in Hyprland (`~/.config/hypr/hyprland.conf`):

```conf path=null start=null
input {
    kb_layout = us
}
```

### Verification

- Tap the key → `` ` ``
- Shift + tap → `~`
- In a terminal: `showkey -a` and press the keys; you should see `` ` `` (0x60) and `~` (0x7e).

## ZMK firmware — build & flash

Arch prerequisites:

```bash path=null start=null
sudo pacman -S --needed git cmake ninja python-pip
pip install --user west
```

Clone + init + update:

```bash path=null start=null
git clone https://github.com/zmkfirmware/zmk
cd zmk
west init -l app/
west update
```

Build Glove80 firmware (left + right halves):

```bash path=null start=null
west build -s app -b nice_nano_v2 -- -DSHIELD=glove80_lh
west build -s app -b nice_nano_v2 -- -DSHIELD=glove80_rh
```

Flash: put each half in bootloader (double-tap reset) and copy `build/zephyr/zmk.uf2` to the mounted mass-storage device.

## Layer map

| Layer | Name | Trigger | Purpose |
|---|---|---|---|
| 0 | Base | default | Typing + home-row mods |
| 1 | Nav | hold Space | Vim arrows, Home/End/PgUp/PgDn |
| 2 | Sym | hold Enter | Brackets, operators, shell symbols |
| 3 | Sys | hold Tab | tmux, media, Bluetooth, bootloader |

## Layer 0 — Base (home-row mods)

Hold = modifier · Tap = letter.

```dts path=null start=null
/* LEFT HAND row 2 */
&mt LCTRL A   &mt LALT S   &mt LGUI D   &mt LSHIFT F   &kp G

/* RIGHT HAND row 2 */
&kp H   &mt RSHIFT J   &mt RGUI K   &mt RALT L   &mt RCTRL SEMI

/* Top-left corner key — fixes ` / ~ */
&kp GRAVE
```

Bonus remaps for Neovim:

- `Caps Lock` → `ESC` (`&kp ESC` on the CapsLock position, or at the OS level).
- Right `Alt` acts as a quick macro key on layer 2.

## Layer 1 — Navigation (Vim-style)

Activated by holding the left thumb Space (`&lt 1 SPACE`).

```dts path=null start=null
&kp ESC   &kp LEFT   &kp DOWN   &kp UP   &kp RIGHT
&kp HOME  &kp PG_DN  &kp PG_UP  &kp END  &kp DEL
```

Bindings:

- `h j k l` → `← ↓ ↑ →`
- `y / o` → `Home / End`
- `u / i` → `PgUp / PgDn`
- `;` → `Delete`

## Layer 2 — Coding / symbols

Activated by holding right thumb Enter (`&lt 2 RET`).

```dts path=null start=null
&kp LBRC   &kp RBRC   &kp LPAR   &kp RPAR   &kp PIPE
&kp LT     &kp GT     &kp EQUAL  &kp MINUS  &kp PLUS
&kp DLLR   &kp AT     &kp HASH   &kp PRCNT  &kp CARET
```

Useful extras:

- `a` → `&` , `s` → `*` , `d` → `\` , `f` → `/` , `g` → `_`
- Arrow macros for JS/TS/Java lambdas:

```dts path=null start=null
arrow_fat: arrow_fat {
    compatible = "zmk,behavior-macro";
    label = "ARROW_FAT";
    #binding-cells = <0>;
    bindings = <&kp EQUAL &kp GT>;   // =>
};

arrow_thin: arrow_thin {
    compatible = "zmk,behavior-macro";
    label = "ARROW_THIN";
    #binding-cells = <0>;
    bindings = <&kp MINUS &kp GT>;   // ->
};
```

## Layer 3 — tmux / system

Activated by holding the ring-finger thumb Tab (`&lt 3 TAB`).

```dts path=null start=null
&tmux_prefix  &kp ENTER   &kp TAB   &kp ESC

&tmux_prev    &tmux_next  &tmux_split_h  &tmux_split_v  &tmux_zoom

&bt BT_CLR    &bt BT_SEL 0  &bt BT_SEL 1  &bt BT_SEL 2  &sys_reset
```

Macros:

```dts path=null start=null
tmux_prefix: tmux_prefix {
    compatible = "zmk,behavior-macro";
    label = "TMUX_PREFIX";
    #binding-cells = <0>;
    bindings = <&kp LC(B)>;
};

tmux_prev: tmux_prev {
    compatible = "zmk,behavior-macro";
    label = "TMUX_PREV";
    #binding-cells = <0>;
    bindings = <&kp LC(B) &kp P>;
};

tmux_next: tmux_next {
    compatible = "zmk,behavior-macro";
    label = "TMUX_NEXT";
    #binding-cells = <0>;
    bindings = <&kp LC(B) &kp N>;
};

tmux_split_h: tmux_split_h {
    compatible = "zmk,behavior-macro";
    label = "TMUX_SPLIT_H";
    #binding-cells = <0>;
    bindings = <&kp LC(B) &kp PRCNT>;   // Ctrl-b %
};

tmux_split_v: tmux_split_v {
    compatible = "zmk,behavior-macro";
    label = "TMUX_SPLIT_V";
    #binding-cells = <0>;
    bindings = <&kp LC(B) &kp DQT>;     // Ctrl-b "
};

tmux_zoom: tmux_zoom {
    compatible = "zmk,behavior-macro";
    label = "TMUX_ZOOM";
    #binding-cells = <0>;
    bindings = <&kp LC(B) &kp Z>;
};
```

## Combos

```dts path=null start=null
combos {
    compatible = "zmk,combos";

    combo_esc {
        timeout-ms = <40>;
        key-positions = <J K>;   // left/right depending on side
        bindings = <&kp ESC>;
    };

    combo_wq {
        timeout-ms = <50>;
        key-positions = <W Q>;
        bindings = <&macro_wq>;
    };

    combo_dd {
        timeout-ms = <40>;
        key-positions = <D D_RIGHT>;
        bindings = <&kp D &kp D>;
    };
};
```

`macro_wq` for `:wq<CR>`:

```dts path=null start=null
macro_wq: macro_wq {
    compatible = "zmk,behavior-macro";
    label = "MACRO_WQ";
    #binding-cells = <0>;
    bindings = <&kp COLON &kp W &kp Q &kp RET>;
};
```

## Thumb cluster

```dts path=null start=null
&lt 1 SPACE     // hold → Nav layer ·   tap → Space
&lt 2 RET       // hold → Sym layer ·   tap → Enter
&lt 3 TAB       // hold → Sys layer ·   tap → Tab
&kp BSPC
&kp DEL
&kp LSHIFT
```

## Shortcut cheat-sheet

### Base

- Home row L: `A S D F` → `Ctrl Alt Gui Shift` (hold)
- Home row R: `J K L ;` → `Shift Gui Alt Ctrl` (hold)
- Corner key: `` ` `` / `~`
- Caps Lock → `Esc`

### Combos

- `j + k` → `Esc`
- `w + q` → `:wq<CR>`
- `d + d` → `dd`
- `y + y` → `yy`

### Navigation (hold Space)

- `h j k l` → arrows
- `y / o` → Home / End
- `u / i` → PgUp / PgDn
- `;` → Delete

### Symbols (hold Enter)

- `{ } ( ) |`
- `< > = - +`
- `$ @ # % ^`
- `=> ->` macros

### System (hold Tab)

- tmux: prefix, prev/next window, splits `% "`, zoom
- Bluetooth: `BT_CLR`, `BT_SEL 0/1/2`
- System: bootloader, reset

### Neovim power moves

- `Caps` → `Esc`
- `j+k` combo → `Esc` (redundant but faster for the right hand)
- `:wq` combo
- Symbol layer keeps hands anchored at home row

### qutebrowser layer ideas

- Nav layer doubles as scroll: `j/k`, `d/u`
- `f` hinting from base row
- Combo `g + h` → `gg` (top of page)

## Files to edit in your ZMK config

```
config/
├── glove80.keymap        # layout + behaviors
├── glove80.conf          # optional tweaks (e.g., sleep timeout)
└── west.yml              # zmk config manifest
```

## Next steps

- [ ] Fix OS layout (`localectl` / `setxkbmap`) and verify `~` works
- [ ] Fork the `zmk-config` template, drop the bindings above in
- [ ] Build left + right UF2s
- [ ] Flash and iterate
- [ ] Tune timeouts: `tapping-term-ms` for mods, `timeout-ms` for combos

## References

- Glove80 docs: https://docs.moergo.com/
- ZMK docs: https://zmk.dev/docs
- Home-row mods guide: https://precondition.github.io/home-row-mods
