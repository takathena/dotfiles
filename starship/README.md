# Starship — Forest theme

Starship prompt configuration (theme: **forest**).

## Files
- `forest.toml` — starship config, symlink to `~/.config/starship.toml`
- `preview.png` — preview of the prompt

## Usage
```sh
ln -sf ~/dotfiles/starship/forest.toml ~/.config/starship.toml
```

Or with Home Manager:
```nix
home.file.".config/starship.toml".source = ./starship/forest.toml;
```
