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
| Knowledge base | TOML files in `knowledge/` — bundled into the binary at compile time |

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
│       │   ├── capture.rs        # CPAL device enumeration + selected input stream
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

`jammr.toml` at the project root is the default config template. On first run jammr copies it to `~/.jammr/jammr.toml` (cross-platform; used on macOS, Windows, and Linux) and reads from there.

The `[audio] device_name` field is populated automatically when the user selects their interface in the first-run device picker — it is not intended to be set manually.

```toml
[audio]
device_name = ""          # set by device picker on first run; do not edit manually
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
- On first run, jammr enumerates all available CPAL input devices and presents them to the user in a picker. The selected device name is stored in config.
- CPAL opens the selected input stream on a dedicated thread.
- Frames are written into a lock-free ring buffer (power-of-2 size).
- The pitch detector reads from the ring buffer at its own cadence — decoupled from audio callback latency.
- Pitch detector output is a `(f32, f32)` tuple: `(frequency_hz, confidence)`. Frames below confidence threshold are treated as silence.

### Pitch detection
- `yin.rs` implements YIN as the baseline — no model weights, ~1% CPU, good for DAW coexistence.
- `crepe.rs` wraps ONNX Runtime (`ort` crate). CREPE model weights are embedded via `include_bytes!` at compile time. The binary is larger (~5–25 MB depending on model variant) and self-contained — no sidecar files.
- `detector.rs` exposes a `Detector` trait so the rest of the system is pitch-algorithm-agnostic.

### Chord classification
- **v1:** Deterministic lookup table — pitch class set → chord name. No training required. Covers standard triads, 7th chords, and common extensions. Ambiguous pitch sets prefer the most compact voicing.
- **v2 (planned):** Before implementing a custom classifier, research existing models: Chordino (VAMP plugin, C++), ACE (Automatic Chord Estimation research), and any ONNX-exportable deep learning variants. If a suitable pre-trained model exists, integrate it. If not, design a training pipeline and dataset strategy. v2 replaces the lookup table behind the same `chord.rs` interface — no upstream changes required.

### Theory knowledge base
- TOML files in `knowledge/concepts/` are loaded and indexed at startup by `knowledge.rs` via `include_dir!` — bundled into the binary at compile time.
- Each concept declares `triggers` — event types that make it relevant (e.g. `borrowed_chord_detected`).
- `explainer.rs` matches live harmonic events against concept triggers and returns the best match.
- Contextual template variables (`{chord}`, `{key}`) are substituted at surface time, not at load time.
- **The knowledge base is a community asset.** Users and contributors are encouraged to submit new concept files as pull requests to the main repository. Adding a new concept requires only writing a TOML file — no Rust knowledge needed.

### Session logging
- jammr logs **harmonic events only** — no audio is ever written to disk.
- Events are stored in SQLite at `~/.jammr/sessions/<date>.db` via `rusqlite`. The `~/.jammr` path is used cross-platform for simplicity.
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

## Architecture Decisions

All open questions from the initial design are resolved:

| Question | Decision |
|---|---|
| CPAL device selection | UI picker on first run — enumerate all plugged-in inputs, user selects; name saved to config |
| ONNX model weights | Embedded in binary via `include_bytes!` — self-contained, larger binary accepted |
| Chord classifier v1 | Deterministic lookup table; research existing classifiers before committing to training for v2 |
| Knowledge base delivery | Bundled in binary; community-contributed via pull request — no local override directory |
| Session storage path | `~/.jammr` cross-platform — simple and predictable |
