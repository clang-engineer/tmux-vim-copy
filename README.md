# tmux-vim-copy

**Vim-style text objects in native tmux copy mode.**

Select words, quotes, paragraphs, and nested brackets without leaving tmux or opening another viewer.

## Highlights

- Characterwise, linewise, and rectangular selection.
- Vim-style inner/around text objects, including multiline brackets.
- Native tmux buffer, navigation, search, and tmux-open integration.
- Python standard library only; no extra Python packages.

## Install

Requires tmux 3.7+ with the required capture-pane features and Python 3.9+.

Add to your tmux configuration before TPM initialization:

```tmux
set -g @plugin 'clang-engineer/tmux-vim-copy'
```

Press `prefix + I` to install. If using tmux-open, declare this plugin after it.

## Keys

Enter copy mode with the standard tmux binding, prefix + `[`.

| Key | Action |
| --- | --- |
| `v` / `V` / `Ctrl-v` | Characterwise / linewise / rectangular selection |
| `y` | Copy the selection; without a selection, use `yy` to copy the current line |
| `O` | Swap the selection endpoints |
| `iw` / `aw`, `iW` / `aW` | Select inside / around a word or whitespace-delimited WORD |
| `ip` / `ap` | Select inside / around a paragraph |
| `i"`, `i'`, `` i` `` and the corresponding `a` combinations | Select inside / around quotes, with escape handling |
| `i(`, `i{`, `i[`, `i<` and the corresponding `a` combinations | Select inside / around nested, multiline brackets |
| `ib` / `ab`, `iB` / `aB` | Aliases for `()` and `{}`, respectively |
| `i)`, `i}`, `i]`, `i>` and the corresponding `a` combinations | Closing bracket keys select the same objects |
| `gg` / `ge` / `gE` | Go to the start of the buffer / end of the previous word / end of the previous WORD |
| `zt` / `zz` / `zb` | Position the cursor line at the top / center / bottom of the screen |

While waiting for a second key after `i`/`a`/`g`/`z`, or the first `y` without a selection, press `Escape`, `Ctrl-c`, `q`, or an unsupported key to cancel without leaving copy mode. Empty or unmatched objects display a message without changing the cursor or existing selection.

Existing tmux word motions, search, and numeric counts remain unchanged. For example, `3w` retains its native tmux behavior. Numeric prefixes for the new Python-backed actions, such as `3iw`, are not supported.

`g` and `z` become prefixes that wait for a second key. Use `gg` for tmux's original single-key `g` action, and `zz` for its original single-key `z` action. In characterwise, linewise, or blockwise mode, pressing the same selection key again clears the selection without leaving copy mode.


## Options

Set these before installing or reloading the plugin.

```tmux
set -g @vim-copy-yank-exit 'on'
set -g @vim-copy-swap-key 'O'
set -g @vim-copy-python 'python3'
```

- `@vim-copy-yank-exit`: defaults to `on`, which exits copy mode after copying. Set it to `off` to keep the selection and remain in copy mode after copying.
- `@vim-copy-swap-key`: the key for swapping selection endpoints; defaults to `O`. Choosing another key may override its existing binding.
- `@vim-copy-python`: a Python executable name or absolute path, without arguments. During installation, the `TMUX_VIM_COPY_PYTHON` environment variable takes precedence over this option. If neither is set, the plugin uses `python3`.

```sh
TMUX_VIM_COPY_PYTHON=/absolute/path/to/python3 bash /absolute/path/to/tmux-vim-copy/vim-copy.tmux
```

The default swap key is uppercase `O`, so it does not take over tmux-open's `o`, `Ctrl-o`, or `S`. You keep the existing copy-mode UI and tmux-open integration; no separate viewer is launched.


## Documentation

[Full manual](docs/manual.md) — all keys, options, manual installation, limitations, tests, and references.

MIT License.
