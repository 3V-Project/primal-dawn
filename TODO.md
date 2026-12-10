# Primal Dawn — Vertical Slice v1 Walkthrough & TODO

Sequential execution roadmap (**M0 → M7**) for **Vertical Slice v1** (`docs/development-phase.md`).
Each milestone produces a playable, testable build in Roblox Studio and integrates **Luau
Engineering**, **Forma + Blender 3D & Animation**, and **VFX & Audio** without violating the
project invariants in `AGENTS.md`.

> **Deferred on purpose (do not build in v1)**: Place A Private Ranch, offline Egg Breeding,
> Islands 4–8 + Event Isle, Cargo Extraction, Live "Admin Abuse" Events, Weather Mutations,
> `Gold` top-up shop, Player Trading, and Guild War (`docs/development-phase.md`).

---

## Pre-Code Design Locks (Resolve During M0 / M3–M6)

- [ ] **Toolchain lock**: Confirm Rojo project workflow (`rojo`, `selene`, `stylua`, `wally` / vendored `ProfileStore`).
- [ ] **v1 numeric formulas (`docs/combat-and-gear.md`)**: Lock `IndexScaling[1..5]` numbers, `SpeciesMaxLvCap` for the 5 v1 species, 4-attribute (`Durability`, `Hardness`, `Flexibility`, `Sharpness`) → stat conversion formulas, and `P-Stone` repair cost curve.
- [ ] **PvP small-stack edge case (`docs/pvp-and-zones.md`)**: Finalize owner call on `1 <= N <= 3` stack drops under `math.floor(N * 0.3)` before M6 sign-off.

---

## M0 — Repository Skeleton & Rojo Toolchain

- [ ] **Rojo & tools**: Initialize `default.project.json`, `selene.toml`, `stylua.toml`, `.gitignore`, and `ProfileStore` dependency.
- [ ] **Directory layout (`docs/technical-architecture.md`)**: Create `src/server/Services`, `src/client`, `src/shared` (`InventoryUtil`, `StatFormula`, `ZoneUtil`, `SchemaMigrator`), and `src/config` (`Items`, `Dinos`, `Islands`, `Quests`, `Sounds`).
- [ ] **Nested `AGENTS.md`**: Add brief area rules once `src/` folders exist (`AGENTS.md`).
- [ ] **3D pipeline convention**: Set up external asset source folder structure (non-synced `.forma` / `.blend` / `.glb` working files → exported `.fbx`/`.glb` imported into `ReplicatedStorage.Assets`) with uniform scale (`units("m")` in Forma → Blender → Roblox stud calibration) and Classic R6 mannequin reference rig.
- **Definition of Done**: `rojo build` succeeds cleanly, `selene` reports zero warnings, and an empty Place B boots in Roblox Studio.

---

## M1 — Data Foundation, StateMutex & Classic R6 Vitals

- [ ] **`DataService`**: Implement `ProfileStore` session locking (`StartSessionAsync`, `Reconcile`, sequential `SchemaVersion = 1` migrator stub, `EndSession` on leave) with trimmed v1 `ProfileTemplate` (`PStone`, `Equip`, `Bag`, `Bank`, `Dinos`, `ActiveDino`, `UnlockedIslands`, `Dex`, `Pity`, `PvP`, `ProcessedReceipts`).
- [ ] **`StateMutex` & rate limiter (`docs/security-and-performance.md`)**: Enforce per-player state (`Idle | Trading | Teleporting | Dead`) and `0.3s` per-remote rate limiting.
- [ ] **`PolicyServiceWrapper`**: Cache join-time `GetPolicyInfoForPlayerAsync(player)` flags for the session.
- [ ] **Classic R6 & player vitals**: Force **Classic R6** character rig on spawn; implement server-authoritative `HP` and `Stamina` (sprint & action drain/regen) plus clean basic HUD bars.
- **Definition of Done**: Joining/leaving saves and reloads `ProfileStore` data reliably with zero session-lock leaks; R6 avatar spawns with working server-validated sprint stamina.

---

## M2 — Island Architecture, Concentric Rings & Dock Travel

- [ ] **3D Islands (Forma + Blender → Studio, `8k–12k` objects/island budget)**:
  - [ ] `01_Starter` (Starter Beach — `PvE`, Lv 1–5 outer coast + concentric `Area 1–5` rings)
  - [ ] `02_FernForest` (Fern Forest — `PvE`, Lv 5–12 + concentric `Area 1–5` rings)
  - [ ] `03_MistSwamp` (Mist Swamp — `LawlessPvPE`, Lv 12–20 + atmospheric fog + concentric `Area 1–5` rings)
  - [ ] Author shared landmarks in Forma + Blender: **Dock** (`Atomic`/`Persistent`, `< 100` parts/meshes), **Campfire**, **NPC Outpost**, **Dock Kiosk**, and perimeter **BorderWall** (`ModelStreamingMode = Default` on island geometry, `RenderFidelity = Automatic`, `ShadowMap`/`Future` + `Atmosphere`).
- [ ] **`ZoneService`**: Resolve player `ZoneType` (`PvE` vs `LawlessPvPE`) and `Area 1–5` (`Index 1–5`) ring position; enforce perimeter border clamping.
- [ ] **`DockTravelService`**: Server-validated Dock Menu travel checking `UnlockedIslands` (Level/Index milestones), holding character, calling `player:RequestStreamAroundAsync(targetPos, timeout)`, and `PivotTo` arrival paired with a 2–3s client travel vessel transition.
- **Definition of Done**: Player can unlock and travel between all 3 island docks smoothly with `StreamingEnabled` active (`15` players/server cap configured) and cannot bypass island borders.

---

## M3 — Gathering, `(Id, IndexTier)` Inventory, 4-Attribute Crafting & Durability

- [ ] **3D Gear & Nodes (Forma + Blender `MeshPart`s)**:
  - [ ] Resource nodes: wood/flora, stone/ore, resin/mushroom nodes + broke/respawn states.
  - [ ] v1 Weapons & Tools: `Wooden Club`, `Stone Spear`, `Bow`, `Bone Sword`, `Crossbow`, `Axe`, `Pickaxe`, `Dino Whistle`, `Spyglass`.
  - [ ] v1 3-slot R6 Armor (`Head`, `Body`, `Shoes`): `Fiber`, `Hide`, `Bone` sets (`CollisionFidelity = Box`, `Massless = true`, `CanCollide = false`, `CanTouch = false`, `CanQuery = false`, auto-hiding conflicting Roblox avatar accessories).
  - [ ] R6 combat/tool animations: idle, equip, melee swing, bow/crossbow draw & fire, chop/mine.
- [ ] **`ResourceService` & `InventoryService`**: `task.delay` node respawns; 20-slot Bag stacking raw materials strictly by `(Id, IndexTier)`; synchronous 1-tick mutations; Safe-island Dock **Bank & Stable Kiosk** (`01_Starter`, `02_FernForest`).
- [ ] **Crafting & Gear Durability (`docs/combat-and-gear.md`)**:
  - [ ] 2–3 slot crafting bench where **Slot 1 (Primary Slot)** transfers `Durability`, `Hardness`, `Flexibility`, and `Sharpness` + rare craft-time trait roll.
  - [ ] Active **Wear & Repair**: Gear degrades with combat/gathering use (`Wear.Cur / Wear.Max`), **breaks permanently (destroyed/trash) at `0`**, and can be **repaired with `P-Stone` anytime while `> 0`** without max-durability loss.
- [ ] **VFX & Audio**: Harvest chip bursts, `< 15%` durability warning crack VFX + SFX cue, and `0/100` **Gear Shatter** VFX + SFX (`docs/vfx-and-audio.md`).
- **Definition of Done**: Full gather → stack by `(Id, Index)` → craft weapon & 3-piece R6 armor (with set bonus) → wear down → repair with `P-Stone` or shatter at `0` loop works with zero item-duplication edges.

---

## M4 — Humanoid-Free Dinosaur Simulation & Server-Authoritative Combat

- [ ] **3D Dinosaurs & Skinned Bone Animations (Blender, `2,000–6,000 tris`, `25–40 bones`, zero `Humanoid`)**:
  - [ ] Stylized chunky-planar Roblox beast models (clean natural silhouettes, zero fantasy clutter) for the 5 v1 species: `Dodo`, `Compy`, `Raptor` (mount), `Stegosaurus` (`Attack 1–4` moveset), and `Sarcosuchus` (coastal/swamp).
  - [ ] Animations per species via `AnimationController` + `Animator`: idle, walk/run (or swim), hit flinch, `Attack 1–2` (`+ Attack 3–4` for Area 2–5 scaling), Torpor collapse & unconscious loop, eat/tame.
- [ ] **`DinoSimService`**: Pure Luau state-table AI supporting **90–120 active wild dinosaurs/server**, sleeping beyond **450 studs**, ticking at **0.15–0.25s**, scaling stats/movesets by `IndexScaling[1..5]` + `StatRoll (0.8x–1.5x)`, broadcasting `UnreliableRemoteEvent` snapshots at **8–10 Hz**.
- [ ] **`ClientDinoRenderer`**: Object-pooled Skinned `MeshPart` + `Bone` rigs with smooth snapshot interpolation, rendering/animating within **<= 400 studs** + camera frustum culling (pausing `Animator` tracks out of range), plus overhead info tags (species, Index, StatRoll, gender) & Spyglass inspection.
- [ ] **`CombatService` + Combat VFX/SFX**: Server-owned distance/angle/LOS/cooldown/stamina validation, damage & Torpor calculation, kill XP & loot drops; client swing trails, hitstop, soft aim-assist for mobile bows/crossbows, and **0.4–0.6s heavy-attack telegraph roar** before `Attack 3–4`.
- **Definition of Done**: 90–120 active wild dinosaurs run smoothly at 60 FPS on 6–16 GB RAM devices with zero `Humanoid` instances; Area 2–5 dinosaurs escalate to `Attack 1–4` cleanly.

---

## M5 — ARK-Style Taming, Mounts, Saddle Storage & Watchdog

- [ ] **`TameService` (`docs/dinosaurs-and-taming.md`)**:
  - [ ] Passive berry taming for starter species (`Compy`, `Dodo`) achievable within the first 4 minutes.
  - [ ] Knockout / Torpor taming (`Wooden Club`, Tranq Arrows) + Kibble/food + Narcotics maintenance (20–90s) + **2-minute Tame Ownership Lock**.
  - [ ] `TameEfficiency` (`0–100%`) & bounded `FinalLv` formula + **1:500 Shiny roll** with visible **Pity Counter**.
- [ ] **`PetService` & 3D Saddles**:
  - [ ] UUID single-location invariant (`"Stable"` vs `"Active"`), max **1 `ActiveDino`** deployed via Dino Whistle, zero permadeath (`RecoverAt = os.time() + 3..5 min`), Safe-island Dock Kiosk swapping, and welded stylized-blocky Saddle `MeshPart` + storage slots.
- [ ] **`ClientMountController` & Kinematic Watchdog**:
  - [ ] Rider posture animation + cross-platform movement reading `Player.Character.Humanoid.MoveDirection` + mobile skill buttons.
  - [ ] Server **2–4 Hz Kinematic Watchdog** (`<= MaxSpeed * 1.25`, altitude & border clamp, rubber-band `PivotTo` on violation) + separated player/mount `CollisionGroup`s.
- [ ] **VFX & Audio**: Torpor dizzy/`Zzz` head loop, tame completion burst & stinger, Shiny aura particles (zero `Highlight`).
- **Definition of Done**: Player passive-tames a Compy on `01_Starter`, torpor-tames and rides a saddled Raptor on `02_FernForest`, recovers knocked-out mounts at the Dock Kiosk, and speed/fly exploits rubber-band reliably.

---

## M6 — `LawlessPvPE` Loop (`03_MistSwamp`)

- [ ] **Entry & engagement rules (`docs/pvp-and-zones.md`)**: Enforce **Level >= 12** gate to enter `03_MistSwamp`, **no Safe Zone on the Lawless Dock**, and `<= 8` level-gap guard for non-Bounty PvP.
- [ ] **5-second Spawn Protection**: Start 5-second PvP invulnerability **after** `RequestStreamAroundAsync` completes on dock arrival (or Campfire respawn), cancel immediately if the protected player attacks, and display clear shield VFX/pooled `Highlight` (`<= 31` global cap) + arrival danger stinger.
- [ ] **30% per-stack drop & Combat-Log guard**:
  - [ ] Drop `math.floor(N * 0.3)` per stack from Bag and Saddle on valid PvP death (keeping equipped `Weapon`, `Tool`, `Head`, `Body`, `Shoes` and Bank 100% safe).
  - [ ] Track `LastCombatTime` (`10s` window): block Bank/Kiosk/Craft/Teleport during combat and auto-apply the 30% drop on `PlayerRemoving` before `ProfileStore` flushes.
  - [ ] Enforce **45-minute** `(killerUserId, victimUserId)` cooldown for `PvPTokens` / Bounty.
- **Definition of Done**: Multi-player test verifies dock arrival protection, 100% equipped-gear protection, 30% Bag/Saddle stack drops, and disconnect-during-combat penalty with zero item duplication.

---

## M7 — Onboarding Hook, Encyclopedia, EN+ID Localization & Soft-Launch Gate

- [ ] **60-Second Hook & Quest Compass (`docs/growth-and-retention.md`)**: Direct spawn on `01_Starter` with starter tools, single active quest compass, and guided first-15-minute onboarding quests; +10% XP & `P-Stone` friend social multiplier.
- [ ] **Encyclopedia / Dinodex & Reverse Recipe Lookup**: Species tracking (`seen` / `owned`), visible Shiny Pity Counter, and clickable material → craftable weapon/armor reverse lookup filtered by Level & Index.
- [ ] **Audio polish & Settings**: Dynamic biome / `Area 5` / `LawlessPvPE` BGM crossfades (`BGM`, `SFX_World`, `SFX_UI` volume sliders) + **Reduce VFX** toggle.
- [ ] **EN + ID Localization**: Localize all player-facing UI copy (English + Indonesian) while keeping all internal code/save keys in English.
- [ ] **Operational Telemetry & QA Gate (`docs/security-and-performance.md`)**: Instrument `Stats:GetTotalMemoryUsageMb()`, FPS (segmented by `TouchEnabled`), `ProfileStore` lock latency, and failed teleports; run full 15-player + 120-dino soak test across mobile and PC devices before soft launch.
- **Definition of Done**: New player completes first kill + Compy tame in `< 4 minutes`, transitions across all 3 islands without errors, EN/ID UI switches cleanly, and soak-test FPS/memory & anti-dupe invariants pass 100%.
