---
id: nvim-replace
aliases: []
tags: []
---

# Replacing Text in Nvim

## Character-level

| Command | Effect |
|---------|--------|
| `r{char}` | Replace one character under cursor with `{char}` |
| `R` | Enter Replace mode (overwrites like Insert) |
| `~` | Toggle case of character under cursor |
| `g~{motion}` | Toggle case of text covered by motion |
| `gu{motion}` | Lowercase |
| `gU{motion}` | Uppercase |
| `g~~` | Toggle case of current line |
| `gugu` | Lowercase current line |
| `gUgU` | Uppercase current line |

### Example: Replace mode
`R` then type freely — each typed character overwrites the existing one. Press `<Esc>` to exit.

## Change Operator (`c`)

`c{motion}` deletes text and enters Insert mode. Equivalent to `d{motion}` then `i`.

| Command | Effect |
|---------|--------|
| `cw` | Change to next word |
| `ciw` | Change inner word |
| `c$` or `C` | Change to end of line |
| `c0` | Change from start of line |
| `ci(` | Change inside parentheses |
| `ci"` | Change inside double quotes |
| `cit` | Change inside HTML/XML tag |
| `cc` | Change entire line |

Visual mode: select text then `c` to delete selection and insert.

## Substitution (`:s`)

### Syntax
```
:[range]s/{pattern}/{string}/[flags]
```

### Range
| Range | Scope |
|-------|-------|
| (none) | Current line only |
| `%` | Entire file |
| `.,+5` | Current line through 5 lines ahead |
| `'<,'>` | Visual selection (automatic) |
| `1,10` | Lines 1 through 10 |
| `1,$` | First line to last (same as `%`) |
| `/pattern/` | Next line matching `pattern` |
| `/pat1/,/pat2/` | Between matches |

### Flags
| Flag | Effect |
|------|--------|
| `g` | Replace all on the line (not just first) |
| `c` | Confirm each replacement |
| `i` | Case insensitive |
| `I` | Case sensitive (overrides `ignorecase`) |
| `n` | Count matches, don't replace |
| `p` | Print last affected line |
| `e` | Suppress error if no match |

### Examples
```
:s/foo/bar                Replace first 'foo' on current line
:s/foo/bar/g              Replace all 'foo' on current line
:%s/foo/bar/g             Replace all 'foo' in file
:%s/foo/bar/gc            Same, with confirmation
:%s/foo/bar/gi            Case insensitive
:'<,'>s/foo/bar/g         Replace in visual selection
:.,+10s/foo/bar/g         Replace in next 10 lines
:1,$s/foo/bar/g           Replace from line 1 to EOF
```

### Confirm mode keys
When using `c` flag:
- `y` — apply this match
- `n` — skip this match
- `a` — apply all remaining
- `q` — quit
- `l` — apply this match and quit

### Delimiters
Any non-alphanumeric character works. Use when the pattern contains `/`:
```
:%s,foo/bar,baz/qux,g
:%s|path/to|new/path|g
```

### Capturing and reordering
```
:%s/\(hello\) \(world\)/\2 \1/     "hello world" → "world hello"
:%s/(\w+),\s*(\w+)/\2 \1/          "Doe, John" → "John Doe"
```

### Real-world example: `audioPlayer.song` → `song`

```
:%s/audioPlayer\.song/song/g          Escape the dot (literal match)
:%s/\vaudioPlayer\.song/song/g        Same with \v (dot still needs escaping)
:%s/\VaudioPlayer.song/song/g         \V — nothing is special, dot is literal
```

To narrow which block of code:
```
:50,70s/audioPlayer\.song/song/g      Only lines 50–70
:'<,'>s/audioPlayer\.song/song/g      Visual selection
```

Or with `cgn` + dot repeat (great when it appears only a few times):
1. Place cursor on `audioPlayer.song`
2. `*` — search for word under cursor (or `/#<C-r><C-w>` for the full `audioPlayer.song`)
3. `cgn` — change the next match
4. Type `song` → `<Esc>`
5. `.` — repeat for next match

### Magic modes
| Prefix | Effect |
|--------|--------|
| `\v` (very magic) | All chars are special: `+`, `(`, `)`, `|`, etc. No escaping needed |
| `\V` (very nomagic) | Only `\` is special; literal everything else |
| `\m` (magic, default) | `.*[]^$` special, rest literal |
| `\M` (nomagic) | Only `^$` special |

Example: match `(foo|bar)+` literally → `\V(foo|bar)+`

### Using current word in pattern
In command mode, `<C-r><C-w>` inserts the word under cursor into the command line:
```
:%s/<C-r><C-w>/replacement/g
```

## `:&` — Repeat last substitute
- `:&` — repeat `:s` on current line
- `:&g` — repeat `:s` with `g` flag
- `:%&` — repeat across entire file
- `:&&` — repeat with same flags

## `:global` — Execute on matching lines
```
:[range]g/pattern/cmd
```

| Command | Effect |
|---------|--------|
| `:g/foo/s//bar/g` | Replace all 'foo' with 'bar' on lines containing 'foo' |
| `:g!/foo/d` | Delete lines NOT containing 'foo' (same as `:v/foo/d`) |
| `:v/pattern/d` | Delete lines NOT matching `pattern` (inverse) |
| `:g/^$/d` | Delete blank lines |
| `:g/\s\+$/s///` | Remove trailing whitespace |

## Visual Block Replace

1. `<C-v>` — enter visual block mode
2. Select the column range
3. `r{char}` — replace all selected chars with `{char}`
4. Or `c` — delete and enter Insert mode (edit once, applies to all lines)

### Align with visual block
```
foo     = 1
barbaz  = 2
foobaz  = 3
```
`<C-v>` on the first `=`, extend down, then `c`, type `= `, `<Esc>` → aligns all.

## `:normal` — Repeat normal commands

```
:[range]normal {commands}
```

Examples:
```
:%normal A;               Append semicolon to every line
:%normal I//              Comment out every line (insert //)
:g/^$/normal dd           Delete all blank lines
:g/foo/normal w~          Toggle case of first letter after 'foo'
:g/^function/normal j%kO{<Esc>  Wraps function body in braces
```

`@:` repeats the last `:normal` command.

## Abolish (vim-abolish plugin)

```
:S/FooBar/foo_bar/g       Coercion-aware: replaces FooBar, foo_bar, FOO_BAR, foo-bar
:%S/oldName/newName/g     Same as :%s but with automatic case handling
```

No plugin in current setup — for reference.

## Cheatsheet

| Command | What it does |
|---------|-------------|
| `r{char}` | Replace one character |
| `R` | Replace mode (overwrite) |
| `ciw` | Change inner word |
| `C` | Change to end of line |
| `:%s/old/new/g` | Replace all in file |
| `:%s/old/new/gc` | Replace all with confirm |
| `:%&` | Repeat last substitute |
| `:g/foo/s//bar/g` | Replace 'foo' with 'bar' on lines containing 'foo' |
| `<C-v>` + select + `r{char}` | Visual block replace |
| `:%normal A;` | Append semicolon to every line |
| `~` | Toggle case of character |
| `gUiw` | Uppercase word |
| `guw` | Lowercase word |
