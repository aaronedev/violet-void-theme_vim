# Violet Void Theme - vim

A deep violet code editor theme with neon accents, designed for clarity and focus during long coding sessions.

<!-- Screenshot: add `screenshot.png` at repo root and uncomment -->
<!-- ![Violet Void](screenshot.png) -->

## Installation

### Manual

Copy the theme file into your vim config:

```bash
# Neovim (recommended)
mkdir -p ~/.config/nvim/colors
cp violet-void.vim ~/.config/nvim/colors/

# Classic vim
mkdir -p ~/.vim/colors
cp violet-void.vim ~/.vim/colors/
```

Then add to your `init.vim` / `init.lua` / `.vimrc`:

```vim
" Vimscript
colorscheme violet-void
```

```lua
-- Lua (Neovim 0.5+)
vim.cmd("colorscheme violet-void")
```

### [Vim-Plug](https://github.com/junegunn/vim-plug)

```vim
Plug 'aaronedev/violet-void-theme', { 'rtp': 'violet-void-theme_vim' }
colorscheme violet-void
```

### [Paq](https://github.com/savq/paq-nvim)

```lua
require("paq")({ "aaronedev/violet-void-theme" })
```

### [folke/lazy.nvim](https://github.com/folke/lazy.nvim)

```lua
{ "aaronedev/violet-void-theme", rtp = "violet-void-theme_vim" }
```

## Features

- Full Neovim LSP diagnostics support (error, warning, hint, info)
- Git signs via `gitsigns.nvim` / `vim-gitgutter`
- `mini.nvim` plugin suite (completion, files, diff,-starter, etc.)
- `vim-test` and `neotest` integration
- `fzf-lua`, `ALE`, `Blink.cmp` support
- `diffview`, `Neogit`, `VimWiki` highlights

## Colors

### Core Palette

| Role         | Hex       | Usage                               |
|--------------|-----------|-------------------------------------|
| Background   | `#0f0f0f` | Main background                     |
| Surface      | `#181818` | Floating windows, menus, popups     |
| Surface-alt  | `#222222` | Cursor line, selected line, tabs    |
| Text         | `#f0f0f5` | Primary foreground                  |
| Dim          | `#333333` | Line numbers, secondary text        |
| Accent cyan  | `#29adff` | Functions, directories, operators   |
| Accent pink  | `#fd0098` | Keywords, identifiers, variables    |
| Accent green | `#42ff97` | Strings                             |
| Accent red   | `#ff004b` | Errors, `Todo`, breakpoints        |
| Accent violet| `#bb7cff` | Warnings, diagnostics, hints        |

### Extended Color Reference

| Hex       | Usage                                                           |
|-----------|-----------------------------------------------------------------|
| `#70c8ff` | Selection match (`PmenuMatch`), `Special` highlights, links    |
| `#00fff9` | `PreProc` / preprocessor directives, neon cyan keyword         |
| `#ff7c7e` | Constants, `CursorLineNr`, `MatchParen`, statusline mode names |
| `#b6e3ff` | Operator highlights (`Operator`)                                 |
| `#d0a9e5` | Purple variants — `NeogitRemote`, `MiniIconsPurple`, neotest   |
| `#42ffad` | Mint/teal — `DiagnosticHint`, Copilot suggestions              |
| `#b8db87` | Git add signs, `DiffAdd` accent                                 |
| `#7ca1f2` | Git change signs, `diffChanged`                                 |
| `#e26a75` | Git delete signs, `diffRemoved`                                |
| `#383838` | `Conceal`, `NonText`, `SpecialKey`, inactive elements          |
| `#414141` | `Comment` (italic), `LspCodeLens`, help examples               |
| `#bd9664` | `MiniTablineModifiedHidden` — amber                            |

### Syntax Highlight Groups

| Group         | Hex       | Notes                                   |
|---------------|-----------|-----------------------------------------|
| `Function`    | `#29adff` | Cyan — functions, methods               |
| `Keyword`     | `#00fff9` | Neon cyan — italic style                |
| `Statement`   | `#fd0098` | Hot pink — if/else/return/etc.          |
| `Type`        | `#70c8ff` | Sky blue — types, classes               |
| `String`      | `#42ff97` | Mint green                              |
| `Constant`    | `#ff7c7e` | Coral red — numbers, booleans          |
| `Character`   | `#42ff97` | Mint green                              |
| `Special`     | `#70c8ff` | Sky blue — special keys                |
| `PreProc`     | `#00fff9` | Neon cyan — preprocessor, includes      |
| `Operator`    | `#b6e3ff` | Pale blue — operators                   |
| `Identifier`  | `#fd0098` | Hot pink — identifiers (var names)     |
| `Comment`     | `#414141` | Italic style                           |
| `Title`       | `#29adff` | Bold — section titles                   |

### Diagnostics & Git

| Group                  | Hex       |
|------------------------|-----------|
| `DiagnosticError`      | `#ff004b` |
| `DiagnosticWarn`       | `#bb7cff` |
| `DiagnosticHint`       | `#42ffad` |
| `DiagnosticInfo`       | `#29adff` |
| `ALEErrorSign`         | `#ff004b` |
| `ALEWarningSign`       | `#bb7cff` |
| `GitGutterAdd`         | `#b8db87` |
| `GitGutterChange`      | `#7ca1f2` |
| `GitGutterDelete`      | `#e26a75` |
| `diffAdded`            | `#b8db87` |
| `diffRemoved`          | `#e26a75` |
| `diffChanged`          | `#7ca1f2` |

### UI & Interface

| Group                  | Hex       | Notes                                      |
|------------------------|-----------|--------------------------------------------|
| `CursorLine`           | `#222222` | Cursor line highlight                      |
| `Visual`               | `#191919` | Visual mode selection                      |
| `Search`               | `#3e68d7` | Search highlight                           |
| `IncSearch`            | `#ff7c7e` | Incremental search                         |
| `Pmenu` / `PmenuSel`   | `#181818` | Popup menu                                 |
| `NormalFloat`          | `#181818` | Floating windows                           |
| `FloatBorder`          | `#29adff` | Cyan border on floats                      |
| `WinSeparator`         | `#181818` | Bold window separator                      |
| `StatusLine`           | `#181818` | Active statusline background               |
| `StatusLineNC`         | `#181818` | Inactive statusline                        |
| `MiniStatuslineMode*`  | varied    | Full mode-color mapping (see below)       |
| `Todo`                 | `#bb7cff` | TODO highlights — violet bg, dark text    |

**Mini Statusline Mode Colors:**

| Mode      | Background | Foreground |
|-----------|------------|------------|
| Normal    | `#29adff`  | `#181818`  |
| Insert    | `#42ff97`  | `#181818`  |
| Visual    | `#fd0098`  | `#181818`  |
| Replace   | `#ff004b`  | `#181818`  |
| Command   | `#bb7cff`  | `#181818`  |
| Other     | `#42ffad`  | `#181818`  |

## Configuration Examples

### Basic Setup

```lua
-- Neovim (init.lua)
vim.cmd("colorscheme violet-void")

-- Enable italic comments (theme supports it)
vim.api.nvim_set_option("italic_comments", true)
```

### Tweaking LSP Diagnostics

```lua
-- Make diagnostic virtual text backgrounds more/less visible
vim.api.nvim_set_hl(0, "DiagnosticVirtualTextError", { bg = "#322639", fg = "#ff004b" })
vim.api.nvim_set_hl(0, "DiagnosticVirtualTextWarn",  { bg = "#38343d", fg = "#bb7cff" })

-- Disable underlines for a cleaner look
vim.api.nvim_set_hl(0, "DiagnosticUnderlineError", { undercurl = false, fg = "#ff004b" })
```

### Airline / Statusline

Violet Void works with `vim-airline` — the theme's `StatusLine` and `StatusLineNC` groups map directly. If using `galaxyline`, point it at the same groups:

```lua
-- galaxyline (galaxyline.nvim)
require("galaxyline.theme.violet-void") -- or manually set section colors
```

### VimWiki

VimWiki headers use a rainbow gradient that mirrors the rainbow spectrum:

```vim
" VimwikiHeader1 = #29adff (cyan)
" VimwikiHeader2 = #bb7cff (violet)
" VimwikiHeader3 = #42ff97 (green)
" VimwikiHeader4 = #42ffad (teal)
" VimwikiHeader5 = #fd0098 (pink)
" VimwikiHeader6 = #d0a9e5 (lavender)
" VimwikiHeader7 = #ff7c7e (coral)
" VimwikiHeader8 = #ff004b (red)
```

### Terminal Colors (Neovim)

For `nvimterminal` or Neovim's built-in `:terminal` to match:

```lua
vim.g.terminal_color_0  = "#0f0f0f"  -- black
vim.g.terminal_color_1  = "#ff004b"  -- red
vim.g.terminal_color_2  = "#42ff97"  -- green
vim.g.terminal_color_3  = "#bb7cff"  -- yellow
vim.g.terminal_color_4  = "#29adff"  -- blue
vim.g.terminal_color_5  = "#fd0098"  -- magenta
vim.g.terminal_color_6  = "#42ffad"  -- cyan
vim.g.terminal_color_7  = "#f0f0f5"  -- white
vim.g.terminal_color_8  = "#333333"  -- bright black
vim.g.terminal_color_9  = "#ff004b"  -- bright red
vim.g.terminal_color_10 = "#42ff97"  -- bright green
vim.g.terminal_color_11 = "#bb7cff"  -- bright yellow
vim.g.terminal_color_12 = "#29adff"  -- bright blue
vim.g.terminal_color_13 = "#fd0098"  -- bright magenta
vim.g.terminal_color_14 = "#42ffad"  -- bright cyan
vim.g.terminal_color_15 = "#f0f0f5"  -- bright white
```

### Treesitter Overrides

If you need to override specific Treesitter highlights (e.g. make `punctuation` brighter):

```lua
vim.api.nvim_set_hl(0, "@punctuation", { fg = "#70c8ff" })
vim.api.nvim_set_hl(0, "@string.escape", { fg = "#ff7c7e" })
```

## Supported Plugins

| Plugin                          | Support                                |
|---------------------------------|----------------------------------------|
| `neovim/nvim-lspconfig`        | Full LSP diagnostics (error/warn/hint/info + virtual text + underline) |
| `gitsigns.nvim`                 | Git add/change/delete signs            |
| `vim-gitgutter`                 | Same git signs via vim-gitgutter groups |
| `folke/lazy.nvim`               | Theme loads cleanly with Lazy bootstrap |
| `echasnovski/mini.nvim`         | Full suite: animate, clue, completion, cursorword, deps, diff, files, hipatterns, icons, indentscope, jump, jump2d, notify, pick, starter, statusline, surround, tabline, test, trailspace, map |
| `nvim-tree/nvim-tree.lua`       | Directory highlights (`Directory`)      |
| `nvim-telescope/telescope.nvim` | Border and normal float groups         |
| `ibhagwan/fzf-lua`              | Full border/title/normal/link groups   |
| `dense-analysis/ale`            | `ALEErrorSign` / `ALEWarningSign`      |
| `saghen/blink.cmp`              | Menu, border, label, kind groups       |
| `sindrets/diffview.nvim`        | `diffAdded`, `diffChanged`, `diffRemoved` + highlights |
| `Neogit/Neogit`                 | Branch, remote, diff highlight groups  |
| `vimwiki/vimwiki`               | Full header rainbow + link/tag/marker |
| `vim-test/vim-test`             | `MiniTestPass` / `MiniTestFail`        |
| `nvim-neotest/neotest`          | Adapter, border, dir, expand, failed, file, focused, indent, marked, namespace, passed, running, skipped, target, test, winSelect |
| `andythigpen/nvim-coverage`     | Coverage highlights                     |

Part of the [Violet Void](https://github.com/aaronedev/violet-void-monorepo) theme ecosystem.

## License

[![MIT License](https://img.shields.io/badge/License-MIT-bb7cff.svg)](LICENSE)

This theme is released under the MIT License. See [LICENSE](LICENSE) for details.
