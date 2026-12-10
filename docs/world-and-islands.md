# World architecture, islands, travel, and danger rings

Two-place world layout, the 8+1 island roster, the Dock Teleport travel pivot, island
borders, and concentric `Area 1–5` danger rings.

## Two-place world architecture

Primal Dawn splits gameplay across two Roblox places:

- **Place B — Adventure World (Start Place, max 15 players/server)**:
  - Set as the **Start Place** so Roblox's native *Join Friend* / `FollowUserId` works out of
    the box and new players land directly on Starter Beach with zero extra loading screens
    (`docs/growth-and-retention.md`).
  - Runs with `StreamingEnabled` active so rich 8,000–12,000-object islands stream smoothly
    across 6–16 GB RAM mobile and PC devices (`docs/security-and-performance.md`).
- **Place A — Private Ranch Island (Sub-Place)**:
  - Kid-friendly, combat-free, PvP-free personal sanctuary accessed from island docks once
    unlocked (`docs/private-ranch.md`).

## Adventure World island roster (8+1 islands)

Islands are separated by role into **PvE Leveling Islands** (safe progression, leveling,
taming, and Dinodex completion) and **Lawless Islands (`LawlessPvPE`)** (high-risk PvP +
PvE, Cargo Extraction, Supply Drops, and the long-term foundation for Guild War; see
`docs/pvp-and-zones.md`).

| Island ID | Name | Level | Zone Type | Unlock Gate (Level / Index) | Featured Dinosaurs | Signature Resources | Biome Hazards |
|---|---|---|---|---|---|---|---|
| `01_Starter` | Starter Beach | 1–5 | `PvE` (Safe) | Unlocked at start (`Index 1`) | Compy, Dodo, small Parasaur | Wood, stone, fiber, berries | Safe (tutorial + v2 Trade hub) |
| `02_FernForest` | Fern Forest | 5–12 | `PvE` (Safe) | Level / Index milestone (Tier 1) | Raptor, Stegosaurus, Parasaur | Hide, bone, resin | Pack Raptors (PvP-free) |
| `03_MistSwamp` | Mist Swamp | 12–20 | `PvE` or `LawlessPvPE`* | Level >= 12 / Index milestone (Tier 2) | Dilophosaurus, Sarcosuchus, Baryonyx | Mushrooms, mud, venom | Dense fog, poison pools |
| `04_RedCanyon` | Red Canyon | 20–30 | `PvE` or `LawlessPvPE`* | Level / Index milestone (Tier 2) | Pteranodon (flyer), Carnotaurus, Pachy | Copper, iron, Ptero eggs | Cliffs, sandstorms |
| `05_AshVolcano` | Ash Volcano | 30–40 | `LawlessPvPE` | Level / Index milestone (Tier 3) | T-Rex, Ankylosaurus, Allosaurus | Obsidian, sulfur | Lava, ash fall |
| `06_BlueGlacier` | Blue Glacier | 40–50 | `PvE` or `LawlessPvPE`* | Level / Index milestone (Tier 3) | Mammoth, Therizinosaurus, Yutyrannus | Ice crystal, fur | Freezing cold (requires Fur armor) |
| `07_CoralAtoll` | Coral Atoll | 50+ | `LawlessPvPE` | Level / Index milestone (Tier 4) | Spinosaurus, Plesiosaurus, Mosasaurus (boss) | Pearls, coral | Aquatic zones & marine dinos |
| `08_SkullRaid` | Skull Island | 50+ | `CoopRaidNoPvP` | Level / Index milestone (Tier 4) | Giganotosaurus (raid boss) | Boss core | Weekly co-op raid arena |
| `99_EventIsle` | Event Isle | All | `PvE` (Safe) | Event Ferry (no gate) | Limited seasonal dinos | Event Tokens | Active only during seasonal events |

> **\*Provisional PvE vs. Lawless island split**: Islands 1–2 are locked as `PvE`
> starter/leveling islands, and dedicated **Lawless (`LawlessPvPE`)** islands separate
> PvP&E + extraction + future Guild War from PvE leveling (`docs/pvp-and-zones.md`). Exact
> per-island PvE vs. Lawless assignment for mid-tier islands (3–6) will be finalized with
> build scope.
>
> **Deprecated `BoatTier` progression gate**: Earlier drafts gated islands by crafting
> physical boats (`BoatTier 0–4`). Following the Dock Teleport pivot, islands unlock via
> **Level & Index milestones** (`UnlockedIslands[id] = { Unlocked, MaxIndex }`). Boat/vessel
> models are retained purely as cosmetic visuals for the local client travel animation.

### Standard island template and exceptions

Every standard adventure island includes:
- A landing **Dock** — the **sole teleport entry/exit point** for the island (hosts the Dock
  Teleport Menu board; `Safe` on `PvE` islands, open PvP with 5-second Spawn Protection on
  `LawlessPvPE` islands; see `docs/pvp-and-zones.md`)
- A **Campfire** (island respawn checkpoint)
- 1 **NPC Outpost** (island quests + basic shop)
- 3–5 **Wild Dino Spawn Zones**
- Respawning **Resource Nodes**
- 1 **Mini-Boss** (30-minute respawn) and **Loot Chests**

> **Removed: separate inland Teleport Stones (`Batu Teleport`)**: Earlier drafts placed a
> separate inland Teleport Stone on every island. This was removed so the **Dock** is the
> single, unambiguous teleport point for entering and leaving every island (also preserving
> extraction tension when returning from inner Area rings to the Dock).

Exceptions:
- `01_Starter`: no aggressive mini-boss.
- `08_SkullRaid`: dedicated co-op boss raid arena (`CoopRaidNoPvP`).
- `99_EventIsle`: open to all players during seasonal events without tier gates.

### Safe-island Dock Kiosks (technical default)

PvE safe-island docks (`01_Starter` and `02_FernForest`) provide a quick **Stable & Bank
Kiosk** UI so players can swap their `ActiveDino`, check knocked-out dinosaur recovery
timers, claim hatched eggs, and deposit or withdraw Bank items without sitting through a
cross-place loading screen to visit Place A.

## Dock Teleport travel and island borders (owner-locked pivot)

### Replaced: manual boat sailing and open piranha sea

The earliest concept used drivable physics boats across an open piranha-infested ocean. That
design was **replaced** because continuous ocean physics and cross-water streaming inflate
mobile CPU/RAM load and create severe boat-fling, clipping, and speed-exploit surfaces.

### Adopted: Dock Menu + local transition animation + island borders

- **Dock Menu Board (single teleport point)**: Every island has one Dock connected to the
  island selection menu. Locked islands display their lock icon and Level/Index unlock
  requirements clearly and cannot be selected.
- **Client transition + server validation**:
  1. Player selects an unlocked destination at the Dock Menu.
  2. Client plays a lightweight local sailing/travel transition animation (~2–3 seconds).
  3. Server validates `UnlockedIslands` against the player's profile (zero trust in client
     input), holds the character, calls `player:RequestStreamAroundAsync(targetPos, timeout)`,
     and moves the player to the destination dock via `PivotTo` (intra-Place B) or
     `TeleportAsync` (Place B ↔ Place A).
- **Island borders**: Every island is enclosed by a physical/visual border wall so servers
  and clients never simulate open-ocean boat traversal (~60% reduction in server physics load
  and exploit surface compared to open-ocean boat physics) and players cannot walk, swim, or
  fly between islands outside the Dock teleport system.

## Concentric danger rings (`Area 1–5 = Index 1–5`)

Adapted from *XDLands*, *ARK: Survival Evolved*, *Monster Hunter*, and *Tinkers' Construct*,
each adventure island (including `PvE` islands, where PvP simply remains disabled) is
structured into five concentric risk-reward zones moving from the outer coast toward the
island's interior core:

- **Area 1 (Index 1 — Outer Ring)**:
  - Entry-level hazard for that island.
  - Wild dinosaurs use basic attack patterns (`Attack 1 & 2`).
  - Resource nodes drop Index 1 tier material attributes.
- **Area 2–5 (Index 2–5 — Deeper Toward the Core)**:
  - Wild dinosaur levels and HP/ATK multipliers (`IndexScaling[1..5]`) scale upward per ring.
  - Dinosaurs unlock expanded combat movesets (`Attack 1–4`, e.g., Stegosaurus tail sweeps
    and heavy attacks).
  - Resource nodes yield higher attribute tiers and higher odds of rare material traits.
- **Cargo Extraction (Lawless PvP&E Islands, v1.5+)**:
  - High-risk loot gathered deep inside Lawless PvP&E islands is extracted back out through
    designated extraction gates or the island dock (a streamlined take on XDLands' Courier
    Hole). See `docs/pvp-and-zones.md` for Lawless extraction rules.

### Provisional `IndexScaling[1..5]` baseline

Draft scaling multipliers and moveset escalation (illustrated with Stegosaurus,
`BaseHP = 4000`, `BaseATK = 80`, `BaseMaxLv = 30`) used as a starting tuning reference:

| Area / Index | HP Multiplier | ATK Multiplier | `MaxLvBonus` | Moveset Scope | Example (Stego) |
|---|---|---|---|---|---|
| **Area 1 (`Index 1`)** | `1.00×` | `1.00×` | `+15` | `Attack 1–2` (`TailSwipe_1`, `Stomp_2`) | 4,000 HP · 80 ATK |
| **Area 2 (`Index 2`)** | `1.50×` | `1.50×` | `+30` | `Attack 1–4` (`+ SpikeVolley_3`, `Charge_4`) | 6,000 HP · 120 ATK |
| **Area 3 (`Index 3`)** | `2.10×` | `2.00×` | `+50` | `Attack 1–4` | 8,400 HP · 160 ATK |
| **Area 4 (`Index 4`)** | `2.80×` | `2.60×` | `+75` | `Attack 1–4` | 11,200 HP · 208 ATK |
| **Area 5 (`Index 5`)** | `3.60×` | `3.30×` | `+100` | `Attack 1–4` (highest rare trait odds) | 14,400 HP · 264 ATK |

> **Provisional tuning note**: Exact numeric multipliers and per-ring rare trait odds remain
> open for playtest tuning during Vertical Slice v1 (`docs/development-phase.md`).
