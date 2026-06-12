---
id: nvim-text-editing
aliases: []
tags: []
---

# Nvim Text Editing

## Operators + Motions = Actions

Vim's core: combine an **operator** with a **motion**.

| Operator | Action |
|----------|--------|
| `d` | delete |
| `y` | yank (copy) |
| `c` | change (delete + insert) |
| `v` | visual select |
| `g~` | swap case |
| `gu` | lowercase |
| `gU` | uppercase |
| `<` / `>` | indent left/right |
| `=` | format / re-indent |

### Motions

| Motion | Action |
|--------|--------|
| `w` / `b` | next/previous word start |
| `e` / `ge` | next/previous word end |
| `W` / `B` | same, WORD (non-blank) |
| `0` / `$` | start/end of line |
| `^` / `g_` | first/last non-blank on line |
| `f{char}` / `F{char}` | find next/prev `{char}` on line |
| `t{char}` / `T{char}` | until next/prev `{char}` |
| `;` / `,` | repeat last f/F/t/T forward/back |
| `{` / `}` | previous/next paragraph |
| `G` / `gg` | go to line / first line |

### Text Objects

`{operator}{a|i}{object}` — `a` = around, `i` = inner

| Object | `i` (inner) | `a` (around) |
|--------|-------------|--------------|
| word | `iw` | `aw` |
| WORD | `iW` | `aW` |
| parens | `i(` or `ib` | `a(` or `ab` |
| brackets | `i[` | `a[` |
| braces | `i{` or `iB` | `a{` or `aB` |
| quotes | `i"`, `i'`, `` i` `` | `a"`, `a'`, `` a` `` |
| angle | `i<` | `a<` |
| tag | `it` | `at` |
| sentence | `is` | `as` |
| paragraph | `ip` | `ap` |

### Examples

`ciw` → change inner word
`di(` → delete inside parens (keeps parens)
`da(` → delete around parens (removes parens too)
`yit` → yank inner tag
`ca"` → change around double quotes
`gUiw` → uppercase word
`=G` → auto-format to end of file

### Selecting 3-functions from 03-functions

Given text `03-functions`, to select and delete `3-functions` (keep `0`):

1. Place cursor on the word
2. `f3` — jump to character `3`
3. `d$` — delete from cursor to end of line
   — or `D` (same as `d$`)
   — or `de` to delete to end of word

In visual mode:
1. `f3` — jump to `3`
2. `v` — start visual selection
3. `e` — extend to end of word
4. `d` — delete selection

## Surround (nvim-surround plugin)

Plugin: https://github.com/kylechui/nvim-surround

### Add surround

`ys{motion}{char}`

| Command | Result |
|---------|--------|
| `ysiw)` | `word` → `(word)` |
| `ysiw]` | `word` → `[word]` |
| `ysiw}` | `word` → `{ word }` |
| `ysiw"` | `word` → `"word"` |
| `yss)` | surround whole line: `line` → `(line)` |
| `S)` | (visual mode) surround selection: `a + b` → `(a + b)` |
| `S(` | (visual) with space: `a + b` → `( a + b )` |

### Delete surround

`ds{char}`

| Command | Result |
|---------|--------|
| `ds(` | `(word)` → `word` |
| `ds"` | `"word"` → `word` |
| `dst` | `<tag>word</tag>` → `word` |

### Change surround

`cs{old}{new}`

| Command | Result |
|---------|--------|
| `cs('` | `(word)` → `'word'` |
| `cs"]` | `"word"` → `[word]` |
| `cs(<q>` | `(word)` → `<q>word</q>` |

### Function call shortcut

`ysiwf` → `word` → `word()` or `(word)` depending on config.
In your setup use `ysiw)` for `(word)`.

### Surround lines with `{}` (or any delimiter)

**Single line:**
`yss}` → `line` → `{ line }`

**Multiple lines (visual line mode):**
1. `V` — start visual line mode
2. `j` / `k` — extend over the lines
3. `S}` or `S{` — wraps the whole block with `{` and `}` on separate lines

Example:
```
// Before (Vjj selects these 3 lines, then S})
foo()
bar()
baz()

// After
{
foo()
bar()
baz()
}
```

## Add Missing Properties (LSP code action)

TypeScript's "Add missing properties" only fills **one level** at a time.

| Key | Action |
|-----|--------|
| `<leader>ca` | **Smart**: if "Add missing" is available, applies recursively; otherwise shows the normal menu |
| `<C-.>` | Open code actions menu (always the normal menu) |

### Example

```ts
const player: AudioPlayer = {}  // cursor here → <leader>ca
```

Result (fills all levels recursively, not just first):
```ts
const player: AudioPlayer = {
  audioVolume: 0,
  songDuration: 0,
  song: '',
  details: { author: '', year: 0 },  // nested too
}
```

### How it works

1. Checks if "Add missing properties" is in the code actions at cursor
2. If yes: applies it, then scans the buffer for `: undefined` and keeps filling until none remain
3. If no: falls through to the normal code action picker

## Combining Operators and Text Objects

`dap` → delete around paragraph
`cip` → change inner paragraph (delete + insert)
`yap` → yank around paragraph (includes trailing blank line)
`daB` → delete around braces (including braces)
`ci(` → change inside parentheses
`ca(` → change around parentheses (includes parens)
