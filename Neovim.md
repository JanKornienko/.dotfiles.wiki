# Neovim

Neovim configuration based on [LazyVim](https://github.com/LazyVim/LazyVim), a Neovim distribution built on [lazy.nvim](https://github.com/folke/lazy.nvim) plugin manager.

## Key Bindings

**Leader Key**: `<Space>`

### General

- `<Esc>` - Clear search highlights and dismiss notifications
- `<leader>?` - Show buffer local keymaps (which-key)
- `<C-d>` - Scroll down and center cursor
- `<C-u>` - Scroll up and center cursor
- `n` - Next search result (centered)
- `N` - Previous search result (centered)

### Window Management

- `<leader>-` - Split window horizontally (below)
- `<leader>|` - Split window vertically (right)
- `<C-h/j/k/l>` - Navigate between windows (also works with tmux)
- `<C-w>` - Window commands prefix

### Buffer Management

- `<S-h>` or `[b` - Previous buffer
- `<S-l>` or `]b` - Next buffer
- `<leader>bd` - Delete buffer
- `<leader>bb` - Switch to other buffer
- `<leader>,` - Show buffers in picker

### File Explorer (Snacks Explorer)

LazyVim uses `snacks.nvim` explorer for file navigation.

- `<leader>e` - Toggle Explorer (root directory)
- `<leader>E` - Toggle Explorer (current working directory)
- `<leader>fe` - Explorer Snacks (root dir)
- `<leader>fE` - Explorer Snacks (cwd)

**Within Snacks Explorer:**

- `Enter` - Open file/folder
- `l` - Expand folder or open file
- `h` - Collapse folder or go to parent
- `a` - Add file
- `A` - Add directory
- `d` - Delete file/folder
- `r` - Rename file/folder
- `y` - Copy file
- `x` - Cut file
- `p` - Paste file
- `R` - Refresh
- `?` - Show help
- `q` - Close explorer
- `g?` - Show all keymaps
- `.` - Toggle hidden files (dotfiles and gitignored files)
- `/` - Search/filter files

### File Search (Snacks Picker)

LazyVim uses `snacks.nvim` picker (formerly used Telescope/FZF).

- `<leader><space>` - Find files (root dir)
- `<leader>ff` - Find files (root dir)
- `<leader>fF` - Find files (current working directory)
- `<leader>fg` - Find files (git files)
- `<leader>fr` - Recent files
- `<leader>/` - Grep search (root dir)
- `<leader>sg` - Grep (root dir)
- `<leader>sG` - Grep (cwd)
- `<leader>sw` - Search word under cursor
- `<leader>fb` - Find buffers
- `<leader>fc` - Find config files
- `<leader>:` - Command history
- `<leader>sh` - Help pages
- `<leader>sk` - Keymaps
- `<leader>sR` - Resume last search

**Within Picker:**

- `<C-s>` - Open file in horizontal split
- `<C-v>` - Open file in vertical split
- `<C-t>` - Open file in new tab
- `<C-j/k>` - Navigate results
- `<Esc>` - Close picker

### Git (GitSigns & Snacks)

LazyVim integrates Git through GitSigns and Snacks Git utilities.

**Hunk Navigation:**

- `]h` - Next git hunk
- `[h` - Previous git hunk

**Git Actions:**

- `<leader>gs` - Git status (Snacks)
- `<leader>gb` - Git blame line (toggle)
- `<leader>gB` - Git blame buffer (full file)
- `<leader>gf` - Lazygit (open current file history)
- `<leader>gl` - Lazygit log (browse commits)
- `<leader>gL` - Lazygit log (current file)

**Hunk Operations:**

- `<leader>ghs` - Stage hunk
- `<leader>ghr` - Reset hunk
- `<leader>ghS` - Stage buffer
- `<leader>ghu` - Undo stage hunk
- `<leader>ghR` - Reset buffer
- `<leader>ghp` - Preview hunk inline
- `<leader>ghd` - Diff this (against index)
- `ih` - Select hunk (visual/operator mode)

### Code Formatting

- `<leader>cf` - Format buffer (uses conform.nvim with Biome/Prettier)
- `<leader>cF` - Format injected languages

### LSP (Language Server Protocol)

LazyVim uses Mason for managing language servers.

**Navigation:**

- `gd` - Go to definition
- `gD` - Go to declaration
- `gI` - Go to implementation
- `gr` - Find references (Trouble)
- `gy` - Go to type definition
- `K` - Hover documentation
- `gK` - Signature help

**Code Actions:**

- `<leader>cr` - Rename symbol (across workspace)
- `<leader>ca` - Code action
- `<leader>cc` - Run Codelens
- `<leader>cC` - Refresh & Display Codelens
- `<leader>cA` - Source action

**Diagnostics:**

- `[d` - Previous diagnostic
- `]d` - Next diagnostic
- `[e` - Previous error
- `]e` - Next error
- `[w` - Previous warning
- `]w` - Next warning
- `<leader>cd` - Line diagnostics
- `<leader>xx` - Trouble diagnostics
- `<leader>xX` - Buffer diagnostics
- `<leader>xL` - Location list
- `<leader>xQ` - Quickfix list

**LSP Info:**

- `<leader>cli` - LSP info
- `<leader>cl` - LspInfo

### Completion (blink.cmp)

LazyVim uses [blink.cmp](https://github.com/Saghen/blink.cmp) for completions.

**Within completion menu:**

- `<C-p>` - Select previous item
- `<C-n>` - Select next item
- `<C-b>` - Scroll docs up
- `<C-f>` - Scroll docs down
- `<C-Space>` - Show completion
- `<C-e>` - Cancel completion
- `<CR>` (Enter) - Accept completion
- `<Tab>` - Select next item and snippet expand/jump
- `<S-Tab>` - Select previous item and snippet jump back

### Treesitter (Syntax & Text Objects)

- `<C-Space>` - Increment selection
- `<BS>` - Shrink selection (visual mode)

### Colorizer

Colorizer is enabled for CSS/Tailwind colors. Shows color previews inline and in completion menu.

**Commands:**

- `:ColorizerToggle` - Toggle colorizer in current buffer
- `:ColorizerAttachToBuffer` - Attach to current buffer
- `:ColorizerDetachFromBuffer` - Detach from current buffer
- `:ColorizerReloadAllBuffers` - Reload in all buffers

### UI & Notifications (Snacks)

- `<leader>un` - Dismiss all notifications
- `<leader>bd` - Delete buffer
- `<leader>bo` - Delete other buffers

### Sessions

- `<leader>qs` - Restore session
- `<leader>qS` - Restore last session
- `<leader>qd` - Don't save current session
- `<leader>ql` - Restore last session

### Search & Replace

- `<leader>sr` - Search and replace (grug-far)

### Terminal

- `<C-/>` - Toggle terminal (root dir)
- `<C-_>` - Toggle terminal (same as above, alternate)
- `<Esc><Esc>` - Enter normal mode in terminal

### UI Toggles

- `<leader>uf` - Toggle auto format (global)
- `<leader>uF` - Toggle auto format (buffer)
- `<leader>us` - Toggle spelling
- `<leader>uw` - Toggle word wrap
- `<leader>uL` - Toggle relative line numbers
- `<leader>ul` - Toggle line numbers
- `<leader>ud` - Toggle diagnostics
- `<leader>uc` - Toggle conceal
- `<leader>uT` - Toggle treesitter highlight
- `<leader>ub` - Toggle background (light/dark)
- `<leader>uh` - Toggle inlay hints

### tmux Integration

- `<C-h/j/k/l>` - Navigate between Neovim splits and tmux panes seamlessly

## Plugins

LazyVim comes with a curated set of plugins. Below are the key plugins and custom additions:

### Core Plugins (LazyVim)

| Plugin                                                                        | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| [`LazyVim/LazyVim`](https://github.com/LazyVim/LazyVim)                       | Neovim configuration framework                  |
| [`folke/lazy.nvim`](https://github.com/folke/lazy.nvim)                       | Plugin manager                                  |
| [`folke/snacks.nvim`](https://github.com/folke/snacks.nvim)                   | UI utilities (explorer, picker, notifications)  |
| [`catppuccin/nvim`](https://github.com/catppuccin/nvim)                       | Catppuccin color scheme                         |
| [`folke/tokyonight.nvim`](https://github.com/folke/tokyonight.nvim)           | Tokyo Night color scheme                        |

### UI & Interface

| Plugin                                                                        | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| [`nvim-lualine/lualine.nvim`](https://github.com/nvim-lualine/lualine.nvim)   | Statusline                                      |
| [`akinsho/bufferline.nvim`](https://github.com/akinsho/bufferline.nvim)       | Buffer tabs                                     |
| [`folke/which-key.nvim`](https://github.com/folke/which-key.nvim)             | Key binding helper                              |
| [`folke/noice.nvim`](https://github.com/folke/noice.nvim)                     | UI for messages, cmdline, and popupmenu         |
| [`echasnovski/mini.icons`](https://github.com/echasnovski/mini.icons)         | Icon provider                                   |

### Editor Enhancements

| Plugin                                                                        | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| [`folke/flash.nvim`](https://github.com/folke/flash.nvim)                     | Navigate code with search labels                |
| [`echasnovski/mini.pairs`](https://github.com/echasnovski/mini.pairs)         | Auto pairs                                      |
| [`echasnovski/mini.ai`](https://github.com/echasnovski/mini.ai)               | Extended text objects                           |
| [`folke/ts-comments.nvim`](https://github.com/folke/ts-comments.nvim)         | Treesitter-based commenting                     |

### Git Integration

| Plugin                                                                        | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| [`lewis6991/gitsigns.nvim`](https://github.com/lewis6991/gitsigns.nvim)       | Git decorations and hunks                       |

### LSP & Completion

| Plugin                                                                        | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| [`neovim/nvim-lspconfig`](https://github.com/neovim/nvim-lspconfig)           | LSP configurations                              |
| [`williamboman/mason.nvim`](https://github.com/williamboman/mason.nvim)       | LSP/DAP/Linter installer                        |
| [`Saghen/blink.cmp`](https://github.com/Saghen/blink.cmp)                     | Completion engine                               |
| [`folke/lazydev.nvim`](https://github.com/folke/lazydev.nvim)                 | Lua LSP configuration                           |

### Formatting & Linting

| Plugin                                                                        | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| [`stevearc/conform.nvim`](https://github.com/stevearc/conform.nvim)           | Formatter (Prettier, Biome, etc.)               |
| [`mfussenegger/nvim-lint`](https://github.com/mfussenegger/nvim-lint)         | Linting                                         |

### Treesitter

| Plugin                                                                        | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| [`nvim-treesitter/nvim-treesitter`](https://github.com/nvim-treesitter/nvim-treesitter) | Syntax highlighting and parsing      |
| [`nvim-treesitter/nvim-treesitter-textobjects`](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) | Treesitter text objects |
| [`windwp/nvim-ts-autotag`](https://github.com/windwp/nvim-ts-autotag)         | Auto close/rename HTML tags                     |

### Utilities

| Plugin                                                                        | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| [`folke/trouble.nvim`](https://github.com/folke/trouble.nvim)                 | Diagnostics list                                |
| [`folke/todo-comments.nvim`](https://github.com/folke/todo-comments.nvim)     | Highlight TODO comments                         |
| [`folke/persistence.nvim`](https://github.com/folke/persistence.nvim)         | Session management                              |
| [`MagicDuck/grug-far.nvim`](https://github.com/MagicDuck/grug-far.nvim)       | Search and replace                              |

### Custom Plugins

| Plugin                                                                        | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| [`okuuva/auto-save.nvim`](https://github.com/okuuva/auto-save.nvim)           | Automatic file saving                           |
| [`NvChad/nvim-colorizer.lua`](https://github.com/NvChad/nvim-colorizer.lua)   | Color highlighter                               |
| [`roobert/tailwindcss-colorizer-cmp.nvim`](https://github.com/roobert/tailwindcss-colorizer-cmp.nvim) | Tailwind colors in completion |
| [`anthropics/claude-code.nvim`](https://github.com/anthropics/claude-code.nvim) | Claude Code integration                       |

## Features

- **Base Configuration**: Built on LazyVim with sensible defaults
- **Theme**: Tokyo Night and Catppuccin color schemes with toggle for light/dark mode
- **Line Numbers**: Relative line numbers with absolute number on current line
- **Indentation**: 2 spaces, tabs converted to spaces
- **Clipboard**: System clipboard integration (`unnamedplus`)
- **Undo**: Persistent undo across sessions
- **Auto-save**: Files automatically saved on `InsertLeave` and `TextChanged` events
- **Statusline**: Lualine showing file info, git status, LSP status, and diagnostics
- **File Explorer**: Snacks Explorer with git status indicators and gitignore support
- **Fuzzy Finder**: Snacks Picker for fast file and content searching
- **Git Integration**: GitSigns for inline git indicators, Lazygit integration for advanced Git operations
- **LSP**: Mason-managed language servers with auto-configuration
- **Completion**: Blink.cmp for fast, intelligent completions
- **Formatting**: Conform.nvim with Biome/Prettier support
- **Linting**: nvim-lint with automatic linting on save
- **Treesitter**: Advanced syntax highlighting and text objects
- **Notifications**: Beautiful notifications via Snacks
- **Session Management**: Automatic session persistence
- **Color Previews**: Inline color highlighting for CSS/Tailwind colors
- **Code Actions**: Quick fixes and refactoring via LSP
- **Diagnostics**: Trouble for organized diagnostic views

## Configuration Files

Your custom Neovim configuration is structured as follows:

```
~/.config/nvim/
├── init.lua                      # Entry point
├── lua/
│   ├── config/
│   │   ├── lazy.lua             # Lazy.nvim setup
│   │   ├── options.lua          # Vim options (Biome over Prettier)
│   │   ├── keymaps.lua          # Custom keymaps
│   │   └── autocmds.lua         # Auto commands
│   └── plugins/
│       ├── autosave.lua         # Auto-save configuration
│       ├── colorizer.lua        # Color highlighter config
│       └── snacks.lua           # Snacks config (explorer/picker settings)
└── lazy-lock.json               # Plugin lockfile
```

## Custom Configuration Highlights

### Snacks Explorer

Configured to show **all files including gitignored files**:
- `hidden: true` - Shows dotfiles
- `ignored: true` - Shows gitignored files (node_modules, build artifacts, etc.)

### Auto-save

Automatically saves files on:
- Leaving insert mode (`InsertLeave`)
- Text changes (`TextChanged`)

### Colorizer

Configured with:
- Background color display mode
- Tailwind color support in completion menu
- Disabled for color names (only hex/rgb)

