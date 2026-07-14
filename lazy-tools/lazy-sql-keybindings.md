---
id: lazy-sql-keybindings
aliases:
  - LazySQL Keybindings
  - LazySQL Cheatsheet
tags:
  - database
  - lazy-sql
  - cheatsheet
  - vim
---

# LazySQL — Keybinding cheatsheet

Parent: [[lazy-sql]]

> [!important]
> Keys are context-sensitive and case-sensitive. Press `?` anywhere for the installed version’s complete, searchable keymap.

## Global and panes

| Key | Action |
|---|---|
| `?` | Open searchable keymap help |
| `Ctrl-p` | Search tables globally |
| `H` / `L` | Focus left / right pane |

## Tree view

| Key | Action |
|---|---|
| `c` | Connect from home; collapse in tree context |
| `e` or `Enter` | Expand/open |
| `j` / `k` | Down / up |
| `G` / `gg` | Bottom / top |
| `/` | Search |
| `n` / `p` | Next / previous match |
| `R` | Refresh |

## Tabs

| Key | Action |
|---|---|
| `[` / `]` | Previous / next tab |
| `{` / `}` | First / last tab |
| `Esc`, `X` | Exit current control, then close tab |

## SQL editor

| Key | Action |
|---|---|
| `Ctrl-e` | Open/return to editor |
| `Ctrl-r` | Run query |
| `Ctrl-Space` | Edit in Neovim |

## Table navigation and inspection

| Key | Action |
|---|---|
| `h` / `j` / `k` / `l` | Left / down / up / right |
| `w` / `b` | Forward / backward |
| `0` / `$` | Beginning / end |
| `G` / `gg` | Bottom / top |
| `S` | Hide/show main sidebar |
| `s` | Toggle/focus vertical row sidebar |
| `Z` | Selected row as JSON |
| `z` | Selected cell as JSON |
| `y` | Copy selected cell or JSON |
| `J` / `K` | Sort descending / ascending |

## Editing and staged changes

| Key | Action |
|---|---|
| `o` | New row |
| `O` | Duplicate row |
| `c` | Change selected data |
| `C` | Choose empty or `NULL` |
| `e` / `n` | Select empty / `NULL` after `C` |
| `Ctrl-s` | Open changes; execute when already in changes view |
| `d` | Remove selected staged query |
| `y` | Copy selected staged query |

## Related detail

- [[lazy-sql-navigation]]
- [[lazy-sql-query-editor]]
- [[lazy-sql-table-view]]
- [[lazy-sql-editing-data]]
