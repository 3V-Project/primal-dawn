# Development phase and roadmap

Current project phase, phased build roadmap (Vertical Slice v1 → v1.5 → v2 / Long-Term),
and open design decisions to resolve before implementation locks down.

## Current status

- **Stage**: **Pre-production / design refinement** (no playable Roblox codebase or live
  player data yet).
- **Schema & layout fluidity**: Because implementation has not started, the Roblox Studio
  folder hierarchy, service boundaries, and `ProfileStore` schema in
  `docs/technical-architecture.md` are **provisional** and will be adjusted to match the
  final Vertical Slice v1 scope.
- **Superseded draft mechanics (do not re-introduce)**:
  - Manual physics boat sailing and open piranha sea (replaced by Dock Teleport Menu + local
    transition animation + island borders; `docs/world-and-islands.md`).
  - Separate inland Teleport Stones (`Batu Teleport`) — the **Dock** itself is the sole
    island teleport entry/exit point.
  - Legacy `BoatTier` progression gates (replaced by `UnlockedIslands` Level/Index gates;
    vessel models are cosmetic only).
  - One-thumb rodeo taming minigame (replaced by ARK-style Passive & Torpor + Tame
    Efficiency taming; `docs/dinosaurs-and-taming.md`).
  - `PEDAL` mount controls (replaced by `Humanoid.MoveDirection`).
  - Raw `Part`-only + `Motor6D` 2–3 GB RAM constraint (superseded by Forma + Blender
    stylized-blocky `MeshPart` + Skinned `Bone` `AnimationController` rigs for 6–16 GB RAM
    devices; `docs/game-identity.md`).
  - Heavy XDLands micro-management: 33 islands, 500 materials, 3,200 SP skill tree,
    Fatigue/Thirst/Dirt meters, and permanent max-durability loss on repair
    (`docs/game-identity.md`).

## Phased roadmap

| Phase | Primary Goal | Scope | Status |
|---|---|---|---|
| **Phase 1: Vertical Slice v1** | Prove the core loop (gather → craft with 4 material attributes → durability/repair → tame with Tame Eff → mount → dock teleport → shiny pity) runs smoothly on modern 6–16 GB RAM mobile and PC devices (max 15 players/server), validating the 60-second hook and Day-1 retention without bloat. | • Place B (15-player cap, `StreamingEnabled`, Classic R6, Player HP + Stamina)<br>• Starter PvE leveling islands (`01_Starter`, `02_FernForest`) + first Lawless PvP&E island (`03_MistSwamp`) built with Forma + Blender stylized-blocky `MeshPart`s (8k–12k budget/island), borders, & concentric `Area 1–5` (`Index 1–5`) rings<br>• 5 stylized-blocky Skinned `MeshPart` + `Bone` dinosaurs (`Dodo`, `Compy`, `Raptor` mount, `Stegosaurus` Attack 1–4, `Sarcosuchus`) simulated without `Humanoid` (`AnimationController`, 90–120 cap, 8–10 Hz snapshots, <= 400-stud culling) + Tame Eff + `StatRoll`<br>• Dock Teleport Menu (sole teleport point) + client local travel animation + Level/Index unlocks<br>• Forma + Blender weapons & 3-slot R6 armor (`Head`/`Body`/`Shoes`) with 4 English-keyed material attributes (`Durability`, `Hardness`, `Flexibility`, `Sharpness`), active **Gear Durability & Repair** (breaks permanently at `0/100`, repairable while `> 0`), `(Id, IndexTier)` stacking, primary-slot inheritance, & Safe-island Dock Stable/Bank Kiosk<br>• Client-pooled VFX & `SoundGroup` audio (`docs/vfx-and-audio.md`)<br>• `LawlessPvPE` rules (Level >= 12, no Dock Safe Zone, 5-second Spawn Protection, 30% per-stack drop, combat-log guard), in-game currency (`P-Stone`), Encyclopedia/Dinodex with reverse recipe lookup, Shiny + Pity Counter, and `ProfileStore` persistence<br>• EN + ID UI localization for soft launch | Planned |
| **Phase 2: Social & Live-Ops Expansion (v1.5)** | Strengthen Day-1/Day-7 retention, establish long-term economy sinks, and drive concurrent player spikes. | • Place A Private Ranch (all 7 zones: Free-Roam Pen, offline Breeding Eggs, Grid Decorator cap 400/1,000, Fishing/Garden, Dinodex Museum)<br>• Islands 4–5 (`04_RedCanyon` + storm-bounded Pteranodon flying, `05_AshVolcano`) + Cargo Extraction on Lawless islands<br>• Live "Admin Abuse" Events (`MemoryStoreService` + `MessagingService` ping + RBAC + AuditLog)<br>• Global Weather Mutations, Daily Quests / Login Streak, top-up `Gold` (strictly non-RNG), and non-P2W convenience Gamepasses | Planned |
| **Phase 3: Endgame, Economy & Guild War (v2+)** | Complete the world roster, player economy, and competitive guild endgame. | • Islands 6–8 + Event Isle (`06_BlueGlacier`, `07_CoralAtoll` + marine dinos, `08_SkullRaid` Giganotosaurus co-op raid, `99_EventIsle`)<br>• Player Trading (2-Phase Escrow Receipt + `PolicyService` `IsPaidItemTradingAllowed` check + UUID audit)<br>• **Guild War** on dedicated `LawlessPvPE` islands (`docs/pvp-and-zones.md`)<br>• PvP Bounty Leaderboard & seasonal Dinodex goals | Planned |

## Open decisions to finalize before coding

These items remain intentionally open until Vertical Slice v1 scoping is locked:

1. **Final mid-tier PvE vs. Lawless island map**: Lock which specific islands beyond
   `01_Starter` and `02_FernForest` (PvE) are assigned `PvE` leveling vs. `LawlessPvPE` for
   v1 and v1.5 (`docs/world-and-islands.md`).
2. **Exact balancing and crafting formulas**: Tune the provisional `IndexScaling[1..5]`
   table, species `SpeciesMaxLvCap`, rare craft-trait odds, and numeric formulas mapping
   `Durability`/`Hardness`/`Flexibility`/`Sharpness` levels into weapon/armor stats
   (`docs/combat-and-gear.md`).
3. **Final Vertical Slice v1 Studio hierarchy and `ProfileStore` schema**: Trim and lock
   the provisional layout and profile keys in `docs/technical-architecture.md` to match the
   exact v1 feature set (and confirm Rojo / Studio project tooling).
4. **Private Ranch hosting topology (before Phase 2)**: Choose between Option 1 (shared
   6–8 player server with >= 1,500-stud plot separation — recommended technical default) and
   Option 2 (pure 1-player `ReserveServer` via `MemoryStoreService`)
   (`docs/private-ranch.md`).
5. **Final public Roblox experience title**: Confirm whether to launch as **Primal Dawn** or
   one of the SEO-safe alternatives in `docs/game-identity.md`.
6. **Small-stack PvP drop rule (`1 <= N <= 3`) & `LawlessPvPE` server topology**: Decide how
   stacks of 1–3 items behave under `math.floor(N * 0.3)` (`docs/pvp-and-zones.md`), and
   confirm whether `LawlessPvPE` islands stay unified inside Place B (15-player server) or
   move to a dedicated PvP matchmaking sub-place.
