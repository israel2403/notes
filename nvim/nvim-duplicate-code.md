# Duplicate Code in Neovim

## Duplicate a Line

| Command | Action |
|---------|--------|
| `yyp` | Duplicate line below |
| `yyP` | Duplicate line above |
| `Yp` | Same as `yyp` (if `Y` is mapped to `y$`) |
| `.` | Repeat the duplication (keep pressing `.`) |

**Explanation:** `yy` yanks the whole line, `p` pastes below, `P` pastes above.

## Duplicate Multiple Lines (Visual Mode)

1. `V` — start visual line mode
2. `jj` or `3j` — select lines
3. `y` — yank
4. `p` — paste below
5. `P` — paste above

Or in one go with `:t` (see below).

## Duplicate a Word or Arbitrary Text

| Command | Action |
|---------|--------|
| `yiw` | Yank inner word |
| `viwp` | Select word, yank, paste (overwrite) |
| `yip` | Yank inner paragraph |
| `yit` | Yank inner HTML tag content |

Then navigate to target and `p` / `P`.

## Duplicate a Block (using text objects)

```vim
yap   " yank around paragraph (includes trailing blank line)
yip   " yank inner paragraph (no trailing blank line)
yaB   " yank around braces { ... }
yiB   " yank inner braces
ya(   " yank around parentheses
yi(   " yank inside parentheses
```

## Duplicate with `:t` (Ex command — most powerful)

`:{range}t{address}` — copies `range` to line after `address`.

| Command | Action |
|---------|--------|
| `:t.` | Duplicate current line (same as `yyp`) |
| `:t5` | Copy current line below line 5 |
| `:t$` | Copy current line to end of file |
| `:t0` | Copy current line to top of file |
| `:3,5t.` | Copy lines 3-5 below current line |
| `:3,5t8` | Copy lines 3-5 below line 8 |
| `:3,5t$` | Copy lines 3-5 to end of file |
| `:'<,'>t.` | Copy visually selected lines below current line |
| `:.,+5t0` | Copy current line + next 5 lines to top |

**Note:** `:co` is an alias for `:t`. Both do the same thing.

### Practical examples

```vim
" Duplicate lines 10-15 below the cursor
:10,15t.

" Duplicate all matching lines to end of file
:g/error/t$

" Duplicate the whole file content (append to itself)
:%t$
```

## Duplicate Multiple Times

```vim
" Current line × 5 below
:for i in range(5) | t. | endfor

" Or with normal mode: yyp, then press . 4 times
```

## Duplicate and Modify (record macro)

1. `qq` — start recording to register `q`
2. `yyp` — duplicate line
3. Edit the duplicate
4. `q` — stop recording
5. `@q` — apply macro
6. `@@` — repeat last macro

## Duplicate Across Files

1. Yank in source: `yy` / visual + `y`
2. Switch buffer: `:bn` / `<C-^>` / `:e file`
3. Paste: `p` / `P`

Or with registers:
```vim
"ayy    " yank line into register a
:bn     " switch buffer
"ap     " paste from register a
```

## Key Takeaways

- `yyp` + `.` is the fastest for single lines
- `:t.` is the Ex equivalent
- Visual select + `:t.` for multiple lines
- `:g/pattern/t$` for bulk duplication by pattern
- Macros (`qq` + `yyp` + edit + `q` + `@q`) for repetitive multi-step duplication
