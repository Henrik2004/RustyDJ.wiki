# Installation

RustyDJ runs natively on **Linux** (Wayland/X11, PipeWire/JACK/ALSA), **macOS** (Metal, CoreAudio, CoreMIDI), and **Windows** (DX12/Vulkan, WASAPI, WinMM).

---

## Option 1: Download Pre-Built Binaries (Recommended)

Grab the latest release directly from the [**GitHub Releases page**](https://github.com/Henrik2004/RustyDJ/releases) (every release includes `SHA256SUMS.txt` for verification):

### Windows (x86_64)
1. Download `rustydj-*-windows-x86_64.exe` (standalone) or `rustydj-*-windows-x86_64.zip`.
2. Double-click to launch — **no extra DLLs or runtime dependencies required**.
   - *Note:* Beta builds are unsigned, so Windows SmartScreen may show a warning on first launch — click **More info → Run anyway**.

### Arch Linux / CachyOS / EndeavourOS (x86_64)
1. Download `rustydj-*-x86_64.pkg.tar.zst` from Releases.
2. Install natively with `pacman`:
   ```bash
   sudo pacman -U rustydj-*-x86_64.pkg.tar.zst
   ```
3. Launch from your app launcher or via terminal (`pw-jack rustydj` for 4-channel PipeWire/JACK Master + Headphone Cue routing).

### Ubuntu / Debian (amd64)
1. Download `rustydj_*_amd64.deb` from Releases.
2. Install with `apt` (automatically resolves runtime dependencies):
   ```bash
   sudo apt install ./rustydj_*_amd64.deb
   ```
3. Launch `rustydj` (or `pw-jack rustydj` for 4-channel PipeWire/JACK routing).

### Universal Linux (Fedora, openSUSE, etc. — x86_64)
1. Download `rustydj-*-linux-x86_64-portable.tar.gz` from Releases.
2. Extract and run:
   ```bash
   tar -xzf rustydj-*-linux-x86_64-portable.tar.gz
   cd rustydj-*-linux-x86_64-portable
   ./rustydj          # or: pw-jack ./rustydj
   ```
   *(Compiled with the pure-Rust Key-Lock engine so it runs across distros without `librubberband.so` SONAME mismatches.)*

### macOS (Apple Silicon `arm64` & Intel `x86_64`)
1. Download `rustydj-*-macos-arm64.zip` (M1/M2/M3/M4) or `rustydj-*-macos-x86_64.zip` (Intel).
2. Unzip and move `RustyDJ.app` into `/Applications` — **100% self-contained, no Homebrew libraries required**.
3. *Unsigned beta build:* If macOS Gatekeeper blocks first launch, right-click `RustyDJ.app` → **Open**, or run:
   ```bash
   xattr -cr /Applications/RustyDJ.app
   ```

---

## Option 2: Building from Source

### 1. Install System Dependencies

**Arch Linux / CachyOS / EndeavourOS:**
```bash
sudo pacman -S --needed base-devel rust rubberband pipewire pipewire-jack alsa-lib sqlite pkgconf
```

**Ubuntu / Debian (24.04+):**
```bash
sudo apt update
sudo apt install build-essential pkg-config librubberband-dev libasound2-dev \
  libjack-jackd2-dev libsqlite3-dev libwayland-dev libxkbcommon-dev
```

**Fedora:**
```bash
sudo dnf install gcc-c++ pkgconf-pkg-config rubberband-devel alsa-lib-devel \
  pipewire-jack-audio-connection-kit-devel sqlite-devel wayland-devel libxkbcommon-devel
```

**macOS (Apple Silicon & Intel):**
```bash
brew install rubberband pkg-config
```
SQLite is bundled automatically on macOS. `crates/dsp/build.rs` auto-detects Homebrew's `librubberband.dylib` (`/opt/homebrew/lib` and `/usr/local/lib`).

**Windows 10 / 11 (MSVC):**
1. Install [Visual Studio Build Tools (C++ desktop workload)](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and [Rustup](https://rustup.rs).
2. Run `cargo run --release` — zero extra native libraries are required (SQLite is bundled and RustyDJ uses its pure-Rust real-time Key-Lock engine).
3. *(Optional)* To link **RubberBand R3** on Windows, install `rubberband` via `vcpkg` and set `VCPKG_ROOT` or `RUBBERBAND_LIB_DIR` before building.

### 2. Build & Run

```bash
git clone https://github.com/Henrik2004/RustyDJ.git
cd RustyDJ

# Run optimized release build (recommended for live sets)
cargo run --release

# Or build the standalone binary: target/release/rustydj
cargo build --release --bin rustydj
```

### 3. Running the Test Suite

```bash
cargo test --workspace
```

---

## Linux Desktop & Wayland Taskbar Icon Integration

System packages (`.pkg.tar.zst` and `.deb`) install the desktop entry and icons system-wide under `/usr/share/`. When running a portable binary or source build, RustyDJ automatically registers itself on startup for Wayland (`app_id = "rustydj"`) and X11 taskbars, docks, Alt+Tab switchers, and app launchers:

- `~/.local/share/icons/hicolor/256x256/apps/rustydj.png`
- `~/.local/share/icons/hicolor/512x512/apps/rustydj.png`
- `~/.local/share/pixmaps/rustydj.png`
- `~/.local/share/applications/rustydj.desktop`
