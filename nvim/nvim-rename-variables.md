---
id: nvim-rename-variables
aliases: []
tags: []
---

# Renaming Variables in Nvim

## LSP Rename (smart, understands scope)

`<leader>rn` → renames the symbol under the cursor using LSP.

- Knows scope (won't rename unrelated variables with the same name)
- [ ] Updates imports and references across all files in the project
- Works best for local/exported symbols

Example: cursor on `userName` → `<leader>rn` → type `fullName` → Enter → all references updated.

## Search and Replace with grug-far (project-wide)

`<leader>sr` → opens grug-far UI for search & replace across files.

- Shows results in a buffer; preview changes before applying
- Supports regex, file filters, case sensitivity
- Can replace across the whole project or only in certain file types

## Native Vim Substitution

### Current line
```
:s/oldName/newName
```

### Whole file
```
:%s/oldName/newName/g
```

### With confirmation
```
:%s/oldName/newName/gc
```
`y` = yes, `n` = no, `a` = all, `q` = quit

### With flags
- `g` — global (all occurrences on line)
- `c` — confirm each
- `i` — case insensitive
- `I` — case sensitive (override ignorecase)

## cgn + Dot Repeat (quick local rename)

1. Place cursor on the variable
2. `*` — search for the word under cursor (forward)
3. `cgn` — change the next match
4. Type the new name → `<Esc>`
5. `.` — repeat for the next match
6. Repeat `.` until done

This is the fastest way to rename a local variable.
`#cgn` works backward (search previous).

## Quickfix List (`:cdo` / `:cfdo`)

1. `:vimgrep /oldName/ **/*.ts` — populate quickfix
2. `:cdo s/oldName/newName/g | update` — replace and save
3. Or `:cfdo s/oldName/newName/g | update` — per file (faster)

## Telescope / Snacks Picker

1. `<leader>sg` (or `:Telescope live_grep` / `:Snacks picker grep`)
2. Search for `oldName`
3. Open results in quickfix with `<C-q>` or `<C-o>`
4. `:cdo s/oldName/newName/g | update`

## Cheatsheet

| Key / Command | What it does | Scope |
|---|---|---|
| `<leader>rn` | LSP rename | project (smart) |
| `<leader>sr` | grug-far UI | project (visual) |
| `:%s/old/new/g` | substitute | whole file |
| `:s/old/new/g` | substitute | current line |
| `* cgn new <Esc> .` | cgn + dot repeat | local (incremental) |
| `:cdo s/old/new/g \| update` | quickfix replace | search results |

## Pro tips

- Use `<leader>rn` for smart LSP-aware renames
- Use `*cgn` then `.` for fast local renames without typing the full command
- Use `<leader>sr` for project-wide changes with preview
- Use `:%s/old/new/gc` when you want to review each change
