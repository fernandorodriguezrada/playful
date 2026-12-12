<p align="center">
  <img src="docs/assets/banner.svg" alt="Playful — Rust Terminal Music Player" width="100%">
</p>

<p align="center">
  <strong>Keyboard-driven Rust TUI music player powered by mpv JSON IPC, Lofty metadata tags, and Kitty inline album art.</strong>
</p>

<p align="center">
  <a href="#preview">Preview</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#keybindings">Keybindings</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#palette">Palette</a>
</p>

---

## Preview

<p align="center">
  <img src="docs/assets/preview-tui.svg" alt="Playful TUI layout with track list, Kitty album art, and playback bar" width="100%">
</p>

## Highlights

- **Recursive library scanning (`walkdir` + `lofty`):** follows symlinks and reads `mp3`, `flac`, `m4a`, `ogg`, `wav`, `wma`, `aac`, and `opus` tags (title, artist, album, year, genre, track number, duration, bitrate, sample rate, channels, file size, modified date).
- **Inline cover art (`viuer`):** renders embedded album art using the Kitty graphics protocol with responsive wide/narrow layout fallback.
- **Persistent state (`~/.config/playful/config.json`):** remembers your music folder and per-track `play_counts` via XDG `directories`.
- **Clean TUI ergonomics (`ratatui` + `crossterm`):** marquee scrolling on long selected titles, first-launch setup overlay, fullscreen folder switcher (`c`), and an `Alt+;` command palette.

## Requirements

- **mpv** available in `$PATH` (audio backend controlled over JSON IPC):
  - Fedora: `sudo dnf install mpv`
  - Arch: `sudo pacman -S mpv`
  - Debian / Ubuntu: `sudo apt install mpv`
  - macOS: `brew install mpv`
- **Kitty terminal** (recommended for inline album art; other terminals work without cover art).

## Installation

### Pre-built binary (GitHub Releases)

Download the latest archive from [Releases](https://github.com/fernandorodriguezrada/playful/releases):

```bash
tar -xzf playful-linux-x86_64.tar.gz
sudo mv playful /usr/local/bin/
```

### Build from source (Rust 2024 edition)

```bash
cargo install --git https://github.com/fernandorodriguezrada/playful.git
```

Or locally:

```bash
git clone https://github.com/fernandorodriguezrada/playful.git
cd playful
cargo build --release
./target/release/playful
```

## Keybindings

| Key | Action |
| :--- | :--- |
| `↑` / `↓` or `j` / `k` | Navigate track list |
| `PgUp` / `PgDn` | Jump 10 tracks |
| `Home` / `End` | Jump to first / last track |
| `Enter` | Play selected track |
| `Space` | Play / pause |
| `n` / `p` | Next / previous track |
| `←` / `→` | Seek ±5 seconds |
| `,` / `.` | Seek ±15 seconds |
| `s` | Stop playback |
| `+` / `-` | Volume up / down |
| `Alt+;` | Open command palette |
| `c` | Change music folder |
| `r` | Rescan library |
| `q` | Quit |

### Command palette (`Alt+;`)

Supported commands: `help`, `play`, `pause`, `stop`, `next`, `prev`, `volume <0-100>`, `refresh`, `quit`.

## Architecture

```text
src/
├── main.rs      # Terminal init, event loop, and graceful mpv shutdown
├── app.rs       # Application state, key handling, command palette, play counts
├── ui.rs        # Ratatui layout, pastel theme tokens, marquee, overlays
├── library.rs   # Recursive audio scanner, Lofty metadata & embedded cover art
├── player.rs    # mpv process launcher and JSON IPC controller (mpvipc)
└── config.rs    # XDG config persistence (music_folder, play_counts)
```

## Palette

<p align="center">
  <img src="docs/assets/palette.svg" alt="Playful TUI pastel color palette" width="100%">
</p>

## License

MIT
