---
id: nvim-terminal-panel
aliases: []
tags: []
---
# Terminal Panel (Custom)

VSCode-style tabbed terminal panel at the bottom. Each tab is a buffer in a single window — like a Java TabPane, not stacked splits.

## Keybindings

| Key | Action |
|-----|--------|
| `<Ctrl>/` | Toggle terminal panel open/closed |
| `<Space>tv` | New terminal tab |
| `<Space>tn` | Next tab |
| `<Space>tp` | Previous tab |

## Tab Bar (Winbar)

The top of the panel shows a clickable tab bar:
- **Tab labels** show the running process name (e.g., `zsh`, `node`, `java`)
- **Active tab** is highlighted
- Click a tab name to switch
- Click **`+`** to create a new tab
- Click **`x`** to close the current tab

Terminal buffers are hidden from the buffer list (`buflisted = false`) so they don't clutter your bufferline/tabline.

Works regardless of what's running in any tab (Angular dev server, Spring Boot, etc.).

## Implementation

Custom Lua module in `config/terminal-panel.lua` with `config/autocmds.lua` for winbar refresh and cleanup. Keymaps in `config/keymaps.lua`.

> Both `<c-/>` and `<c-_>` are mapped to the panel toggle to override LazyVim's default Snacks.terminal bindings.
