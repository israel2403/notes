# Neovim Commenting

## Built-in (Neovim native, no plugins needed)

|  Key | Mode | Action |
|-----|------|--------|
| `gcc` | normal | Toggle comment on current line |
| `gc` + motion | normal | Toggle comment over a motion (e.g. `gcj` = this + next line) |
| `gc` | visual | Toggle comment on selection |
| `gco` | normal | Add comment line **below** (LazyVim) |
| `gcO` | normal | Add comment line **above** (LazyVim) |

All are **toggles** — same key comments and uncomments.

## Examples

- `gcc` → comment/uncomment the current line
- `gc2j` or `gcjj` → comment/uncomment current + 2 lines down
- `gcG` → comment/uncomment from cursor to end of file
- `gcip` → comment/uncomment inside a paragraph
- Select text in visual mode, then `gc` → comment/uncomment selection
