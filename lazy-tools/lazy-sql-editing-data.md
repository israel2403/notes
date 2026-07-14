---
id: lazy-sql-editing-data
aliases:
  - LazySQL Data Editing
tags:
  - database
  - lazy-sql
  - sql
  - data-safety
---

# LazySQL — Creating, changing, and committing rows

Parent: [[lazy-sql]]

LazySQL stages row edits as SQL statements. The statements accumulate in a changes view so they can be reviewed, removed, copied, and executed as a batch.

## Create and modify rows

| Key | Action |
|---|---|
| `o` | Create a new row |
| `O` | Duplicate the selected row |
| `c` | Change the selected value/row |
| `C` | Set a value to empty or `NULL` |

After `C`, choose:

| Key | Value |
|---|---|
| `e` | Empty value |
| `n` | `NULL` |

Empty and `NULL` have different database semantics. An empty string is a value; `NULL` represents an absent or unknown value. Check the column’s type and constraints before choosing.

> [!warning] Duplicating rows
> `O` copies every value, including primary keys or other unique fields. Change those fields before execution or the database may reject the statement with a unique-constraint violation.

## Review and execute changes

1. Press `Ctrl-s` from the table to open the list of staged statements.
2. Inspect every generated query.
3. Press `d` on any statement that should be removed from the batch.
4. Optionally press `y` to copy a statement.
5. Press `Ctrl-s` in the changes view to execute the remaining statements.

| Context | Key | Action |
|---|---|---|
| Table | `Ctrl-s` | Open/review staged changes |
| Changes view | `d` | Remove the selected statement |
| Changes view | `y` | Copy the selected statement |
| Changes view | `Ctrl-s` | Execute the remaining statements |

## Safe operating checklist

- Confirm the active database and table.
- Check primary-key and unique-column values, especially after `O`.
- Distinguish deliberately between empty and `NULL`.
- Review the generated `INSERT`/`UPDATE` statements before execution.
- Remove accidental statements with `d`.
- For important data, execute a narrow change first and verify the resulting row.

See also: [[lazy-sql-table-view]], [[lazy-sql-query-editor]]

