# Art Bible v1.1 Addendum — Locked Visual & Grid Specifications

**Date:** 2026-12-13 | **Status:** LOCKED (Supplements and refines `docs/GAME_DESIGN.md` Part III — Art Bible v1.0)

This addendum records the six resolved `OPEN` Art Bible topics and five approved biome travel master paintings. Where any v1.0 concept (`AB-03`, `AB-04`, `AB-05`) conflicts with the rules below, **v1.1 written rules take precedence**.

---

## 1. Bamboo Walker Canonical Grid, Armored Prow & 1:1 Cutaway (Topic 1)
- **Master References:** `art-bible-assets/v1.1/topic1_exterior_vs_cutaway_v4.jpg`, `art-bible-assets/v1.1/topic1_bamboo_walker_grassland_cutaway.jpg` (use v4 armored prow).
- **Grid Unit:** `1×1` square (`64×64` world units = `16×16` terrain cells at `4×4`; 4× production art `256×256 px`). Rooms may occupy `1×1`, `2×1`, or `3×1`.
- **Starter `6×2` Core Layout:**
  - `Row 0`: `Crew Quarters (2×1)` [`Col 1–2`] · `Cargo Hold (1×1)` [`Col 3`] · `Cargo Hold (1×1)` [`Col 4`] · `Workshop Bay (2×1)` [`Col 5–6`].
  - `Row 1`: `Rooftop Hardpoint (2×1)` [`Col 1–2`, open] · `Pagoda Command Center (2×1)` [`Col 3–4`] · `Exterior Roof Cannon (2×1)` [`Col 5–6`, open].
- **Armored Prow:** Oriental Steampunk riveted bronze/steel armored prow with curved jade brow, bronze paw crest, and hanging amber lantern (replaces `AB-03`'s literal Panda head).
- **Locomotion:** Exact **4 mechanical legs** (2 near + 2 far).
- **Exterior vs. Cutaway:** All rooms enclosed externally with 1:1 removable facades; crew visible externally only on open stations (Roof Cannon, Pagoda Lookout, exterior scavenger/balcony stations). Camera zooms in to 1:1 cutaway during interior walking/building and zooms out to closed exterior for scavenging/rooftop/exterior actions.
- **Destruction & Collapse (`Option B`):** Destroyed rooms leave only charred floor ashes & scraps with open air above. Upper rooms survive while `>= 1` supporting cell beneath remains intact, and collapse/destroy once **all** supporting cells beneath are destroyed. Row 0 chassis spine remains intact.

## 2. Steam Saucer & Single Command Dock (Topic 2)
- **Master Reference:** `art-bible-assets/v1.1/topic2_steam_saucer_single_dock_v3.png`
- **Starter Craft:** Open-top **Jade & Bronze Hover-Saucer** (~1.8–2.2× commander width / ~1.0–1.2× `1×1` room width) keeping the 2.2-head commander, hat, and scarf fully visible.
- **Single Dock Rule:** Only **1** Saucer Dock exists on the fortress — the circular bronze-and-jade **`Command Dock (Pagoda Crown)`** atop the Center Pagoda (`Col 3–4`), acting as both home vertical launch pad and battle command dock (`E` dock / `Q` undock). Rear roof (`Col 1–2`) stays free for cranes or artillery.
- **Readability:** Forward velocity tilt, streaming scarf, pale-jade/cream steam trail (contrasting fiery artillery trails), team lantern/emblem, and diegetic dock ring.

## 3. Scavenging Collector Modules (Topic 3)
- **Master Reference:** `art-bible-assets/v1.1/topic3_scavenging_collectors_spec.png`
- **`Collection Net Room (1×1)`:** Occupies a `1×1` room slot; supports swappable net types (Bamboo Rope, Reinforced Steel Ore, Bronze Magnetic Salvage) with matching exterior net attachments; auto-folds flush in combat.
- **`Grappling Hook Room (1×1)`:** Occupies a `1×1` room slot; fires tri-claw brass grapple rightward into the collection lane.
- **`Rooftop Crane / Giant Claw`:** Occupies a rooftop hardpoint (e.g., `Col 1–2` rear roof); folds cleanly in combat.
- **Intake Feedback:** Physical pull-in to intake hatch with gentle warm glow and `+N` resource popup.

## 4. Rat Faction & Rustfang Boiler Fortress (Topic 4)
- **Master Reference:** `art-bible-assets/v1.1/topic4_rat_faction_master_spec.png`
- **Characters:** Pure 2.2-head **Tinkerer Rats** (notched round ears, pointed muzzle, long tail, goggles, red-ochre patched workwear — clever/scrappy, not monstrous wolves/boars).
- **Fortress:** **Pure Iron Boiler Fortress** (riveted dark iron `1×1` modular bays, heavy smokestacks, exposed brass/copper pipes, crimson/ochre banners, NO pagoda roofs, exterior roof-mounted scrap cannon) on **asymmetric riveted scrap treads + spoked iron wheels**, painted with rich Vanillaware warm copper highlights.
- **Troop Silhouettes:** Rifleman (long steam rifle), Iron Guard (Panda round bronze/wood shield vs. Rat riveted square iron shield + bucket helm), Combat Engineer (oversized wrench/pickaxe).

## 5. Scale, Camera Zoom, Parallax & Destructible Terrain (Topic 5)
- **Master Reference:** `art-bible-assets/v1.1/topic5_parallax_destructible_terrain_spec.png`
- **Scale:** `1×1` room = `64×64` world units; 2.2-head crew = `36–38` units; saucer = `~70` units wide.
- **Zoom Levels (1080p baseline):** Battle Overview `0.65–0.85x`, Scenic Travel `1.0x`, Construction `1.3–1.5x`, Interior Cutaway `2.0–2.5x`.
- **Parallax & Uniform Detail:** 6 layers (`L1 0.03x` through `L6 1.30x`); `L6` foreground auto-fades in battle/build while retaining the 70/30 bright palette. **Every layer must maintain uniform Vanillaware brushwork density across its full horizontal span.**
- **Terrain Visuals:** Seamless painted material fills, smooth contoured blast edges, zero floating grass after blasts, darker painted background cavity wall for dug tunnels, distinct indestructible bedrock texture.

## 6. PC/Steam Minimalist HUD (Topic 6)
- **Master Reference:** `art-bible-assets/v1.1/topic6_pc_steam_hud_spec_v1.png` *(written overrides: battle Panda walker uses v1.1 armored prow & single Command Dock; omit bottom-right minimap)*.
- **Style:** Minimalist translucent dark-ink panels with fine burnished bronze hairline borders.
- **Travel:** Ultra-slim top-edge bar (resources, route progress, Pause/0.5x/1x/2x/4x, `Hide-HUD` toggle).
- **Battle:** Top core bars + module alerts, bottom-left active station & steam/ammo, compact low-profile bottom-center **`1–8` hotkey bar** (troops, turrets, emergency repair), plus diegetic battlefield indicators.

## 7. Approved Biome Travel Master Concepts
- `Emerald Grasslands`: `art-bible-assets/v1.1/AB-02v5_grassland_travel_final.png`
- `Whispering Bamboo`: `art-bible-assets/v1.1/biome_02_whispering_bamboo_travel.png`
- `Rustwind Wasteland`: `art-bible-assets/v1.1/biome_03_rustwind_wasteland_travel.png`
- `Frozen Iron Mountains`: `art-bible-assets/v1.1/biome_04_frozen_iron_mountains_travel.png`
- `Cloud Sea`: `art-bible-assets/v1.1/biome_05_cloud_sea_travel.png`
