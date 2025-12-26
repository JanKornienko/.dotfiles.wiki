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
| [`z`](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/z)                                 | Jump to frequently used directories                                                         |
| [`zsh-autosuggestions`](https://github.com/zsh-users/zsh-autosuggestions)                       | Fish-like autosuggestions                                                                   |
| [`zsh-bat`](https://github.com/fdellwing/zsh-bat)                                               | Syntax highlighting using bat                                                               |
| [`zsh-syntax-highlighting`](https://github.com/zsh-users/zsh-syntax-highlighting)               | Fish-like syntax highlighting                                                               |

## Custom Aliases

```bash
# File listing
alias la="ls -a"          # List all files including hidden
alias lla="ls -la"        # List all files with details
```

## Additional Configuration

- **NVM**: Node Version Manager is configured and loaded automatically
- **BAT Theme**: Set to `gruvbox-dark` for syntax highlighting
- **Autosuggestions**: Highlight style set to `fg=60`

## Plugin Highlights

### Navigation Plugins

- **z** - Jump to frequently used directories with `z <partial-directory-name>`
- **dirhistory** - Use keyboard shortcuts to navigate directory history

### Development Plugins

- **git** - Extensive Git aliases like `gst` (git status), `gco` (git checkout), etc.
- **yarn** - Yarn command completion and aliases
- **you-should-use** - Reminds you when you could have used an existing alias

### Productivity Plugins

- **copyfile** - Use `copyfile filename` to copy file contents to clipboard
- **copypath** - Use `copypath` to copy current directory path
- **web-search** - Search from terminal: `google search-term`, `stackoverflow query`, etc.

