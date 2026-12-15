# Real-Time Track Separation (AI Stems)

RustyDJ lets you isolate or mute **Vocals (`VOC`)**, **Drums (`DRM`)**, and **Instruments (`INS`)** independently on each deck in real time:

- **Left-click** `VOC`, `DRM`, or `INS` in a deck header to **Mute / Unmute** that stem.
- **Right-click** any stem button to **Solo** it (e.g. instant Acapella or Drum-only loop); right-click again to restore all stems.

---

## Two Separation Engines

### 1. Built-In Pure-Rust STFT HPSS + Center-Vocal Engine
- Works completely offline with zero extra dependencies.
- Runs a 2048-point 75%-overlap-add STFT with 2D-median Harmonic-Percussive Source Separation (HPSS) and spectral center-pan Wiener vocal extraction.
- Exact partition-of-unity reconstruction: with all 3 stems enabled, output equals the original track bit-for-bit.

### 2. Optional Studio-Grade Neural AI Stems (Meta HTDemucs)
For studio-grade neural separation (clean acapellas, punchy drum isolation, minimal bleed):

```bash
python3 -m venv ~/.local/share/rustydj/venv
~/.local/share/rustydj/venv/bin/pip install demucs numpy
```

**How it works under the hood:**
- RustyDJ runs `htdemucs` directly through your venv's Python (detected automatically via shebang) using lossless `f32` PCM from the already-decoded track buffer and Python's standard `wave` module—avoiding `torchaudio.load/save` and `torchcodec` compatibility issues on PyTorch 2.9+.
- Automatically runs on **NVIDIA CUDA** when available, with automatic fallback to **CPU** on VRAM/driver errors.
- Resamples stems cleanly back to the track's exact native sample rate (e.g. `48 kHz`) for 1:1 frame accuracy.

---

## Automatic Analysis & Permanent Disk Cache

- By default (**`⚙ Preferences → STEMS & AI → Auto-Analyze AI Stems on Track Load`**), loading a track automatically runs HTDemucs in the background (or falls back to STFT if HTDemucs is not installed).
- Separated stems are cached permanently under:
  ```text
  ~/.local/share/rustydj/stems/<track-path-hash>/{vocals,drums,bass,other}.wav
  ```
- Reloading a previously separated track loads the studio-grade AI stems from disk in **under 0.5 seconds** (badge lights up green **`AI`**).
- Click the **`AI+`** badge on a deck anytime to manually upgrade an STFT-separated track to Neural AI stems.
