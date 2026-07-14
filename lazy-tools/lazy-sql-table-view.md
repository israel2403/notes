---
id: lazy-sql-table-view
aliases:
  - LazySQL Table View
tags:
  - database
  - lazy-sql
  - json
---

# LazySQL — Browsing and inspecting table data

Parent: [[lazy-sql]]

## Inspect values as JSON

| Key | Action |
|---|---|
| `Z` | Show the selected row as JSON |
| `z` | Show the selected cell as JSON |
| `y` | Copy the selected cell or displayed JSON |

The cell JSON view is useful for actual JSON columns, but ordinary scalar cells can also be displayed through it.

## Work with wide tables

Shrinking the font creates more columns at the cost of readability. LazySQL offers two better options:

| Key | Action |
|---|---|
| `S` | Hide/show the main sidebar to reclaim horizontal room |
| `s` | Toggle/focus the row sidebar |

The row sidebar displays the current record vertically, one field per line. This is usually the best way to inspect a wide table: keep moving between rows in the main grid, then use `s` to inspect all columns for the selected row.

Inside the vertical view, use `G` for the bottom and `gg` for the top.

## Move through the grid

| Key | Action |
|---|---|
| `h` / `l` | Move left / right |
| `j` / `k` | Move down / up |
| `w` / `b` | Move forward / backward by a wider Vim-style motion |
| `0` | Beginning of the row |
| `$` | End of the row |

## Sort by the selected column

| Key | Action |
|---|---|
| `J` | Sort descending |
| `K` | Sort ascending |

Sorting is driven by the currently selected column. Before pressing `J` or `K`, confirm that the cursor is on the intended field.

See also: [[lazy-sql-navigation]], [[lazy-sql-editing-data]]

