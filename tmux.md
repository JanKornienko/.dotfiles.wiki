# tmux

## Key Bindings

**Prefix Key**: `Ctrl-B` (default tmux prefix)

### Pane Navigation (Vi mode)

- `h` - Move to left pane
- `j` - Move to down pane
- `k` - Move to up pane
- `l` - Move to right pane
- `Ctrl-h/j/k/l` - Navigate seamlessly between tmux panes and Neovim splits (vim-tmux-navigator)

### Window Management

- `Shift + Left Arrow` - Previous window
- `Shift + Right Arrow` - Next window

### Pane Splitting

- `|` - Split window horizontally (maintains current directory)
- `-` - Split window vertically (maintains current directory)

### Configuration

- `r` - Reload tmux configuration

### Plugin Management

- `Ctrl-B` then `I` - Install plugins
- `Ctrl-B` then `U` - Update plugins
- `Ctrl-B` then `Alt + u` - Uninstall plugins

## Features

- **Mouse Support**: Enabled for clickable windows, panes, and resizable panes
- **Vi Mode Keys**: Enabled for copy mode
- **Window Indexing**: Starts from 1 instead of 0
- **Theme**: Gruvbox Dark Hard color scheme
- **Status Bar**: Shows session name, date, and time

## Plugins

Managed via [TPM (Tmux Plugin Manager)](https://github.com/tmux-plugins/tpm):

| Plugin                        | Description                                      |
| ----------------------------- | ------------------------------------------------ |
| `tmux-plugins/tpm`            | Tmux Plugin Manager                              |
| `tmux-plugins/tmux-sensible`  | Basic tmux settings everyone can agree on        |
| `tmux-plugins/tmux-resurrect` | Persists tmux environment across system restarts |
| `tmux-plugins/tmux-continuum` | Continuous saving of tmux environment            |
| `tmux-plugins/tmux-yank`      | System clipboard integration                     |

### Plugin Installation

1. Press `Ctrl-B` then `I` to install plugins
2. Press `Ctrl-B` then `U` to update plugins
3. Press `Ctrl-B` then `alt + u` to uninstall plugins

### Plugin Features

- **Automatic Restore**: Enabled - tmux sessions are automatically restored on system restart
- **Pane Contents**: Captured and restored with sessions

## Configuration Notes

- The tmux configuration uses Gruvbox Dark Hard theme colors
- All pane splits maintain the current directory path
- Seamless integration with Neovim via vim-tmux-navigator plugin

## Common Workflows

### Session Management

```bash
# Create new session
tmux new -s session-name

# Attach to session
tmux attach -t session-name

# List sessions
tmux ls

# Kill session
tmux kill-session -t session-name
```

### Window Workflow

1. `Ctrl-B` + `c` - Create new window
2. `Ctrl-B` + `,` - Rename window
3. `Shift + Left/Right Arrow` - Navigate between windows
4. `Ctrl-B` + `&` - Kill current window

### Pane Workflow

1. `Ctrl-B` + `|` - Split horizontally
2. `Ctrl-B` + `-` - Split vertically
3. `Ctrl-B` + `h/j/k/l` or `Ctrl-h/j/k/l` - Navigate panes
4. `Ctrl-B` + `x` - Kill current pane
5. Hold `Ctrl-B` and use arrow keys to resize panes (with mouse enabled, just drag)

