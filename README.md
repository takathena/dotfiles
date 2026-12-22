# dotfiles

Konfigurasi pribadi untuk **Arch Linux (CachyOS)** dengan **niri + DMS (DankMaterialShell)**, **fish**, **starship**, dan **opencode**.

## Struktur

| Folder | Isi |
|---|---|
| `starship/` | Tema prompt **Forest** untuk Starship (`starship.toml`, `preview.png`, panduan di `README.md`) |
| `home/` | File dotfile di `$HOME`: `.bashrc`, `.bash_profile`, `.profile`, `.zshrc`, `.gitconfig` |
| `config/` | Isi `~/.config/`: `fish/`, `niri/`, `dms/`, `shelly/`, `opencode/`, `environment.d/`, `gtk-3.0/`, `gtk-4.0/`, `konsolerc`, `konsolesshconfig`, `mimeapps.list`, `user-dirs.dirs` |
| `local/share/konsole/` | Profil & colorscheme Konsole (`d.profile`, `Breeze.colorscheme`) |
| `packages/` | `pkglist.txt` (182 paket eksplisit repo resmi) & `aur-pkglist.txt` (4 paket AUR) |

## Cara pasang ulang (restore / symlink)

Dari root repo (`~/Projects/dotfiles`):

```sh
# 1. dotfiles di $HOME (.bashrc, .zshrc, .gitconfig, dll)
for f in home/.*; do
  [ -f "$f" ] && ln -sf "$PWD/$f" "$HOME/$(basename "$f")"
done

# 2. isi ~/.config
mkdir -p ~/.config
cp -rs "$PWD/config/." ~/.config/

# 3. profil Konsole
mkdir -p ~/.local/share/konsole
cp -rs "$PWD/local/share/konsole/." ~/.local/share/konsole/

# 4. starship (lihat starship/README.md)
mkdir -p ~/.config
ln -sf "$PWD/starship/starship.toml" ~/.config/starship.toml
```

> `cp -rs` membuat **symlink** (bukan copy), jadi perubahan di home tetap mengarah ke repo.
> Kalau file asli sudah ada dan ingin ditimpa, tambahkan `--remove-destination`.

### Restore paket

```sh
# paket repo resmi
sudo pacman -S --needed - < packages/pkglist.txt

# paket AUR (butuh paru/yay)
paru -S --needed - < packages/aur-pkglist.txt
```

### Update paket list

```sh
pacman -Qqe > packages/pkglist.txt
pacman -Qqm > packages/aur-pkglist.txt
```

## Catatan

- **Tidak di-backup:** token OAuth `gh`, pairing `browse`, profil browser (Firefox/Helium — cookie & login), riwayat shell/atuin, `known_hosts`, file runtime (`service.json`, `fish_variables`, dll).
- Beberapa file desktop (`gtk-*/dank-colors.css`, `niri/dms/colors.kdl`) di-generate otomatis oleh DMS — ikut disimpan supaya warnanya sama saat restore.
- `config/opencode/opencode.json` berisi alamat server model lokal (`10.10.66.101:8080` PolyStrata & `10.10.66.40:20130` 9Router, model `B`) — sesuaikan kalau pindah mesin/jaringan. API key 9Router di backup sengaja memakai `{env:NINE_ROUTER_API_KEY}` (jangan commit key asli); set env var itu atau isi manual setelah restore.
