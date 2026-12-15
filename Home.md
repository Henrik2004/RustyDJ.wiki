# RustyDJ Wiki

Welcome to the **RustyDJ** documentation! Everything in this `docs/` directory is automatically synced to the [GitHub Wiki](https://github.com/Henrik2004/RustyDJ/wiki) via `.github/workflows/wiki-sync.yml`.

![RustyDJ Performance View](images/rustydj-main.png)

## Guides

1. [**Installation & Building from Source**](Installation) — Dependencies for Linux (Arch, Ubuntu/Debian, Fedora), macOS, and Windows.
2. [**Audio Setup (PipeWire / JACK / 4-Channel Cue)**](Audio-Setup-PipeWire) — Setting up dedicated Master (1–2) + Headphone Cue (3–4) outputs and low-latency audio tuning.
3. [**MIDI Controllers & Live MIDI Learn**](MIDI-Controllers) — Built-in profiles (Pioneer/AlphaTheta, Numark, Hercules), mapping any USB-MIDI controller, SysEx knob sync, and LED feedback.
4. [**Real-Time Track Separation (AI Stems)**](AI-Stems) — Built-in STFT HPSS + Vocal separation vs Meta HTDemucs Neural AI (CUDA/CPU), caching, and Mute/Solo workflows.
5. [**Keyboard & Mouse Shortcuts**](Keyboard-Shortcuts) — Full hardware-free mixing controls and UI tips.
6. [**Architecture & Real-Time Audio Design**](Architecture) — Thread separation, lock-free ringbuffers, DSP signal chain, GPU Mesh waveform rendering, and workspace crates.

## Configuration & Data Paths

| Purpose | Linux | macOS | Windows |
|---|---|---|---|
| Persistent App Settings | `~/.config/rustydj/settings.conf` | `~/Library/Application Support/rustydj/settings.conf` | `%APPDATA%\rustydj\settings.conf` |
| Per-Controller MIDI Mappings | `~/.config/rustydj/mappings/` | `~/Library/Application Support/rustydj/mappings/` | `%APPDATA%\rustydj\mappings\` |
| SQLite Library & Hot-Cues | `~/.local/share/rustydj/library.db` | `~/Library/Application Support/rustydj/library.db` | `%LOCALAPPDATA%\rustydj\library.db` |
| Cached Neural AI Stems | `~/.local/share/rustydj/stems/` | `~/Library/Application Support/rustydj/stems/` | `%LOCALAPPDATA%\rustydj\stems\` |
| Optional HTDemucs Venv | `~/.local/share/rustydj/venv/` | `~/Library/Application Support/rustydj/venv/` | `%LOCALAPPDATA%\rustydj\venv\` |
| Master WAV Recordings | `~/Music/RustyDJ_Recordings/` | `~/Music/RustyDJ_Recordings/` | `%USERPROFILE%\Music\RustyDJ_Recordings\` |
