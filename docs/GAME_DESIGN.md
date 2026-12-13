# STEAM & FUR: Walking Fortress Wars — GAME_DESIGN.md

**Project handover to Codex | 13 December 2026 | English | Consolidated design and art reference**

Working title; original IP; offline single-player PC/Steam first. This is the authoritative *handover baseline*, not a report of implemented software. It consolidates the Master GDD v2.0, Master Art Bible v1.0 and the decisions made in the preceding concept conversation. It preserves extensive source specifications below rather than replacing them with a short pitch. No code repository, builds, engine benchmarks, production asset pipeline, commercial budget or release schedule have been verified for this project.

## 0. How Codex should use this document

Read this handover before proposing architecture or coding. Treat the user as the game designer and decision owner. Preserve the current design, ask for approval when changing major mechanics or style, and surface contradictions rather than silently choosing a new direction. Start by inspecting the actual repository (if one exists); never assume that proposed folders or systems have already been created. A handover is not authorization to implement every possible feature at once.

### Status vocabulary and precedence

- **CONFIRMED / LOCKED**: explicitly selected user direction or a directly established constraint. Do not replace without designer approval.
- **REFERENCE**: accepted visual concept, not exact engineering geometry, final UI, finished sprite or measured runtime result.
- **BASELINE**: recommended working assumption to prototype and tune; not a final user mandate.
- **EXPERIMENT**: optional, needs technical or gameplay validation before promotion.
- **OPEN**: unresolved, no invented answer. Propose options and record decisions after review.
- **DEFERRED**: deliberately outside present scope; do not implement now.
- **SUPERSEDED**: older proposal replaced by a later direction; retained only for reasoning/history.

If there is a conflict, explicit later user corrections take priority. Art Bible v1.0 governs painting, visual composition and asset requirements; GDD v2.0 governs gameplay and engineering intent. Written constraints override mistakes in generated illustrations. Numbers, names, controls, priorities, content counts and algorithms that were suggested by the assistant remain provisional unless expressly confirmed. The designer's general praise of an illustration or discussion is not approval of every incidental detail.

### Contents / navigation

- Part I — Handover essentials: designer preferences, decisions and reasons, rejected ideas, unresolved questions, present status, next steps.
- Part II — Complete gameplay specification (G01–G20): vision, travel, construction, combat, terrain, mobility, progression, world, characters, UI/audio, multiplayer, technical architecture and validation.
- Part III — Complete visual specification (A01–A14): art direction, approved reference catalog, characters, fortress, travel, parallax, biome, combat, effects and technical art.
- Part IV — Supplemental design history and engineering notes for continuity.

For a local Markdown viewer or Codex, keep `art-bible-assets/` alongside `GAME_DESIGN.md`. The complete handover bundle contains the five referenced images; the standalone Markdown contains the same textual specification but does not embed image binaries.

## Part I — Handover essentials

### I.1 Product snapshot and designer intent

STEAM & FUR is an original 2D side-scrolling action-strategy artillery roguelite in an anthropomorphic animal Oriental Steampunk world. A small player-controlled animal commander lives and works aboard a giant modular walking fortress, then flies a personal Steam Saucer to operate artillery, deploy autonomous troops, build tactical defenses, repair damage and pilot the fortress in real time. Between battles, the same machine travels through beautiful living landscapes, with a walkable interior, crew, scavenging and construction. Regional branching routes and randomized blueprints create varied expeditions; permanent research and cosmetic/design collections reward replay without making all future runs trivial.

Core identity: **During travel, it is your home. During battle, it is your weapon.** Permanent progression expands possibilities; expedition progression creates power. A destroyed fortress may lose its equipment but its design survives. Simple, charming animals; intricate modular machines; beautiful living landscapes; spectacular readable battles.

### I.2 Designer preferences and expectations

These are derived from explicit project discussions, not guesses about the designer's personal life.

| Preference | Practical implication |
|---|---|
| Vibe Coding with Codex and Cursor | Code-first, familiar language, readable modules, versioned data, small changes, tests and playable sandboxes; use AI to assist, not override design decisions |
| Steam PC single-player first | Complete enjoyable offline product before shipping multiplayer; no mandatory online account for solo |
| Future co-op and PvP | Keep shared simulation and team/station ownership architecture extensible now; no full MMO infrastructure |
| Relaxing travel plus active tactical battle | Travel is an enjoyable interactive phase, not a loading screen or pure automatic idle timer |
| Creative modular construction | Meaningful hull/module variety, room-by-room damage, crew work and salvage; permanent saved designs |
| Roguelite replayability | Reward choices, tech-tree access, varied starts and new races/crew; defeat resets expedition power |
| Oriental Steampunk rather than typical dark rusty steampunk | Roughly 70% bright fantasy / 30% weathered industrial world mood |
| Vanillaware only for painting/rendering | Muramasa and Odin Sphere primary; Dragon’s Crown secondary; Ghibli and Imperial Boy removed from active direction |
| 2.2-head animal humanoids | Use approved AB-01 faces, clothing, fur and three-quarter left/right view; maintain small consistent in-game crew scale |
| Five simple paper-doll slots | Headwear/hairstyles, skins, facewear, complete outfits, accessory; many collectible looks without excessive slots |
| Distinctive multiplayer identities | Keep appearance independent of performance; emphasize hats, silhouettes, vehicle paint, symbols and names |
| Gameplay-first concept art | Actual side view, exact four legs, roof gun, compact lower-left travel composition, clear collecting lane and matching cutaway |
| Technical caution | Study Cortex Command and Hedgewars, test terrain/AI/Spine/Phaser/desktop before freezing engine or production assets |
| Documentation | Detailed editable Markdown usable by agents; clear confirmed/proposed/deferred distinctions, explicit acceptance criteria and unresolved questions |

The designer has prior experience with Phaser and TypeScript-oriented development, and NestJS/Prisma/PostgreSQL in other projects. That familiarity informed the recommended stack; it is not proof that those technologies are already installed for STEAM & FUR. No staffing, budget, language-release list, final monetization model or release date is established.

### I.3 Consolidated decision register — with reasoning

| ID | Status | Decision | Reason / consequence |
|---|---|---|---|
| H01 | CONFIRMED | Offline single-player roguelite first; PC Steam | Validate the core game without online operational overhead |
| H02 | CONFIRMED | Real-time artillery + autonomous armies + modular walking fortress | Combines active aiming and strategy without controlling each soldier |
| H03 | CONFIRMED | Branching regional map, resource/enemy/neutral shop nodes | Choices, replayability and distinct peaceful/combat encounters |
| H04 | CONFIRMED | Playable scenic travel, walkable interior, zoom, manual and crew auto construction, net/claw collection | Fortress is a living home and player activity continues between fights |
| H05 | CONFIRMED | WASD flying commander; dock cannon and command center; deploy, build turrets and repair | Player directly participates and changes stations instead of only issuing abstract orders |
| H06 | CONFIRMED | Fine 2D destructible material grid, smooth graphics and separate dynamic navigation graph | Supports craters, floating islands, mountain excavation and diverse movement profiles |
| H07 | CONFIRMED | Study Cortex Command/Hedgewars before freezing terrain implementation | Avoid speculative engine choices; evaluate practical collision and navigation techniques |
| H08 | BASELINE | Kinematic fortress, procedural legs; staged hydraulic jump and rocket mobility | Movement must respect variable terrain and mass without unbounded rigid-body complexity |
| H09 | CONFIRMED direction / BASELINE rules | Hulls, modules, weapon blueprints, tech/skill tree, unlocked races/crew and random starting upgrades | Slay the Spire-style variety translated into machines, not cards; exact rewards and rates TBD |
| H10 | CONFIRMED concept | Specialized fortress collection; exploration, raid, mining, risky PvPvE, competitive and rare chassis | Supports creativity and different modes; physical online ownership deferred |
| H11 | BASELINE | Separate live run, saved design, permanent research and future owned equipment | Protects roguelite reset and future economy fairness |
| H12 | CONFIRMED | Future co-op and PvP kept in mind during solo design | Reuse gameplay rules and reduce architectural rework |
| H13 | DEFERRED | Separate persistent Faction War DLC after simpler multiplayer; no MMO-RTS now | Scope, population, hosting, security and balance costs |
| H14 | BASELINE | Animals first, Panda starter/Rat opponent; mechanical races later; human/elf/dwarf/orc deferred | More distinctive world and shared anatomy; no species inherently evil |
| H15 | CONFIRMED | 2.2-head animal humanoids, three-quarter left/right gameplay facing | Strong readability and visible front clothing |
| H16 | BASELINE accepted direction | Five cosmetic slots, shared body template, complete outfits, hats or hair | Reduces clipping, invisible tiny details and asset burden |
| H17 | BASELINE | Separate appearance randomization and gameplay recruitment/traits; permanent cosmetics | Retain favorite identity while experimenting with runs; no cosmetic stat advantage |
| H18 | EXPERIMENT | Spine 2D candidate for shared skins/animation | Reuse animations; runtime compatibility, license and performance not validated |
| H19 | CONFIRMED | Vanillaware-only rendering family: Muramasa and Odin Sphere primary, Dragon’s Crown secondary | Designer wants a distinctive painterly look rather than familiar Ghibli style |
| H20 | CONFIRMED | Oriental Steampunk; 70/30 bright fantasy/weathered industrial mood | Avoid excessive gloom; contrast peaceful travel with conflict |
| H21 | CONFIRMED | Six primary parallax layers, strictly 2D gameplay | Rich depth while preserving a single physical play plane |
| H22 | CONFIRMED | Panda fortress strict side view, exactly four legs (two per side), exterior roof cannon | Terrain-adaptive animation, readable modular geometry, unobstructed gun operation |
| H23 | CONFIRMED | Room-by-room partial destruction; visible walkable interior when cutaway selected | Same fortress must function in construction, travel and combat |
| H24 | CONFIRMED composition / BASELINE numeric ranges | Compact lower-left travel fortress; open right collection space, small onboard crew | Room for scavenging, anticipation and scenery; target ~30–35% screen width not exact lock |
| H25 | REFERENCE | AB-01 characters; AB-02 grassland travel; AB-03 Panda exterior; AB-04 battle mood | Current approved concept hierarchy; not final gameplay art, HUD or exact dimensions |
| H26 | BASELINE | Strict TypeScript, Phaser 4 candidate; pure simulation independent of renderer | Familiar code-first AI workflow, shared server logic and testing; benchmark first |
| H27 | BASELINE | Electron/Steamworks, local versioned saves; future Colyseus/Node, NestJS/Prisma/PostgreSQL | Offline now, authoritative rooms and relational durable data later; Redis only when necessary |
| H28 | BASELINE | Data-driven definitions, stable IDs, fixed-step simulation, seeded RNG, save/protocol versioning, tests | Makes agent changes reviewable and future multiplayer possible |

### I.4 Rejected, superseded and deferred ideas

Do not treat every alternative as a rejected idea. Some are valid options that were only deferred or not selected.

| Earlier idea | Current status | Reason |
|---|---|---|
| 1D terrain heightmap | SUPERSEDED | Cannot represent tunnels, overhangs or floating islands; use 2D grid |
| Entire world modeled as freely collapsing rigid bodies | Not selected / EXPERIMENT later | Complexity, unpredictable blockers, performance and network burden; controlled islands/debris possible later |
| Full permanent building construction during active combat | BASELINE not selected | Preserve travel planning; limited tactical building and emergency repair in battle instead |
| Every soldier manually controlled | Not selected | Autonomous units are central to artillery/commander workload |
| Permanently stuck troops or unavoidable rare-tool gate | Rejected as design outcome | Temporary tactical blockers allowed; recover, reroute, engineer or offer alternative objectives |
| Unlimited stationary loot/production without inputs | Rejected as economy outcome | Prevent farming exploits and protect travel pacing |
| Unlimited free reuse of archived fully equipped fortresses in new roguelite runs | Not selected | Would bypass expedition progression; archive layout, not actual ownership |
| Broad 18-slot body customization and independent boots/gloves/trousers | SUPERSEDED | Small characters cannot show most details; asset/animation cost and clipping |
| 2.5-head body and true side-facing character | SUPERSEDED | 2.2-head and three-quarter facing keep clothing visible and maintain mascot readability |
| Separate simultaneous hair and hat slots | BASELINE not selected | Headgear occludes hair; shared headwear category reduces incompatibility |
| Oversized crew standing on ground in default travel scene | Rejected by user revision | Inconsistent scale and obstructs gathering; small onboard crew in travel benchmark; actual dismount/deployment still possible |
| Fortress filling most of screen, too many legs, firing from inside rooms | Rejected by user revision | Compact lower-left composition; exactly 4 legs; roof gun with clearance |
| Ghibli/Miyazaki/Howl and Imperial Boy painting directions | SUPERSEDED | User selected only Vanillaware rendering references; earlier artwork archived, not active art inputs |
| Conventional consistently dark rusty steampunk | Rejected as dominant atmosphere | 70/30 bright fantasy vs industrial mood; selective rust remains welcome |
| Traditional fantasy races as starting setting | DEFERRED, not categorically banned | Distinctive animal world first; revisit only with a compelling narrative/gameplay need |
| True seamless MMO-RTS physics world, guild/territory/market services now | DEFERRED / not planned as seamless MMO | Designer wants simpler co-op/PvP first; separate persistent Faction War possible later |
| Phaser owns all simulation; database writes every physics tick | Not selected architecture | Shared headless sim, RAM for active state, durable checkpoints only |
| Godot, Unity, Phaser 3, other languages | Alternatives, not rejected outright | TypeScript/Phaser chosen as preferred candidate; Phaser 3.90 fallback; Godot alternative if benchmark or tooling warrants |
| Early WASM/native optimization, Redis and full API/database stack | DEFERRED until demonstrated need | Avoid overengineering and hosting dependency in offline prototype |

### I.5 World/lore, balance and other open questions

No complete canon narrative, main villain, player name, world history, ending, campaign dialogue, region order, faction war origin or quest script was decided. The animal civilization concept, Panda vs Rat initial encounter and proposed culture names are all that currently exists for lore. Do not invent a canonical plot. Rare ancient technology, lost machines and neutral trading societies are worldbuilding hooks, not finalized story events.

| Area | Still unresolved / next decision |
|---|---|
| Scope | Launch roster/biomes/run length/price, schedule, budget, hardware and localization/controller support |
| Map | Exact route length, boss order, node generation, repeatability, encounter triggers and retreat rules |
| Combat | Commander vulnerability, player death/recovery, aim assistance, friendly fire, time control, targeting ranges, troop caps and deployment currency |
| Fortress | Construction grid units, support model, attachment sizes, exact core/boiler/leg failure behavior, damage thresholds, emergency recovery and jump balance |
| Economy | Resource quantities, recipes, crew wages/food (if any), construction cancellation/refunds, repair rates, cargo loss, reward weighting and difficulty |
| Progression | Starting choices, rerolls, traits, race bonuses, research costs, reward unlock eligibility and legacy recovery |
| Visuals | Compact matching cutaway, module/damage art, exact sprite size and rig, Rat design, saucer design, final UI/typography, other biomes and lighting variants |
| Audio | Music genre/instrumentation, tracks, sound library, voice policy, implementation and licensing |
| Engineering | Phaser version, Spine/Electron/Steamworks compatibility/licenses, chosen grid resolution and benchmark budgets, reference test hardware, protocol and save schemas |
| Multiplayer | Host/dedicated selection, invites, shared saves, authority, co-op pause/votes, ruleset normalization, latency budgets and cross-mode unlock policy |

### I.6 Current development status and next work

As of this handover, concept design and visual reference production are documented. Master GDD v2.0 and Art Bible v1.0 exist, and the approved concept references are packaged. No playable prototype, source tree, actual production assets, benchmark, finished rig, backend, deployment, test result or release readiness has been demonstrated in this conversation. If the receiving repository contains work, inspect it and update this status from evidence.

Recommended next steps (not a commitment or permission to build everything):

1. Read and index this file and asset catalog; inspect repository and document current implementation status. Establish a root `AGENTS.md` and decision log, without overwriting existing instructions.
2. Validate candidate Node/pnpm/TypeScript/Phaser and Spine versions, licenses, Electron packaging and Steam integration. Review relevant terrain source references. Pin versions only after the spike.
3. Build small independent terrain/navigation and artillery sandboxes. Test cell sizes, crater/tunnel edits, collision, path recovery and performance before building full features.
4. In parallel, produce modular Panda side-view art: four distinct leg assemblies, room boundaries, pivots, roof-mounted gun, matching cutaway and room damage states. Split actual six grassland layers; create character rig/wardrobe proof using AB-01.
5. Integrate the core commander/fortress combat and travel loop using the same authoritative state. Add collecting, construction and crew. Validate one short run with map, rewards, defeat/restart and save/load.
6. Add the research and design archive proof, then small two-client sync proof. Do not build production online account/economy services until needed.
7. Playtest, profile and report outcomes; promote successful BASELINE/EXPERIMENT items to confirmed only after designer approval. Then extend content.

The proposed initial vertical slice is intentionally small (see G17 and A13); it is not the complete game. No production milestone is marked finished merely because concept art exists.

### I.7 Source provenance and usage

Primary inputs inspected for this handover: `Steam_and_Fur_Master_GDD.md` (v2.0, 11 December 2026), `Steam_and_Fur_Master_Art_Bible_v1.0.md` (v1.0, 12 December 2026), and the preceding design/art conversation. Part II preserves the gameplay detail with outdated visual handoff wording updated; Part III preserves the art specification and its references. Supplemental notes distinguish earlier proposals from confirmed directions. This is a consolidation, not new independent external research; technical links are starting points and versions should be reverified. No original source files are overwritten.

---

## Part II — Gameplay and engineering specification (Master GDD v2.0, reconciled)

### G01 — Product vision
A 2D side-scrolling action-strategy artillery roguelite in an original steampunk world of anthropomorphic animals. The player captains a modular walking fortress, travels through beautiful landscapes, scavenges and constructs a living home, then directly pilots a small flying craft to command intense battles against enemy armies and mobile fortresses. The fortress is simultaneously transportation, workshop, home, army carrier and weapon.

**Pitch:** Build. Travel. Fly. Command. Aim. Destroy. Salvage. Repeat.

**Design pillars:** During travel, it is your home; during battle, it is your weapon. Permanent progression expands possibilities; expedition progression creates power. A destroyed fortress can lose its equipment without losing its design. Simple characters, complex machines, beautiful worlds. Single-player first; architect for future co-op and PvP.

| Product attribute | Direction |
|---|---|
| Audience | PC players who enjoy physics artillery, creative construction, strategy, cozy resource gathering and roguelite builds |
| Platform | Windows PC on Steam initially; Steam Deck testing later |
| Perspective | Side-scrolling 2D world; zoomable fortress interior; three-quarter-facing characters |
| Business model | Premium game candidate; pricing and release scope not decided |
| Session | Save/resume essential; no mandatory online connection for solo |
| Working title | STEAM & FUR: Walking Fortress Wars; trademark clearance outstanding |

#### G01.1 Design references (inspiration, not asset sources)
| Reference | Lesson |
|---|---|
| Forts | Modular fortress damage and artillery warfare |
| Cannon Brawl | Flying commander, station interaction, active tactical construction |
| Plants vs. Zombies | Deployment and autonomous troop combat |
| Worms / ShellShock Live | Ballistic weapons and terrain deformation |
| Cortex Command / Hedgewars | Research terrain collision, excavation, navigation and pixel landscape approaches before freezing engine |
| Airships: Conquer the Skies / FTL | Modular vehicles, crew, damage persistence and expedition management |
| Fortress Saga / Ark of Charon | Scenic side-scrolling travel and moving home construction |
| Raft | Manual scavenging and progressive automatic collection |
| Slay the Spire / Rogue Legacy | Branching runs, reward choices, varied starting builds and traits |
| Super Animal Royale / Panda-Z | Readable animal silhouettes, simple cosmetics, tiny pilots versus giant machines |
| Barotrauma | Future cooperative station roles |

### G02 — Scope and decision register
| ID | Status | Decision |
|---|---|---|
| D01 | CONFIRMED | Two main phases: playable travel/building and real-time combat |
| D02 | CONFIRMED | Branching regional map with resource, enemy and neutral shop nodes |
| D03 | CONFIRMED | Free WASD flying commander; dock to artillery and command center; deploy troops, repair and build small turrets |
| D04 | CONFIRMED | Fine-resolution 2D material grid, smooth visual rendering, separate dynamic navigation graph; study Cortex Command and Hedgewars |
| D05 | BASELINE | Walking, hydraulic jump and rocket-assisted mobility; validate in stages |
| D06 | CONFIRMED | Scenic travel, walkable zoomed interior, manual/automatic construction and scavenging |
| D07 | CONFIRMED | Roguelite hulls, components, blueprints, tech unlocks, new races and randomized starts |
| D08 | CONFIRMED | Single-player first; future co-op and PvP; separate Faction War expansion deferred |
| D09 | CONFIRMED | Specialized fortress collection concept; distinguish designs from owned equipment |
| D10 | BASELINE | Animal civilizations first; mechanical beings later; humans and fantasy races deferred |
| D11 | CONFIRMED | Three-quarter left/right character views; consider Spine |
| D12 | CONFIRMED proportions / BASELINE wardrobe | 2.2-head proportions; five cosmetic slots, shared body template |
| D13 | BASELINE | Strict TypeScript, Phaser 4 candidate, independent simulation, Electron; PostgreSQL for future online services |
| D14 | DEFERRED | MMO world, full online economy, guilds and faction territory systems |

### G03 — Core experience and game flow
Start at the Academy/Shipyard → choose race, commander, chassis and starting bonus → select route → scenic travel, scavenge, build, assign crew → arrive at node → resource/shop/event or combat → salvage and choose rewards → repair and continue → regional boss → next region → victory or defeat → bank research and archive designs → new expedition.

Travel should be calming and player-paced. Combat should be active, readable and demanding, without requiring simultaneous manual control of every system. Recovery reconnects the two phases: surviving damage, lost modules and collected loot directly affect the next journey.

| Activity | Travel | Battle |
|---|---|---|
| Permanent hull/room construction | Yes | Normally no |
| Commander | Walk inside, use saucer, operate collectors | Fly, dock, command and repair |
| Crew | Build, refine, gather, rest | Load, repair, support |
| Artillery | Test/prepare | Aim, fire, reload |
| Troops | Recruit and prepare | Deploy, autonomous combat |
| Temporary turrets and bridges | Prepare equipment | Build in valid territory |
| Time controls | Pause, slow, accelerate | Real-time; solo pause policy TBD |

Baseline pacing: roughly 40% travel/construction, 40% battles, 20% nodes/events. Typical travel 1–3 min, combat 2–5 min, bosses 5–10 min; full run target 90–180 min with save/resume. These estimates must be reconciled with actual route count and playtest results.

### G04 — Expedition map and node design
The world is divided into regional maps with branching routes, meaningful previews and a boss gate. A seeded generator selects authored encounter templates and variations, not wholly unrestricted random levels. Show destination, distance, likely materials, hazard and terrain hints, enemy threat, and available alternatives. Paths contain finite collection opportunities independent of node rewards.

| Node type | Activity / reward |
|---|---|
| Forest | Bamboo, wood, herbs; harvesting |
| Mine | Ore, coal, excavation using terrain engine |
| Scrapyard | Heavy salvage and recovered machinery |
| Ruins | Artifacts, blueprints, exploration |
| Neutral mobile base | Shop, trades, recruitment |
| Workshop | Repair and engineering services |
| Refugee camp | Recruit specialists or assist travelers |
| Natural wonder | Discovery and morale event |
| Patrol | Short battle and basic salvage |
| Enemy fortress | Full combat and reward selection |
| Elite | Difficult encounter and rare choices |
| Mystery | Event with visible choices and consequences |
| Boss | Unique enemy machine; unlock next region |

Proposed regions: Bamboo Frontier (introductory forests and temples); Rustwind Wasteland (industrial ruins); Frozen Iron Mountains (ice, mines); Cloud Sea (floating islands); Bioluminescent Forest (rare materials); Mechanical Empire (advanced enemy cities). Initial commercial target 3–4 regions, with additional biomes later; initial prototype one region, 8–12 available nodes, one boss. A run normally visits only a subset of nodes. Route graph and resource distribution must guarantee a viable route, including basic repair and supply access, without requiring random rare technology.

Example fork: Bamboo Trail offers wood and safety; Forgotten Industrial Road offers scrap and higher risk; Cloud Mountain Pass offers rare minerals and terrain obstacles. Travel events include abandoned weapons, stranded merchants, damaged friendly bases, mineral showers, hidden islands and broken bridges. Hostile transitions should be clearly telegraphed; preserve player readiness rather than interrupting peaceful building arbitrarily.

### G05 — Scenic travel and fortress life
Travel is playable, not a loading screen. The fortress walks through a layered landscape while the player chooses whether to enjoy scenery, gather, explore or construct. Six parallax layers, confirmed; latest Art Bible baseline factors: sky/clouds (0.03x), distant mountains (0.12x), midground (0.30x), nearby vegetation (0.60x), physical ground/resources (1x), near foreground (1.30x). Atmospheric loops: day/night, rain, wind, birds, lanterns, fireflies and steam. Visual speed factors are starting values.

Three camera modes: scenic wide view; medium construction overview with module grid and resource HUD; close character-follow interior view with cutaway rooms. Smooth zoom preserves state and position. Interior characters use fortress-local coordinates, avoiding moving-platform jitter. External saucer, terrain and resources use world coordinates; modules and collectors attach through transforms. Camera is presentation only.

Travel speed: stop/0.5x/1x/2x/4x proposed. Distinguish stopping the vehicle (crew may continue working) from true simulation pause. Resource spawns are seeded by traveled distance, finite and marked consumed. No new resources while stationary; production consumes inventory. Automatic collectors should behave consistently at fast-forward. Manual collection is optional, rewarding and never required for every common resource. Launching saucer exploration should have a safe return rule and clear operating range.

#### G05.1 Collection devices
| Device | Role | Automation |
|---|---|---|
| Grappling hook | Small crates, wood, loose scrap; aim/cast/reel | Manual |
| Giant claw/crane | Heavy ore, wrecked machinery, rare objects; extend/grab/lift | Manual first; crew upgrade later |
| Collection net | Small passing materials | Automatic early |
| Magnetic collector | Ferrous salvage | Automatic |
| Saw/drill/harvesting arm | Specific deposits | Automatic or crew-operated |
| Steam Saucer | Elevated cliffs, islands, hidden loot | Manual |
| Scout drone | Locate or retrieve small remote items | Later |

Use accessible collection windows and generous aiming assistance. Claw limits include reach, lifting capacity and inventory space. Upgrades improve reach, capacity, speed or automation. Do not require precise full rope physics for initial prototype. Resource nodes offer finite exploration areas; players can depart before exhausting them. Neutral NPC fortresses approach, dock and trade; shop interface first, walkable NPC interiors later.

### G06 — Fortress construction, hulls and crew
Main chassis defines locomotion and fundamental load envelope. Hull sections expand physical build space and support machinery. Modules are placed on a construction grid with connectivity, space, mass, power, crew, material and station access checks. The same actual layout persists from travel into battle. Major rebuilding occurs during travel; battlefield construction is limited to tactical devices.

Construction workflow: place blueprint → validate placement → reserve materials → create job → crew or commander builds → complete and activate. Show ghost, frame, work-in-progress and completed visuals. Cancel/refund policy must be explicit; avoid double-spending reservations. Commander assistance accelerates building but automation remains viable. Deconstruct/rearrange in travel with partial material recovery; values TBD.

| Component | Function |
|---|---|
| Command center / core | Required command and navigation; destruction ends battle/run according to mode |
| Boiler / generator | Steam or power capacity |
| Engine / legs | Movement and terrain traversal |
| Standard / reinforced / light hull | Space, mass capacity and support trade-offs |
| Barracks / armory | Troop availability and deployment |
| Artillery mount / automatic turret | Manual primary weapon / autonomous defense |
| Ammo factory / loader | Ammunition production and reload support |
| Workshop / repair station | Construction and maintenance |
| Cargo / foundry | Storage and material processing |
| Crew quarters / kitchen / medical | Crew capacity, morale and recovery |
| Armor / shield | Protection, additional mass or power cost |
| Claw / net / scout tower / hangar | Travel economy, detection and saucer launch |
| Jump legs / boosters / stabilizer / shocks | Mobility specialization |
| Drill / bridge fabricator | Terrain engineering |

Crew are visible inhabitants and workers. Assign priorities or worker counts to build, repair, gather, refine, operate and rest. Initial roles: engineer, mechanic, scavenger; expand to miner, gunner, cook, medic, scout, quartermaster and pilot. AI chooses feasible jobs, reserves inputs and uses interior access graph. Keep shared morale/light recovery; no detailed per-character hunger/thirst simulation initially. Crew on board move with fortress; deployed units remain independent. Damaged vital modules need emergency recovery options to avoid unwinnable travel states.

### G07 — Resources and economy
Prototype resources: wood/bamboo, scrap/iron, coal, components, gold. Expand only after pacing is proven. Later refined steel, ammunition, repair kits, food, floating crystals, ancient technology and blueprints. Gold trades; research points are permanent progression and never ordinary combat currency.

Raw deposits and loot → storage → workshop/foundry → construction, ammo, repairs and fuel. Combat steam and deployment capacity may regenerate through functional modules, while ammunition and repair supplies are limited. All quantities and recipes data-driven. Cap inventory, preserve finite deposits, prevent duplication and avoid infinite passive production while stopped. Cargo damage may reduce capacity or lose resources; ensure recovery is possible. Automatic gathering should cover basic needs, while manual play targets unusually valuable items.

### G08 — Real-time battle design
A side-scrolling battlefield typically starts with the player fortress left and the enemy right, but targeting uses teams and entity positions rather than hardcoded directions. Battles combine artillery physics, troop deployment, tactical construction, repairs, terrain engineering and fortress piloting. Primary win condition: enemy command core destroyed. Player core destruction ends expedition. Retreat, objective encounters and time limits are configurable rules, with penalties and rewards TBD.

#### G08.1 Commander controls and action states
Default proposed keyboard/mouse mapping: WASD moves Steam Saucer; E interacts/docks; Q undocks; mouse aims or previews placement; left click confirms/fire; right click cancels; 1–4 select deployment/build/repair/support; Space boost or station-specific jump; Tab overview. Interior A/D walk, W/S ladders, E interact, B build, M map, F saucer entry. Controls remappable; station context must be clearly displayed.

States: walking interior, free flight, docking, station operation, undocking, incapacitated/recovery. Stations have exclusive ownership, proximity checks and attachment anchors. Commander flies to artillery to aim manually; reload continues after leaving. At command center, issue persistent advance/hold/retreat orders. At barracks deploy units; use field placement or limited airdrop when unlocked. Commander can repair within range and place small tactical turrets. Prototype commander invulnerable; later shield/recovery delay rather than immediate run loss. Avoid tedious station travel through generous interaction radius and fast movement.

#### G08.2 Artillery and damage
Angle and launch power determine ballistic path; gravity, projectile speed and optional wind modifiers are tunable. Moving weapon projectiles inherit fortress velocity. Predict trajectory from actual simulation parameters. Swept collision detects terrain and modules; impacts apply damage and terrain deformation according to shell and material. Main gun manually operated; secondary turrets, troops and reload automatic. Module damage has functional effects: boiler reduces power, barracks reduces troops, engine/legs reduce movement, ammo storage may explode, core ends encounter. Prototype grid-based destruction plus cosmetic debris, not full rigid-body structural collapse.

| Weapon | Tactical role |
|---|---|
| Standard cannon | Direct explosive damage |
| Mortar | High arc over obstacles |
| Cluster shell | Wide shallow terrain and troop damage |
| Drill shell | Excavation/penetration |
| Tesla | Electrical effects, little terrain destruction |
| Incendiary | Fire and area denial |
| Missile / harpoon | Guided or specialized utility, later |
| Machine gun / anti-air | Automated close or air defense |
| Seismic / terrain repair | Specialized engineering, later |

#### G08.3 Troops, turrets and support
Deployable units fight autonomously using targets, movement profiles, range, cooldown and priorities. Proposed roster: rifleman, iron guard, combat engineer, sky trooper, siege walker, drill walker, spider walker, drone. Barracks unlock and limit roster; deployment consumes points/supplies. Initial 3 types (rifleman, guard, engineer). Ground deployment from barracks is standard; limited friendly-territory airdrop later. Turrets: machine gun, mortar, shield, repair station, barricade and Tesla. Placement requires range, valid support and territory; enemy territory restricted. Turrets remain where built even if fortress moves. Friendly fire policy mode-specific.

Repair orders consume supplies/time; crew can perform slow auto repairs. Commander can prioritize emergency repairs and suppress fires. Destroyed modules normally cannot be rebuilt in combat. Capture remaining salvage after victory; destroyed tactical assets may return partial materials. Never force manual control of every troop, turret or worker.

### G09 — Terrain engineering and level design
CONFIRMED architecture: fine-resolution 2D destructible material grid, smooth graphical rendering, separate dynamic navigation graph. Earlier 1D heightmap is superseded because it cannot represent tunnels, overhangs and floating islands. Research Cortex Command and Hedgewars before freezing engine; exact commercial game internals must not be inferred from visuals. Hedgewars source and OpenClonk material landscape documentation are useful additional technical references. Compare 4x4 material cells with 1x1 pixel/sample mask on identical workloads; no completed benchmark is asserted.

Terrain layers: destructible soil/rock/ore, separate objects such as trees and structures, protected bedrock/world boundaries. Material attributes: solidity, hardness, health, destructibility, resource amount. Terrain may form tunnels, slopes, caverns and island surfaces. Static floating islands can be part of grid; moving/falling islands are separate controlled terrain objects later. Visual contours/masks are derived from authoritative grid; collision cannot depend on rendered pixels.

| Archetype | Tactical choices |
|---|---|
| Plains / rolling hills | Direct artillery, troop waves, shallow craters |
| Valley / canyon | High ground, mortar, ramps and bridge routes |
| Industrial ruins | Cover, destructible structures, elevated platforms |
| Trench / broken bridge | Engineer recovery, jump, bridge or ranged combat |
| Great mountain wall | Dig tunnel, bombard, fly over, capture summit |
| Shattered skylands | Flying commander, elevated turrets, air units |
| Abandoned mine | Underground routes, ore, ambushes |
| Mountain fortress boss | Multiple attack routes and protected weak points |

Excavation devices: commander tool, drill shell, drill walker, tunnel boring machine and fortress drill. Tunnel widths must meet infantry, vehicle or fortress clearance; fortress-scale tunnels deferred until smaller tunnels validated. Opened paths can be used by either faction. Mines finite. Floating islands may support infantry and turrets; large reinforced islands may support lightweight or heavy fortress later. Island lift collapse, complex cave collapse and fully dynamic terrain chunks are experiments, not launch dependencies.

#### G09.1 Navigation and stuck prevention
Separate graph extracts traversable surfaces and connects walk, step, jump, climb, bridge and tunnel transitions. Movement profile specifies size, clearance, slope, jump/climb and movement mode. Flying units use obstacle-aware routes. Update dirty regions after explosions/excavation and invalidate affected edges; share paths per group/profile, not A* for every unit every frame. Infantry can cross ordinary craters; heavy vehicles and fortress have stricter limits. Stuck detection: attempt local recovery → replan → request engineering → attack from range or retreat/regroup. Units may temporarily be blocked; no permanent softlock. The fortress stops before invalid clearance and displays obstruction. Every mandatory encounter must be solvable with basic available tools or alternative route/retreat; do not require a rare randomized mobility upgrade.

### G10 — Fortress mobility
BASELINE: walking chassis with procedural legs and kinematic body. Advanced chassis grant hydraulic jumps, rocket-assisted jumps or sustained hover (late). Charge and release jump while docked at command center; preview full clearance envelope and potential landing, not merely center trajectory. Rocket thrust adds directional steering at energy/fuel cost. Commander stays docked during active jump initially. Normal movement orders persist after undocking.

| Mobility | Advantage | Trade-off |
|---|---|---|
| Mechanical walker | Reliable, heavy load | Limited obstacles |
| Hydraulic jumper | Cross craters/trenches | Mass-dependent range, landing stress |
| Rocket-assisted | Longer jumps and steering | Fuel, cooldown, stabilization |
| Levitation | Elevated routes | High energy, limited load; deferred |

Mass, thrust, gravity, leg reach, support width, landing velocity and stability govern behavior. State machine: grounded → charging → airborne/boosting → landing approach → safe/hard landing → recovery. Continuous swept collision; revalidate landing surface after terrain changes. Emergency brake/redirection if supported, otherwise controlled hard landing. Limited visual tilt (~10–15 degrees) rather than unrestricted rigid-body rotation; conservative collision envelope. Friendly infantry scatter; enemy knockback/shockwave optional, balance against artillery. Ground troops and turrets stay behind; crew and attached modules travel with chassis. Prevent fortress crossover initially; later flanking requires bidirectional weapons, territory logic and camera support. AI jump options use validated takeoff/landing points. Proposed chassis: Bamboo Walker, Iron Tortoise, Iron Grasshopper, Rocket Rhino, Mining Mole, Steam Spider and Cloud Dragon.

### G11 — Roguelite progression
Three layers: (1) temporary expedition power, (2) permanent research access, (3) civilization/commander/chassis collection. Reward choice after battles and exploration: guaranteed salvage plus select one of three viable rewards (or skip), e.g. weapon blueprint, hull section, specialist. Other rewards include complete or damaged gear, artifacts, modifications and research. Blueprint knowledge grants construction access, not a free installed item. Expedition blueprints reset; permanent research expands future eligible reward pool. Rare equipment should change gameplay, not merely increase damage.

Build synergies: artillery (mortar + loader + boiler + gunner); swarm (drone factory + barracks + recycling); rocket assault (light hull + jump legs + boosts + shocks); industrial (claw + net + refinery + engineer); terrain engineering (drill + bridge fabricator + scanner). Rewards weighted by general pool, current build, region, civilization/chassis and unexpected choices. Illustrative weights 35/25/15/15/10%; validate against pool dilution and guaranteed basic survival options. Prevent incompatible rewards and uncontrolled infinite loops. Rarity: common, uncommon, rare, epic, legendary.

#### G11.1 Academy and permanent technology
Grand Steam Academy is permanent menu/hub initially. Six research branches: artillery (cannons, mortar, Tesla, special ammo); engineering (hulls, repair, bridges, drills); military (troops, drones, elite crew); mobility (legs, jumps, rockets, levitation); industry (nets, claws, refineries, production); exploration (scouting, artifacts, hidden regions). Research points earned for meaningful milestones, not idle duration. Points bank once; award transaction IDs prevent duplicate grants. Costs and reward rates TBD. Emphasize horizontal unlocks, limited starting loadout and convenience; avoid excessive permanent damage bonuses. Skilled new player should be able to win with starter technology.

Start run: select unlocked race/commander/chassis → choose limited equipment within budget → choose one of three seeded bonuses. Examples veteran engineer, mortar blueprint, net, reinforced hull, gold, compass, repair supplies, rocket blueprint. No unlimited reroll farming; deterministic offers stored in save. Commander can gain run-only skill choices from meaningful milestones. Difficulty ranks unlock after victory; increase enemy tactics, terrain challenges and resource pressure rather than HP alone.

#### G11.2 Defeat, victory and persistence
Core destroyed → run ends → commander escape narrative optional → report region progress, enemies, constructions, discoveries, research, quests and archived fortress. Lose active hull, equipment, resources, recruited crew, temporary blueprints, artifacts and run skills. Retain permanent research, unlocked races/chassis/commanders/cosmetics, achievements, encyclopedia, design archive and completed faction quests. Optional legacy recovery converts one item into research or bounded future starting option; not guaranteed full item carryover. Victory also banks progress. Save/resume is mandatory for long expeditions.

### G12 — Grand Fortress Shipyard and collection
Separate three record types: expedition fortress (live run equipment), registered design (permanent serialized layout), owned fortress (future online modes only). Saving a design does not grant its equipment in a new run. Archive complete or partial layouts, names, chassis, module positions, upgrade levels, visual configuration and content version. Validate space, mass, power, connectivity and availability; estimate reconstruction cost. Sandbox tests use separate inventory and never grant expedition rewards. Version history, import/export and Steam Workshop optional.

Specialized designs: PvE exploration (balanced endurance), heavy artillery raid (firepower/armor), mining and scavenging (cargo/industry), high-risk PvPvE (mobility/escape, deferred), competitive PvP (equal deployment budget), rare collectible chassis (unique appearance/mechanics). These are purposes, not rigid classes. Calculated profile: firepower, defense, mobility, cargo, industry and endurance. Shipyard facilities: garage, construction laboratory, artillery range, mobility test grounds, AI combat simulator, chassis archive, crew academy, trophy hall. Future ownership remains separate from solo progression.

### G13 — World, civilizations and characters
Original anthropomorphic steampunk setting. Panda is default; Rat is initial opponent, not inherently evil as a species. Race, culture, political alliance and profession are independent. A Rat can join a Panda alliance. Animals first, sentient clockwork beings later; humans/elves/dwarves/orcs deferred unless narrative requires them. Proposed cultures: Jade Steam Republic (Panda, balanced), Rustfang Union (Rat, scrap), Great Timber Federation (Beaver, construction), Golden Tail League (Fox, trade), Deepstone Kingdom (Mole, mining), Celestial Sky Dominion (Owl/Crane, flight), Iron Shell Confederacy (Tortoise, defense), Windrunner Republic (Rabbit, speed), Crimson Tusk Clans (Boar, assault), Clockwork Collective (mechanical). Additional Cat, Bear, Raccoon and others later. Shared equipment majority; faction specialties expand options, not strict race restrictions. Initial playable race Panda; initial release three races proposed, not committed.

#### G13.1 Character identity and generation
Persistent personal avatar for collection and future multiplayer; expedition commander with randomized gameplay background. Appearance independent from traits and power. Generate three compatible candidates from unlocked backgrounds/races, each with one background, one positive trait, one mild negative or trade-off, and starting item. Names and cosmetics editable; appearance randomizer separate from gameplay generation. Backgrounds: artillery cadet, engineer, scavenger, miner, merchant, test pilot, soldier, mechanic, explorer, scholar, shipwright, inventor. Example traits: Handy Paws (construction), Eagle Eyes (aim help), Natural Pilot (mobility), Scrap Genius (salvage); trade-offs slower loading, increased fuel, reduced rest benefit. Avoid penalties that make an essential activity inaccessible. Run skills reset. Commander Hall of Fame preserves memorable names, portraits and results.

#### G13.2 Five-slot cosmetic system
Latest revision supersedes 18-slot design. Use original 2.2-head proportions (head roughly 45% height excluding ears/headgear), confirmed in the later Art Bible. Three-quarter front view facing left/right, retaining front outfit visibility, with mirrored rig where compatible. Front/three-quarter portrait and cockpit presentation. Common body template initially; anatomy packaged as skin rather than individual customization.

| Slot | Contents |
|---|---|
| Animal skin | Species/breed, fur, face, ears, tail; cosmetic variants separate from race stats |
| Headwear | Hat, helmet OR hairstyle/fur tuft; mutually exclusive by default |
| Facewear | Goggles, glasses, patch or prominent facial accessory |
| Outfit | Complete clothing including gloves, trousers and boots |
| Accessory | Scarf, cape or backpack |

Dyes optional per compatible item. Headgear includes aviator, miner, captain, bamboo hat, top hat, iron helm, rocket pilot, winter cap, crowns; target 30 hats/helmets and 20 hairstyles at initial release only if art capacity allows. Prototype 3 skins, 6 hats, 4 hair options, 3 outfits, 3 facewear, 2 accessories. Skin variants e.g. classic, brown, snow, golden Panda; red panda may be separate species. Compatibility groups for round, long, pointed and large ears, beak/muzzle; hide occluded hair, prevent clipping, preserve asymmetric patches/emblems with separate attachments. Cosmetic collision shapes unchanged. Unlock cosmetics through achievements, exploration and bosses; no PvP stat advantage. Saucer skins separate (classic, rocket scooter, propeller pod, jade cloud, scrap hopper); paint, emblem and exhaust purely visual unless functional equipment separately defined.

#### G13.3 Animation direction
Spine 2D is a candidate, not final commitment. Shared skeleton, skin composition, near/far limbs, draw order, anchors for tools, seat, hands, ears, scarf and tail. Approx. 20–30 bones as initial test only. Core animations idle/blink, walk, run, jump/land, ladder, build/repair, carry, sit/operate. Station-specific IK where useful. Preserve three-quarter clothing visibility; avoid mirrored text. Character detail targets: 24–40 screen pixels battle overview, 48–64 normal, 96–128 interior, 256+ creator. Test at actual scale; distant troops may use cached frames/LOD, offscreen animation suspended. Gameplay collision/timing independent of Spine. Fortress legs procedural, weapons recoil transforms, terrain custom renderer, particles client-side.

### G14 — UI, audio and accessibility
Map: route previews, resources, threats, node progress. Travel HUD: materials, fuel, power, crew, build queue, journey distance, speed and camera modes. Construction UI: category filters, ghost placement, cost, mass/power/support warnings. Battle HUD: core health, module damage, steam/ammo, troop cards, station context, cooldowns, trajectory and landing warnings. Reward screen: salvage plus compare three choices; show build relevance and prerequisites. Academy: research tree, collection and starting loadout. Shipyard: design validation and test launch. End report: meaningful progress and permanent unlocks. Minimize panels covering scenery; clear status and contextual controls.

Audio direction: tranquil regional ambient music, subtle footsteps/gears/steam, satisfying collection and construction feedback; battle percussion, readable warning cues, distinct cannon and impact sounds. Dynamic transitions without abrupt volume jumps. Accessibility: remappable controls, scalable UI/text, color plus symbols, camera shake/flash reduction, audio sliders, aim assistance and readable contrast. Localization-ready strings from day one; exact languages and controller scope TBD.

### G15 — Multiplayer roadmap and rules
CONFIRMED single-player first, keep co-op and PvP in mind. Do not implement MMO services now. Preserve shared simulation, team/owner IDs, multiple commanders, exclusive station ownership and mode-specific validation. A small two-client technical test is recommended, not a full multiplayer feature commitment.

| Mode | Design |
|---|---|
| Shared fortress co-op | 2–4 flexible roles: pilot, gunner, engineer, field commander; AI fills gaps |
| Independent fortress co-op | 2–4 specialized bases, convoy and raids; test 2D crowding and formations |
| Competitive duel | 1v1 equal budget, validated legal pool, no permanent stat advantage |
| Fortress draft | Draft chassis/modules/artifacts, build within budget, fight rounds; later |
| Team PvP | 2v2 or shared crew warfare after duel validation |
| Asynchronous challenge | AI-controlled saved designs; no real equipment loss |
| Persistent PvPvE | Future optional risk zones, registered equipment, extraction; deferred |
| Faction War DLC | Separate persistent strategic world and instanced battles; explicitly deferred |

Co-op shared resource transactions atomic, station lock/handover, build permissions, captain or vote for route/speed/rewards, reconnect and AI takeover, party save ownership policy TBD. Ranked PvP standardized competitive roster and budget; offline saves untrusted. Same appearance can remain cosmetic across modes but account unlock validation required for trusted online economy. Faction War candidate title War of the Iron Nations; separate online inventories/economy, possibly share validated designs/cosmetics. No seamless massive physics world planned. Later multiplayer modes require population, hosting, security, moderation and commercial validation.

### G16 — Technical architecture and Vibe Coding
Candidate stack: strict TypeScript throughout; Phaser 4 rendering (4.3.0 previously proposed; verify pinned version/runtime compatibility before use), Phaser 3.90 fallback; Spine candidate; Electron desktop wrapper and Steamworks integration test. Vite, pnpm, Node.js LTS (validate actual supported version), Git/GitHub, Cursor + Codex, Vitest, Playwright, ESLint, Prettier, Zod. No assertion of controlled AI coding benchmark superiority. Prefer familiar code-first ecosystem and testability.

**Architecture rule:** Phaser handles presentation, input, camera, audio and animation. Authoritative pure TypeScript simulation runs without DOM/Phaser, locally or on future server. Commands in → validated fixed-step simulation → snapshots/events out. Stable IDs, seeded RNG, versioned schemas, no direct mutation by rendering, no gameplay damage from animation callbacks. Configurable mode rules. Start with few packages rather than excessive micro-packages; split at stable boundaries.

Suggested repository: apps/game-client, apps/desktop; packages/simulation-core, terrain/navigation, game-data, save-system, protocol; tools/sandboxes; tests/integration, performance, replay; docs/gdd, art-bible, technical-design; root AGENTS.md. Future apps/battle-server and account-api. All content definitions data-driven with IDs, dimensions, costs, tags, compatibility, effect definitions and asset references. Validate schemas at load. AI tasks specify acceptance criteria, inspect relevant docs, make small changes, run typecheck/tests, playtest, review and commit. Pin dependencies and version-matched engine docs. Do not let agents rewrite unrelated systems or introduce MMO dependencies.

#### G16.1 Terrain and physics implementation
Initial experiment: 4096x2048 world units, 4x4 cells = 1024x512 = 524,288 cells; at 4 bytes/cell raw 2 MiB; 1x1 = 32 MiB, 2x2 = 8 MiB, 8x8 = 0.5 MiB. Excludes textures/nav/buffers. 64x64-cell chunks candidate; typed arrays, material lookup, local dirty-region updates, derived contour/mask textures. Collision uses swept grid traversal and fortress envelope queries. Kinematic units/fortress; projectile gravity; controlled objects; decorative debris independent. Worker offload only after profiling; WASM/Rust/C++ only for measured bottlenecks. Dynamic navigation separate with invalidation and revision checks.

Target 60 FPS rendering; compare 30/60 Hz fixed simulation; initial future network snapshots 15 Hz. Test 50/100/200/500 units, repeated explosions, tunnel opening, floating islands, 1/20/50/100/200 skeletal characters, two moving fortresses, 1080p/1440p scenic travel, packaged Windows build. Record frame-time percentiles, memory, terrain edits, nav latency, stuck/recovery, CPU/GPU and visual quality on agreed reference machine. No performance guarantees yet.

#### G16.2 Persistence and future services
Offline: versioned JSON profile/designs/settings, expedition snapshots, compressed binary terrain, atomic writes and backups, migration and content versions, RNG state, checkpoint resume. SQLite optional for growing archives. Steam Cloud/achievements candidate; appropriate user-data directory. Offline save edits must not grant trusted online items.

Future battle server: Node.js + Colyseus candidate for room management, reconnect and state synchronization. Private host authority possible for co-op; dedicated authority for competitive outcomes. NestJS + Prisma for account/progression APIs; PostgreSQL relational records and JSONB design layouts; Redis only when distributed coordination needed. Docker for deployment. Steam ticket validation server-side; keys never client-side. Active physics, terrain, troops and projectiles in RAM, not database per tick. Persist validated results, checkpoints and transactions. Large replays in file/object storage. Tables: players, commander profiles, unlocks, cosmetics, fortress designs/versions, expedition saves, match records/participants, ratings, achievements, reward transactions. No MMO schema now.

Networking: send input commands, authoritative snapshots and sequenced versioned terrain changes; initial full compressed snapshot on join/reconnect, checksums/resync on mismatch. Clients predict local commander movement and interpolate remote entities; server validates shot, inventory, construction and ownership. Do not replicate every particle or Spine bone. Terrain updates custom, not assumed solved by Colyseus. Test latency, disconnect and mismatch recovery. Separate trusted online and local saves.

### G17 — Prototype roadmap and acceptance gates
Prototype projects can overlap, but integrate through stable interfaces. P0 = essential slice, P1 = next validation, P2 = expansion, P3 = deferred/experimental. The following is a proposed scope, not a schedule or cost estimate.

| Prototype | Minimum deliverable | Acceptance gate |
|---|---|---|
| A Combat | Saucer WASD, dock 3 stations, cannon, 3 troops, 2 turrets, repair, two bases | Complete battle by deliberate aiming, deploy/repair; no stuck station ownership; enemy core defeat works |
| B Terrain | Fine grid, smooth render, craters, mountain tunnel, static island, dynamic graph | Repeated blasts and excavation update collision/nav; units recover or report blockage; protected floor; no softlock |
| C Travel | Parallax, zoom interior, hook/claw/net, 3 crew roles, construction, finite route collection | Complete travel/build/collect at different speeds; stop does not spawn infinite loot; layout survives battle transition |
| D Roguelite/Shipyard | Map, reward choice, 15 research nodes, 2 chassis, 10 artifacts, save/archive | Defeat resets run but preserves unlocks; archive cannot grant free gear; seed/save reproduces offers |
| E Network proof | Headless sim, two clients, station lock, projectile and terrain changes | Authoritative results agree after updates/reconnect; no duplicate resources; latency tested |
| F Character | Three-quarter Panda, five slots, candidate Spine rig, 8 animations | No major clipping in both directions, readable at battle scale, station anchors and performance validated |

Recommended integration order: prove B/A movement and terrain fundamentals together; test F rig/renderer and desktop packaging early; implement C with same fortress state; integrate D; run E proof on shared simulation before architecture freeze. First vertical slice: one Panda race, Rat enemy, 1 region, 8–12 map nodes (one short path), two scenic environments, 1–2 starter chassis, roughly 8–10 modules, 3 weapons, 3 troop types, one merchant, one resource node of each of two types, one boss. Aim for 15–25 minutes of playable loop; numbers intentionally smaller than full prototype content targets. Build additional content only after this loop feels good.

#### G17.1 Critical test cases
- Shot trajectory preview matches collision/impact within agreed tolerance; high-speed shells cannot tunnel through solid terrain.
- Terrain edit invalidates affected paths; infantry, vehicle and flying profiles respect clearances; impossible paths recover gracefully.
- Jump envelope avoids mountains, landing surface can change midflight, and failed landing has defined recovery.
- Build reservations, cancellation, refunds and crew jobs never produce negative or duplicate inventory.
- Travel speed and pause cannot multiply finite route loot; save/reload cannot reroll claimed rewards.
- Mode transition preserves module IDs, health, resources, crew and fortress layout.
- Defeat and victory bank rewards exactly once; archived design excludes live ownership.
- Cosmetics do not change hitboxes; all prototype hats/outfits tested against skin group and both directions.
- Headless simulation has no graphical dependency; two-client proof recovers from stale terrain and disconnect.

### G18 — Risks and open decisions
| Risk / question | Mitigation or decision gate |
|---|---|
| Too many systems for indie scope | Vertical slice first; cut optional colony depth, hover, collapse and large roster |
| Destructible terrain vs autonomous units | Local graph updates, profile clearance, engineering and guaranteed alternate objectives |
| Travel turns into repetitive grind | Early automation, finite distance-based loot, speed controls and optional valuable manual tasks |
| Excessive micro during battle | Automatic reload/turrets/troops, persistent movement, generous station interaction |
| Jumping dominates combat | Mass/fuel/cooldown, landing risk, no crossover initially |
| Random unlock dilution | Weighted compatible choices, guaranteed core tools |
| Overpowered permanent progress | Horizontal unlocks, bounded starting budget, normalized PvP |
| Asset explosion | Five slots, shared body/rig, compatibility groups; test before bulk production |
| Engine/runtime mismatch | Pin only after Phaser/Spine/Electron benchmark and license review |
| Online cheating/economy | Authority and trusted progression separation; defer services |
| IP/title | Original art; reference games only; title clearance needed |

Open tuning: combat duration, economy recipes, camera scale, unit caps, difficulty curve, exact movement/landing and territory rules, commander vulnerability, starting bonuses, crew recovery, retreat and boss victory rules, supported controllers/languages, actual launch scope and pricing. No finalized story campaign, production-ready art assets, benchmarks or commercial budget yet. Approved concept artwork exists (see Part III).

### G19 — Art Bible handoff (updated after v2.0)

The Master Art Bible v1.0 is complete as a concept-stage visual baseline and reproduced in Part III. Its later decisions supersede conflicting older visual guidance. Vanillaware-only painting reference family, Oriental Steampunk, 2.2-head animal humanoids with three-quarter facing, six-layer parallax, exactly four legs on the starting Panda fortress, exterior roof artillery, room destruction, compact lower-left travel framing and open right collection area govern the current design. Super Animal Royale is a proportion/cosmetic reference only. Ghibli, Howl and Imperial Boy are excluded from the active painting direction. AB-01/02/03/04 are approved concept benchmarks for their respective domains; AB-05 is an exploratory older interior study. Production assets, exact dimensions, UI, rig, parallax layer separation and performance remain open. See A01–A14.

### G20 — Reference and verification notes
This GDD consolidates the design conversation, not external research claims. Official technical references for later validation: https://phaser.io/ ; https://esotericsoftware.com/spine-phaser ; https://esotericsoftware.com/spine-skins ; https://docs.colyseus.io/ ; https://www.electronjs.org/docs/latest/ ; https://partner.steamgames.com/doc/home ; https://docs.nestjs.com/ ; https://www.prisma.io/docs/ ; https://www.postgresql.org/docs/ ; https://www.sqlite.org/ . Terrain study: https://www.hedgewars.org/kb/PresetMaps ; https://sources.debian.org/src/hedgewars/1.0.2-6/hedgewars/uVariables.pas ; https://docs.openclonk.org/ ; https://store.steampowered.com/app/209670/ . These are study starting points, not a completed source-code audit. See Part IV for additional research notes. Recheck current versions, licenses and integration before implementation. Earlier illustrative mockups, ratings and percentages were design aids; this master document retains relevant decisions rather than reproducing every mockup.


---

## Part III — Master Art Bible v1.0 (visual specification)

![Emerald Grasslands — approved travel reference](art-bible-assets/AB-02_grassland-travel.png)

*AB-02 — Master travel composition. Compact fortress at lower left, small onboard crew, open collection area and richly painted grassland.*

### A01 — Visual identity and artistic references

**Painterly Oriental Steampunk:** a tiny animal civilization operating giant mechanical homes and war machines inside a living fantasy painting. The world should feel inviting, adventurous, tactile and sometimes mysterious. Travel invites observation; battle invites rapid tactical decisions.

| Reference | Scope |
|---|---|
| Muramasa: The Demon Blade (朧村正) | Primary painting reference: Oriental scenery, saturated shadows, sunlit foliage, cloth texture, organic shapes, side-scrolling composition |
| Odin Sphere Leifthrasir (奧丁領域) | Primary painting reference: fantasy colors, painted volume, exaggerated plants, dramatic atmospheric depth and lighting |
| Dragon's Crown (魔龍寶冠) | Secondary reference within the Vanillaware family: stone, wood, metal, large architecture and selected industrial/underground environments |
| Super Animal Royale | Character proportions and simplified collectible cosmetic architecture ONLY |
| Panda-Z | Earlier tiny-pilot/giant-machine concept reference ONLY; not an active rendering reference |

**LOCKED:** Vanillaware is the only active painting/rendering reference family. Remove Studio Ghibli, Hayao Miyazaki, Howl's Moving Castle and Imperial Boy from active art-generation direction. Earlier images influenced by those references are archived, not master style sources. Use original designs and original assets; do not extract commercial game sprites, reproduce their locations or copy identifiable characters. The references describe broad artistic qualities, not instructions to reuse existing artwork.

#### A01.1 Visual pillars

- **Simple characters:** compact, 2.2-head animal humanoids, expressive faces, recognizable ears and strong costume silhouettes; painted, not flat-vector.
- **Complex machines:** readable, physically plausible stylized mechanisms, warm wood, jade roof tiles, bronze fittings, animal-inspired armor and modular room boundaries.
- **Beautiful worlds:** deep greens and jewel-like fantasy colors, warm sunlight, colored shadows, a clear horizontal play plane and layered landscapes.
- **Spectacular but readable battles:** visual damage, clear ballistic motion, distinct sides, visible troop silhouettes and transient effects that do not hide targets.

#### A01.2 Atmosphere balance (LOCKED)

Approximately 70% bright, beautiful fantasy and 30% darker, weathered industrial steampunk across the world content. This is a mood and biome distribution guideline, not a pixel ratio, fixed color formula or mandatory allocation of playtime. Rust regions can still contain flowers, daylight and lush vegetation. The player's fortress should look cared for rather than permanently filthy. Reserve soot, deep rust and heavy darkness for relevant materials, damage and selected dangerous locations.

#### A01.3 Painting grammar (BASELINE)

Use high-resolution hand-painted appearance with controlled visible brushwork, softly blended volume, selective crisp edges and rich colored shadows. Avoid uniformly heavy black outlines, plastic-looking 3D gloss, generic film-background rendering, uniform sepia haze, excessive noise and indiscriminate golden trim. Make near objects more textured and contrast-rich; simplify distant objects into atmospheric masses. Characters, fortress and scenery share the same light direction and color temperature. Give metal selective reflected highlights, wood directional grain, fabric painted folds, ceramic a soft sheen and vegetation clustered brush shapes. Test small silhouettes before adding texture detail.

### A02 — Master reference catalog and precedence

| ID | File | Status and use |
|---|---|---|
| AB-01 | `AB-01_character-style.png` | REFERENCE — approved improved character look; use character lineup and expressions, not the older fortress shown in its background |
| AB-02 | `AB-02_grassland-travel.png` | REFERENCE — approved travel framing, environment palette, reduced crew size and onboard placement |
| AB-03 | `AB-03_panda-fortress-blueprint.png` | REFERENCE — Panda chassis exterior, materials, roof gun and silhouette; not an engineering/CAD drawing |
| AB-04 | `AB-04_grassland-battle.png` | REFERENCE — accepted battle mood, artillery, opposing forces and readable contrast; illustrative UI and combat layout only |
| AB-05 | `AB-05_interior-cutaway-study.png` | EXPLORATORY — earlier oversized interior concept; room visibility and work activities only, not approved exterior/scale/leg layout |

**Precedence:** written locked requirements override any inconsistency in generated art. AB-01 governs character design; AB-02 governs travel camera; AB-03 governs Panda exterior; AB-04 governs battle mood, not geometry. AB-05 is a design study. The last approved exterior and character proportions must be preserved in later variations. AI-generated images are concept references; all production assets require layer separation, consistency correction and manual review. The included reference images are original concept outputs from the design conversation, not runtime screenshots.

### A03 — Character design

![Approved animal humanoid character style reference](art-bible-assets/AB-01_character-style.png)

*AB-01 — Character master reference. Match the compact Panda silhouette, simple eyes, painted fur, flowing scarf, patterned Oriental outfit and expressive animal faces. The other panels are exploratory animation and turnarounds.*

#### A03.1 Proportions and perspective (LOCKED)

- Use approximately **2.2-head** proportions; head height is about 45% of standing body height, excluding long ears, hats and decorative hair. Avoid realistic adult anatomy or oversized humanoid torsos.
- Gameplay facing left and right uses three-quarter front view (roughly 30–45° from front, BASELINE) so the front of clothing remains visible. Movement and collision remain strictly 2D.
- Large head, short limbs, compact body, clear eyes, small muzzle and species-specific ears/tail. Match AB-01 rather than inventing a new facial style for each scene.
- Keep all crew consistently scaled relative to their room doors, railings, gun controls and ladders. No oversized crew walking beside the fortress in the standard travel reference. Deployed troops and a deliberately dismounted commander are separate gameplay cases.
- Use front or three-quarter portraits for recruitment and wardrobe; rear views only when needed. Mirror left/right where compatible; preserve asymmetric emblems, patches or tools when their orientation matters.

#### A03.2 Animal skin and faction identity

Panda is the starting playable race. Rat is the initial enemy culture, not an inherently evil species. Race, profession, civilization and political alliance are independent. AB-01 provides Panda commander, Fox scout, Rabbit support, Cat engineer, Otter merchant/scavenger and Owl scholar examples; these are visual archetypes, not a locked launch roster. Human, elf, dwarf and orc races remain deferred; mechanical beings may be explored later.

| Animal | Readable traits | Suggested visual motifs (BASELINE) |
|---|---|---|
| Panda | Round ears, black eye patches, ivory face | Jade roofs, dark blue fabric, red scarf, cloud patterns, bronze hardware |
| Rat | Large round ears, pointed muzzle, long tail | Riveted scrap, dark iron, ochre/red textiles, asymmetrical repairs |
| Fox | Pointed ears, muzzle, bushy tail | Warm russet, leather, travel robes, brass instruments |
| Rabbit | Long ears, small tail | Light cloth, petal motifs, compact equipment |
| Cat | Triangular ears, whiskers, tail | Headbands, tool belts, indigo and workwear |
| Otter/Beaver | Rounded muzzle, compact silhouette | Cargo packs, woven reed, wooden engineering tools |
| Owl | Wide eyes, beak, feather silhouette | Scholar robes, lenses, star/sky motifs |

Shared humanoid rig first; special anatomies require compatibility testing before additional body rigs. Skin colors and cosmetics never imply combat strength. Create original faction emblems, not copied cultural or commercial logos.

#### A03.3 Five-slot paper-doll wardrobe (BASELINE retained)

| Slot | Player chooses | Art requirements |
|---|---|---|
| Animal skin | Species/breed/fur and facial pattern | Includes head, ears, tail, body skin; consistent anchors |
| Headwear | Hat, helmet OR hairstyle | Mutually exclusive by default; compatibility and hair hiding |
| Facewear | Goggles, eyepatch, glasses or large facial accessory | Readable on small face; prevent collisions with headgear |
| Outfit | Complete clothing | Includes torso, sleeves, gloves, trousers and boots as one item |
| Accessory | One scarf, cape or backpack | Separate near/far layers where needed |

Dye palettes are parameters, not additional slots. Internal animation attachments may be more numerous than UI slots. Equipment stats and cosmetic appearance are independent; the Steam Saucer wardrobe is separate. Unlock skins through exploration, bosses and achievements. Randomize compatible appearance independently of commander traits. Same cosmetic asset IDs can later support co-op/PvP; team indicators remain distinct from dyes.

Content targets, not release promises: prototype 3 skins, 6 hats, 4 hairstyles, 3 outfits, 3 facewear, 2 accessories. Initial release candidate 20 skins, 30 hats/helmets, 20 hairstyles, 15 outfits, 10 facewear and 8 accessories, subject to production capacity. Prioritize iconic silhouettes rather than tiny interchangeable gloves or boots.

#### A03.4 Animation and Spine candidate

Test one shared master skeleton with swappable skins and attachments. Approximately 20–30 bones is a benchmark starting point, not a fixed limit. Define root/feet, hip/torso/head, near/far limbs, ears, tail, scarf, hand/tool grips and cockpit/seat anchors. Draw far limbs behind torso and near limbs in front; adjust ordering for reaching/operating. Use constraints or IK only when justified. Preserve painted volume when deforming meshes; avoid rubbery bending of rigid objects.

Core prototype animation families: idle/blink, walk, run, jump/land, ladder climb, build/repair, carry, sit/operate. Expand to loading, aiming, crane operation, hook collection, hit/recover, cheer and emotes later. Gameplay timing and collision remain in simulation, not Spine events. Confirm Spine runtime compatibility, licensing, skin mix performance and export version before production. Distant troops may use baked/cached animations; offscreen presentation can stop without stopping AI.

Screen-space test targets (BASELINE, not source resolution): 24–40 px battle overview; 48–64 px ordinary view; 96–128 px interior close-up; 256+ px wardrobe. Actual default travel crew should match AB-02 and remain visibly smaller than rooms. Check at native 1080p before finalizing.

### A04 — Panda mobile fortress — master exterior

![Panda Fortress exterior blueprint](art-bible-assets/AB-03_panda-fortress-blueprint.png)

*AB-03 — Accepted concept blueprint. The side view is the main production reference; front/rear thumbnails support design consistency. Exact geometry, grid dimensions, weight and joints remain to be engineered.*

#### A04.1 Non-negotiable requirements (LOCKED)

1. Strict side-view gameplay silhouette, not an isometric vehicle. Shallow visible surface depth is acceptable as an illustration technique, not another movement axis.
2. Exactly **four mechanical legs total: two on the near side and two on the far side**. Far-side legs can be partially occluded, but no additional center leg or hidden extra supports. Use front/rear attachment pairs.
3. Main artillery is **exterior roof-mounted**, with muzzle and recoil clearance outside the hull. It must not appear to shoot through a room or the crew. Aiming, elevation and recoil are separate movable parts.
4. Modular rooms are independently damageable and replaceable. Provide readable room boundaries and connection points. Exterior walls can be shown or cut away for interior interaction.
5. Standard scenic travel uses closed exterior walls with small crew on decks, balconies or visible stations. Walkable cutaway interior is selectable at closer zoom.
6. Animal cues are integrated into the machine: black/ivory Panda front armor, round ear-shaped housings, paw ornaments and curved shapes. Keep it recognizable as a mechanical fortress, not a living giant animal.

#### A04.2 Panda material language

Jade green glazed roof tiles; dark lacquered or stained wood beams; warm amber windows and lanterns; burnished bronze/brass gears and fittings; dark steel joints; ivory ceramic/painted metal armor with dark Panda patches. Use cloud patterns, original paw emblems, lattice windows, small tassels, green banners and red/ochre cloth as accents. Selective patina and worn edges, not blanket orange rust. Machinery must visibly connect to the load-bearing chassis. Avoid excessive ornamental clutter that obscures module boundaries.

| Functional group | Art treatment and required separation |
|---|---|
| Chassis/frame | Continuous structural platform, modular sockets, underside and leg anchors |
| Four legs | Near/far art; hip, upper limb, lower limb, foot, pistons and joints independently transformable |
| Command center | Readable pagoda tower/bridge; docking and control anchors |
| Boiler/engine | Rear/lower mechanical housings, pressure fittings, chimneys, removable smoke FX |
| Cargo/workshop | Distinct windows/doors and room frame, cargo props, tools and workstations |
| Roof artillery | Base, rotating/elevating barrel, breech, recoil and muzzle FX anchors; crew standing pad |
| Collectors | Hook/net/claw/crane with clear reach, storage destination and motion envelope |
| Saucer station | Dock/launch point with readable approach space |
| Hull expansions | Repeatable edges and connections; decorative roofs cannot hide invalid attachments |

Detailed room grid dimensions and starter inventory are OPEN. Artwork must follow the future construction grid, not dictate arbitrary geometry from the concept image. This avoids unusable decorative rooms and permits other chassis silhouettes.

#### A04.3 Exterior / interior / construction states

![Earlier exploratory cutaway study](art-bible-assets/AB-05_interior-cutaway-study.png)

*AB-05 — Exploratory only. Useful for the idea of a living interior, visible workstations and floor connections. It predates the latest compact design; do not copy its scale, leg count or artillery arrangement.*

Build exterior and interior from the same module transforms. Each room contains a back wall, floor/ceiling frame, equipment, access points, worker anchors and removable facade/roof layer. Selectively hide foreground shell in construction/character view; never swap to a differently sized fortress. Crew movement uses fortress-local coordinates; external actors use world coordinates. Ladders and passages must be visually and physically reachable. Work-in-progress uses translucent blueprint, structural frame/scaffolding, active construction, then finished room. Avoid permanent decorative objects that block the player from seeing build targets.

#### A04.4 Room damage states (BASELINE)

| State | Visible treatment |
|---|---|
| Healthy | Clean readable materials and active machinery |
| Damaged | Dents, cracked tiles, exposed timber, damaged lamps; local sparks |
| Critical | Broken panels, exposed internal machinery, localized smoke/fire, warning icon |
| Destroyed | Missing/broken room silhouette, ruined supports and disabled machinery; no misleading intact visual |
| Repairing | Scaffolding/tools/crew, repair indicator, gradual restoration |

Functional damage must match authoritative module state. Smoke and debris may extend beyond collision but cannot misrepresent remaining solid terrain or cover important targeting information. Decorative particles do not cause gameplay damage unless the simulation separately defines it. Full arbitrary rigid-body structural collapse is not an art baseline.

### A05 — Emerald Grasslands — travel master composition

AB-02 is the governing visual target for the normal scenic travel camera. Preserve the rightward collecting space even when adding environmental details. Crew can operate artillery or scout, gather and repair from onboard stations. Actual player movement can enter/exit the fortress in accordance with GDD rules.

| Parameter | Starting composition target |
|---|---|
| Aspect ratio | 16:9, PC 1920×1080 evaluation |
| Fortress position | Lower-left, facing right in default travel |
| Fortress width | Around 30–35% of screen, adjustable with hull size |
| Fortress height | Around 35–45%, illustrative; flags may extend above |
| Collection / anticipation space | Around 60% or more on right |
| Gameplay ground | Approximately 80–85% down the screen; adjust to foreground and HUD |
| Crew | Small, consistently scaled, onboard in baseline shot |
| HUD | Minimal coverage in scenic mode; contextual on demand |

These are intended design ranges, not pixel measurements of AB-02. Large customized forts may require dynamic zoom. Camera modes: scenic overview, construction overview, close character-follow/interior. Zoom preserves simulation state and geometry; parallax responds smoothly. Do not make collectible crates so small or similar to background props that they disappear. Keep a legible ground lane, foreground vegetation below important objects, and open sky for scouting/saucer movement.

#### A05.1 Grassland palette (BASELINE)

| Role | Hex |
|---|---|
| Deep foliage shadow | `#203E2C` |
| Forest green | `#52743B` |
| Meadow | `#99B94F` |
| Sunlit grass | `#D0D87D` |
| Golden light | `#E5C76A` |
| Sky | `#8BBED4` |
| Cream highlight | `#F3E8C9` |

Palette derives from prior art-direction proposals, not exact sampled colors. Use saturated emerald shadows, yellow-green sunlight, turquoise/blue distant atmosphere, creamy cloud edges, gold grasses and restrained pink/white flowers. Fields, windmills, pagoda settlements and stone bridges can serve as middle-distance landmarks. Preserve a calm visual rhythm rather than placing a landmark in every screen.

### A06 — Six-layer parallax (LOCKED)

| Layer | Contents | Initial horizontal scroll factor |
|---|---|---:|
| L1 | Sky gradient, sun, distant clouds | 0.03 |
| L2 | Distant mountains, far floating islands | 0.12 |
| L3 | Rolling hills, villages, distant fields | 0.30 |
| L4 | Nearby woods, decorative ruins and trees | 0.60 |
| L5 | Physical terrain, resources, fortresses, troops and gameplay props | 1.00 |
| L6 | Near foreground grass, branches, rocks, framing | 1.30 |

These art-side factors refine the approximate earlier GDD values; all except physical L5 are tuning baselines. Weather, lighting and particles are separate render passes, not extra primary scenery layers. Layer 5 alone defines world-anchored collision; a decorative tree on L4 never blocks a shell. Floating islands that are playable must exist on L5, not solely in the distant painted backdrop. Vertical movement and camera zoom need independent testing; avoid gaps at high zoom-out and repetitive seams. Paint edge overlap/bleed for adjacent panels and use modular repeating terrain pieces plus occasional handcrafted landmarks.

Animate selected parts instead of whole background videos: independent cloud movement, plant sway, flowing water and particles, rotating windmills/gears, fluttering flags, birds and fireflies. Shader wind, transform loops, mesh or Spine animation are candidates. Use subtle motion in travel; suppress decorative foreground occlusion in battle. Keep moving environmental effects separate from interactable objects.

### A07 — Biome and civilization art catalog

All biomes share the Vanillaware-inspired painting grammar. Differences come from regional materials, light, silhouettes and culture, not a change of rendering style. The grassland is the only approved master biome at this stage. Others are proposals to be painted and validated later.

| Biome | Palette and mood | Signature scenery / resource cues |
|---|---|---|
| Emerald Grasslands | Deep emerald, golden grass, blue-green mountains; peaceful | Windmills, farm villages, bridges, wood and supply crates |
| Whispering Bamboo | Jade, indigo shadows, shafts of warm light; lush | Bamboo clusters, moss, hidden shrines and timber |
| Jade Peaks | Blue-green stone, pale mist and gold highlights; majestic | Cliffs, waterfalls, ore seams, bridges and tunnels |
| Enchanted Forest | Jewel greens, violet and turquoise glows; magical | Oversized foliage, luminous plants, ancient machines |
| Rustwind Wasteland | Ochre, weathered iron, oxidized copper and moss; nostalgic | Abandoned locomotives, boilers, mechanical wrecks, salvage |
| Golden Desert | Warm sand, burnt orange, cool turquoise sky; expansive | Sandstone formations, oasis traders, buried machinery |
| Cloud Sea | Cerulean, lavender, cream, jade; dreamlike | Floating islands, suspended waterfalls, sky docks, levitation crystals |
| Frozen Iron Mountains | Cool blue and violet, snow cream, amber windows; serene | Ice cliffs, snow-covered machines, ore, sheltered settlements |
| Crystal Underground | Teal, dark green, purple, localized glow; mysterious | Mineral veins, mines, glowing fungi, abandoned factories |
| Industrial city / stronghold | Iron, bronze, deep red, soot; dramatic | Factories, cranes, layered walls and fortified towers |

Possible handcrafted landmarks: Sleeping Colossus (overgrown ancient machine), Great Waterwheel, Bridge of the Giants, World Tree Workshop, Fallen Skyship and Celestial Observatory. Treat these as potential event-node compositions, not mandatory content. Start with grassland and one contrasting industrial or mountain environment before expanding.

Faction-specific art should distinguish Panda and Rat at distance through roof/armor shapes, materials, banners and emblems. Proposed Panda forms are rounded, balanced and carefully maintained; Rat scrap engineering may be angular, patched and asymmetrical. Do not make every member of a species visually villainous. Future cultures can introduce new architecture and mechanical design families while keeping the shared painting technique.

### A08 — Grassland real-time battle — master mood reference

![Grassland battle concept](art-bible-assets/AB-04_grassland-battle.png)

*AB-04 — Accepted combat concept. The ornate HUD, illustrative health totals, ability icons, damage numbers, enemy shape, camera scale and exact room/leg geometry are not finalized. Reuse the approved AB-03 Panda exterior geometry in the production battle scene.*

#### A08.1 Composition and readability

- Initial player fortress left, opposing Rat fortress right. Leave meaningful ground and air space between them for autonomous troops, turrets, artillery arcs, terrain changes and the player-controlled Steam Saucer. Combat camera can zoom out relative to travel; fit both fortresses when feasible or supply clear offscreen indicators. The world is not hardcoded to those directions.
- Both vehicles use modular external artillery and recognizable silhouettes. Enemy designs should be visually distinct, not simple palette swaps. Finalize enemy chassis separately. Artillery crew remain small and consistent with AB-01.
- Maintain the same grassland palette as AB-02. Temporarily reduce distracting foreground details, background contrast or decorative motion rather than changing to a dark generic war aesthetic.
- Distinguish friendly and enemy units using team colors AND emblems/outlines, not only green/red. Ground troops use readable compact shapes. Siege units can be larger when deliberately designed that way.
- Show trajectory, muzzle flash, projectile travel, impact and localized damage. Effects must not obscure the target's actual hit area or imply a different projectile path. Show damaged rooms, missing armor panels and craters as simulation changes occur.
- Keep commander/saucer, active station, deploy preview, repair targets and urgent threats identifiable even in busy combat. Cosmetic details never affect hitboxes.

#### A08.2 UI and HUD (BASELINE)

The battle image is a mood and layout exploration. No final UI language, font, numbers, button count, health scale, battle speed controls or specific icon arrangement is approved by this image.

| Screen | UI hierarchy |
|---|---|
| Travel | Resource summary, progress, speed, collection/interaction prompts; scenic view first |
| Battle | Core/fortress condition, actionable module damage, ammo/steam, troops and tactical construction, active station and aim preview |
| Interior | Room/status overlays, construction queue, crew assignments, interaction anchors |
| Shipyard | Saved designs, module costs/constraints, preview, cosmetic collection |
| Expedition/research | Branching map, clear reward cards, technology prerequisites and persistent unlocks |

Use restrained Oriental-inspired bronze/wood frames, jade accents and parchment where appropriate. Favor high-contrast readable text over ornate display type at small sizes. Icons should be recognizable by silhouette and remain distinct in grayscale. Support scalable UI, localization, color-independent team markers, reduced flashes/shake and legible warnings. Exact HUD layout and typography are OPEN; create travel, combat and construction wireframes separately.

### A09 — Artillery, troops, Steam Saucer and tactical assets

Design machinery around recognizable functional silhouettes: cannon with clear barrel/breech/mount, mortar with elevated tube, rapid turret with compact rotating head, drill with segmented auger, crane with hook and pivot. Reuse family material motifs and standardized mounting anchors. No barrel passes through living rooms. Split rotating and recoiling parts for independent transforms. Enemy silhouettes and shell FX should communicate threat category before fine detail is visible.

Troop prototypes: rifleman, armored guard and engineer, following the 2.2-head body language where applicable. Different roles use uniform silhouette, tool/weapon, stance and role marker rather than dozens of tiny outfit details. Extend to mechanical walkers and flying units later. Standardize near/far sorting. Large troop counts may use baked frames, subject to benchmark.

The Steam Saucer is a compact personal flying machine with visible pilot, clear dock anchor, directional propulsion and readable friendly identifier. A separate vehicle wardrobe can add paint, emblem, canopy and exhaust appearances without altering the functional collision envelope. Initial design and scale are OPEN. Test alongside the fortress and crew rather than as an isolated illustration. It must remain distinguishable from projectiles, drones and collectable items.

### A10 — Destructible terrain art system

The authoritative fine-resolution 2D material grid and separate navigation graph are GDD decisions. Graphics must derive from current material occupancy, not a permanently painted collision image. Proposed 4×4 world-unit cells and chunk sizes are engineering test candidates, not fixed art pixels.

| Asset layer | Requirement |
|---|---|
| Material fill | Seamless painted soil, rock, ore, metal, ice and sand textures |
| Surface dressing | Grass, moss, roots, flowers and snow on valid exposed terrain |
| Dynamic mask | Display only occupied material cells; update dirty chunks |
| Exposed contour | Smoothed painted edge/shading after explosion or excavation; bounded discrepancy from collision |
| Background cavity | Distinguish empty tunnels and deep underground walls from solid terrain |
| Props | Independently placed trees, machinery, buildings and loot with support/destruction rules |
| Protected bedrock | Visually identifiable when relevant; cannot be mistaken for diggable material |

Newly dug holes and craters must look like part of the painting. No remaining grass floating over empty terrain or fake solid walls concealing a passable tunnel. Recompute decorations near modified edges, avoid seams across chunk boundaries and maintain visual continuity during repeated impacts. Gameplay queries use authoritative grid even while graphics refresh. Test floating islands, thin rock bridges, tunnels, craters, ore extraction and fortress clearance. Terrain collision and navigation timing belong to the technical design, not illustration files.

### A11 — Lighting, VFX and environmental movement

Paint a coherent regional light direction and shared shadow palette for both scenery and movable assets. Baseline: warm daylight and cool reflected shadows in grassland; amber interior lanterns; localized glowing boiler and forge. Night, sunset, rain and snow are lighting variants to test after daylight is approved. Avoid painting a fixed bright sun highlight into every reusable prop if it prevents later relighting.

| Effect | Art direction / implementation candidate |
|---|---|
| Steam | Soft, creamy drifting clusters; distinct from dark damage smoke |
| Cannon fire | Brief warm flash, readable recoil, short-lived smoke and shell trails |
| Explosion | Bright core, painted smoke, material-colored debris; scale to gameplay radius |
| Digging / mining | Local rock/soil particles and exposed mineral highlights |
| Repair / construction | Small sparks, tools and progress cue, not large combat-like flashes |
| Jump / rocket | Dust, directional exhaust and landing response; preserve contact visibility |
| Ambient | Grass sway, wind, leaves, clouds, birds, water, fireflies |
| Weather | Separate overlays with controllable density and reduced-effects setting |

Effects use a consistent lighting language and should have quality/quantity caps. Keep important cues visible in reduced-effects mode. No permanent full-screen haze over normal battles. Audio is specified in the GDD; sound design should reinforce mechanical weight and tranquil travel without adding constant noise.

### A12 — Technical art and asset production standards

#### A12.1 Asset construction (BASELINE)

Use original layered source files with editable components. Export transparent sRGB PNG for modular sprites and compatible atlas textures; retain lossless originals. Background delivery can use optimized formats only after quality and engine support tests. Do not bake crew, smoke, loose props, dynamic damage or HUD into scenery panels. Preserve consistent lighting, relative proportions, pivots and draw order. Use lossless source and runtime-optimized derivatives separately. Avoid scaling generated concepts directly into production atlases without redrawing and separating parts.

| Asset | Production components |
|---|---|
| Character | Layered body/head/ears/tail, outfit attachments, headwear, facewear, accessory, facial variants, rig and anchors |
| Fortress | Chassis, four leg assemblies, independent module facades/interiors, damage variants, roof weapon, collector, flags |
| Environment | Six depth groups, modular landscapes, isolated props and animated overlays; matching terrain textures |
| Weapon | Mount, barrel, mechanical parts, projectile, effect and contact anchors |
| UI | Transparent reusable frames, scalable panels, icons, font references, semantic color tokens |

Proposed resolution test: 1920×1080 base display, 256–512 px full-height character source as a trial, texture atlases 2048 or 4096 as GPU/packing tests, and background panels sized for required zoom and overlap rather than one fixed width. These are not frozen dimensions. Validate the actual camera zoom, min-spec GPU texture limits and memory budget before generating a large asset library. Texture padding/extrusion, alpha edges and mipmaps/filtering require in-engine tests. Painted surfaces should remain clean at 1080p and 1440p without shimmer.

#### A12.2 Naming and metadata

Suggested convention: lowercase snake_case, stable IDs and explicit variant/state. Examples:

```text
char_panda_classic_head.png
outfit_panda_engineer_torso.png
headwear_aviator_01.png
fort_panda_bamboo_walker_leg_near_front.png
module_boiler_01_damaged.png
weapon_cannon_01_barrel.png
env_grassland_l03_hills_01.png
terrain_grassland_soil_fill_01.png
vfx_cannon_muzzle_01.png
```

Asset manifest records: asset ID, art category, version, source/export paths, pixel dimensions, world-size reference, pivot/anchors, compatibility group, draw-order layer, animation state, damage state, approved reference ID and provenance/licensing notes. Keep editable source, runtime export and generated reference directories separate. For each AI-generated revision, keep prompt/inputs where available, model/output identifier when available and review notes; never assume generated geometry or text is accurate. No third-party game assets in the runtime project without appropriate rights.

#### A12.3 Production workflow

Reference and brief → silhouette/scale study → approve design → separate layered artwork → assign pivots/rig → export → integrate in sandbox → test zoom, animation, clipping and damage → revise → approve production version. For each new concept variation, explicitly keep AB-01 character identity, AB-03 fortress geometry and the active painting grammar unless the task is an approved redesign. No retired rendering references in art-generation prompts. Art leads approve appearance; programmers validate dimensions, attachment transforms and state consistency. Use version-controlled manifests and small reviewable changes for Cursor/Codex.

Spine is a candidate for characters, not mandatory for all assets. Use procedural transform animation for mechanical legs, cannon recoil and crane joints; independent physics for projectiles and terrain. Phaser 4 is the current client candidate, with rendering tests and runtime/licensing validation required. No engine benchmark or production rig has been completed by this Art Bible.

### A13 — Vertical-slice art roadmap and acceptance criteria

| Phase | Deliverable | Acceptance gate |
|---|---|---|
| A0 | Master Panda character, small Fox/Rabbit variants | AB-01 recognizable, 2.2-head proportions, left/right three-quarter front readability |
| A1 | Shared rig and 5-slot wardrobe | Walk/operate/build with multiple outfits, no major clipping; small-size readable |
| A2 | Panda exterior modular sprite set | Exact four legs, roof gun clearance, near/far separation and consistent anchors |
| A3 | Interior room set and state variants | Same chassis/layout; crew can walk, use stations, build and repair; visible room destruction |
| A4 | Six-layer Emerald Grasslands | Smooth scrolling/zoom, no seams, recognizable collection area, matched palette |
| A5 | Grassland battle slice | Both fortresses, small troops, saucer, artillery arcs, room damage and craters visually coherent |
| A6 | Second biome and Rat fortress | Same painterly language with clear silhouette/material differentiation |
| A7 | UI and runtime polish | Scalable/localizable UI, readable alerts, performance and reduced-effects tests |

Prioritize one coherent scene over producing all hats, races or biomes early. Test at 1080p and 1440p, at the travel/battle/interior zooms, with 50/100/200 units or character instances as engineering benchmarks. Evaluate frame time, texture memory, visible clipping, render ordering, contrast, terrain update latency and animation smoothness. 60 FPS is a target, not a result. Minimum hardware and allowable performance budgets must be established during the technical prototype.

#### A13.1 Approval checklist

- [ ] Scene matches AB-02 composition and palette without retired painting influences.
- [ ] Animal crew matches AB-01 and maintains the same scale across rooms and deck stations.
- [ ] Panda chassis has four legs total, correctly paired and separated for animation.
- [ ] Cannon is exterior roof-mounted with correct muzzle and recoil clearance.
- [ ] Exterior and cutaway are the same geometry and module positions.
- [ ] Damaged/destroyed room art matches live module state.
- [ ] Terrain and visual mask agree after digging and shell impacts.
- [ ] Six-layer parallax remains stable at every supported camera zoom.
- [ ] Combat actors, shells and collection items remain distinguishable from decor.
- [ ] Cosmetics and team indicators never change hitbox or conceal faction identity.
- [ ] Source layers, exports, metadata and asset provenance are complete.

### A14 — Decision register and outstanding work

| Item | Status |
|---|---|
| Vanillaware-only painting references; Muramasa and Odin Sphere primary | LOCKED |
| Oriental Steampunk; 70% bright / 30% weathered industrial atmosphere | LOCKED |
| Ghibli / Miyazaki / Howl / Imperial Boy excluded from active direction | LOCKED |
| Six-layer parallax and strictly 2D gameplay | LOCKED |
| 2.2-head animal humanoids and three-quarter character facing | LOCKED |
| Compact lower-left scenic travel with open right collection area | LOCKED |
| Panda fortress strict side view, four legs total, external roof cannon | LOCKED |
| Room-by-room destruction and selectable walkable interior | LOCKED |
| Character sheet, grassland travel, Panda exterior and battle mood | REFERENCE |
| Five wardrobe slots, cosmetic collection targets | BASELINE |
| Spine rig, exact source dimensions, parallax factors, palette codes | BASELINE / test |
| Rat chassis, final module grid, approved compact interior sheet | OPEN |
| Steam Saucer master sheet, troop/weapon catalog, UI wireframes | OPEN |
| Production-separated grassland layers, terrain materials, damage art | OPEN |
| Other biome master paintings, day/night/weather variants | OPEN |
| Co-op/PvP-specific cosmetic rules and competitive HUD | Future validation |
| Faction War world artwork and large online world assets | DEFERRED |

#### A14.1 Revision and relationship to GDD

v0.1–0.3: explored painted scenery, then adopted six-layer parallax and prioritized Muramasa/Odin Sphere. v0.4: excluded Ghibli and other non-Vanillaware painting directions; fixed Oriental Steampunk, compact camera and core character style. v1.0: consolidates approved character, compact travel, Panda blueprint and combat studies with production requirements. Earlier concept images are not automatically carried forward. The original GDD v2.0 file remains unchanged; this Art Bible governs current art decisions and supersedes older visual references where they conflict. The handover reconciles those conflicts in Part II. Future changes to mechanics require separate GDD updates.

**Next art milestone:** produce a clean, game-ready modular Panda side-view asset sheet and matching compact interior/damage states; then separate the Emerald Grasslands into six actual parallax layers and integrate the scene with the shared character rig. Concept direction is established; production assets and technical validation remain unfinished.

---

## Part IV — Supplemental continuity notes from earlier design discussions

The following are retained to preserve useful design reasoning and examples beyond the two master documents. They are **BASELINE or EXPERIMENT unless identified as confirmed in Part I**. They are not an instruction to implement all options. No numbers below are tested balancing values.

### IV.1 Terrain research and implementation boundaries

The user explicitly approved “a fine-resolution 2D destructible material grid with smooth graphical rendering and a separate dynamic navigation graph” and requested studying Cortex Command and Hedgewars before finalizing the engine. Earlier research discussed Terraria-style coarse tiles, fine pixel masks, OpenClonk material landscapes and Noita’s much more ambitious material simulation. A pixel mask is essentially a fine grid; graphics, collision and navigation need not have the same resolution. Do not assume commercial games’ private implementation details from appearance. Noita-style per-pixel fluid/chemical simulation is not a requirement.

Prior discussion identified Cortex Command Community Project's pathfinder as a useful example of movement-profile and localized path updates; Hedgewars' landscape/collision and explosion routines as a reference for local terrain edits and texture updates. These were research leads, not a compiled or benchmarked audit. Reopen source, inspect exact revision, and review GPL/AGPL and other licensing before copying any code; favor independent implementation. Reference links:

- https://github.com/cortex-command-community/Cortex-Command-Community-Project
- https://sources.debian.org/src/hedgewars/1.0.2-6/hedgewars/uVariables.pas
- https://sources.debian.org/src/hedgewars/1.0.2-6/hedgewars/uLandGraphics.pas
- https://sources.debian.org/src/hedgewars/1.0.2-6/hedgewars/uCollisions.pas
- https://www.hedgewars.org/kb/PresetMaps
- https://hedgewars.org/kb/LuaGameplay

Candidate implementation detail: packed material/durability/flags/resource arrays, four bytes per cell; 64×64-cell chunks, 128 chunks for the example 4096×2048 world at 4×4-cell resolution. Batch edits per tick; collision changes authoritative immediately, visual and navigation work can be derived and versioned; handle neighboring borders. Use smooth masks or contour extraction with bounded visual/collision discrepancy. Proposed interfaces: `getMaterial`, `isSolid`, `damageCircle`, `excavateCapsule`, `fillCircle`, `raycast`, `checkClearance`, `sweepClearance`, `findLandingSurface`, `validateLanding`, `predictJump`. These names are examples, not existing APIs. Movement cost can include travel, excavation time and danger. Reject stale routes and query current collision. Use local invalidation and shared route caches. Stuck thresholds (0.5/1/3 seconds in earlier discussion) were illustrative. Provide protected bedrock, finite ore, viable routes, and explicit retreat or recovery. Full arbitrary cave collapse and freely falling islands deferred; static islands first. Compare 1/2/4/8 world-unit cell sizes, repeated explosions, tunnels, thin bridges, 50–500 units, latency and frame-time percentiles. No tests have run yet.

### IV.2 Mobility and combat examples

A hydraulic jump is a candidate intermediate milestone before rocket steering, then specialized sustained hover. While docked: A/D move or steer, S hold, Space charge/release, W thrust, Q undock (restrict during flight initially); exact bindings are not fixed. Preview landing position and full hull/module envelope. Airborne state includes gravity, thrust, limited steering and landing stress; aim/collision independent of decorative tilt. Friendly and enemy impact effects, flight firing, jumping over the enemy and floating-island landings are later experiments. A player cannot simultaneously operate main artillery and pilot the command station unless an automated gunner is available. On moving-base artillery, inherit launch-platform velocity. Avoid giving rockets so much power that artillery or engineering becomes irrelevant.

Candidate ammo beyond starter cannon/mortar includes explosive, cluster, Tesla, incendiary, drill, and troop-deployment shells; the latter is exploratory. Auto turrets/units and reload support reduce micromanagement. A base's ruined room can lose its specific function; do not infer full rigid structural physics from “room-by-room destruction.” Temporary bridges and turrets remain on battlefield when base moves. No fixed enemy-right assumption inside core targeting logic.

### IV.3 Additional character and collection ideas

Previous profession suggestions included Farmer (greenhouse), Medical Apprentice (supplies), Blacksmith (refined steel), Ancient Scholar (research fragment), Veteran Soldier (riflemen), Railway Mechanic (engine), Frontier Explorer (route preview), Merchant’s Child (gold), Mining Apprentice (scanner), and Test Pilot (hydraulics). Traits were proposed as small positives, mild negatives or meaningful trade-offs, e.g. Quick Learner, Handy Paws, Eagle Eyes, Scrap Genius, Natural Pilot, Resourceful, Perfectionist (quality vs time), Thrill Seeker (mobility vs fuel), Overclocked Mechanic (output vs steam). Earlier two-positive/one-negative generator superseded by simpler one-positive/one-negative or trade-off baseline. Appearance stays editable and independent. Candidate professions/traits are not an approved stat table; some would require systems not yet planned for prototype.

Headwear catalog examples: aviator/ace/rocket pilot, cloud hood, sky captain; engineer/miner/welding/mechanic/inventor; infantry/iron/artillery officer/admiral/general; explorer/turban/winter/cowboy/tricorn; top hat/bamboo/chef/merchant/scholar; mechanical dragon/clockwork crown/crystal helmet/rat crown/founder. Target 30 hats and 20 hairstyles is aspirational, not launch commitment. Unlock via exploration, bosses, culture quests, achievements; later multiplayer cosmetics possible. No pay-to-win. Keep helmet compatibility head groups (round, long, pointed, large round, short muzzle, beak, reptilian, mechanical) rather than assume every item fits every species. Existing AB-01 lineup is the art reference, not confirmation that every pictured species is playable at launch.

Additional neutral races proposed: Fox traders, Beaver engineers, Rabbit caravans, Owl inventors, Tortoise miners, Raccoon scavengers, Crane/Bear specialists. Civilization names in G13 are working concepts only. Do not assume every member of a race shares faction allegiance or behavior.

### IV.4 Shipyard and future competitive possibilities

Registered designs may include versioned complete/partial layouts, favorite names, construction-cost estimates, automatic best-run archives, sandbox testing and later sharing. The illustrative competitive point system used 1,000 points and mass capacity 100 with sample equipment costs; these were UI concept numbers only, not approved balance. Use a separate competitive valuation parameter if needed rather than equating crafting material costs with PvP fairness. Same design can be validated against different mode rules without transferring actual gear between modes.

Future co-op examples: shared ship with captain/pilot, artillerist, engineer, field commander; separate forts for support/tank/artillery/industrial roles, raids against unique giant bosses such as Mountain Eater, Sky Leviathan or Clockwork Colossus (names/concepts only). Multiplayer crowding in a 2D lane is a design issue; test wider maps, elevation and formation positions before considering any extra lanes. Do not introduce a depth movement axis into the current design. PvP ideas: duels, draft equal budgets, siege, king of hill, escort, resource contest, artifact and survival; draft rounds 3–5 illustrative. Ranked competitive pools should not reward permanent unlock power.

Long-term persistent Frontier/extraction concepts: sanctuary, opt-in low-risk frontier, contested partial cargo loss, war risks and high-risk voluntary deployed-fortress loss; no forced PvP for peaceful players. Separate permanent owned fortress from design blueprint and expedition instance. Separate online economy from editable solo saves. Faction War DLC may use persistent strategic territories and instanced battles, faction membership independent of species, logistics and seasonal wars; deferred. No large seamless physics MMO. Commercial feasibility, server operations, moderation, anti-cheat, economy balance, player population and scope must be evaluated much later. No commitment to DLC release. Smaller endgame ideas: daily seeds, weekly modifiers, boss rush, endless runs, AI-designed fortress challenges, Steam Workshop and competitive ranks; all optional.

### IV.5 Codex engineering conventions and candidate stack detail

Preferred primary language is strict TypeScript; Phaser 4 is a test candidate (4.3.0 was discussed), Phaser 3.90 fallback; no measured AI coding suitability comparison. Node 26 LTS and Node 24 fallback were earlier suggestions, not installed versions or validated compatibility. Recheck official release documentation and version-specific agent skills rather than mix Phaser 3 and 4 APIs. Electron/Steamworks native package compatibility and overlay/authentication must be tested. Candidate `steamworks.js` (https://github.com/ceifa/steamworks.js); use context isolation, sandboxed renderer and restricted preload bridge. No publisher keys in client. Spine runtime/license review required. No need to install PostgreSQL for solo prototype.

Proposed monorepo boundary sketch (do not create every subpackage prematurely):

```text
steam-and-fur/
  AGENTS.md
  README.md
  GAME_DESIGN.md
  art-bible-assets/
  apps/game-client/
  apps/desktop/
  packages/simulation-core/
  packages/terrain-engine/
  packages/navigation-engine/
  packages/game-data/
  packages/save-system/
  packages/network-protocol/
  tools/terrain-sandbox/
  tools/combat-sandbox/
  tools/travel-sandbox/
  tools/character-sandbox/
  tools/multiplayer-sandbox/       # technical proof only
  tests/integration/
  tests/performance/
  tests/replay/
  docs/                            # decisions, specs, plans
  # future: apps/battle-server, apps/account-api
```

Simulation must run without graphics or DOM. Client sends commands, sim validates, tick produces state and events; UI cannot directly mutate authoritative state. Use stable IDs, content definitions, deterministic seeded random generation, fixed timestep, schema checks, versioned saves, atomic inventory transactions and simulation tests. Server-authoritative does not require deterministic lockstep across devices; test reproducibility within chosen runtime, use snapshots and correction for multiplayer. Candidate 30/60Hz sim, 60FPS renderer, 15Hz network snapshots; benchmark. A prior bandwidth estimate of 200 units × 15 updates/s × 12 bytes = 36 kB/s per client excluded overhead, terrain, projectiles and protocol; do not treat as a measured budget. Keep active state in RAM and write meaningful durable transactions/checkpoints only. PostgreSQL JSONB layout plus relational account/unlock tables is preferred online. Redis only with need. Keep game-data definitions independent of code; special behaviors may require shared effect handlers. Vitest/Playwright and performance harnesses; verify changes via typecheck/test/playtest and small commits. Do not refactor unrelated modules without reason.

### IV.6 Recommended first Codex task (proposed)

The designer has requested a transfer/handover, not implementation yet. Once explicitly authorized to start, inspect the repository and produce a concise initial technical plan referencing H01–H28, G16–G18 and A13. List actual files/dependencies, what is missing, proposed first sandbox and acceptance tests. Do not create online MMO services, declare unverified features complete, or lock version numbers solely because they appeared in earlier discussions. Request decisions only for genuine blockers; for reversible prototype choices, state assumptions and record them. Keep this document and future decision log updated with user-approved changes.

**End of handover.**
