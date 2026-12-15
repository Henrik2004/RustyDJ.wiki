# Audio Setup (PipeWire / JACK / 4-Channel Cue)

RustyDJ supports two audio modes automatically:

1. **PipeWire / JACK (Primary — 4-Channel or Stereo):** Dedicated `master_l`, `master_r`, `cue_l`, and `cue_r` ports for full club-style Master (Ch 1–2) + Pre-Fader Headphone Cue (Ch 3–4) monitoring.
2. **CPAL / PipeWire System Default (Automatic Fallback):** Stereo output routed straight to your active Linux desktop output (speakers or headphones) with zero configuration.

---

## Dedicated 4-Channel DJ Controller Setup (Master 1–2 + Headphones 3–4)

Works with Pioneer/AlphaTheta (`DDJ-400`, `DDJ-FLX4`, etc.), Numark, Hercules, Denon, Reloop, Traktor, and any 4-channel class-compliant USB audio interface.

### Step 1: Enable `Pro Audio` Profile in `pavucontrol`
1. Plug in your DJ controller via USB.
2. Open **`pavucontrol`** → **Configuration** tab.
3. Find your DJ controller and change its profile to **`Pro Audio`**.
   This exposes all 4 independent hardware channels (`AUX0`, `AUX1` = Master L/R; `AUX2`, `AUX3` = Headphone Cue L/R) to PipeWire.

### Step 2: Launch via `pw-jack`
```bash
pw-jack cargo run --release
# or, with an installed binary:
pw-jack ./target/release/rustydj
```

RustyDJ automatically detects the 4 physical playback ports of your DJ controller and connects:
- `rustydj:master_l` → Channel 1 (Master L)
- `rustydj:master_r` → Channel 2 (Master R)
- `rustydj:cue_l` → Channel 3 (Headphones L)
- `rustydj:cue_r` → Channel 4 (Headphones R)

You can inspect or customize routing visually at any time using **qpwgraph** or **Helvum**.

---

## Low-Latency PipeWire Quantum Tuning (Optional)

For ultra-tight vinyl scratching and instant Hot-Cue response, you can force a 256-sample PipeWire quantum (`~5.3 ms` @ 48 kHz) just for RustyDJ without affecting other apps:

```bash
PIPEWIRE_LATENCY="256/48000" pw-jack ./target/release/rustydj
```

---

## Troubleshooting

| Symptom | Cause / Fix |
|---|---|
| `PipeWire/JACK unavailable` in logs | Launch with `pw-jack` so `libjack.so` resolves to PipeWire's JACK bridge (`pipewire-jack` package required). |
| No headphone cue separation | Controller profile in `pavucontrol` is still on *Analog Stereo* instead of *Pro Audio* (only 2 channels exposed). |
| Audio plays on wrong device in stereo mode | Check your default output sink in your desktop audio settings or `pavucontrol` → *Playback*. |
