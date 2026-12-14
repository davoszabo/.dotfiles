<p align="center"><img src="desktop/icons/devenv.svg" alt="DEVENV launcher icon" width="96"></p>

# Overview

This is my configurations for linux distros.

## Layout

- `.config`, `.bashrc.d`, dotfiles in the root: symlinked into `$HOME` by `install.sh`.
- `desktop/applications`: `.desktop` launchers (DEVENV, Herdr), symlinked into `~/.local/share/applications`.
- `desktop/icons`: launcher icons, symlinked into `~/.local/share/icons/hicolor` (svg to `scalable`, png to `128x128`); launchers use them by name, e.g. `Icon=devenv`.
- `utils`: helper scripts, not linked.

