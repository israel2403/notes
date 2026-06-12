# Neovim HTML Editing

## Wrap selection with a tag

Select lines visually (`V` + `j`/`k`), then:

```
<leader>S
```

Type the tag name (e.g. `hgroup`) and press Enter.

Inserts `<hgroup>` before the first line, `</hgroup>` after the last.

---

## Insert text at cursor on all selected lines

Position cursor at the right column on the first line, select lines with `V` + `j`/`k`, then:

```
<leader>I
```

Prompt appears — type text, press Enter. Text is inserted at that column on every selected line.

---

## Visual block mode (built-in multi-cursor)

Insert at the same position on multiple adjacent lines without a prompt:

1. Place cursor where insertion should start
2. `Ctrl-v` — enters visual block mode
3. `j`/`k` — select lines to include
4. `I` — insert at start of block (or `A` to append)
5. Type the text
6. `Esc` — applies to all lines

This works for adding `<a href="">` inside `<li></li>` on consecutive lines.

---

## Move lines up/down

In visual mode (`V` + select lines):

- `J` — move selected lines **down**
- `K` — move selected lines **up**

`gv` restores the visual selection after the move.

---

## Dev Server

```bash
# Serve a specific file
START=filename.html yarn serve

# Serve default index.html
yarn serve
```
