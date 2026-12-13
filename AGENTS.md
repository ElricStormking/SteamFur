# AGENTS.md — STEAM & FUR: Walking Fortress Wars

## 1. Authority & Design Governance
- The human user is the Game Designer and final decision-maker.
- Read `docs/GAME_DESIGN.md`, `docs/DECISIONS.md`, and `docs/art-bible/ART_BIBLE_v1.1_ADDENDUM.md` before proposing architecture, mechanics, or art changes.
- Respect status precedence:
  - **CONFIRMED / LOCKED**: Never alter silently; requires explicit designer approval.
  - **BASELINE / EXPERIMENT**: May be prototyped and benchmarked; promote to CONFIRMED only after validation and designer approval.
  - **OPEN**: Propose options rather than inventing canonical lore, stats, or mechanics.
  - **DEFERRED / SUPERSEDED**: Do not implement or reintroduce (no MMO infrastructure, no Faction War DLC, no Ghibli/Imperial Boy art, no Panda-head prow, no 1D heightmap).
- Update `docs/DECISIONS.md` whenever the designer approves a new decision.

## 2. Core Technical & Architectural Rules
- **Language**: Strict TypeScript (`"strict": true`, `"noUncheckedIndexedAccess": true`, no `any`, no unchecked casts) across the entire workspace.
- **Headless Simulation Boundary**: `packages/simulation-core` and `packages/terrain-nav` MUST have **zero imports** from Phaser, DOM, WebGL, Audio, or Electron. Gameplay runs via fixed-step ticks (`commands in -> validated state & events out`) with seeded RNG and stable entity/module IDs.
- **Presentation Isolation**: `apps/game-client` (Phaser) owns rendering, camera, input capture, audio, particles, and Spine/procedural animation. Rendering may never mutate authoritative state directly; animation callbacks may never deal gameplay damage or alter hitboxes.
- **Data-Driven Content**: Define hulls, modules, weapons, troops, resources, recipes, cosmetics, and encounters in `packages/game-data` with runtime Zod schema validation. Do not hardcode balance tables inside logic modules.
- **Multiplayer & Persistence Readiness**: Preserve team/owner IDs, multi-commander support, exclusive station locks (`Command Dock`, `Roof Cannon`, etc.), atomic resource transactions, and versioned schemas so future Co-op/PvP reuses `simulation-core`. Keep offline single-player completely self-contained.
- **Scope Guardrail**: Do NOT implement MMO services, online account databases (PostgreSQL/Prisma/Redis), or Faction War systems now.

## 3. Artistic Direction & Asset Guardrails (Art Bible v1.1)
- **Style Lock**: Vanillaware-inspired painterly Oriental Steampunk (*Muramasa: The Demon Blade* & *Odin Sphere Leifthrasir* primary; *Dragon's Crown* secondary). **NEVER** use Studio Ghibli, Hayao Miyazaki, Howl's Moving Castle, or Imperial Boy references.
- **Atmosphere**: ~70% bright fantasy / ~30% weathered industrial mood.
- **Uniform Layer Detail Density**: Every horizontal span of a given parallax layer (`L1–L6`) must maintain consistent brushwork density from left edge to right edge.
- **Gameplay Visual Locks**:
  - Strict 2D play plane with 6 parallax layers (`L6` foreground auto-fades in battle/build).
  - 2.2-head three-quarter-facing animal humanoids; 5 cosmetic slots with zero stat/hitbox impact.
  - `1x1` square base room unit (`64x64` world units = `16x16` `4x4` terrain cells; 4x source `256x256 px`); multi-unit modules (`1x1`, `2x1`, `3x1`).
  - Panda Bamboo Walker: strict side view, Oriental bronze/jade armored prow (NO Panda head), Rear Boiler, exact **4 mechanical legs** (2 near + 2 far), 6 enclosed main-deck bays with 1:1 cutaway, **only 1 Saucer `Command Dock`** atop the Center Pagoda (`Col 3-4`), `Rooftop Hardpoint` at rear (`Col 1-2`), `Exterior Roof Cannon` at front (`Col 5-6`).
  - Destroyed rooms collapse to bottom-floor ashes/scraps; upper rooms collapse when all supporting cells beneath are destroyed (`Option B`); chassis spine remains intact.
  - PC/Steam Minimalist HUD: translucent dark-ink panels with fine bronze hairline borders, travel top bar + Hide-HUD toggle, battle `1-8` hotkey bar, no mobile-RPG clutter.
- **Asset Hygiene**: Never treat concept artwork in `art-bible-assets/` as production-ready assets. Never copy commercial game sprites or GPL/AGPL source code. Maintain provenance and metadata in `docs/art-bible/`.

## 4. Engineering Workflow & Quality Gates
- Validate technical candidates (Phaser, Spine runtime/license, terrain resolution, Electron/Steamworks) before pinning production dependencies.
- Build incrementally with playable sandboxes (`tools/*-sandbox`), unit/integration tests (`vitest`), and automated benchmarks (`tests/performance`).
- Before finishing any code task: run `typecheck`, simulation tests, and verify zero renderer imports exist inside headless packages.
