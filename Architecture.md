# Architecture & Real-Time Audio Design

RustyDJ is engineered around strict **real-time audio isolation**: UI rendering, SQLite queries, file decoding, MIDI I/O, and AI stem separation never block the audio callback thread.

---

## Thread & Dataflow Architecture

```text
┌───────────────────────────┐      rtrb (lock-free SPSC)      ┌──────────────────────────────┐
│  UI Thread (wgpu / egui)  │ ──────────────────────────────► │                              │
│  60–144 FPS GPU Waveforms │ ◄────────────────────────────── │    Real-Time Audio Thread    │
└───────────────────────────┘     triple_buffer (wait-free)   │  PipeWire/JACK or CPAL CB    │
                                                              │                              │
┌───────────────────────────┐      rtrb (lock-free SPSC)      │   AudioEngineRt::process()   │
│  MIDI Thread (ALSA-Seq)   │ ──────────────────────────────► │  • Zero heap allocations     │
│  Hot-plug, Learn, 52 LEDs │ ◄────────────────────────────── │  • Zero mutexes / syscalls   │
└───────────────────────────┘     AtomicU64 (AtomicLedState)  │  • 256-frame RT sub-blocks   │
                                                              └──────┬───────────────┬───────┘
┌───────────────────────────┐      rtrb (LoadTrack / Stems)          │ rtrb (f32)    │ rtrb (old Arcs)
│  Background Workers       │ ───────────────────────────────────────┼───────────────┼──────────────┐
│  • Symphonia Decoder      │                                        ▼               ▼              │
│  • STFT / HTDemucs Stems  │                             ┌──────────────────┐ ┌──────────────────┐ │
│  • Batch Library Analyzer │                             │ WAV Disk Writer  │ │ Off-Thread GC    │ │
└───────────────────────────┘                             │ (16-bit Stereo)  │ │ Reaper Threads   │ │
                                                          └──────────────────┘ └──────────────────┘ │
```

---

## DSP Signal Chain (Per Deck)

1. **Transport & Time-Stretching:**
   - Standard / Scratch / Reverse / Vinyl Brake: **4-point cubic Hermite interpolator** with 2-stage critically damped vinyl platter inertia (`18 ms/stage`), velocity-proportional soft mute, and per-channel DC blocker.
   - Master Tempo (`MT`) / Key-Shift: **RubberBand R3** (`EngineFiner` + `WindowShort`) via safe C-FFI with incremental sub-block retrieval (`while written < needed`) so large PipeWire/ALSA buffers never underfill.
2. **Real-Time Stems Mixing:** 3-stem PCM sum (`Vocal + Drums + Inst`) with per-stem click-free `ParamSmoother` gains (or real-time fallback isolator while background stems compute).
3. **Gain Staging:** Auto-Gain (`-13 dBFS` RMS target) × smoothed Channel Trim × transport click-free envelope.
4. **Channel Strip:** Linkwitz-Riley 4th-order 3-band Isolator EQ (`250 Hz` / `2.5 kHz`, Full-Kill to `+6 dB`) → Cytomic TPT State-Variable bipolar Color Filter (LPF/HPF).
5. **Beat FX & Summing:** Pre-allocated BPM-synced Beat FX (`Echo`, `Reverb`, `Flanger`, `Trans`, `Bitcrush`) insertable on Deck 1, Deck 2, or Master → Channel Faders × Crossfader (`Smooth` constant-power or `Sharp Cut`) + 8-slot Sampler → Soft-clipper (`tanh` knee at `0.85`).
6. **Dual Output Bus:**
   - **Master Out (Ch 1–2):** Post-fader Master sum (+ optional lock-free WAV recorder feed).
   - **Headphone Cue Out (Ch 3–4):** Pre-fader Deck 1/2 Cue mix blended with Master via `Cue/Master Mix` knob.

---

## High-FPS GPU Waveform Pipeline

To maintain rock-solid 60–144 FPS even on large monitors:
- Zoom waveforms, overview strips, and browser preview bars are built as **single raw `egui::Mesh` batches** (4 vertices / 6 indices per bar, bypassing `epaint`'s CPU stroke tessellator completely).
- Bar columns are anchored to track-frame boundaries (`frames_per_col`) so peaks glide across sub-pixels with zero shimmer.
- A per-deck **Phase-Locked Visual Clock (PLL)** smooths out bursty ALSA/PipeWire callback intervals while snapping immediately on Seek, Loop wrap, Hot-Cue jump, or Vinyl Scratch.

---

## Crate Responsibilities

- **`rustydj-dsp`**: Pure DSP building blocks (zero OS/audio-driver dependencies except `librubberband` C-FFI).
- **`rustydj-audio-engine`**: Real-time engine state, lock-free queues, decoder, stems worker, WAV recorder, JACK & CPAL backends.
- **`rustydj-midi`**: Universal MIDI port scanner, built-in controller parsers, Live MIDI Learn + mapping persistence, Pioneer LED diff engine, SysEx hardware sync.
- **`rustydj-library`**: SQLite persistence (`tracks`, `playlists`, `history`, `pinned_folders`), `lofty` metadata scanner, and native Linux file explorer.
- **`rustydj-app`**: Native `eframe`/`wgpu` UI, GPU waveform renderer, custom hardware widgets, XDG settings persistence, and Linux `.desktop`/icon self-registration.
