# Phase 0 Technical Validation Report

**Date:** 2026-12-13 | **Status:** Registry & Toolchain Verified — Awaiting Designer Pin Approval

No production dependencies (`phaser`, `@esotericsoftware/spine-phaser-*`, etc.) have been installed yet, per the project rule to validate candidates before committing.

---

## 1. Verified Local Toolchain
- **OS:** Windows
- **Node.js:** `v22.11.0`
- **npm:** `10.9.0`
- **Corepack:** `0.29.4`
- **pnpm:** Not yet activated globally (`corepack enable` + `corepack prepare pnpm@latest --activate` recommended before workspace install).

## 2. Live npm Registry Verification (2026-12-13)

| Package | Verified Version / Tags | License | Notes & Compatibility |
|---|---|---|---|
| `phaser` | `latest: 4.3.0` (`phaser@3.90`: `3.90.0`) | `MIT` | Phaser 4.3.0 is officially published on `latest`; Phaser 3.90.0 remains available as fallback. |
| `@esotericsoftware/spine-phaser-v4` | `latest: 4.3.13` (`v4.2-latest: 4.2.120`) | `LicenseRef-LICENSE` | `peerDependencies: { "phaser": "^4.2.1" }` — official Spine v4 runtime supports Phaser 4.3.0! |
| `@esotericsoftware/spine-phaser-v3` | `latest: 4.3.13` (`v4.2-latest: 4.2.120`) | `LicenseRef-LICENSE` | `peerDependencies: { "phaser": "^3.60.0" }` — fallback if Phaser 3.90 is ever needed. |
| `@esotericsoftware/spine-phaser` | `latest: 4.1.56` | `LicenseRef-LICENSE` | Legacy v4.1 package (`phaser ^3.60.0`); do not use for Phaser 4. |
| `vite` | `8.4.2` | `MIT` | Client & sandbox bundler. |
| `vitest` | `5.1.2` | `MIT` | Headless simulation & benchmark test runner. |
| `typescript` | `7.0.2` | `Apache-2.0` | Note: verify TypeScript `5.x` vs `7.0.2` compatibility with Phaser 4.3.0 & Vite 8.4.2 during Prototype B spike. |
| `zod` | `4.6.7` | `MIT` | Runtime schema validation for `packages/game-data` and `packages/save-protocol`. |
| `electron` | `45.7.0` | `MIT` | Desktop wrapper candidate (test context-isolation + preload bridge). |
| `steamworks.js` | `0.4.0` | `MIT` | Native Node/Electron Steamworks wrapper (ABI test against Electron 45 required at packaging spike). |

### Critical License & Runtime Gates
1. **Spine Commercial License (`LicenseRef-LICENSE`)**: Esoteric Software's Spine runtimes are source-available, **not MIT/Apache**. Distributing a commercial game using `@esotericsoftware/spine-phaser-v4` requires a valid **Spine Editor license (Essential or Professional)** for the project/studio.
2. **Terrain Research Clean-Room Rule**: Hedgewars (`uLandGraphics.pas`, `uCollisions.pas`) and Cortex Command Community Project use GPL/AGPL-family licenses. Study their algorithms conceptually only; write **100% clean-room TypeScript** in `packages/terrain-nav`.

## 3. Recommended Candidate Stack to Pin for Phase 1
- **Renderer:** `phaser@4.3.0` (with `phaser@3.90.0` fallback only if a Phaser 4 WebGL/dynamic-texture issue appears in Prototype B).
- **Character Animation (Phase 3 Spike):** `@esotericsoftware/spine-phaser-v4@4.3.13` (pending Spine license confirmation & 1/20/50/100/200-unit benchmark in `character-sandbox`).
- **Core Tooling:** `pnpm` (via `corepack`), `vite@8.4.2`, `vitest@5.1.2`, `zod@4.6.7`, and `typescript` (`7.0.2` or `5.8.x` if Phaser 4 `.d.ts` requires TS 5).

## 4. Phase 1 — Prototype B (`tools/terrain-sandbox`) Benchmark Matrix
Before building full gameplay features, Prototype B will validate `packages/terrain-nav` headlessly + in a minimal Phaser sandbox:
- **World & Cell Comparison:** `4096×2048` world units tested at `1×1`, `2×2`, `4×4` (baseline: `1024×512 = 524,288` cells, ~2 MiB at 4 bytes/cell), and `8×8` in `64×64`-cell chunks.
- **Edits & Rendering:** `damageCircle`, `excavateCapsule`, `fillCircle`, dirty-chunk flagging, smooth painterly edge-contour mask updates, zero floating surface grass, darker cavity wall, protected bedrock.
- **Artillery Swept Physics:** 30 Hz vs. 60 Hz fixed-step integrator + swept DDA raycast/segment queries (zero tunneling at max shell velocity; trajectory preview within `<= 1` cell).
- **Dynamic Navigation:** Dirty-chunk surface/tunnel graph invalidation + revision checks across 3 movement profiles (infantry, heavy walker, flying) with **50 / 100 / 200 / 500 agents**, recording p50/p95/p99 frame & replan times.

## 5. Designer Sign-Off Needed Before `pnpm install`
1. Approve activating `pnpm` via Corepack and pinning `phaser@4.3.0` + `vite@8.4.2` + `vitest@5.1.2` + `zod@4.6.7` for **Prototype B (`tools/terrain-sandbox`)**?
2. Confirm whether you hold (or plan to acquire) a commercial **Spine Editor** license for `@esotericsoftware/spine-phaser-v4`, or prefer to evaluate Spine in Phase 3 before committing?
