# MIDI Controllers & Live MIDI Learn

RustyDJ uses a dedicated hot-plugging ALSA-Sequencer MIDI thread (`crates/midi`) that works with **any class-compliant USB-MIDI controller on Linux**.

---

## Built-In Zero-Config Controller Profiles

| Brand / Family | Auto-Detected Models | Support Level |
|---|---|---|
| **Pioneer / AlphaTheta** | `DDJ-400`, `DDJ-FLX4`, `DDJ-FLX6`, `DDJ-FLX10`, `DDJ-RB`, `DDJ-SB2/3`, `DDJ-800`, `DDJ-1000`, `XDJ-*` | Full 14-bit MSB/LSB CCs, capacitive Jogwheel Scratch/Bend, Browse Rotary + Push + Load 1/2, Beat FX, 8 Pads across 5 modes, **52 LEDs** (Transport, Loop IN/OUT/RELOOP, Key-Lock, Beat Sync, Hot-Cue & Loop Pads) |
| **Numark** | `Mixtrack Pro / Platinum / FX`, `Party Mix`, `NS4FX` | Built-in Transport, Jog, Tempo, EQ, Filter, Faders, Crossfader, Pads, Browse & Load |
| **Hercules** | `DJControl Inpulse 200 / 300 / 500`, `Starlight` | Built-in Transport, Jog, Tempo, EQ, Filter, Faders, Crossfader, Loops & Hot-Cues |
| **Any Other Controller** | Denon, Reloop, Traktor (MIDI mode), Behringer, Rane, Roland, Akai, generic MIDI | Automatic detection + **Live MIDI Learn** |

---

## Live MIDI Learn (Any Controller)

1. Plug in your controller (hot-plugging works even while RustyDJ is already running).
2. Open **`⚙ Preferences → CONTROLLER`**.
3. Pick your controller in **Input Port** (or leave on *Auto-Detect DJ Controller*).
4. Under **UNIVERSAL MIDI LEARN**, select the target action (e.g. `Deck 1 Play / Pause`, `Deck 1 Tempo Fader`, `Mixer Crossfader`, `Browser Scroll Encoder`, etc.).
5. Click **`LEARN`**, then press the button or move the knob/fader/jogwheel on your hardware.
6. The mapping takes effect **immediately** and is permanently saved to:
   ```text
   ~/.config/rustydj/mappings/<controller-slug>.conf
   ```

> **Tip:** Custom MIDI-Learn bindings have higher priority than built-in profiles, so you can also remap any individual control on a Pioneer, Numark, or Hercules controller. Click **`CLR`** to revert a single control back to its built-in default.

---

## Hardware Knob & Fader Sync

When a controller connects, RustyDJ automatically sends manufacturer-standard SysEx/CC status-dump queries (`250 ms` after connect) so physical knob and fader positions sync to the UI. You can also trigger a manual re-sync anytime via **`↻ SYNC KNOBS`** in `⚙ Preferences → CONTROLLER`.

*(Note: some older controller firmware revisions do not respond to SysEx state dumps and only transmit a control's position the first time it is nudged.)*

---

## Live Raw Hex MIDI Monitor

Open **`⚙ Preferences → CONTROLLER`** to inspect every incoming Note, CC, and Pitch Bend message in real time (`AUDIO`, `UI`, `LEARNED`, or `UNMAPPED`). This is also the fastest way to author a new built-in profile in [`crates/midi/src/mapping.rs`](../crates/midi/src/mapping.rs).
