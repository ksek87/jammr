# jammr — Claude Code Context

> Real-time harmonic analysis for guitar. Listens through your audio interface, detects pitch, infers chords, surfaces music theory tied to what you just played, and tracks your habits over time. Runs fully local. No LLM dependency. Ships as a native desktop app.

---

## Stack

| Layer | Technology |
|---|---|
| Desktop shell | [Tauri](https://tauri.app/) (v2) |
| Backend | Rust (stable toolchain) |
| Audio capture | [CPAL](https://github.com/RustAudio/cpal) |
| Pitch detection | YIN (CPU, deterministic) + [CREPE](https://github.com/marl/crepe) via ONNX Runtime |
| ML runtime | [ort](https://github.com/pykeio/ort) (ONNX Runtime Rust bindings) |
| Session storage | SQLite via [rusqlite](https://github.com/rusqlite/rusqlite) |
| Frontend | HTML + CSS + vanilla JS (rendered in Tauri webview) |
| Config | TOML (`jammr.toml` in project root; user config in `~/.jammr/`) |
| Knowledge base | TOML files in `knowledge/` — bundled into the binary |

---

## Project Structure

```
jammr/
├── src-tauri/                    # Rust backend (cargo workspace member)
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs
│       ├── audio/
│       │   ├── mod.rs            # audio subsystem entry point
│       │   ├── capture.rs        # CPAL device selection + Scarlett input stream
│       │   ├── buffer.rs         # lock-free ring buffer for audio frames
│       │   └── config.rs         # sample rate, buffer size, device config structs
│       ├── pitch/
│       │   ├── mod.rs
│       │   ├── yin.rs            # YIN algorithm — low-latency, no model weights
│       │   ├── crepe.rs          # CREPE via ONNX Runtime (tiny/small/full variants)
│       │   └── detector.rs       # unified Detector trait; switches by config
│       ├── harmony/
│       │   ├── mod.rs
│       │   ├── chord.rs          # pitch set → chord name + quality classifier
│       │   ├── context.rs        # key inference, harmonic function, tension score
│       │   ├── progression.rs    # tracks chord movement + voice-leading deltas
│       │   └── suggest.rs        # inside / color / outside note suggestions
│       ├── theory/
│       │   ├── mod.rs
│       │   ├── knowledge.rs      # loads + indexes TOML knowledge base at startup
│       │   ├── explainer.rs      # event → matching concept lookup + template fill
│       │   └── curriculum.rs     # gap map from session history + challenge generator
│       ├── session/
│       │   ├── mod.rs
│       │   ├── logger.rs         # writes harmonic events to SQLite (NOT audio)
│       │   ├── patterns.rs       # comfort-zone detection: repeated phrases, avoided chords
│       │   └── history.rs        # cross-session queries: keys played, functions visited
│       ├── compute/
│       │   └── config.rs         # compute budget: model size, device (cpu/gpu), CPU cap
│       └── ipc.rs                # Tauri IPC — emits typed events to frontend
│
├── src/                          # Frontend
│   ├── index.html
│   ├── styles/
│   │   ├── base.css
│   │   ├── theme.css             # dark theme, CSS custom properties
│   │   └── components.css
│   └── js/
│       ├── main.js
│       ├── ui/
│       │   ├── chord-wheel.js    # radial chord map — Canvas 2D, real-time updates
│       │   ├── tension-meter.js  # arc fill proportional to current tension score
│       │   ├── waveform.js       # amplitude strip — phrasing and silence visualization
│       │   ├── suggestions.js    # inside / color / outside suggestion cards
│       │   ├── theory-panel.js   # contextual theory explainer panel
│       │   └── timeline.js       # session harmonic history strip (scrollable)
│       └── ipc.js                # subscribes to Tauri events from Rust backend
│
├── knowledge/                    # Theory knowledge base (bundled into binary)
│   ├── concepts/                 # one TOML file per concept
│   │   ├── tritone.toml
│   │   ├── modal-interchange.toml
│   │   ├── secondary-dominant.toml
│   │   └── ...                   # target: 20-30 concepts for v1
│   ├── scales.toml
│   ├── chords.toml
│   └── progressions.toml
│
├── jammr.toml                    # default user config (committed as template)
├── CLAUDE.md                     # this file
├── PROJECT_PLAN.md               # phased roadmap and architecture decisions
└── README.md
```

---

## Build & Run

```bash
# Prerequisites: Rust stable, Node.js, Tauri CLI
cargo install tauri-cli

# Development (hot-reload)
cargo tauri dev

# Run Rust tests only
cargo test --manifest-path src-tauri/Cargo.toml

# Production build
cargo tauri build
```

Audio capture requires a real audio interface at dev time. Use `--features mock-audio` (to be wired up) to stub the CPAL stream with a sine wave for UI development without hardware.

---

## Configuration

`jammr.toml` at the project root is the user-facing config. On first run jammr copies it to `~/.jammr/jammr.toml` and reads from there.

```toml
[audio]
device = "Scarlett"       # partial match on device name; first match wins
input_channel = 1
sample_rate = 44100
buffer_ms = 20

[compute]
pitch_detection = "crepe-tiny"   # "yin" | "crepe-tiny" | "crepe-small" | "crepe-full"
device = "gpu"                   # "cpu" | "gpu"
gpu_id = 0
max_cpu_percent = 10             # hard budget when device = "cpu"

[session]
data_dir = "~/.jammr/sessions"
```

---

## Architecture: Key Decisions

### Audio pipeline
- CPAL opens the Scarlett input stream on a dedicated thread.
- Frames are written into a lock-free ring buffer (power-of-2 size).
- The pitch detector reads from the ring buffer at its own cadence — decoupled from audio callback latency.
- Pitch detector output is a `(f32, f32)` tuple: `(frequency_hz, confidence)`. Frames with confidence below threshold are treated as silence.

### Pitch detection
- `yin.rs` implements YIN as the baseline — no model weights, ~1% CPU, good for DAW coexistence.
- `crepe.rs` wraps ONNX Runtime (`ort` crate). CREPE model weights are embedded via `include_bytes!` at compile time for the bundled binary.
- `detector.rs` exposes a `Detector` trait so the rest of the system is pitch-algorithm-agnostic.

### Chord classification
- v1 uses a **deterministic lookup table** (pitch class set → chord name). No model training required.
- The table covers all standard triads, 7th chords, and common extensions. Ambiguous pitch sets prefer the most compact voicing.
- If/when accuracy demands it, a small neural classifier can replace the lookup table behind the same `chord.rs` interface.

### Theory knowledge base
- TOML files in `knowledge/concepts/` are loaded and indexed at startup by `knowledge.rs`.
- Each concept declares `triggers` — event types that make it relevant (e.g. `borrowed_chord_detected`).
- `explainer.rs` matches live harmonic events against concept triggers and returns the best match.
- Contextual template variables (`{chord}`, `{key}`) are substituted at surface time, not at load time.
- Knowledge files are bundled in the binary via `include_dir!` — users can override by placing files in `~/.jammr/knowledge/`.

### Session logging
- jammr logs **harmonic events only** — no audio is ever written to disk.
- Events are stored in SQLite (`~/.jammr/sessions/<date>.db`) via `rusqlite`.
- Schema is migrations-based (embedded SQL, applied at startup).
- `history.rs` provides read queries for cross-session analysis (keys played, chord functions visited, session count).

### IPC (Rust → Frontend)
- Tauri's event system is used for all backend→frontend communication.
- Rust emits typed JSON payloads; `ipc.js` deserializes and routes them to UI components.
- Events: `chord-update`, `tension-update`, `suggestion-update`, `theory-surface`, `waveform-chunk`, `session-event`.
- Frontend never calls Rust commands in the hot path — all real-time data is push-only from Rust.

---

## UI Design Principles

- Dark, minimal, musical. Think hardware synth display — not a consumer music app.
- Single accent color (warm amber `#E8A838` or electric teal `#00C9B1` — decide at Phase 5).
- No gradients. Tight typography. Purposeful negative space.
- Canvas-rendered chord wheel and tension meter — not DOM elements.
- All UI components receive data via IPC events; they hold no business logic.

---

## Coding Conventions

- All Rust code: `cargo clippy -- -D warnings` must pass before commit.
- No `unwrap()` in non-test code — use `?` or explicit error handling.
- Errors: define domain-specific error enums in each module; convert at boundaries.
- No `println!` in production paths — use `tracing` for structured logging.
- Frontend: no framework, no build step, no bundler. Vanilla JS modules only.
- CSS: BEM-ish naming. Component styles in `components.css`, theme tokens in `theme.css`.

---

## Open Questions (Unresolved)

1. **CPAL device enumeration** — reliable Scarlett detection across Mac/Windows? Partial name match may not be sufficient on Windows where device names differ.
2. **ONNX bundling** — `include_bytes!` for model weights vs. shipping weights alongside the binary. Binary size trade-off (~5 MB tiny, ~25 MB full).
3. **Knowledge base override** — user-editable `~/.jammr/knowledge/` directory vs. read-only bundled files. Merge strategy if both exist.
4. **Session storage location** — `~/.jammr` vs. `XDG_DATA_HOME` on Linux. macOS: `~/Library/Application Support/jammr`?
5. **Chord classifier v1 scope** — how many extended chord types to cover before shipping Phase 2?
