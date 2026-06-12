---
id: nvim-navigation
aliases: []
tags: []
---
# Navigate between buffers

Those are buffers, not tabs. LazyVim shows them as tabs in the top bar (using bufferLine)

## Line navigation (normal mode)

| Key | Action |
|-----|--------|
| `w` / `b` | Next / previous **word** start |
| `e` / `ge` | Next / previous **word** end |
| `W` / `B` | Same, skip punctuation |
| `0` / `$` | Start / end of **line** |
| `^` / `g_` | First / last **non-whitespace** |
| `f{x}` / `F{x}` | Jump **to** next/previous `x` |
| `t{x}` / `T{x}` | Jump **until before** `x` |
| `;` / `,` | Repeat `f`/`t` forward/backward |

## Buffer navigation
- [[Copy entire file in Neovim]]

[[copy-entire-file-in-neovim|Copy entire file in Neovim]]



