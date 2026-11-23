# Dotfiles

Stow-managed packages in this repo:

- `config` -> `~/.config`
- `local` -> `~/.local`
- `stow` -> `~/.stow-global-ignore` (shared ignore rules, including `.DS_Store`)
- `vim` -> `~/.vim`, `~/.vimrc`
- `zsh` -> `~/.zsh`, `~/.zprofile`, `~/.zshrc`

## Restow

Run:

```bash
./scripts/stow.sh
```

This applies all current packages to `$HOME`.

## Manual Stow

If needed:

```bash
stow -t ~ stow
stow -t ~ config local vim zsh
```

## Project picker

All three sessionizers list visited directories in zoxide order when they
fall under the configured project paths and directly contain a `.git`
directory or file. This includes linked worktrees and submodules.
tmux and Herdr use the themed fzf picker from `pick-project`. Rex reads
`pick-project --list` and shows those home-relative paths in its command palette.

Run `rex-sessionizer` to open the palette. Selecting a project reuses its live
indexed session or creates a session for that directory. Escape cancels the
picker. Each sessionizer also accepts a directory argument for a direct jump.
The Rex wrapper uses the locally configured `sessionizer` and `sessionizer_go`
actions.
