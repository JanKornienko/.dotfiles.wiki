# Oh My Zsh Configuration

## Theme

**Powerlevel10k** - A fast and highly customizable Zsh theme.

- Repository: [romkatv/powerlevel10k](https://github.com/romkatv/powerlevel10k)
- Configuration: Run `p10k configure` to customize the prompt
- Config file: `~/.p10k.zsh`

## Plugins

The following Oh My Zsh plugins are installed. Click on any plugin name to view its source code and documentation:

| Plugin                                                                                          | Description                                                                                 |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| [`aliases`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/aliases)                     | Helps list the shortcuts that are currently available based on the plugins you have enabled |
| [`brew`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/brew)                           | Adds aliases for common Homebrew commands                                                   |
| [`colored-man-pages`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/colored-man-pages) | Adds colors to man pages                                                                    |
| [`command-not-found`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/command-not-found) | Suggests package installation if command not found                                          |
| [`common-aliases`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/common-aliases)       | Provides many useful aliases and functions                                                  |
| [`copyfile`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/copyfile)                   | Copies content of a file to clipboard                                                       |
| [`copypath`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/copypath)                   | Copies current directory path to clipboard                                                  |
| [`dirhistory`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/dirhistory)               | Adds keyboard shortcuts for directory navigation                                            |
| [`git`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/git)                             | Provides aliases and functions for Git                                                      |
| [`git-prompt`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/git-prompt)               | Adds Git status info to prompt                                                              |
| [`macos`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/macos)                         | Adds macOS-specific functions and aliases                                                   |
| [`sudo`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/sudo)                           | Press ESC twice to add sudo to current command                                              |
| [`tmux`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/tmux)                           | Provides aliases for tmux, the terminal multiplexer                                         |
| [`web-search`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/web-search)               | Adds aliases for searching the web from terminal                                            |
| [`yarn`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/yarn)                           | Adds completion and aliases for Yarn                                                        |
| [`you-should-use`](https://github.com/MichaelAquilina/zsh-you-should-use)                       | Reminds you of existing aliases                                                             |
| [`zsh-autosuggestions`](https://github.com/zsh-users/zsh-autosuggestions)                       | Fish-like autosuggestions                                                                   |
| [`zsh-bat`](https://github.com/fdellwing/zsh-bat)                                               | Syntax highlighting using bat                                                               |
| [`zsh-syntax-highlighting`](https://github.com/zsh-users/zsh-syntax-highlighting)               | Fish-like syntax highlighting                                                               |

## Modern CLI Tools

A set of modern command-line tools are installed via Homebrew and wired into `.zshrc`:

| Tool                                                | Replaces       | Key usage                                                          |
| --------------------------------------------------- | -------------- | ----------------------------------------------------------------- |
| [`eza`](https://github.com/eza-community/eza)       | `ls`           | `ll` (long+git), `la` (all), `lla`, `lt` (tree), `lta` (tree+all+git) |
| [`zoxide`](https://github.com/ajeetdsouza/zoxide)   | `cd` / `z`     | `z <dir>` jump by frecency, `zi` interactive picker               |
| [`fzf`](https://github.com/junegunn/fzf)            | —              | `Ctrl-T` insert file, `Alt-C` cd into dir, `**<Tab>` completion   |
| [`atuin`](https://github.com/atuinsh/atuin)         | shell history  | `Ctrl-R` searchable history; `Ctrl-S` cycles scope (global/dir/…) |
| [`git-delta`](https://github.com/dandavison/delta)  | git pager      | automatic on `git diff` / `show` / `log -p`; `n`/`N` navigate     |
| [`thefuck`](https://github.com/nvbn/thefuck)        | —              | `fuck` (or `fk`) corrects the previous mistyped command           |
| [`navi`](https://github.com/denisidoro/navi)        | —              | `Ctrl-G` interactive cheatsheet; insert commands into the prompt  |

> **Note:** `fzf` owns `Ctrl-T`/`Alt-C`; `atuin` owns `Ctrl-R`. `git-delta` is configured in `~/.gitconfig` (gruvbox-dark theme). `navi` cheats live in `.config/navi/cheats/` (version-controlled via `NAVI_PATH`).

### Learning Nudges

To build muscle memory for the new tools, typing `ls` or `cd` prints a one-time-per-session reminder (e.g. *"try eza / z"*) and then runs the command normally. Remove the `LEARNING NUDGES` block in `.zshrc` once the habits stick.

## Custom Aliases

```bash
# File listing (eza)
alias ll="eza -l --icons --git --group-directories-first"   # long list + git status
alias la="eza -a --icons --group-directories-first"          # all files (incl. hidden)
alias lla="eza -la --icons --git --group-directories-first"  # long list, all files
alias lt="eza --tree --level=2 --icons --group-directories-first"        # tree view
alias lta="eza --tree --level=2 -a --git --icons --group-directories-first"  # tree + all + git

# thefuck
alias fk=fuck   # short alias for the command corrector
```

## Additional Configuration

- **NVM**: Node Version Manager is configured and loaded automatically
- **BAT Theme**: Set to `gruvbox-dark` for syntax highlighting
- **Autosuggestions**: Highlight style set to `fg=60`
- **fzf colors**: `FZF_DEFAULT_OPTS` set to a Gruvbox Dark Hard palette

## Plugin Highlights

### Navigation Plugins

- **zoxide** - Jump to frequently used directories with `z <partial-directory-name>` (replaces the old `z` plugin; `zi` for an interactive fzf picker)
- **dirhistory** - Use keyboard shortcuts to navigate directory history

### Development Plugins

- **git** - Extensive Git aliases like `gst` (git status), `gco` (git checkout), etc.
- **yarn** - Yarn command completion and aliases
- **you-should-use** - Reminds you when you could have used an existing alias

### Productivity Plugins

- **copyfile** - Use `copyfile filename` to copy file contents to clipboard
- **copypath** - Use `copypath` to copy current directory path
- **web-search** - Search from terminal: `google search-term`, `stackoverflow query`, etc.

