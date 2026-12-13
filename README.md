# STEAM & FUR: Walking Fortress Wars

Offline single-player-first 2D side-scrolling action-strategy artillery roguelite for PC/Steam, architected for future Co-op and PvP compatibility.

## Current Status: Phase 0 (Art Bible v1.1 Locked · Monorepo & Technical Validation)

- **Design & Art Bible**: Consolidated handover GDD (`docs/GAME_DESIGN.md`), locked Art Bible v1.1 addendum (`docs/art-bible/ART_BIBLE_v1.1_ADDENDUM.md`), decision log (`docs/DECISIONS.md`), and 17 indexed reference visuals in `art-bible-assets/`.
- **Implementation**: Workspace skeleton initialized; **no playable prototype or production runtime dependencies installed yet** pending designer sign-off on `docs/technical-design/PHASE0_VALIDATION_REPORT.md`.

## Repository Layout

- [`AGENTS.md`](AGENTS.md) — AI engineering & art guardrails
- [`docs/GAME_DESIGN.md`](docs/GAME_DESIGN.md) — Consolidated Master GDD v2.0 & Art Bible v1.0 handover
- [`docs/DECISIONS.md`](docs/DECISIONS.md) — Append-only register of CONFIRMED/LOCKED decisions
- [`docs/art-bible/ART_BIBLE_v1.1_ADDENDUM.md`](docs/art-bible/ART_BIBLE_v1.1_ADDENDUM.md) — Locked v1.1 visual & grid specifications
- [`docs/art-bible/asset-catalog.json`](docs/art-bible/asset-catalog.json) — Reference image catalog and override notes
- [`docs/technical-design/PHASE0_VALIDATION_REPORT.md`](docs/technical-design/PHASE0_VALIDATION_REPORT.md) — Live npm/toolchain/license check & Prototype B plan
- `packages/game-data` — Zod schemas & data-driven definitions
- `packages/terrain-nav` — Headless 2D destructible material grid & dynamic navigation graph
- `packages/simulation-core` — Pure headless fixed-step simulation
- `packages/save-protocol` — Versioned offline saves & future multiplayer command/snapshot protocol
- `apps/game-client` — Phaser presentation client
- `tools/terrain-sandbox` — Prototype B interactive testbed & benchmark runner
- `tests/` — Integration, performance, and replay determinism suites
