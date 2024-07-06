Welcome to the tool-settings wiki!

- [Alacritty](#Alacritty)
- [Tmux](#Tmux)
- [GitHub Markdown Preview](#GitHub-Markdown-Preview)

# Alacritty
## Config file
- Path: `~/.config/alacritty/alacritty.yml`
- Reference: [alacritty.yml](https://github.com/liuminhaw/tool-settings/blob/master/alacritty/alacritty.yml)
## Requirements
- [Nerd Fonts](https://www.nerdfonts.com/): fonts install path `~/.local/share/fonts`
    - FiraCode
    - IntoneMono
- [Catppuccin for Alacritty](https://github.com/catppuccin/alacritty): Install `Mocha`
## Installation
https://github.com/alacritty/alacritty?tab=readme-ov-file#installation

# Tmux
## Config File
- Path: `~/.config/tmux/tmux.conf`
- Reference: [tmux.conf](https://github.com/liuminhaw/tool-settings/blob/master/tmux/tmux.conf)
## Requirements
- [Tmux Plugin Manager](https://github.com/tmux-plugins/tpm)
## Installation
https://github.com/tmux/tmux/wiki/Installing
## Commands
Reload Tmux environment
```bash
# type this in terminal if tmux is already running
tmux source ~/.config/tmux/tmux.conf
```
Installing plugins via tpm
1. Add new plugin to `~/.tmux.conf` with `set -g @plugin '...'`
1. Press `prefix + I` (capital i, as in Install) to fetch the plugin.

# GitHub Markdown Preview
## Requirements
- [GitHub CLI](https://cli.github.com/)
## Installation
https://github.com/yusukebe/gh-markdown-preview
## Set Alias
In `~/.bash_aliases` file
```bash
alias ghmd='gh markdown-preview'
```


