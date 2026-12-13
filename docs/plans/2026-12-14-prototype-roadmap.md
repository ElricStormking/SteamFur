# STEAM & FUR | Prototype development plan

14 December 2026 · Proposal for designer review · No new design decisions or dependency pins

**First playable goal** — Fire a shot from a moving placeholder fortress into a thin bridge. See the crater, watch a unit stop or reroute, excavate a lower passage and see which units can cross. Replay the same commands headlessly and compare results. This tests whether a player can trust what they see as the battlefield changes.

**Why start here** — Prototype B with a small part of A exercises the dependencies shared by combat, mining and movement. Starting with a full duel would mix navigation failures with AI and balance problems. Starting with a polished travel scene would delay the collision test and risk producing assets at the wrong scale. Run a small camera and character study alongside the terrain work to catch scale problems early.

## Evidence and authority

Read the [full handover](../GAME_DESIGN.md) including H01–H28, G01–G20, A01–A14 and Part IV, the [decision register](../DECISIONS.md), [Art Bible v1.1](../art-bible/ART_BIBLE_v1.1_ADDENDUM.md), [catalog](../art-bible/asset-catalog.json), [agent rules](../../AGENTS.md) and [Phase 0 report](../technical-design/PHASE0_VALIDATION_REPORT.md). The report records a candidate shortlist. The repository contains no measured gameplay or rendering results.

The designer owns decisions. Apply later explicit corrections to their scope, including D-AB-01 through D-AB-12. Written locks override conflicting depictions. Retain the handover for history. Append approvals to the decision log and update the relevant living specification. Keep proposals and measurements outside that register until approved.

| Status | Treatment |
|---|---|
| CONFIRMED / LOCKED | Preserve until the designer explicitly changes it. |
| BASELINE | Reversible starting assumption for a test. Record tuning and results. |
| REFERENCE | Use only for the named visual qualities. A painting cannot establish dimensions, rules or performance. |
| EXPERIMENT | Optional comparison with an explicit success criterion and fallback. |
| OPEN | Present options and trade-offs. Avoid encoding a canonical default. |
| DEFERRED | Outside the current build. Revisit only on explicit direction. |
| SUPERSEDED | Historical rationale. Follow the replacement. |

### Repository inspection

- Git has no initial commit. The existing files are untracked. Preserve the handover and agree on a baseline before parallel branches.
- The private pnpm workspace contains six child manifests and six source files. Four packages export versions or scale constants. The game client and terrain sandbox export readiness flags set to false. No renderer, simulation, editor, content schemas, save implementation, tests, rig or production assets are present.
- The root TypeScript base enables strict mode, unchecked-index safeguards and exact optional properties. All six typecheck scripts point to missing local `tsconfig.json` files. No dependencies or lockfile are declared for this toolchain. The sandbox has no `dev` script. The three test directories are empty.
- Local shell Node is 22.11.0. A bundled pnpm 11.25.0 was available. With automatic dependency installation disabled, typecheck exited 1 because `tsc` was unavailable. Test exited 0 because `--if-present` found no child tests. A passing process alone would give false confidence.
- The [Vite compatibility guide](https://vite.dev/guide/) specifies at least 22.12 on the Node 22 line. Verify the exact candidate packages together and select a compatible supported Node version before any install. Check which executable the package manager actually uses.

## What should survive every prototype

The player lives in the machine they take to war. Choosing a branching route determines opportunities to gather finite resources, build by hand or through crew jobs, trade, fight and salvage. The same room that provides a useful service while travelling must be recognisable when damaged in battle. The commander flies the Steam Saucer, operates stations and manages emergencies while troops, reloads and defenses continue autonomously. Core loss ends the expedition. A saved design preserves the player's ideas, while the next run earns its own equipment. Permanent research broadens future choices.

Offline Windows and Steam play comes first. A complete run must work without a service. Stable command, ownership and save boundaries let us test future shared control and competitive rules without adding accounts, servers or online economies to the solo game.

### What the five original images contribute

| Original | Keep | Apply v1.1 |
|---|---|---|
| [AB-01](../../art-bible-assets/AB-01_character-style.png) | Readable faces, Panda eye patches, red scarf, patterned clothing and painted fur | Use the lineup for 2.2-head three-quarter characters. The backdrop and roster carry no construction or launch commitments. |
| [AB-02](../../art-bible-assets/AB-02_grassland-travel.png) | Golden grasses, cool ridges, small onboard crew and the clear lane ahead | [AB-02v5](../../art-bible-assets/v1.1/AB-02v5_grassland_travel_final.png) governs travel framing and the current silhouette. |
| [AB-03](../../art-bible-assets/AB-03_panda-fortress-blueprint.png) | Jade tile, bronze joints, rear boiler, four legs and exterior roof gun | [Topic 1 v4](../../art-bible-assets/v1.1/topic1_exterior_vs_cutaway_v4.jpg) replaces the face-shaped prow and open room facades. |
| [AB-04](../../art-bible-assets/AB-04_grassland-battle.png) | Bright battlefield, visible arcs, impact contrast and separated silhouettes | Use Tinkerer Rats and their mobile iron boiler fortress, a visible Saucer and the ink-and-bronze HUD. Discard the pictured HUD, statistics and static enemy fort. |
| [AB-05](../../art-bible-assets/AB-05_interior-cutaway-study.png) | Warm occupied rooms, visible work and circulation | Superseded study. Discard its dimensions, leg configuration and interior cannon. |

I also reviewed the 12 v1.1 images. The five travel paintings carry a consistent route silhouette across grassland windmills, bamboo shafts of light, rusted machinery, snowy settlements and cloud islands. These establish art direction without committing five playable biomes. Keep the Vanillaware-inspired Oriental Steampunk palette around 70% bright fantasy and 30% weathered industry. Maintain uniform brushwork density across each layer, with distance handled through contrast and atmosphere. Only L5 represents physical space. Fade L6 in build and battle. Use original layered art with provenance, anchors, scale and damage variants before runtime integration.

The starter has six square columns across two rows. Below are quarters, two cargo rooms and a workshop spanning 2 + 1 + 1 + 2 cells. Above are the rear hardpoint, central pagoda with the sole Command Dock, and front exterior cannon, each spanning two columns. Use the same transforms for the closed exterior and cutaway. Test automatic doors, ladders and hatches against occupied cells. Destroyed rooms leave floor debris and open air. An upper room survives on its last supporting cell and collapses when that cell is lost. The chassis spine survives.

## Proposed layout and dependency direction

Keep the current boundaries. Add a directory only when its first test or playable entry point needs it.

| Path | Ownership and timing |
|---|---|
| `packages/game-data/` | Stable content IDs and Zod-validated definitions for modules, units, materials, recipes, encounters and cosmetics. Reject invalid or missing references on load. |
| `packages/terrain-nav/` | Headless grid, edits, clearance, collision and a separate revisioned navigation graph. Start with distinct internal folders. |
| `packages/simulation-core/` | Own fixed ticks, commands, RNG, entity IDs, station locks, transactions, damage and expedition state. Use game-data and terrain-nav. |
| `packages/save-protocol/` | Versioned commands, snapshots, saves, migrations and replay formats. Keep serialization independent of platform I/O and avoid circular imports. |
| `apps/game-client/` | Input mapping, presentation, camera, HUD, graphics, audio and animation. Share presentation adapters with the sandboxes. |
| `tools/terrain-sandbox/` | First executable with a headless scenario runner and interactive view. |
| `tools/{combat,character,travel}-sandbox/` | Add focused scenes as A, F and C need them. Reuse the same simulation. |
| `apps/desktop/` | Later Windows packaging trial, restricted platform bridge, local file I/O and optional Steam adapter. |
| `tests/{integration,performance,replay}/` | Cross-package invariants, reproducible workloads and saved command traces. Put unit tests beside their code. |
| `docs/{technical-design,art-bible,plans}/` | Measurements, provenance, design proposals and links to approved decisions. Keep concept images in `art-bible-assets/` outside runtime bundles. |
| `tools/multiplayer-sandbox/` | Later two-client proof only. No service scaffolding now. |

**Proposed tick contract** — Collect tick-stamped commands, validate actor, ownership, proximity and cost, then resolve in a stable documented order. Reject invalid commands without partial spending or orphaned locks. Update authoritative terrain immediately on edits. Invalidate affected routes including adjacent chunk boundaries. Compare cached revisions and current clearance before movement. Publish read-only snapshots, events and revisioned changes. The client may interpolate or skip drawing without changing outcomes. Crew and rooms use fortress-local coordinates, external actors use world coordinates. Save RNG state and content versions with the expedition. Test reproducibility within a pinned runtime, without assuming cross-machine lockstep.

## Prototype sequence and exit tests

These are proposed engineering gates. Counts and timings from G17 are trial scope. No phase has passed.

| Phase | Deliverable | Evidence required to advance |
|---|---|---|
| 0 · Foundation | Working TypeScript workspace, one real simulation test, boundary check and replay fixture | Fresh setup typechecks all six projects. An intentional assertion failure and forbidden renderer import each fail the appropriate gate. Restore both and show a nonzero test count. One seed and command stream produce repeatable state hashes. |
| 1 · B + part of A | Interactive shot, crater, tunnel, island and rerouting scenario | Meet the terrain, projectile, navigation and renderer correctness checks below. Attach replay, performance table and visual comparisons. Record a candidate decision or repeat with fallback. |
| 2 · F + desktop trial | One original Panda rig or baked equivalent, six-layer scale mockup and packaged Windows launch | Verify both facings, five slots, eight animation families, camera readability and unchanged hitboxes. Launch offline, save, close and resume. Test Steam integration separately when available. Record any untested platform features. |
| 3 · A | Panda versus Rat duel with two moving bases, Saucer, station control, three troop roles, two tactical turrets and repair | Win and lose by core destruction. Verify exclusivity, interrupted station use, autonomous reload, persistent orders, Option B collapse, obstruction recovery and one outcome per battle. Resolve station access before accepting the full loop. |
| 4 · C | Travel, interior, crew work, construction and net, hook and crane trials | Complete a route at each speed. Compare automatic intake over equal distance. Stopping creates no loot, pause freezes work, cancellation cannot duplicate resources. A travel → battle → travel trace preserves module IDs, crew, layout, damage and inventory except for validated changes. |
| 5 · D | Short seeded expedition, merchant, two resource encounters, boss, research and archive | Play a branch through victory and defeat. Save before an offer and after a claim. Reload preserves offers and prevents double banking. A new run keeps unlocks and designs without carrying live gear. Recover from an interrupted save using a valid backup. |
| 6 · E | Isolated proof with two clients after the offline loop works | Race for one station and one resource. Exactly one valid claim succeeds. Inject delay, disconnect and stale terrain. Reconnect and compare authoritative state and terrain checksums. Solo play remains independent. |

Review the G17 target of a 15–25 minute route in one region with 8–12 available nodes, two scenic settings and a small loadout after the short loop works. Test walking and clearance first. Hydraulic jumps and rocket assistance need separate envelope, changed-landing and recovery tests before expansion. Keep the full research catalog, broad roster and additional biomes out of the first proof.

## First validation tasks

1. **Make the checks meaningful.** Verify Node, pnpm, TypeScript, Vite, Vitest and Zod engine ranges in an isolated trial. Before adopting versions, demonstrate the toolchain together, document licenses and get the designer's pin decision. Add real child configs extending `tsconfig.base.json`, explicit test discovery, sandbox launch and a dependency check that includes transitive imports. Use a headless TypeScript library set without DOM globals. Require `pnpm run typecheck`, `pnpm run test` and `pnpm run dev:terrain-sandbox` to exercise their documented targets. Start each change with a failing test, implement minimally, then rerun the suite.
2. **Study terrain before freezing it.** Record source revisions and license notes for the [Cortex Command Community Project](https://github.com/cortex-command-community/Cortex-Command-Community-Project) pathfinder and [Hedgewars landscape](https://sources.debian.org/src/hedgewars/1.0.2-6/hedgewars/uLandGraphics.pas) and [collision](https://sources.debian.org/src/hedgewars/1.0.2-6/hedgewars/uCollisions.pas) routines. Document concepts independently. Copy no code. Treat these as research leads until reviewed.
3. **Destructible grid.** In `packages/terrain-nav/src/`, build a seeded 4096 × 2048 fixture with a tunnel, overhang, island, narrow bridge, ore, chunk seam and bedrock. Compare identical world-space damage, excavation and fill sequences at 1, 2, 4 and 8 units per cell. Start with 64 × 64 cell chunks. Preserve 4 × 4 as the v1.1 reference. At four bytes per cell the raw grids alone cost 32, 8, 2 and 0.5 MiB respectively. Compare incremental results to a full rebuild at each resolution. Require identical occupancy for the same trace at the same resolution, no bedrock edits, no duplicate ore and no missed seam updates.
4. **Artillery physics.** In `packages/simulation-core/src/`, compare 30 and 60 Hz fixed steps using the same gameplay integrator for prediction and live flight. Include moving launch platforms, thin terrain, module boundaries, grazing contacts, chunk corners and high speeds. Check the first hit against an independent fine-step reference. Require no missed obstacles in the declared speed range and at most one cell of preview error on an unchanged scene. Recompute the actual hit if terrain changes in flight. Record speed ranges as fixtures.
5. **Dynamic navigation.** Keep a separate graph in `packages/terrain-nav/src/`. Compare incremental updates against fresh reachability queries with infantry, heavy walker and flying profiles at 50, 100, 200 and 500 agents. Remove a bridge, open a tunnel and then close it during transit. Reject stale edges, check profile clearance and reuse group routes. Require zero invalid crossings, reachable units making progress and unreachable units explicitly reporting blockage or recovering within a declared test window. Record replan latency, queue depth and stuck counts. Verify a starter route or recovery option exists in mandatory encounters.
6. **Phaser candidate.** In `tools/terrain-sandbox/src/`, render the same trace with Phaser 4 WebGL. Compare local texture updates with a full redraw. Overlay the collision grid, edit revisions, paths and impact markers. Test 1080p and 1440p, two moving fortresses, all six layers and zooms of 0.65–0.85×, 1×, 1.3–1.5× and 2–2.5×. Check for seams, floating grass, false tunnel walls, unreadable targets and L6 occlusion. Require identical headless and rendered replay hashes at each tick rate. Try Phaser 3.90 on the same workload if the primary candidate fails. Keep game rules unchanged.
7. **Spine experiment.** Before producing a wardrobe, verify the [official Phaser runtime matrix and matching editor/export major and minor versions](https://esotericsoftware.com/spine-phaser), [runtime terms](https://esotericsoftware.com/spine-runtimes-license) and [editor terms](https://esotericsoftware.com/spine-editor-license). Record project coverage and required notices before distribution. In `tools/character-sandbox/`, compare live skeletons with cached animation for 1, 20, 50, 100 and 200 characters. Exercise idle, walk, run, jump/land, ladder, build/repair, carry and seated operation. Inspect hands, seat, scarf, ear clipping and asymmetric accessories in both directions. Hitbox and timing traces must match with animation disabled. Keep baked frames as the fallback.

**Measurement protocol** — Put scenarios under `tests/performance/` and traces under `tests/replay/`. Record hardware, OS, runtime, exact versions, seed, fixture, revision, resolution, warm-up, repeats and sample count. Compare identical traces within each tick rate. Report p50/p95/p99 frame, tick, edit, texture upload and replan times, memory, CPU/GPU load, invalid paths and worst visible discrepancies. Separate ordinary scenes from stress cases. A proposed 60 FPS target allows about 16.7 ms per frame. Agree on reference hardware, representative unit count and percentile threshold before declaring a performance pass. Record regressions and failed candidates alongside successes.

## Conflicts and decisions by milestone

| When | Finding | Recommended handling |
|---|---|---|
| Before performance sign-off | No minimum PC, expected battle load or allowable hitch duration has been set. | Collect comparative results now. Ask the designer to select the representative machine and workload before production pins. |
| Before final terrain selection | G09 and Phase 0 compare resolutions. D-AB-01 fixes the 64-unit room to 16 cells per side. | Keep the 4-unit mapping. Treat alternatives as diagnostic comparisons. Any change to the locked mapping requires approval. |
| At camera proof | Six bays span 384 world units. At one pixel per unit they occupy 20% of a 1920-wide screen before endcaps, while D-AB-11 targets roughly 38% for the whole machine. | Measure full silhouette including boiler and prow. Test the base projection and crew legibility together before exporting sprites. Keep the room grid and zoom locks intact. |
| Before full combat | H05, G08 and Prototype A describe several station interactions. D-AB-07 allows only one Saucer dock. | Model station ownership separately from physical docking. Compare operating the cannon from a nearby hovering Saucer with leaving the dock on foot for the station. The first favors pace, the second physical circulation. Designer chooses the interaction. Never add a second dock. |
| Before deployment and collecting | G08 expects a barracks. D-AB-01 has neither a barracks nor spare main-deck cells for the hook and net. Topic 3 illustrates a crane at the front. | Use separate test layouts for module trials. Decide whether deployment follows expansion or a starter capability. Preserve the canonical starter, rear hardpoint and front cannon. |
| Before damage and recovery | Both cargo cells support the central pagoda. Option B resolves collapse, while core identity and occupant recovery need clarification. | Test one support lost and both lost. Confirm whether pagoda loss directly means core defeat and what happens to occupants, locks and jobs. Preserve the spine. |
| Before economy and input tuning | Earlier 1–4 suggestions and illustrative HUD art conflict with D-AB-12. Combat pause, vulnerability, friendly fire, retreat, refunds, cargo loss and repair rates remain open. | Use the remappable 1–8 bar, slim travel bar and Hide-HUD, no minimap. Keep balance fixtures isolated. Compare action load and recovery in playtests before approving rules. |

Later decisions include route pacing, progression costs, launch content, story, localization, controller scope, audio rights and multiplayer authority. None needs a canonical answer for the first sandbox. Keep MMO infrastructure and Faction War deferred.

See the [proposed root AGENTS.md additions](AGENTS.proposal.md). The active instructions and confirmed decision register are unchanged.
