# Installation

## Quick Install

### Cargo (Recommended)

If you have Rust installed:

```bash
cargo install spotatui
```

### Windows
```bash
winget install spotatui
```


### macOS
```bash
brew tap LargeModGames/spotatui
brew install spotatui
```

spotatui uses the `portaudio` backend for better stability and bluetooth device support (AirPods, etc.):

```bash
brew install portaudio
```

### Pre-built Binaries

Download from [GitHub Releases](https://github.com/LargeModGames/spotatui/releases/latest):

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit) | `spotatui-windows-x86_64.zip` |
| Linux (Ubuntu, Arch, Fedora, etc.) | `spotatui-linux-x86_64.tar.gz` |
| macOS (Intel) | `spotatui-macos-x86_64.tar.gz` |
| macOS (Apple Silicon M1/M2/M3) | `spotatui-macos-aarch64.tar.gz` |

Checksums (`.sha256`) are provided if you want to verify the download.

### Arch Linux (AUR)

```bash
yay -S spotatui
# or
paru -S spotatui
```

---

## Platform-Specific Requirements

### Linux

For audio visualization, you need PipeWire installed:

```bash
# Debian/Ubuntu
sudo apt-get install libpipewire-0.3-0

# Arch Linux (already included with pipewire)
sudo pacman -S pipewire

# Fedora (already included with pipewire)
sudo dnf install pipewire
```

> **Note:** Most modern Linux distributions already have PipeWire installed by default.

---

## Building from Source

Ensure you have [Rust](https://www.rust-lang.org/tools/install) installed.

### Prerequisites

**macOS:**
```bash
brew install portaudio
```

**Linux (Debian/Ubuntu):**
```bash
sudo apt-get install libssl-dev libasound2-dev pkg-config
```

**Linux (Arch):**
```bash
sudo pacman -S openssl alsa-lib pkg-config
```

**Linux (Fedora):**
```bash
sudo dnf install openssl-devel alsa-lib-devel pkg-config
```

### Build

```bash
git clone https://github.com/LargeModGames/spotatui.git
cd spotatui
```

**macOS:**
```bash
cargo install --path . --no-default-features --features telemetry,streaming,portaudio-backend,audio-viz-cpal
```

**Linux/Windows:**
```bash
cargo install --path .
```

**Nix:**
```bash
nix-build
```

---

## Updating

When a new version is available, you'll see a popup notification on startup. To update:

1. Close spotatui
2. Run:
   ```bash
   spotatui update --install
   ```

If you installed via a package manager (AUR, cargo, etc.), update through there instead.

---

## Command-Line Usage

Beyond the TUI, spotatui has a full command-line interface for scripting playback, searching, and
managing plugins — see **[CLI Usage](CLI-Usage)** for the complete reference.

Useful top-level flags:

| Flag | Purpose |
| --- | --- |
| `-c, --config <PATH>` | Use a custom config file |
| `--completions <SHELL>` | Print shell completions (`bash`/`zsh`/`fish`/`power-shell`/`elvish`) |
| `--reconfigure-auth` | Forget the cached Spotify login and log in again |
| `-U, --no-update` | Skip the auto-update check on this launch |
| `-t, --tick-rate <MS>` | Override the UI tick rate |

---

## Connecting to Spotify

spotatui talks to Spotify the way the official app does. It needs no Spotify developer app and no
client ID, and Spotify in spotatui needs a **Premium** account.

To log in, pick Spotify on the first run, or press `d` and pick Spotify later. spotatui shows a short
code and opens Spotify's pairing page in your browser. Confirm the code there; the login is cached, so
this happens once. Run `spotatui --reconfigure-auth` to forget the login and log in again, for example
with another account.

A `client.yml` from an older version stays on disk and is no longer used for the login. spotatui copies
its native-streaming settings and saved device into `config.yml` and `state.yml` once.
