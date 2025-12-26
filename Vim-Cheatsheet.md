# Vim Cheatsheet

## Motion Commands

### Line Navigation

| Command | Description                                           |
| ------- | ----------------------------------------------------- |
| `0`     | Move to the **beginning** of the line (column 0)      |
| `_`     | Move to the **first non-blank character** of the line |
| `$`     | Move to the **end** of the line                       |

### Character Finding

| Command   | Description                                                                        |
| --------- | ---------------------------------------------------------------------------------- |
| `f{char}` | **Find** forward: jump to the next occurrence of `{char}` on the current line      |
| `F{char}` | **Find** backward: jump to the previous occurrence of `{char}` on the current line |
| `t{char}` | **Till** forward: jump to just before the next occurrence of `{char}`              |
| `T{char}` | **Till** backward: jump to just after the previous occurrence of `{char}`          |
| `;`       | Repeat the last `f`, `F`, `t`, or `T` motion **forward**                           |
| `,`       | Repeat the last `f`, `F`, `t`, or `T` motion **backward**                          |

## Operators

| Command     | Description                                                      |
| ----------- | ---------------------------------------------------------------- |
| `d{motion}` | **Delete** text covered by motion (e.g., `d$`, `dw`, `df)`)      |
| `c{motion}` | **Change** text covered by motion (delete and enter insert mode) |
| `y{motion}` | **Yank** (copy) text covered by motion                           |

### Common Operator Combinations

- `dd` - Delete entire line
- `cc` - Change entire line
- `yy` - Yank entire line
- `d$` - Delete to end of line
- `c0` - Change to beginning of line
- `y_` - Yank from first non-blank character to cursor
- `dt{char}` - Delete till (before) character
- `cf{char}` - Change up to and including character

## Visual Mode

| Command  | Description                                      |
| -------- | ------------------------------------------------ |
| `v`      | Enter **visual mode** (character-wise selection) |
| `V`      | Enter **visual line mode** (line-wise selection) |
| `Ctrl+v` | Enter **visual block mode** (block selection)    |

### In Visual Mode

- Use motion commands to expand selection
- Press operator keys (`d`, `c`, `y`) to apply action to selection
- Press `Esc` to exit visual mode

## Tips

- **Operators + Motions**: Vim's power comes from combining operators (`d`, `c`, `y`) with motions (`$`, `_`, `f`, `t`)
- **Repeat with `.`**: After using an operator+motion, press `.` to repeat the action
- **Count prefix**: Add numbers before commands (e.g., `3dd` deletes 3 lines, `2f)` finds second occurrence of `)`)

