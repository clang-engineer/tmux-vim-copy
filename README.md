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

## Quick start

Enter copy mode with `prefix + [`.

| Key | Action |
|---|---|
| `v` / `V` / `Ctrl-v` | Character / line / block selection |
| `iw` / `aw` | Inner / around word |
| `i"` / `a"` | Inner / around quotes |
| `i(` / `a(` | Inner / around parentheses |
| `ip` / `ap` | Inner / around paragraph |
| `y` / `yy` | Yank selection / current line |
| `O` | Swap selection endpoints |

Text objects operate on terminal text, not a programming-language syntax tree. Copying uses the tmux buffer; clipboard integration depends on your tmux configuration.

## Documentation

[Full manual](docs/manual.md) — all keys, options, manual installation, limitations, tests, and references.

MIT License.
