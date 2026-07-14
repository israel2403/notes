---
id: lazy-sql
aliases:
  - LazySQL
  - Lazy SQL
tags:
  - database
  - sql
  - terminal
  - tui
  - vim
---

# LazySQL

LazySQL is a minimal terminal database client with Vim-style keybindings. It is a strong fit when the job is mostly browsing tables, inspecting records, making small data changes, and occasionally running SQL without leaving the terminal.

> [!tip] Built-in reference
> Press `?` anywhere to open the complete keymap. The help view is searchable and is the source of truth if a shortcut differs between versions or contexts.

## Mental model

LazySQL is easiest to learn as four areas:

1. **Home/tree view** — connect to a database and discover tables.
2. **Table tabs** — browse, sort, inspect, and edit rows.
3. **SQL editor** — write and run ad hoc queries.
4. **Changes view** — review generated statements before executing them.

## Notes

- [[lazy-sql-navigation|Connections, tree navigation, and tabs]]
- [[lazy-sql-query-editor|SQL editor and Neovim workflow]]
- [[lazy-sql-table-view|Browsing and inspecting table data]]
- [[lazy-sql-editing-data|Creating, changing, and committing rows]]
- [[lazy-sql-keybindings|Keybinding cheatsheet]]

## Fast workflow

1. Press `c` from the home view and choose a saved connection.
2. Find a table in the tree with `/`, or press `Ctrl-p` to search tables globally.
3. Open the table with `Enter`.
4. Inspect wide records with the `s` sidebar or inspect a row as JSON with `Z`.
5. Make edits with `o`, `O`, `c`, or `C`.
6. Press `Ctrl-s` to review the queued SQL.
7. Remove unwanted statements with `d`, then press `Ctrl-s` again to execute the remainder.

## Senior usage guidance

- Treat table edits as a **reviewable batch**, not as immediate mutations. Always inspect the changes view before execution.
- Duplicate rows with `O` only after identifying primary keys and unique columns; change those values before committing.
- Prefer the row sidebar over shrinking the terminal font when a table is wide.
- Use `Ctrl-p` for known table names and the tree view when exploring an unfamiliar schema.
- Use the built-in editor for short queries and `Ctrl-Space` for multi-line or complicated SQL.
- LazySQL is intentionally minimal. The transcript identifies editor autocomplete as its main missing feature compared with DataGrip.

## Caveats from the transcript

- Shortcuts are context-sensitive. For example, `c` collapses the tree but changes a selected row in a table.
- The transcript says “`G` to the top” in places. This note records the Vim-consistent interpretation: `G` goes to the bottom and `gg` goes to the top. Confirm with `?` in the installed version.
- Letter case matters: `z` and `Z`, `o` and `O`, and `c` and `C` perform different actions.

