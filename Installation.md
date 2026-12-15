# Installation & Building from Source

RustyDJ is written in Rust and runs natively on **Linux** (Wayland/X11, PipeWire/JACK/ALSA), **macOS** (Metal, CoreAudio, CoreMIDI), and **Windows** (DX12/Vulkan, WASAPI, WinMM).

## 1. Install System Dependencies

### Arch Linux / CachyOS / EndeavourOS
```bash
sudo pacman -S --needed base-devel rust rubberband pipewire pipewire-jack alsa-lib sqlite pkgconf
```

### Ubuntu / Debian (24.04+)
```bash
sudo apt update
sudo apt install build-essential pkg-config librubberband-dev libasound2-dev \
  libjack-jackd2-dev libsqlite3-dev libwayland-dev libxkbcommon-dev
```

### Fedora
```bash
sudo dnf install gcc-c++ pkgconf-pkg-config rubberband-devel alsa-lib-devel \
  pipewire-jack-audio-connection-kit-devel sqlite-devel wayland-devel libxkbcommon-devel
```

### macOS (Apple Silicon & Intel)
```bash
brew install rubberband pkg-config
```
SQLite is bundled automatically on macOS. `crates/dsp/build.rs` auto-detects Homebrew's `librubberband.dylib` (`/opt/homebrew/lib` and `/usr/local/lib`).

### Windows 10 / 11 (MSVC)
1. Install [Visual Studio Build Tools (C++ desktop workload)](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and [Rustup](https://rustup.rs).
2. Run `cargo run --release` — zero extra native libraries are required! SQLite is compiled from source automatically and RustyDJ uses its pure-Rust real-time Key-Lock engine.
3. *(Optional)* To enable **RubberBand R3** on Windows, install `rubberband` via `vcpkg` and set `VCPKG_ROOT` or `RUBBERBAND_LIB_DIR` before building.

## 2. Build & Run

```bash
git clone https://github.com/Henrik2004/RustyDJ.git
cd RustyDJ

# Run optimized release build (recommended for live sets)
cargo run --release

# Or build the standalone binary: target/release/rustydj
cargo build --release --bin rustydj
```

## 3. Linux Desktop & Wayland Taskbar Icon Integration

On startup, RustyDJ automatically registers itself for Wayland (`xdg_toplevel` `app_id = "rustydj"`) and X11 taskbars, docks, Alt+Tab switchers, and app launchers:

- `~/.local/share/icons/hicolor/256x256/apps/rustydj.png`
- `~/.local/share/icons/hicolor/512x512/apps/rustydj.png`
- `~/.local/share/pixmaps/rustydj.png`
- `~/.local/share/applications/rustydj.desktop`

A template desktop file is also included in [`assets/rustydj.desktop`](../assets/rustydj.desktop) for system-wide packaging (`/usr/share/applications/`).

## 4. Running the Test Suite

```bash
cargo test --workspace
```
