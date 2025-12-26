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

### Paragraph/Block Navigation

| Command | Description                                                  |
| ------- | ------------------------------------------------------------ |
| `{`     | Move **backward** to the beginning of the previous paragraph |
| `}`     | Move **forward** to the beginning of the next paragraph      |

### Matching Pairs

| Command | Description                                                      |
| ------- | ---------------------------------------------------------------- |
| `%`     | Jump to **matching pair**: `()`, `[]`, `{}`, or matching keyword |

**What `%` matches:**

- Parentheses: `(` ↔ `)`
- Square brackets: `[` ↔ `]`
- Curly braces: `{` ↔ `}`
- HTML/XML tags: `<div>` ↔ `</div>`
- Some language keywords: `if`/`endif`, `#ifdef`/`#endif`, etc.

**Useful with operators:**

- `d%` - Delete from cursor to matching pair
- `y%` - Yank from cursor to matching pair
- `c%` - Change from cursor to matching pair
- `v%` - Visual select to matching pair

### Search

| Command      | Description                                                  |
| ------------ | ------------------------------------------------------------ |
| `/{pattern}` | **Search forward** for `{pattern}` (press Enter to execute)  |
| `?{pattern}` | **Search backward** for `{pattern}` (press Enter to execute) |
| `*`          | **Search forward** for the word under the cursor             |
| `#`          | **Search backward** for the word under the cursor            |
| `n`          | Jump to the **next** match in the same direction             |
| `N`          | Jump to the **previous** match (opposite direction)          |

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

## Number Operations

| Command  | Description                                    |
| -------- | ---------------------------------------------- |
| `Ctrl+a` | **Increment** the number under or after cursor |
| `Ctrl+x` | **Decrement** the number under or after cursor |

**Features:**

- Works with decimal, hexadecimal (0x), octal (0), and binary (0b) numbers
- Can use count prefix: `10<Ctrl+a>` increments by 10
- In visual block mode: creates a sequence when applied to multiple lines
- Cursor doesn't need to be exactly on the number, just on the same line before it

**Examples:**

- Cursor on `42` → press `Ctrl+a` → becomes `43`
- Cursor on `99` → press `5<Ctrl+a>` → becomes `104`
- Visual block select multiple `1`s → press `g<Ctrl+a>` → creates sequence `1, 2, 3, 4...`

## Text Objects

Text objects allow you to operate on semantic units of text. Use with operators (`d`, `c`, `y`) or visual mode (`v`).

### Inside vs Around

| Modifier | Description                                                  |
| -------- | ------------------------------------------------------------ |
| `i`      | **Inside**: selects content without surrounding delimiters   |
| `a`      | **Around**: selects content including surrounding delimiters |

### Common Text Objects

| Object  | Description                 |
| ------- | --------------------------- |
| `w`     | Word                        |
| `W`     | WORD (whitespace-separated) |
| `s`     | Sentence                    |
| `p`     | Paragraph                   |
| `""`    | Double quotes               |
| `''`    | Single quotes               |
| `` ` `` | Backticks                   |
| `()`    | Parentheses (also `b`)      |
| `{}`    | Curly braces (also `B`)     |
| `[]`    | Square brackets             |
| `<>`    | Angle brackets              |
| `t`     | HTML/XML tags               |

### Text Object Examples

- `diw` - Delete inside word
- `daw` - Delete around word (includes surrounding whitespace)
- `ci"` - Change inside double quotes
- `da"` - Delete around double quotes (includes the quotes)
- `vi(` - Visual select inside parentheses
- `va{` - Visual select around curly braces (includes the braces)
- `yit` - Yank inside HTML/XML tag
- `dat` - Delete around HTML/XML tag (includes tags)
- `yap` - Yank around paragraph (includes blank lines after)
- `dap` - Delete around paragraph (includes blank lines after)
- `cip` - Change inside paragraph (excludes blank lines)
- `vap` - Visual select around paragraph

## Registers and Paste

### Paste Commands

| Command | Description                 |
| ------- | --------------------------- |
| `p`     | **Put/Paste** after cursor  |
| `P`     | **Put/Paste** before cursor |

### Special Registers

| Register | Description                                         |
| -------- | --------------------------------------------------- |
| `"`      | Unnamed register (default for yank/delete/change)   |
| `0`      | Yank register (only stores yanked text)             |
| `_`      | Black hole register (discards deleted/changed text) |
| `+`      | System clipboard                                    |
| `*`      | System selection (primary clipboard on Linux)       |

### Register Usage

- `"{register}{operator}` - Use specific register with operator
- `"0p` - Paste from yank register (preserves last yank)
- `"_d` - Delete to black hole register (doesn't overwrite default register)
- `"+y` - Yank to system clipboard
- `"+p` - Paste from system clipboard

### Useful Register Patterns

- **Paste over without losing clipboard**: In visual mode, use `"_dP` to delete selection to black hole register, then paste before
  - Select text with `v` → press `<leader>p` (mapped to `"_dP`)
  - This preserves what you originally yanked for multiple paste operations

## Visual Mode

| Command  | Description                                      |
| -------- | ------------------------------------------------ |
| `v`      | Enter **visual mode** (character-wise selection) |
| `V`      | Enter **visual line mode** (line-wise selection) |
| `Ctrl+v` | Enter **visual block mode** (block selection)    |

### In Visual Mode

| Command | Description                                                |
| ------- | ---------------------------------------------------------- |
| `o`     | Move cursor to the **other end** of the visual selection   |
| `O`     | Move cursor to the **other corner** (in visual block mode) |

**Other actions:**

- Use motion commands to expand selection
- Press operator keys (`d`, `c`, `y`) to apply action to selection
- Press `Esc` to exit visual mode

**Using `o` to adjust selection:**

- Select text with `v` or `V`
- Press `o` to jump to the opposite end
- Use motions to adjust selection from that end
- Useful for fine-tuning selection boundaries

## Tips

- **Operators + Motions**: Vim's power comes from combining operators (`d`, `c`, `y`) with motions (`$`, `_`, `f`, `t`)
- **Repeat with `.`**: After using an operator+motion, press `.` to repeat the action
- **Count prefix**: Add numbers before commands (e.g., `3dd` deletes 3 lines, `2f)` finds second occurrence of `)`)
