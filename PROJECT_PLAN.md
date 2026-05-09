# jammr — Project Plan

> A real-time playing companion that listens to your guitar, understands what you're playing harmonically, and helps you improve through your own playing — without ever making you stop to study.

---

## Overview

jammr listens through your audio interface, detects pitch in real time, infers chords and harmonic context, surfaces theory explanations tied to what you just played, tracks your habits over time, and gently pushes you toward growth. No LLM dependency. No web app. Runs locally, works offline, ships as a native desktop application.

---

## Stack Decision

### Why Tauri

- Native desktop app — ships as a binary, not a browser tab
- Rust backend handles all audio processing, pitch detection, and analysis
- Frontend (HTML/CSS/JS via webview) handles the rich visual UI without compromise
- No server, no network dependency — runs entirely local
- Single binary distribution
- Rust on the systems layer where performance and correctness matter

### Why not egui

egui is pure Rust but the aesthetic ceiling is lower. Immediate-mode rendering makes the kind of fluid, styled UI jammr needs harder to achieve. Tauri gives full CSS design freedom with Rust doing the real work.

### Why not terminal UI

ratatui would work for a hacker tool. jammr has a chord wheel, a tension meter, a waveform strip, and a session timeline — these need more visual space than a character grid provides. A headless/terminal mode is a candidate for Phase 8.

---

## Compute Configuration

| Model | Accuracy | CPU cost | GPU cost | Best for |
|---|---|---|---|---|
| `yin` | Good | ~1% | n/a | DAW coexistence, lowest footprint |
| `crepe-tiny` | Very good | ~5% | ~0% | Default — best balance |
| `crepe-small` | Excellent | ~15% | ~1% | jammr as primary focus |
| `crepe-full` | Best | ~40% | ~3% | Maximum accuracy, GPU recommended |

The user controls this tradeoff — jammr never makes the accuracy decision for you.

---

## UI Layout

```
┌─────────────────────────────────────────────────────────┐
│  ●  jammr          D minor 7    tension: ████░░░  [jam] │  ← header bar
├──────────────────────┬──────────────────────────────────┤
│                      │                                  │
│    CHORD WHEEL       │   SUGGESTIONS                    │
│                      │   ─────────────────────────────  │
│   [radial canvas]    │   inside   Fmaj7                 │
│                      │   color    Bb major  ←           │
│                      │   outside  Eb7                   │
│                      │                                  │
│                      ├──────────────────────────────────┤
│                      │   THEORY                         │
│                      │   ─────────────────────────────  │
│                      │   That Bb chord is borrowed from │
│                      │   D Dorian — modal interchange.  │
│                      │   It creates that bittersweet    │
│                      │   pull away from home.           │
│                      │                                  │
├──────────────────────┴──────────────────────────────────┤
│  SESSION TIMELINE  [harmonic movement strip]            │
├─────────────────────────────────────────────────────────┤
│  waveform strip                              48 min  ◉  │
└─────────────────────────────────────────────────────────┘
```

### Key UI Components

**Chord wheel** — radial visualization. Current chord highlighted. Neighboring chords (by function and voice-leading proximity) dimly lit. Suggestions illuminate as inside/color/outside. Canvas-rendered, updates in real time.

**Tension meter** — a single arc that fills as harmonic tension builds. Resolution drops it back. Visual sense of narrative in your playing.

**Suggestion cards** — three cards max. Inside (cool), Color (neutral), Outside (warm). Tap/click any for the theory explanation. Never overwhelming.

**Theory panel** — contextual, concise, first-person. Written in a voice that assumes you're a player not a student. Always ends with a question or an invitation, never a rule.

**Session timeline** — horizontal strip at the bottom. Each chord event is a colored block by function: tonic = blue, subdominant = green, dominant = red, borrowed = amber. Scroll back through your session to see patterns you didn't notice while playing.

**Waveform strip** — lightweight amplitude display. Shows silence vs. playing. Reveals phrasing — where you breathe, where you're dense.

---

## Theory Knowledge Base

Each concept is a structured TOML file:

```toml
# knowledge/concepts/modal-interchange.toml

id = "modal-interchange"
title = "Modal Interchange"
tags = ["borrowed-chord", "color", "minor", "major"]
triggers = ["borrowed_chord_detected"]

[explanation]
short = "Borrowing a chord from the parallel minor (or major)."
contextual = """
That {chord} you just played doesn't belong to {key} major — it's borrowed
from {key} minor. This is modal interchange: pulling a chord across the
major/minor boundary to add color. It creates that bittersweet tension,
neither fully happy nor fully sad.
"""
question = "Notice how it pulls away from home? Where does your ear want to go next?"

[examples]
recordings = [
  { title = "So What", artist = "Miles Davis", note = "Built entirely on modal thinking" },
  { title = "Blackbird", artist = "The Beatles", note = "bVII chord, borrowed from Mixolydian" },
]

[related]
concepts = ["parallel-modes", "borrowed-chords", "dorian"]
```

The `contextual` field uses template variables — jammr fills in the actual chord and key from the live session. Theory tied to your exact moment, not a generic textbook entry.

**Contributing:** The knowledge base is community-driven. Adding a new concept requires only writing a TOML file — no Rust knowledge needed. Contributions via pull request are welcomed and encouraged. The more concepts in the base, the smarter jammr gets for everyone.

---

## Session Data Model

jammr never records audio. It logs harmonic events only:

```json
{
  "session_id": "2026-05-08T21:34:00",
  "duration_seconds": 2847,
  "events": [
    {
      "t": 0.0,
      "chord": "Dm7",
      "root": "D",
      "quality": "minor7",
      "function": "tonic",
      "key_context": "D minor",
      "tension": 0.2
    },
    {
      "t": 4.3,
      "chord": "Bbmaj7",
      "root": "Bb",
      "quality": "major7",
      "function": "borrowed",
      "key_context": "D minor",
      "tension": 0.6,
      "theory_surfaced": "modal-interchange"
    }
  ],
  "patterns_detected": ["pentatonic_loop", "avoided_major7"],
  "challenges_issued": ["try_resolving_to_major7"],
  "challenges_attempted": []
}
```

Stored in SQLite at `~/.jammr/sessions/` via `rusqlite`. Small, fast, queryable, no external database dependency.

---

## The Improvement Layer

### Comfort Zone Detection

After 3+ sessions jammr builds a player profile:

- Keys you always play in
- Chord qualities you avoid
- Functions you never visit (e.g. secondary dominants)
- Dynamic range patterns (do you always play at the same volume?)
- Phrase length patterns (how long before you repeat?)

### Micro-Challenges

Generated from profile gaps, surfaced at session start or on demand:

```
Tonight's challenge:
"You've played 12 sessions without leaving the minor pentatonic.
 Tonight, try adding just the major 6th — one note — and hear what changes."
```

Specific. Achievable in one session. Tied to your actual playing history.

### Progress Visualization

A **harmonic range map** — shows which chord qualities, functions, and keys you've explored over time. Grows as you play. Visual record of musical growth without gamification.

---

## Build Order (Phases)

### Phase 1 — Audio Foundation
**Goal:** Prove the hardware pipeline works end to end.

- [ ] CPAL audio capture: enumerate all plugged-in input devices
- [ ] First-run device picker: present enumerated devices to user, save selection to `~/.jammr/jammr.toml`
- [ ] Lock-free ring buffer for audio frames
- [ ] YIN pitch detection running in real time
- [ ] Terminal output: note name + frequency as you play

**Done when:** You can pluck a string and see the note name printed in the terminal with <20ms latency.

---

### Phase 2 — Harmony Engine
**Goal:** Pitch → chord → harmonic function in real time.

- [ ] Pitch class set → chord classifier (deterministic lookup table, v1)
- [ ] Key inference from chord sequence (weighted voting)
- [ ] Harmonic function labeling: tonic / subdominant / dominant / borrowed
- [ ] Tension scoring (0.0–1.0 float)
- [ ] Console output: chord name, key, function, tension as you play
- [ ] Research existing chord classifier models for v2 (Chordino, ACE, ONNX-exportable deep learning variants); document findings and define training pipeline if no suitable pre-trained model exists

**Done when:** Playing a ii–V–I in C prints the correct chord names and functions with correct tension arc. v2 classifier research is documented.

---

### Phase 3 — CREPE Integration
**Goal:** Add ML-based pitch detection as an optional higher-accuracy backend.

- [ ] ONNX Runtime setup via `ort` crate
- [ ] CREPE-tiny model weights embedded via `include_bytes!` (binary grows ~5 MB — accepted)
- [ ] CREPE-small and CREPE-full variants embedded behind feature flags
- [ ] Config switching: `pitch_detection = "yin"` vs `"crepe-tiny"` etc.
- [ ] GPU vs CPU routing via `[compute]` config
- [ ] Accuracy + latency benchmark: YIN vs CREPE-tiny on same input

**Done when:** Both detectors produce correct output; switching via config works without recompile.

---

### Phase 4 — Tauri Shell
**Goal:** Rust backend talking to a live webview UI.

- [ ] Tauri v2 project setup with existing `src-tauri/` structure
- [ ] IPC event types defined in `ipc.rs`
- [ ] `ipc.js` receiving and logging events in browser console
- [ ] Minimal UI: chord name and tension value updating in real time
- [ ] Prove end-to-end: pluck string → Rust detects → JS displays

**Done when:** A bare HTML page shows the current chord name updating as you play.

---

### Phase 5 — Core UI
**Goal:** Full visual interface, dark theme, all real-time components.

- [ ] Chord wheel: Canvas 2D radial visualization, real-time updates
- [ ] Tension meter: arc fill driven by tension score
- [ ] Suggestion cards: inside / color / outside with click-to-expand
- [ ] Session timeline strip: scrollable, color-coded by harmonic function
- [ ] Waveform strip: amplitude display from audio frames
- [ ] Dark theme: accent color decision, typography, spacing
- [ ] Full aesthetic pass: matches design direction in CLAUDE.md

**Done when:** The UI looks and feels right when playing a real guitar through the audio interface.

---

### Phase 6 — Theory Layer
**Goal:** Context-aware music theory surfaced as you play.

- [ ] Knowledge base schema finalized
- [ ] Seed content: 20–30 concept files covering common harmonic events
- [ ] `knowledge.rs`: load and index all concepts via `include_dir!` at compile time
- [ ] `explainer.rs`: event → trigger match → concept lookup
- [ ] Template variable substitution: `{chord}`, `{key}`, `{function}`
- [ ] Theory panel in UI: displays contextual explanation with fade-in
- [ ] CONTRIBUTING guide for knowledge base: how to write and submit a concept TOML file

**Done when:** Playing a borrowed chord surfaces the modal interchange explanation in the UI within 1–2 seconds. CONTRIBUTING guide is published.

---

### Phase 7 — Session + Improvement Layer
**Goal:** Persistent history, pattern detection, and personalized challenges.

- [ ] SQLite schema + migrations (embedded SQL, applied at startup)
- [ ] `logger.rs`: write harmonic events to SQLite in real time
- [ ] `patterns.rs`: detect pentatonic loops, avoided chord qualities, repeated phrases
- [ ] `history.rs`: cross-session queries — keys, functions, session count
- [ ] `curriculum.rs`: generate micro-challenges from profile gaps
- [ ] Harmonic range map visualization in UI
- [ ] Session summary screen (shown on stop/close)
- [ ] Micro-challenge display at session start

**Done when:** After 3 sessions, jammr detects a comfort zone and generates a specific, playable challenge for the next session.

---

### Phase 8 — Polish
**Goal:** Ship-ready experience for real daily use.

- [ ] Compute config UI: model selector, device picker (change device without re-running onboarding), CPU cap slider
- [ ] First-run onboarding: device picker, sample rate confirmation, test tone
- [ ] Error states: audio device not found, model weights missing, SQLite failure
- [ ] Headless/terminal mode (`--headless` flag, ratatui display) — optional
- [ ] macOS + Windows packaging: `.app`, `.dmg`, `.msi`
- [ ] App signing (macOS notarization, Windows Authenticode) — if distributing
- [ ] README: install, setup, first-run guide

**Done when:** A guitarist who has never heard of jammr can install it and have a useful session within 10 minutes.

---

## Architecture Decisions

All design questions are resolved:

| Question | Decision |
|---|---|
| CPAL device selection | UI picker on first run — enumerate all plugged-in inputs, user selects; name saved to `~/.jammr/jammr.toml` |
| ONNX model weights | Embedded in binary via `include_bytes!` — self-contained; larger binary accepted |
| Chord classifier v1 | Deterministic lookup table; research existing classifiers before committing to training for v2 |
| Knowledge base delivery | Bundled in binary via `include_dir!`; community-contributed via pull request |
| Session storage path | `~/.jammr` cross-platform — simple and predictable |

---

*Plan version: May 2026.*
