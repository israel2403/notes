---
id: lazy-sql-query-editor
aliases:
  - LazySQL Query Editor
tags:
  - database
  - lazy-sql
  - sql
  - neovim
---

# LazySQL — SQL editor and Neovim workflow

Parent: [[lazy-sql]]

## Basic query loop

| Key | Action |
|---|---|
| `Ctrl-e` | Open or return to the SQL editor |
| `Ctrl-r` | Run the query |
| `Ctrl-Space` | Open the query in a full Neovim instance |

Typical flow:

1. Press `Ctrl-e`.
2. Write the SQL.
3. Press `Ctrl-r` to execute it.
4. Press `Ctrl-e` when you need to revise it.

For a complicated query, press `Ctrl-Space` and use full Neovim editing rather than fighting the compact embedded editor.

## When to use which interface

- Use the table view for routine inspection, sorting, and small row-level changes.
- Use the embedded editor for short filters or one-off queries.
- Use Neovim for joins, CTEs, nested queries, or any SQL that benefits from full editor motions.

## Known limitation

The transcript notes that the SQL editor does not provide autocomplete. This is the main capability the speaker misses from DataGrip. Keep schema names visible in the tree, or use the table search and schema browser as a lightweight substitute.

See also: [[lazy-sql-table-view]], [[lazy-sql-editing-data]]

