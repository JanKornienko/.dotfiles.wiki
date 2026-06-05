# Neovim

Hand-rolled Neovim configuration (no distribution) built on the [lazy.nvim](https://github.com/folke/lazy.nvim) plugin manager. Web-first — TypeScript, JavaScript, PHP, HTML/CSS/Tailwind, JSON — plus Lua, shell, YAML/TOML/Markdown. Theme is **Gruvbox Dark Hard**, matching tmux, the shell, fzf, and bat.

> Rebuilt from scratch in June 2026, replacing the previous LazyVim-based setup. The config is fully modular: one concern per file under `lua/plugins/`.

## Key Bindings

**Leader Key**: `<Space>`

### General

- `<Esc>` - Clear search highlight
- `j` / `k` - Move by display line when wrapped
- `<C-d>` / `<C-u>` - Half-page scroll, cursor centered
- `n` / `N` - Next/previous search result, centered
- `<` / `>` (visual) - Indent and keep selection
- `<A-j>` / `<A-k>` - Move line (or selection) down/up
- `<C-s>` - Save file (normal/insert/visual)
- `<leader>qq` - Quit all
- `<leader>?` - Buffer-local keymaps (which-key)

### Window Management

- `<leader>-` - Split below (horizontal)
- `<leader>|` - Split right (vertical)
- `<leader>wd` - Delete window
- `<C-Up/Down>` - Resize height · `<C-Left/Right>` - Resize width
- `<C-h/j/k/l>` - Navigate splits (and tmux panes, seamlessly)

### Buffer Management

- `<S-Left>` / `<S-Right>` - Previous / next buffer
- `[b` / `]b` - Previous / next buffer (bufferline)
- `<leader>bd` - Delete buffer · `<leader>bD` - Delete buffer (snacks)
- `` <leader>` `` - Last buffer
- `<leader>bp` - Pin buffer · `<leader>bo` - Close other buffers

### File Explorer & Picker (snacks.nvim)

`snacks.nvim` provides the explorer, picker, dashboard, notifier, and lazygit.

- `<leader>e` - Toggle explorer (opens on the right, shows hidden + gitignored)
- `<leader>ff` - Find files
- `<leader>fg` - Grep (live)
- `<leader>fw` - Grep word under cursor (normal/visual)
- `<leader>fr` - Recent files
- `<leader>fb` - Buffers
- `<leader>:` - Command history

### Search (snacks picker)

- `<leader>sk` - Keymaps
- `<leader>sd` - Diagnostics
- `<leader>sh` - Help pages
- `<leader>st` - Todo comments
- `<leader>s"` - Registers
- `<leader>ss` - LSP document symbols

### LSP (Language Server Protocol)

Servers are installed and managed by **Mason** and enabled via `nvim-lspconfig`. On first launch Mason auto-installs: `vtsls` (TS/JS), `intelephense` (PHP), `tailwindcss`, `html`, `cssls`, `emmet_language_server`, `jsonls`, `bashls`, `yamlls`, `marksman`, `lua_ls`.

**Navigation:**

- `gd` - Go to definition (snacks picker)
- `gr` - References (snacks picker)
- `gI` - Go to implementation
- `gD` - Go to declaration
- `gy` - Go to type definition
- `K` - Hover documentation

**Code actions:**

- `<leader>ca` - Code action (normal/visual)
- `<leader>cr` - Rename symbol
- `<leader>cR` - Rename file (snacks)
- `<leader>cs` - Signature help · `<C-k>` - Signature help (insert mode)

**Diagnostics:**

- `]d` / `[d` - Next / previous diagnostic
- `<leader>cd` - Line diagnostics (float)
- `<leader>xx` - Diagnostics list (Trouble)
- `<leader>xX` - Buffer diagnostics (Trouble)
- `<leader>xs` - Symbols (Trouble)
- `<leader>xL` - Location list · `<leader>xQ` - Quickfix list

### Completion (blink.cmp)

- `<CR>` (Enter) - Accept completion
- `<Tab>` / `<S-Tab>` - Select next/previous, snippet jump
- `<C-space>` - Open menu / toggle docs
- `<C-e>` - Cancel
- `<C-n>` / `<C-p>` - Next / previous item
- `<C-b>` / `<C-f>` - Scroll docs

Auto-brackets, ghost text, and signature help are enabled.

### Formatting & Linting

- `<leader>cf` - Format buffer (normal/visual)
- Format on save via **conform.nvim**: Biome for JS/TS/JSON/CSS (Prettier fallback), Prettier for HTML/Markdown/YAML, Pint for PHP, stylua for Lua, shfmt for shell.
- Linting via **nvim-lint** on save/read/InsertLeave: `biomejs` for JS/TS, `shellcheck` for shell.

### Git

**Hunks (gitsigns):**

- `]h` / `[h` - Next / previous hunk
- `<leader>ghs` - Stage hunk (normal/visual) · `<leader>ghr` - Reset hunk
- `<leader>ghp` - Preview hunk
- `<leader>ghb` - Blame line · `<leader>ghB` - Blame buffer
- `<leader>ghd` - Diff this

**Lazygit & pickers (snacks):**

- `<leader>gg` - Lazygit · `<leader>gl` - Lazygit log
- `<leader>gs` - Git status · `<leader>gb` - Git branches
- `<leader>gf` - File history

> Lazygit must be installed separately: `brew install lazygit`.

### Motions & Text Objects

**Flash:**

- `s` - Jump · `S` - Treesitter jump · `r` - Remote (operator) · `<C-s>` - Toggle in search

**Treesitter selection:**

- `<C-space>` - Increment selection · `<BS>` - Shrink selection

**Treesitter text objects:** `af`/`if` (function), `ac`/`ic` (class), `aa`/`ia` (parameter). Move: `]m`/`[m` (function), `]c`/`[c` (class).

**Todo comments:** `]t` / `[t` - Next / previous todo.

### Sessions (persistence.nvim)

Session is restored per working directory — pairs with tmux-resurrect/continuum.

- `<leader>qs` - Restore session
- `<leader>ql` - Restore last session
- `<leader>qd` - Stop saving the current session

### Notifications & Misc

- `<leader>n` - Notification history (snacks)
- `:ASToggle` - Toggle auto-save
- `:ColorizerToggle` - Toggle inline color preview

### tmux Integration

- `<C-h/j/k/l>` - Navigate Neovim splits and tmux panes seamlessly (`vim-tmux-navigator`, keys identical to `.tmux.conf`)
- `<C-\>` - Navigate to previous

## Plugins

### UI & Theme

| Plugin | Description |
| --- | --- |
| [`ellisonleao/gruvbox.nvim`](https://github.com/ellisonleao/gruvbox.nvim) | Gruvbox Dark Hard colorscheme |
| [`nvim-lualine/lualine.nvim`](https://github.com/nvim-lualine/lualine.nvim) | Statusline (gruvbox theme) |
| [`akinsho/bufferline.nvim`](https://github.com/akinsho/bufferline.nvim) | Buffer tabs |
| [`folke/snacks.nvim`](https://github.com/folke/snacks.nvim) | Picker, explorer, dashboard, notifier, lazygit |
| [`folke/which-key.nvim`](https://github.com/folke/which-key.nvim) | Keybinding helper (helix preset) |
| [`folke/noice.nvim`](https://github.com/folke/noice.nvim) | Cmdline / message UI |
| [`echasnovski/mini.icons`](https://github.com/echasnovski/mini.icons) | Icons |

### Editor

| Plugin | Description |
| --- | --- |
| [`folke/flash.nvim`](https://github.com/folke/flash.nvim) | Jump with search labels |
| [`echasnovski/mini.ai`](https://github.com/echasnovski/mini.ai) | Extended text objects |
| [`echasnovski/mini.pairs`](https://github.com/echasnovski/mini.pairs) | Auto pairs |
| [`folke/ts-comments.nvim`](https://github.com/folke/ts-comments.nvim) | Treesitter commenting |
| [`folke/todo-comments.nvim`](https://github.com/folke/todo-comments.nvim) | Highlight TODO comments |
| [`NvChad/nvim-colorizer.lua`](https://github.com/NvChad/nvim-colorizer.lua) | Inline color preview (CSS/Tailwind) |

### Treesitter

| Plugin | Description |
| --- | --- |
| [`nvim-treesitter/nvim-treesitter`](https://github.com/nvim-treesitter/nvim-treesitter) | Syntax highlighting & indent (master branch) |
| [`nvim-treesitter/nvim-treesitter-textobjects`](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) | Treesitter text objects |
| [`windwp/nvim-ts-autotag`](https://github.com/windwp/nvim-ts-autotag) | Auto close/rename tags (HTML/TSX/PHP) |

### LSP, Completion, Format/Lint

| Plugin | Description |
| --- | --- |
| [`mason-org/mason.nvim`](https://github.com/mason-org/mason.nvim) | LSP/tool installer |
| [`mason-org/mason-lspconfig.nvim`](https://github.com/mason-org/mason-lspconfig.nvim) | Bridge Mason ↔ lspconfig |
| [`neovim/nvim-lspconfig`](https://github.com/neovim/nvim-lspconfig) | LSP server configs |
| [`WhoIsSethDaniel/mason-tool-installer.nvim`](https://github.com/WhoIsSethDaniel/mason-tool-installer.nvim) | Auto-install formatters/linters |
| [`saghen/blink.cmp`](https://github.com/saghen/blink.cmp) | Completion engine |
| [`stevearc/conform.nvim`](https://github.com/stevearc/conform.nvim) | Formatter (Biome/Prettier/Pint/stylua/shfmt) |
| [`mfussenegger/nvim-lint`](https://github.com/mfussenegger/nvim-lint) | Linting (biomejs/shellcheck) |

### Git, Diagnostics, Navigation

| Plugin | Description |
| --- | --- |
| [`lewis6991/gitsigns.nvim`](https://github.com/lewis6991/gitsigns.nvim) | Git hunks & blame |
| [`folke/trouble.nvim`](https://github.com/folke/trouble.nvim) | Diagnostics / quickfix list |
| [`folke/persistence.nvim`](https://github.com/folke/persistence.nvim) | Session persistence |
| [`okuuva/auto-save.nvim`](https://github.com/okuuva/auto-save.nvim) | Auto-save on InsertLeave/TextChanged |
| [`christoomey/vim-tmux-navigator`](https://github.com/christoomey/vim-tmux-navigator) | Seamless tmux pane navigation |

## Features

- **No distribution** — handpicked plugins, modular `lua/plugins/*.lua`, each file one concern
- **Theme**: Gruvbox Dark Hard, consistent with tmux/shell/fzf/bat
- **Line numbers**: relative + absolute on current line
- **Indentation**: 2 spaces, tabs expanded
- **Clipboard**: system clipboard (`unnamedplus`)
- **Undo**: persistent across sessions (`undofile`)
- **Search**: `:grep` uses ripgrep
- **Auto-save** on `InsertLeave` / `TextChanged`
- **LSP**: Mason-managed servers, attached keymaps, inline diagnostics with signs
- **Completion**: blink.cmp with snippets, ghost text, auto-brackets
- **Format on save**: Biome-first, Prettier fallback
- **Sessions**: per-cwd restore, pairs with tmux-continuum
- **Seamless tmux navigation** via `Ctrl-h/j/k/l`

## Configuration Files

```
~/.config/nvim/
├── init.lua                  # Entry point → require("config.lazy")
├── stylua.toml               # Lua formatting (2 spaces, 120 cols)
├── lua/config/
│   ├── lazy.lua              # Bootstrap lazy.nvim + setup
│   ├── options.lua           # Vim options
│   ├── keymaps.lua           # Global keymaps
│   └── autocmds.lua          # Autocommands (yank highlight, trim ws, …)
└── lua/plugins/
    ├── theme.lua             # gruvbox + lualine + bufferline
    ├── ui.lua                # snacks, which-key, noice, icons
    ├── editor.lua            # flash, mini.ai/pairs, todo/ts-comments, colorizer
    ├── treesitter.lua        # treesitter + textobjects + autotag
    ├── completion.lua        # blink.cmp + snippets
    ├── lsp.lua               # mason + lspconfig + servers
    ├── formatting.lua        # conform + nvim-lint + tool installer
    ├── git.lua               # gitsigns + lazygit (snacks)
    ├── diagnostics.lua       # trouble
    └── navigation.lua        # vim-tmux-navigator + persistence + auto-save
```

## First Launch

1. Open `nvim` — lazy.nvim installs plugins automatically.
2. Watch `:Lazy` (plugins) and `:Mason` (LSP servers / formatters / linters) until installs finish.
3. Treesitter parsers auto-install on first open of each filetype, or run `:TSUpdate`.
4. Install lazygit for `<leader>gg`: `brew install lazygit`.
5. Run `:checkhealth` to confirm dependencies. Restart once after the first install settles.
