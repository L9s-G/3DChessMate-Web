# ChessMate Web

A high-performance 3D chess web game built with Rust and WebAssembly. Featuring an AI "Trash-Talk Coach" powered by Chrome's built-in Gemini Nano model, ChessMate turns routine practice into an immersive and entertaining experience.

## Highlights

- **Edge AI Coaching** — Calls the browser-local Gemini Nano model first, delivering zero-latency, zero-cost AI commentary with no server round-trip.
- **Blazing Performance** — Rust-powered computation with a professional-grade Stockfish engine at configurable search depths.
- **Immersive 3D Visuals** — Pseudo-3D board with rich physics animations (parabolic arcs, knock-off effects) that make the game approachable for beginners.
- **Privacy-First / BYOK** — Supports user-supplied API keys (OpenAI-compatible). All settings are stored locally and never uploaded.

## Features

### Board & Gameplay (Rust/Wasm)

- 3D chessboard rendered with the Bevy engine — zoom, rotate, and explore freely.
- Embedded Stockfish Wasm engine with adjustable difficulty (Beginner to Master).
- Real-time move validation, undo support, and perpetual-check alerts.

### AI Coach (Hybrid Mode)

1. User-configured Cloud API key (OpenAI-compatible format) takes priority.
2. Falls back to Chrome's built-in Gemini Nano via `window.ai`.
3. If local AI is unavailable, the UI guides the user to enter a custom API key and base URL.

The coach generates personalized commentary — sarcastic jabs on blunders and encouragement on good moves.

### Animations & Interaction

- **Parabolic movement** — pieces travel in realistic arcs instead of snapping between squares.
- **Capture effects** — captured pieces are knocked off the board with physics-driven feedback.
- **Legal-move highlights** — ripple glow on valid destination squares.

### Storage & Distribution

- **PWA** — fully offline-capable. The ~7 MB asset bundle is cached permanently after first load.
- **Game history** — automatically saves the last 10 games to IndexedDB.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Rust |
| Compilation Target | WebAssembly (Wasm) |
| 3D Rendering / ECS | Bevy |
| Piece Interaction | bevy_mod_picking |
| Animations | bevy_tweening |
| Chess Logic | shakmaty |
| Chess Engine | Stockfish 18 Lite (Wasm) |
| Async Bindings | wasm-bindgen-futures |
| Build Tool | Trunk |
| AI | Gemini Nano (local) / OpenAI-compatible Cloud API |

## Project Structure

```
3DChessMate-Web/
├── assets/
│   ├── models/           # 3D chess set (glTF + textures)
│   └── engine/           # Stockfish Wasm binary & worker glue
├── src/
│   └── main.rs           # Bevy app entry point & all 3D rendering
├── sw.js                 # Service Worker for PWA offline caching
├── Cargo.toml            # Rust dependencies
├── Trunk.toml            # Trunk build configuration
├── design.md             # Technical design document
├── pdr.md                # Product requirements document
└── LICENSE               # MIT
```

## Getting Started

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (latest stable)
- [Trunk](https://trunkrs.dev/) (`cargo install trunk`)
- A WebGL/WebGPU-capable browser with hardware acceleration enabled

### Build & Run

```bash
# Clone the repository
git clone https://github.com/L9s-G/3DChessMate-Web.git
cd 3DChessMate-Web

# Serve with hot-reload
trunk serve
```

Open `http://127.0.0.1:8080` in your browser.

### Production Build

```bash
trunk build --release
```

Output is written to the `dist/` directory.

## Browser Compatibility

| Feature | Support |
|---------|---------|
| Core game (Wasm + WebGL) | All modern browsers |
| Local AI (Gemini Nano) | Latest Chrome only |
| PWA / Offline mode | All modern browsers |

## License

[MIT](LICENSE) © 2026 L9s-G
