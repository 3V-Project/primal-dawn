# Game identity, visual standards, and IP guardrails

Core product concept, target hardware constraints, hard visual/rig rules, and copyright
compliance rules for Primal Dawn on Roblox.

## Core concept

- **Genre**: Cross-island dinosaur survival, ARK-style taming, concentric danger-zone
  progression (`Area 1–5`), and personal ranch management.
- **Core gameplay loop**:
  1. Gather resources with material attributes (Durability, Hardness, Flexibility,
     Sharpness) and craft weapons, tools, and 3-slot armor (`docs/combat-and-gear.md`).
  2. Kill or tame blocky dinosaurs using Passive or Torpor + Tame Efficiency mechanics
     (`docs/dinosaurs-and-taming.md`).
  3. Push inward through concentric island danger rings (`Area 1–5 = Index 1–5`) for higher
     material tiers and rare traits (`docs/world-and-islands.md`).
  4. Unlock new islands via the Dock Teleport Menu with local travel transitions.
  5. Care for, breed, mutate, and display collected dinosaurs on a Private Ranch
     (`docs/private-ranch.md`).
- **Target audience**: Broad Roblox audience spanning casual/younger players (dedicated PvE
  leveling islands, fishing, gardening, ranch decorating) and competitive adventure/PvP
  players (dedicated Lawless PvP&E islands, Cargo Extraction, boss raids, and long-term
  Guild War).
- **Hardware and server target**: High-clarity visuals, fluid multi-animation combat, and
  stable frame rates on modern mobile and PC devices (**6–16 GB RAM**) with a hard cap of
  **15 players per server** in the Adventure World (`docs/security-and-performance.md`).

## Visual rules, 3D pipeline, and avatar rig standard

### Stylized-blocky Forma + Blender `MeshPart` pipeline (owner-locked)

- **Forma + Blender 3D pipeline**: All dinosaurs, weapons, tools, 3-slot R6 armor pieces,
  buildings, landmarks, and environment props are authored as stylized blocky/planar
  `MeshPart` assets via **Forma** (fast hard-surface / multi-part `.glb` blocking) and
  **Blender** (organic beast shaping, UV/surfacing, armature rigging, and animation).
- **Dinosaur art direction**: Chunky, sharp-planed stylized Roblox beast silhouettes
  (comparable in bold planar facets, jaw/tooth chunkiness, and color-blocked readability to
  modern Roblox beast transformations, **kept clean and natural without fantasy chains,
  bandages, or excessive ornament clutter**). Saddles and storage chests attach separately
  only when tamed/equipped.
- **Surfacing and lighting**: Clean color-blocked textures / `SurfaceAppearance` paired with
  `MaterialVariant` terrain/architecture slabs and modern atmospheric lighting
  (`ShadowMap` / `Future`, `Atmosphere`, biome fog, and emissive accents).
- **Rigging and attachment**:
  - **Dinosaurs**: Skinned `MeshPart` + `Bone` rigs driven by `AnimationController` +
    `Animator` (**zero `Humanoid`**), budgeted at **2,000–6,000 tris** and **25–40 bones**
    per species so jaws, tails, wings, and `Attack 1–4` animations play smoothly.
  - **Equipment & props**: `WeldConstraint` for R6 armor pieces and dinosaur saddles/storage
    chests (`CollisionFidelity = Box`, `RenderFidelity = Automatic`, `Massless = true`,
    `CanCollide = false`, `CanTouch = false`, `CanQuery = false`).
- **Superseded rule**: The earliest pre-production draft restricted visuals to 100% raw
  Roblox `Part` primitives + `Motor6D` for 2–3 GB phones; that constraint was superseded by
  the Forma + Blender `MeshPart` pipeline once target hardware moved to 6–16 GB RAM devices.

### Avatar rig standard (owner-locked)

- **Classic R6** is the locked player avatar rig.
- **Why Classic R6**:
  - Iconic classic Roblox silhouette contrasting cleanly against chunky skinned-mesh
    dinosaurs.
  - Uniform hitboxes across players for fair PvP and predictable melee/ranged combat.
  - Exact, consistent attachment dimensions for Forma + Blender 3-slot armor (`Head`,
    `Body`, `Shoes`) without clipping across varied R15 avatar bundles.
- **Accessory handling**: Default Roblox player avatar accessories are hidden automatically
  for any slot currently occupied by equipped armor.

## Copyright, trademark, and DMCA guardrails

Based on a direct scan of Roblox Discover (no exact conflict found for the early draft title
"Dino Islands"), the project follows strict IP hygiene:

- **Safe public-domain concepts and names**: Taming dinosaurs, dock travel, 3-slot armor,
  and real scientific species names (*Tyrannosaurus Rex*, *Velociraptor*, *Stegosaurus*,
  *Pteranodon*, *Spinosaurus*, *Ankylosaurus*, *Mammoth*, *Giganotosaurus*, etc.) are safe
  to use.
- **Forbidden trademarked terms**: Never use `"Jurassic"`, `"ARK"`, `"Arise Crossover"`,
  `"Blox Fruits"`, or fictional film dinosaur names (such as *Indominus Rex* or
  *Indoraptor*) in the game title, description, tags, badges, or in-game UI.
- **Original assets only**: All Forma + Blender dinosaur/gear/environment meshes, animations,
  VFX, UI elements, sound effects, and Luau scripts must be authored in-house or cleanly
  licensed. Never pull unverified free models or ripped meshes from the Roblox Toolbox—both
  to avoid stolen assets/DMCA takedowns and to prevent injected backdoor scripts. Never copy
  third-party UI iconography (such as ARK engram icons); keep crafting recipes simple (2–3
  slots) with original UI styling.

## Deliberately rejected complexity

Several systems from heavier survival references (such as XDLands / Durango) are
**intentionally rejected** to keep Primal Dawn accessible on mobile and enjoyable for
younger Roblox players:

- **No 33-island bloat or 500-material catalogs**: Depth comes from 5–8 distinct biome
  islands each partitioned into concentric `Area 1–5` (`Index 1–5`) rings
  (`docs/world-and-islands.md`).
- **No massive skill trees** (e.g., 3,200 SP grids).
- **No tedious survival micro-management meters**: Fatigue, Thirst, and Dirt are excluded.
  Players manage **HP and Stamina** only (`docs/combat-and-gear.md`).
- **No permanent max-durability degradation on repair**: Gear wears down with use and
  **breaks permanently (destroyed/trash) if it reaches `0`**, but players can repair it
  anytime while durability is `> 0` without permanently reducing its maximum durability
  (`docs/combat-and-gear.md`).

### Title and branding notes

- **Repository / working name**: `Primal Dawn`.
- **Early brainstorming title candidates** (recorded as SEO-safe alternatives to the generic
  draft name "Dino Island"): *StudSaur Isles*, *BlockSaur Archipelago*, *BrickFang Isles*,
  *Dino Raft & Ranch*. Final public Roblox experience title remains open until launch prep.
