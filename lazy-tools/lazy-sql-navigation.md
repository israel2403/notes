---
id: lazy-sql-navigation
aliases:
  - LazySQL Navigation
tags:
  - database
  - lazy-sql
  - navigation
---

# LazySQL — Connections, navigation, and tabs

Parent: [[lazy-sql]]

## Connect and explore the schema

From the home view, press `c` to select a saved database connection.

The left pane is the schema tree:

| Key | Action |
|---|---|
| `e` or `Enter` | Expand the selected item |
| `j` / `k` | Move down / up |
| `G` | Jump to the bottom |
| `gg` | Jump to the top |
| `/` | Search the tree |
| `n` / `p` | Next / previous search result |
| `c` | Collapse the tree |
| `R` | Refresh the tree |

Press `Ctrl-p` from anywhere to search for a table directly. This is faster than returning to the tree when the table name is already known.

## Move between panes

| Key | Action |
|---|---|
| `H` | Focus the pane on the left |
| `L` | Focus the pane on the right |

These uppercase keys move between major UI panes; lowercase Vim motions generally move inside the currently focused pane.

## Manage open tabs

| Key | Action |
|---|---|
| `[` / `]` | Previous / next tab |
| `{` | First tab |
| `}` | Last tab |
| `Esc`, then `X` | Leave the active editor/control and close its tab |

## Practical choice

- **Exploring an unfamiliar database:** use the tree, expanding only relevant branches.
- **Opening a known table:** use `Ctrl-p`.
- **Many tables already open:** use `[` and `]`; use `{` and `}` for the endpoints.

