# Combat, player vitals, weapons, armor, and material crafting

Player vitals (`HP` & `Stamina`), server-authoritative combat, weapon and tool progression,
3-slot blocky R6 armor, the four-attribute material crafting system (with `(Id, IndexTier)`
stacking and primary-slot inheritance), Encyclopedia reverse recipe lookup, and the
durability/repair wear system (breaks at `0`, repairable while `> 0`).

## Player vitals (`HP` and `Stamina`)

- **HP**: Standard health pool.
- **Stamina (required)**: Consumed by sprinting, weapon swings, and combat mobility actions;
  directly scaled by the `Flexibility` material attribute below.
- **Rejected survival meters**: Fatigue, Thirst, and Dirt meters (from heavier survival
  references like XDLands / Durango) are deliberately excluded (`docs/game-identity.md`).

## Server-authoritative combat

- **Server owns all truth**: Hit distance, attack angle / line-of-sight (LOS), attack
  cooldowns, stamina validation, damage calculation, torpor buildup, and death drops are
  computed exclusively on the server.
- **Client owns feel**: Weapon swing animations, hitstop, pooled client particles, 3D sound
  effects (`docs/vfx-and-audio.md`), and mobile soft aim-assist targeting previews run on
  the client so combat feels responsive even on variable mobile network latency.

## Weapons (7 progression tiers)

Weapons progress across island tiers and support both kill and torpor-taming playstyles
(`docs/dinosaurs-and-taming.md`):

1. **Wooden Club** — early blunt weapon for starter combat and Torpor knockouts
2. **Stone Spear** — early melee reach upgrade
3. **Bow + Tranquilizer Arrows** — ranged combat and Torpor taming, equipped with **soft
   aim-assist for mobile touch players**
4. **Bone Sword** — early-mid melee upgrade (Fern Forest)
5. **Crossbow** — mid-tier high-impact ranged/tranq upgrade
6. **Iron Sword** — mid-game melee upgrade (Red Canyon)
7. **Endgame elemental/biome weapons**: **Obsidian Axe** (Ash Volcano) → **Ice Spear**
   (Blue Glacier) → **Coral Trident** (Coral Atoll)

## Core tools

- **Axe** — harvests wood and flora nodes
- **Pickaxe** — harvests stone, ore, obsidian, and ice crystal nodes
- **Fishing Rod** — catches fish for feed/kibble (works in both Adventure World and Place A
  Ranch Fishing Pond)
- **Dino Whistle** — deploys or recalls the player's `ActiveDino`
- **Spyglass** — inspects wild dinosaurs from a safe distance (species, Index, StatRoll,
  gender, mutations)

## 3-slot blocky armor (`Head`, `Body`, `Shoes`)

Designed specifically for the Classic R6 avatar rig (`docs/game-identity.md`):

- **Slots**: `Head`, `Body`, `Shoes`. Equipped armor attaches via `WeldConstraint`
  (`Massless = true`, `CanCollide = false`, `CanTouch = false`, `CanQuery = false`) and
  hides conflicting default Roblox avatar accessories.
- **Material progression**:
  `Fiber` → `Hide` → `Bone` → `Iron` → `Obsidian` → `Fur` *(cold resistance required for
  Blue Glacier)* → `Coral`.
- **3-piece Set Bonuses**: Wearing all 3 slots from the same tier activates a tier-specific
  set bonus, such as biome temperature protection (cold/heat), resource harvest bonus, or
  movement speed bonus.
- **PvP protection**: Equipped weapons, tools, and 3-slot armor are **100% protected from
  PvP death drops** (`docs/pvp-and-zones.md`).

## Material crafting attributes, stacking, and inheritance

Adapted from *Tinkers' Construct*, *Monster Hunter*, and *XDLands*, gathered resources carry
four crafting attributes whose level scales with island tier and concentric danger ring
(`Area 1–5 = Index 1–5`, see `docs/world-and-islands.md`).

### Naming convention (owner-locked)

- **Internal code, config, and save keys use English**: `Durability`, `Hardness`,
  `Flexibility`, `Sharpness`.
- **Player-facing UI is localized** (English + Indonesian from soft launch, e.g.,
  *Ketahanan*, *Keras*, *Fleksibel*, *Sharpness*).

### Inventory stacking and primary-slot inheritance (anti-bloat rule)

- **Stack by `(Id, IndexTier)`**: Raw materials never store randomized per-drop attribute
  rolls. Every material of the same `Id` and `Index` stacks cleanly into one Bag slot (e.g.,
  `{ Id = "bone", Index = 2, N = 15 }`), protecting the 20–35 slot Bag and keeping
  `ProfileStore` JSON compact (`docs/security-and-performance.md`).
- **Primary-slot inheritance**: Recipes stay simple (2–3 material slots). Only the material
  placed in **Slot 1 (Primary Slot)** transfers its attribute values to the crafted weapon
  or armor piece; supporting slots contribute quantity only.
- **Rare craft-time trait**: Crafting a weapon or armor piece rolls a chance for **1 rare
  bonus trait** (scaling up in deeper Area rings). Like dinosaur shinies/mutations, this RNG
  roll can **never** be bought or accelerated with Robux or `Gold`
  (`docs/economy-and-monetization.md`).

### Attribute effects (Weapon vs. Armor)

| Internal Key | Primary Weapon Effect | Primary Armor (`Head`/`Body`/`Shoes`) Effect | Best Sources |
|---|---|---|---|
| `Durability` | Increases weapon durability / wear life | Grants bonus Max HP and armor durability | Spine / shell materials (Area 2+) |
| `Hardness` | Increases Base Damage (ATK) | Increases Defense (DEF) damage reduction | Dense bone, stone ore, obsidian |
| `Flexibility` | Faster Attack Speed and lower swing stamina cost | Bonus Move Speed and lower sprint stamina cost | Fiber, supple hide, rib bones |
| `Sharpness` | Increases Crit Chance and Armor Penetration | Light damage-reflection (*Thorns*) effect | Predator teeth, Raptor claws, horns |

> **Open tuning item**: Exact numeric formulas converting `Index` tier and attribute levels
> into weapon/armor stats will be locked during Vertical Slice v1 prototyping
> (`docs/development-phase.md`).

## Durability and repair (active in v1)

- Gear experiences **wear over time** (e.g., `100/100`) as it is used in combat and
  gathering, creating a natural `P-Stone` and material economy sink
  (`docs/economy-and-monetization.md`) and making the `Durability` attribute meaningful
  from Vertical Slice v1.
- **Breaks permanently at `0`**: If an item's durability reaches `0/100`, it is **destroyed
  (trash)** and removed from the player's inventory/equip slot.
- **Repairable while `> 0` (no permanent max-durability decay)**: Players can repair worn
  gear using `P-Stone` (and/or basic materials) anytime before it reaches `0`. Unlike
  XDLands, repairing **never permanently reduces an item's maximum durability**.

## Encyclopedia and reverse recipe lookup

- Inside the in-game **Encyclopedia / Dinodex**, players can click any discovered material
  (e.g., `Bone (Index 2)`) to immediately list every weapon and armor recipe that uses it,
  filterable by Level and Index tier.
- Eliminates external wiki dependency for mobile and younger players.
