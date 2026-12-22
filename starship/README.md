# Starship — Forest theme

Tema prompt [Starship](https://starship.rs) bernama **Forest** untuk shell (fish, zsh, bash, …).
Tema ini menampilkan segmen berwarna untuk OS, user, direktori, git, bahasa pemrograman, dan jam.

![preview](preview.png)

## Isi folder

| File | Fungsi |
|---|---|
| `starship.toml` | Konfigurasi tema Forest |
| `preview.png` | Contoh tampilan prompt |

## 1. Install Starship

Pilih salah satu sesuai sistem:

- **Arch / CachyOS:** `sudo pacman -S starship`
- **NixOS:** tambahkan `pkgs.starship` ke `environment.systemPackages`, atau dengan Home Manager:
  ```nix
  programs.starship.enable = true;
  ```
- **Script resmi (semua distro):**
  ```sh
  curl -sS https://starship.rs/install.sh | sh
  ```
- **Cara lain:** lihat [panduan instalasi resmi](https://starship.rs/guide/#%F0%9F%9A%80-installation)

Verifikasi: `starship --version`

## 2. Letakkan file konfigurasi

Secara default Starship membaca konfigurasi dari:

```
~/.config/starship.toml      # atau $XDG_CONFIG_HOME/starship.toml
```

### Opsi A — Symlink (disarankan, biar selalu sinkron dengan repo)

```sh
mkdir -p ~/.config
ln -sf ~/Projects/dotfiles/starship/starship.toml ~/.config/starship.toml
```

### Opsi B — Copy biasa

```sh
mkdir -p ~/.config
cp starship.toml ~/.config/starship.toml
```

### Opsi C — Lokasi custom

Kalau mau file tetap di tempat lain, set variabel environment `STARSHIP_CONFIG`:

```sh
# fish
set -gx STARSHIP_CONFIG ~/Projects/dotfiles/starship/starship.toml
```

```sh
# bash / zsh
export STARSHIP_CONFIG=~/Projects/dotfiles/starship/starship.toml
```

## 3. Aktifkan di shell

Tambahkan baris init Starship ke file konfigurasi shell-mu, lalu buka terminal baru:

- **Fish** — `~/.config/fish/config.fish`
  ```fish
  starship init fish | source
  ```
- **Zsh** — `~/.zshrc`
  ```sh
  eval "$(starship init zsh)"
  ```
- **Bash** — `~/.bashrc`
  ```sh
  eval "$(starship init bash)"
  ```

## 4. NixOS / Home Manager (opsional)

Kalau repo ini dipakai untuk mendefinisikan sistem NixOS, pasang config lewat Home Manager:

```nix
home.file.".config/starship.toml".source = ./starship/starship.toml;
```

## Troubleshooting

- Prompt tidak berubah → pastikan baris `starship init …` ada di config shell dan buka terminal baru.
- Tema tidak muncul → cek `~/.config/starship.toml` ada dan isinya benar (`starship config` untuk membuka editor).
- Cek konfigurasi yang terbaca: `starship print-config` (nama file aktif ada di baris `config_file`).
