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
- **Hardware and server target**: Smooth, stable performance on low-end mobile devices
  (2–3 GB RAM) with a hard cap of **12 players per server** in the Adventure World
  (`docs/security-and-performance.md`).

## Visual rules and avatar rig standard

### Hard blocky visual rule (owner-locked)

- **100% classic blocky/stud Roblox `Part`s.** Every dinosaur, prop, weapon, armor piece,
  and environment structure is built from Roblox `Part` primitives.
- **Textures**: Use `MaterialVariant` for stud surfaces rather than applying hundreds of
  `Texture` instances across part faces.
- **Animation and attachment**:
  - Use `Motor6D` joints for dinosaur rigs and animations.
  - Use `WeldConstraint` for armor pieces and dinosaur saddles/storage chests, with
    `Massless = true`, `CanCollide = false`, `CanTouch = false`, and `CanQuery = false`.
- **Rejected**: Smooth Blender meshes and low-poly sculpted meshes are banned. Keeping the
  game 100% native blocky `Part`s keeps the art direction unmistakable, cuts asset download
  and memory overhead on low-end phones, and prevents third-party mesh copyright risks.

### Avatar rig standard (technical default)

- **Classic R6** is the standard player avatar rig.
- **Why R6 over R15**:
  - Lowest part count per player character, saving CPU and memory on 2–3 GB RAM devices.
  - Uniform hitboxes across players for fair PvP and predictable melee/ranged combat.
  - Consistent attachment points for the 3-slot armor system (`Head`, `Body`, `Shoes`)
    without clipping across varied R15 avatar bundles.
- **Accessory handling**: Default Roblox player avatar accessories are hidden automatically
  for any slot currently occupied by equipped armor.

## Copyright, trademark, and DMCA guardrails

Based on a direct scan of Roblox Discover (no exact conflict found for the early draft title
"Dino Islands"), the project follows strict IP hygiene:

- **Safe public-domain concepts and names**: Taming dinosaurs, dock travel, 3-slot armor,
  and real scientific species names (*Tyrannosaurus Rex*, *Velociraptor*, *Stegosaurus*,
  *Pteranodon*, *Spinosaurus*, *Ankylosaurus*, *Mammoth*, *Giganotosaurus*, etc.) are safe
  to use.
- **Forbidden trademarked terms**: Never use `"Jurassic"`, `"ARK"`, `"Arise Crossover"`, or
  fictional film dinosaur names (such as *Indominus Rex* or *Indoraptor*) in the game
  title, description, tags, badges, or in-game UI.
- **Original assets only**: All blocky dinosaur models, UI elements, sound effects, and
  Luau scripts must be authored in-house or cleanly licensed. Never pull unverified free
  models from the Roblox Toolbox—both to avoid stolen assets/DMCA takedowns and to prevent
  injected backdoor scripts. Never copy third-party UI iconography (such as ARK engram icons);
  keep crafting recipes simple (2–3 slots) with original UI styling.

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
