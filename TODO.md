# Primal Dawn — Vertical Slice v1 Walkthrough & Master TODO

Test-first, asset-complete execution roadmap (**M0 → M8**) for **Vertical Slice v1**
(`docs/development-phase.md`). Development starts in a **Flat Greybox Testbed** with
**Base UI → R6 Character Animations → Starter Items & Basic Weapons → Basic Test Dinosaurs
→ Full UI Suite & Cutscene Bridge → Ferry & Complete 3D Modeling Pass → 3-Island Assembly &
`LawlessPvPE` → Polish & 15-Player Soak Gate**.

> **Deferred on purpose (do not build in v1)**: Place A Private Ranch, offline Egg Breeding,
> Islands 4–8 + Event Isle, Cargo Extraction, Live "Admin Abuse" Events, Weather Mutations,
> `Gold` top-up shop, Player Trading, and Guild War (`docs/development-phase.md`).

---

## Pre-Code Design Locks (Resolve During M0 / M3–M7)

- [ ] **Toolchain lock**: Confirm Rojo workflow (`rojo`, `selene`, `stylua`, `wally` / vendored `ProfileStore`).
- [ ] **Scale & export calibration**: Lock `1 unit` scale between **Forma** (`units("m")`), **Blender** (`Apply Scalings = FBX Unit Scale` or `roblox_gltf`, `Add Leaf Bones = off`), and **Roblox Studio** against a reference **Classic R6** rig + mount saddle height.
- [ ] **v1 numeric formulas (`docs/combat-and-gear.md`)**: Lock `IndexScaling[1..5]`, `SpeciesMaxLvCap` (5 v1 species), 4-attribute (`Durability`, `Hardness`, `Flexibility`, `Sharpness`) → stat conversion formulas, and `P-Stone` repair cost curve.
- [ ] **PvP small-stack edge case (`docs/pvp-and-zones.md`)**: Finalize owner call on `1 <= N <= 3` stack drops under `math.floor(N * 0.3)` before M7 sign-off.

---

## M0 — Rojo Toolchain, Data Foundation & Flat Greybox Testbed

- [ ] **Rojo & repository skeleton (`docs/technical-architecture.md`)**:
  - [ ] Initialize `default.project.json`, `selene.toml`, `stylua.toml`, `.gitignore`, and `ProfileStore`.
  - [ ] Create `src/server/Services`, `src/client` (`UIControllers`, `ClientDinoRenderer`, `ClientMountController`, `ClientVFXController`, `ClientAudioController`, `ClientCutsceneController`), `src/shared` (`InventoryUtil`, `StatFormula`, `ZoneUtil`, `SchemaMigrator`), and `src/config` (`Items`, `Dinos`, `Islands`, `Quests`, `Sounds`).
  - [ ] Add nested `AGENTS.md` files once `src/` directories exist (`AGENTS.md`).
- [ ] **`DataService`, `StateMutex` & `PolicyServiceWrapper` (`docs/security-and-performance.md`)**:
  - [ ] `ProfileStore` session lock (`StartSessionAsync`, `Reconcile`, `SchemaVersion = 1`, clean `EndSession`), `StateMutex` (`Idle | Trading | Teleporting | Dead`), `0.3s` per-remote rate limiter, and join-time `PolicyService` cache.
- [ ] **Flat Greybox Testbed Arena**:
  - [ ] Build a lightweight flat test arena in Studio with spawn pads for dummy resource nodes, weapon test dummies, a tame/mount paddock, and station triggers so M1–M5 can be tested immediately without waiting for full island maps.
- **Definition of Done**: `rojo build` + `selene` pass with zero errors; player joins the Testbed as Classic R6 with `ProfileStore` data saving/loading cleanly.

---

## M1 — Base UI Framework & Core HUD (`docs/ui-and-ux.md`)

Build the foundational *Fisch*-inspired clean UI shell first so every subsequent character,
item, weapon, and dino test has live visual controls and feedback:

- [ ] **UI Framework & Theme Tokens**:
  - [ ] `ScreenGui` root manager (`ResetOnSpawn = false`, `CoreUISafeInsets`, resolution-calibrated `UIScale`, `>= 48×48 px` mobile tap targets, single active modal mutex, EN/ID localization lookup helper).
  - [ ] Clean style tokens: warm muted high-contrast palette, consistent `UICorner` (`12–16px`), crisp `1.5–2px` `UIStroke`, `UIPadding`, `UIListLayout`/`UIGridLayout` (`AutomaticCanvasSize = Y`), event-driven signal updates (zero `Heartbeat` polling), and `TweenService` (`Quad Out ~0.2s` cancelling stale tweens and honoring `ReducedMotionEnabled`).
- [ ] **Core HUD (Always-On)**:
  - [ ] **Player Vitals Cluster**: Server-authoritative `HP` bar, `Stamina` bar (with low-stamina flash), `Level + XP` bar, and live `P-Stone` (`PStone`) counter.
  - [ ] **Zone & Danger Ring Pill**: Current island name, `Area 1–5 (Index 1–5)` badge, `SAFE PvE` vs `LAWLESS PvP&E` indicator, plus placeholders for **5s Spawn Protection** & **10s Combat Tag** timers.
  - [ ] **Quick Hotbar (5–6 slots) + Mini Armor Strip**: Slot selection (`1–6` PC / tap mobile) with per-item mini **Durability bar** (`green → amber → flashing red < 15%`).
  - [ ] **`ActiveDino` Mini-Widget**: Portrait, Dino HP bar, quick *Whistle Call/Recall*, *Saddle*, and `RecoverAt` cooldown timer slot.
  - [ ] **Mobile Touch Action Cluster (`TouchEnabled`)**: Attack/Use, Sprint, Aim/Secondary (soft aim-assist reticle), and contextual Mount Skill / Dismount buttons.
  - [ ] **Custom `ProximityPrompt` & Toast/Floating Numbers**: Styled interaction prompt, pickup toast feed (`+Item (Index X)`), and floating Damage / Crit / Torpor numbers.
- **Definition of Done**: Core HUD scales cleanly on 16:9 PC and 19.5:9 mobile screens in Studio Device Emulator; sprint drains/regens server stamina live on the HUD.

---

## M2 — Classic R6 Character Rig & Complete Player Animations

Lock player feel and all R6 animations before plugging in weapons and mounts:

- [ ] **Classic R6 Enforcement & Attachment Rig**:
  - [ ] Force **Classic R6** avatar on spawn (`Game Settings` + server guard), setup standard `WeldConstraint` attachment sockets for right-hand `Weapon`/`Tool` and 3-slot Armor (`Head`, `Body`, `Shoes`), and auto-hide conflicting Roblox avatar accessories.
- [ ] **Animation Standards (Blender → Roblox)**:
  - [ ] Author pose-to-pose (`CONSTANT` blocking → Graph Editor `BEZIER` curves with snappy post-anticipation slopes & moving holds/follow-through), **zero bone scale animation**, **1 clip per `.fbx`**, matching first/last loop frames (bake `CYCLES`).
  - [ ] Load exclusively via `Animator:LoadAnimation()` and **cache tracks** per character (`<= 64` track limit per `Animator`), layered by priority (`Core < Idle < Movement < Action..Action4`), firing VFX/SFX via `GetMarkerReachedSignal`.
- [ ] **R6 Locomotion & Core State Animations**:
  - [ ] `Idle`, `Walk`, `Sprint` (tied to stamina drain), `Jump`, `Fall / Land`, `Swim Idle` & `Swim Stroke`.
  - [ ] `Hit Flinch / Knockback`, `Death / Collapse`, and `Interact / Pickup / Feed Berry`.
- [ ] **R6 Tool & Weapon Combat Animations**:
  - [ ] Gathering: `Axe Chop` & `Pickaxe Mine` swings.
  - [ ] Melee: `Club Overhead Slam` (Torpor blunt feel), `Spear Thrust`, `Sword 2-Hit / 3-Hit Combo`.
  - [ ] Ranged: `Bow Draw → Aim Hold → Release` and `Crossbow Aim → Fire → Reload`.
  - [ ] Utility: `Spyglass Hold/Inspect` and `Dino Whistle Blow`.
- [ ] **R6 Dinosaur Riding Poses**:
  - [ ] `Ride_MediumSaddle` (straddle posture for fast runners like `Raptor` / `Sarcosuchus`) + `Ride_LargeSaddle` (wide saddle posture for heavy mounts like `Stegosaurus`).
- **Definition of Done**: All R6 locomotion, tool, melee, ranged, and saddle animations trigger, blend, and fire marker events smoothly on PC and mobile controls in the Testbed.

---

## M3 — Starter Items, Basic Weapons/Tools & Starter 3-Slot Armor

Build the early-game item catalog, basic weapons, and crafting/durability loop for hands-on
combat and gathering tests:

- [ ] **Starter Item Catalog (`src/config/Items.lua`)**:
  - [ ] **Starter Raw Materials** (stacking strictly by `(Id, IndexTier)`): `Wood`, `Stone`, `Fiber`, `Berries`, `RawMeat`, `Hide`, `Bone`, `Resin`.
  - [ ] **Starter Consumables & Ammo**: `SedativeHerb / Narcotic`, `StarterKibble`, `WoodenArrow`, `TranqArrow`.
- [ ] **Basic 3D Weapons, Tools & Starter Armor (Forma → `.glb` → Blender → `MeshPart`)**:
  - [ ] **Starter Tools**: `Axe`, `Pickaxe`, `Dino Whistle`, `Spyglass` (+ `Berry / Meat / Kibble / Narcotic` hand-feed props).
  - [ ] **Basic Test Weapons**: `Wooden Club` (blunt Torpor), `Stone Spear` (early melee reach), `Bow` + `Quiver` + `Arrow / TranqArrow` projectiles (with mobile soft aim-assist).
  - [ ] **Starter 3-Slot R6 Armor**: `Fiber` Armor Set (`Fiber_Head`, `Fiber_Body`, `Fiber_Shoes`, weighted 100% rigid + 3-piece set bonus; `CollisionFidelity = Box`, `Massless = true`, non-colliding).
  - [ ] **Basic Test Nodes**: 1 Tree node + 1 Stone node (intact + depleted stump `MeshPart`) for Testbed gathering.
- [ ] **Core Inventory, Crafting & Combat/Durability Services (`InventoryService`, `ResourceService`, `CombatService`)**:
  - [ ] 20-slot Bag (`(Id, IndexTier)` stacking, synchronous 1-tick mutations, `0.3s` rate limit).
  - [ ] Server-authoritative melee/ranged combat using filtered server **`Raycast` / `GetPartBoundsInBox`** (never `.Touched`) with distance/angle/LOS/stamina validation.
  - [ ] 2–3 slot crafting logic (**Slot 1 Primary** transfers `Durability`, `Hardness`, `Flexibility`, `Sharpness` + rare craft-time trait roll).
  - [ ] Active **Gear Durability & Repair**: Wear decreases per hit/harvest (`Wear.Cur / Wear.Max`), **shatters permanently (trash) at `0/100`**, and repairs with `P-Stone` anytime while `> 0`.
- [ ] **Combat & Durability VFX/SFX (`docs/vfx-and-audio.md`)**:
  - [ ] Weapon `Trail` (`Trail:Clear()` on reuse), `4×4` Flipbook (`OneShot`) slash/hit bursts (`<= 100/s` mobile emitter cap), squash-and-stretch projectiles, harvest chips, `< 15%` crack warning VFX/SFX, `0/100` **Gear Shatter**, local Hitstop (`0.04–0.1s`), **Impact Frame** (`ColorCorrectionEffect` + `Bloom`), and **Trauma² Screen Shake** (non-drifting `RenderPriority.Camera` remove/re-apply).
- **Definition of Done**: In the Testbed, player chops/mines starter nodes → crafts `Wooden Club`, `Stone Spear`, `Bow`, and 3-piece `Fiber` armor → hits dummies with snappy VFX/Hitstop → repairs worn gear with `P-Stone` or shatters it at `0`.

---

## M4 — Basic Test Dinosaurs (`Dodo` + `Raptor` Mount) in Testbed

Validate the entire zero-`Humanoid` Skinned `Bone` simulation, combat, ARK Torpor taming,
and constraint-based mount controller using **2 archetype dinosaurs** before modeling the
full roster:

- [ ] **2 Basic Test Dinosaurs & Saddle (Forma + Blender Skinned `MeshPart` + `Bone`, `AnimationController`, zero `Humanoid`)**:
  - [ ] Enforce Roblox rig invariants: `<= 4` bone weights per vertex, **`0` weights on `Root`**, frozen scale/rot, bake control rig → `DEF`-only game skeleton, **zero bone scale animation**, `AnimationController` + `Animator` + designated `PrimaryPart` root.
  - [ ] **`Dodo`** (Passive starter archetype): model, UV/color-block texture, armature & animations (`Idle`, `Walk/Flee`, `Hit`, `Eat/Tame`, `KO/Death`).
  - [ ] **`Raptor` + `Raptor Saddle`** (Torpor knockout + fast mount archetype, chunky sharp-planed stylized beast silhouette without fantasy clutter): model, armature (`25–40` bones, `2,000–6,000` tris) & animations (`Idle`, `Walk`, `Sprint`, `Attack 1 Bite`, `Attack 2 Pounce`, `Hit`, `Torpor Collapse`, `Unconscious Loop`, `Eat`).
- [ ] **Simulation, Taming & Mount Pipeline (`DinoSimService`, `ClientDinoRenderer`, `TameService`, `PetService`, `ClientMountController`)**:
  - [ ] Server pure-Luau state-table AI (`0.15–0.25s` tick, `8–10 Hz` `UnreliableRemoteEvent` snapshots) + client pooled Skinned `MeshPart` interpolation & `<= 400`-stud frustum culling.
  - [ ] Overhead wild dino `BillboardGui` (Species, Level, `Index`, `StatRoll 0.8x–1.5x`, `M`/`F`) + Spyglass card.
  - [ ] **Passive Tame** (`Dodo` with Berries) + **Knockout Torpor Tame** (`Raptor` with `Wooden Club` / `TranqArrow` + Kibble/Meat + Narcotic maintenance + `TameEfficiency` formula + 2-min ownership lock + 1:500 Shiny roll & Pity Counter).
  - [ ] **Constraint-Based Mount & Watchdog**: Deploy 1 `ActiveDino`, drive smooth mount physics via **`LinearVelocity` + `AlignOrientation` + `ApplyImpulse`** (zero legacy BodyMovers) reading `Player.Character.Humanoid.MoveDirection` + mobile skill buttons, register player/mount `CollisionGroup`s once at boot, Saddle storage, zero-permadeath `RecoverAt` (`3–5m`), and server **2–4 Hz Kinematic Watchdog** (`<= MaxSpeed * 1.25`).
- **Definition of Done**: Complete core gameplay loop works smoothly in the Testbed from bare hands → gather → craft → passive tame `Dodo` → knockout & ride saddled `Raptor` at 60 FPS with zero `Humanoid` on dinosaurs.

---

## M5 — Complete UI Suite, Cutscene Bridge & Expanded UX Modals (`docs/ui-and-ux.md`)

Upgrade all temporary test menus into the full, localized (`EN` + `ID`) production UI suite
and build the Blender → Roblox cutscene playback bridge:

- [ ] **`ClientCutsceneController` (`CameraBone` Pipeline)**:
  - [ ] Support Blender `Armature` `CameraBone` FBX clips (`AnimationController` + `BindToRenderStep` at `RenderPriority.Last` to eliminate default camera snap-back), `GetMarkerReachedSignal` cues (FOV, letterbox, VFX, SFX, subtitles), `RequestStreamAroundAsync` pre-streaming, and guaranteed clean camera/HUD restore on `Stopped`, **Skip**, or character respawn.
- [ ] **Bag & R6 Character Equipment UI**: 20-slot grid, category filters, R6 character preview (`Weapon`, `Tool`, `Head`, `Body`, `Shoes` + active 3-piece Set Bonus badge), and **Rich Item Tooltip** (4 attributes, `RareTrait`, `Wear.Cur / Wear.Max` bar).
- [ ] **Crafting Bench & Repair Station UI**: Tier/slot recipe filters, highlighted **Slot 1 (Primary Attribute)** with **live pre-craft stat preview**, and dedicated **Repair Tab** (`P-Stone` 1-click repair for `0 < Wear < Max`, flagging `< 15%` gear).
- [ ] **World Knockout Taming UI (`BillboardGui`)**: Live Torpor bar + quick *Feed Narcotic* button, Taming Progress bar, live **Tame Efficiency % + projected `+TameBonusLv`**, preferred Kibble hint, and 2-min lock countdown.
- [ ] **Dock Ferry Travel Map & Sailing Cutscene UI**: Stylized island map, `SAFE PvE` vs `LAWLESS PvP&E` badges, Level/Index lock requirements, **Lawless No-Safe-Zone Warning Confirmation**, and **2–3s Ferry Sailing Cutscene** driven by `ClientCutsceneController`.
- [ ] **Safe-Dock Bank & Stable Kiosk UI**: Fast Bag ↔ 100-slot Bank transfers + Stable collection viewer (derived stats, `RecoverAt` timers, swap `ActiveDino`, Saddle storage transfer).
- [ ] **Encyclopedia / Dinodex & Reverse Recipe Lookup UI**: `Unseen / Seen / Owned` species cards, milestone claims, **Visible Shiny Pity Counter (`X / 500`)**, and clickable material → craftable weapon/armor reverse lookup.
- [ ] **NPC Outpost Shop & Quest Dialogue UI**: Sell surplus materials for `P-Stone`, buy basic supplies/recipes, accept/claim quests + **Single Active Quest Compass** integration.
- [ ] **Death / PvP Drop Summary Modal**: Killer/dino summary, itemized **30% Bag/Saddle stacks dropped** vs **100% protected Equipped Gear & Bank**, and respawn choice (*Island Campfire* vs *Safe Starter Dock*).
- [ ] **First-Join Loading Splash & Settings Modal**: Non-blocking asset preloader with *Skip*, `BGM` / `SFX_World` / `SFX_UI` sliders, **Reduce VFX** toggle, **Mobile Aim-Assist** toggle, and **English / Bahasa Indonesia** switch.
- **Definition of Done**: Every menu opens/closes cleanly under the single-modal mutex, the Ferry cutscene plays and restores camera control cleanly (including mid-cutscene Skip), and EN/ID switches live.

---

## M6 — Ferry, World Stations, Cutscene Shots & Master 3D Modeling Pass (Forma + Blender)

Complete all remaining v1 3D models, rigs, animations, gear tiers, cutscene cameras, and
interactive world components (Forma `.glb` blocking → Blender polish/UV → Roblox `MeshPart`):

- [ ] **Ferry, Cutscene Rigs & Dock Travel Components**:
  - [ ] **`TravelVessel_T1` (Starter Wooden Raft / Ferry)** & **`TravelVessel_T2` (Outrigger / Swamp Ferry)** — docked props + animated transition vessels.
  - [ ] **Blender `CameraBone` Cutscene Clips**: 2–3s Ferry departure/arrival shot (`M5` Dock travel) + `Area 5` / Mini-Boss dramatic reveal shot (`camera-cinematography` & `blender-cameras`).
  - [ ] **Modular Landing Dock / Pier** (`Atomic`/`Persistent` landmark `< 100` parts/meshes: wooden/stone pier, mooring posts, ropes, boarding stairs, dock lanterns).
  - [ ] **3D Dock Ferry Menu Board** (interactive island map signboard at the pier).
  - [ ] **Safe-Island Bank & Stable Kiosk Booth** (vault chest + dinosaur hitching post for `01_Starter` & `02_FernForest`).
- [ ] **Interactive World Stations, Chests & Ring Landmarks**:
  - [ ] **Island Campfire Checkpoint** (stone firepit, burning logs, seating logs).
  - [ ] **Crafting Bench & Repair Anvil** (worktable + tool rack + repair anvil).
  - [ ] **NPC Outpost Hut / Stall** (merchant canopy, props, and R6 NPC outfit accessories).
  - [ ] **Loot Containers**: `Wooden Loot Chest` (outer rings), `Reinforced Bone Chest` (inner rings, hinged lid open animation), and **`Dropped Loot Sack / PvP Death Crate`** (spawned for world drops and 30% PvP death drops).
  - [ ] **Concentric Ring Totems / Gates (`Area 1–5`)**: Distinct warning pillars/skull totems marking transitions into deeper `Area 2–5` danger rings.
- [ ] **Complete v1 Resource Nodes (Intact + Depleted States)**:
  - [ ] Flora: `Beach Palm Tree`, `Fern Hardwood Tree`, `Swamp Mangrove Tree`, `Fiber Bush`, `Berry Bush`, `Swamp Mushroom Cluster`, `Sedative Herb Plant`.
  - [ ] Mineral: `Coastal Rock`, `Dense Bone / Ore Vein`, `Resin / Mud Mound`.
- [ ] **Remaining v1 Weapons & R6 3-Slot Armor Sets**:
  - [ ] Mid-tier Weapons: `Bone Sword` (`02_FernForest`), `Crossbow` + `Bolt / TranqBolt`, plus optional starter `Fishing Rod` prop.
  - [ ] Mid-tier R6 Armor Sets (`Head`, `Body`, `Shoes`): **`Hide` Set** and **`Bone` Set** (+ 3-piece set bonuses).
- [ ] **Remaining v1 Dinosaurs & Saddles (Skinned `MeshPart` + `Bone`, `<= 4` weights/vert, `0` Root weight, `2,000–6,000` tris, `25–40` bones)**:
  - [ ] **`Compy`** (tiny starter pack/passive dino — `01_Starter` 60-second hook).
  - [ ] **`Stegosaurus` + `Stego Heavy Saddle & Storage Chest`** (`02_FernForest` — full `Attack 1–4` escalated moveset: `TailSwipe_1`, `Stomp_2`, `SpikeVolley_3`, `Charge_4` + 0.4–0.6s heavy telegraph roar & Impact Frame).
  - [ ] **`Sarcosuchus` + `Sarco Saddle`** (`03_MistSwamp` — amphibious coastal/swamp ambush predator & swimmer mount).
- **Definition of Done**: Every v1 3D asset and cutscene clip is imported under `ReplicatedStorage.Assets` with verified scale against Classic R6, `<= 4` bone weights, proper `CollisionFidelity` / `Massless` flags, and working `Animator` tracks.

---

## M7 — 3-Island World Assembly & `LawlessPvPE` (`03_MistSwamp`)

Assemble the 3 full islands (`8,000–12,000` objects/island budget, `StreamingEnabled`,
`15` players/server) and activate open-PvP rules:

- [ ] **3 Islands Assembly (`docs/world-and-islands.md`)**:
  - [ ] **`01_Starter` (Starter Beach — `PvE`, Lv 1–5 coast + `Area 1–5` rings)**: Spawn beach, immediate `Compy` & `Dodo` sightlines, Dock + Ferry + Kiosk, Campfire, NPC Outpost, no aggressive mini-boss, perimeter `BorderWall`.
  - [ ] **`02_FernForest` (Fern Forest — `PvE`, Lv 5–12 + `Area 1–5` rings)**: Dense fern canopy, `Raptor` packs & `Stegosaurus` core rings, 30-min Mini-Boss + Loot Chests, Dock + Ferry + Kiosk, perimeter `BorderWall`.
  - [ ] **`03_MistSwamp` (Mist Swamp — `LawlessPvPE`, Lv 12–20 + `Area 1–5` rings)**: Volumetric swamp fog, poison-pool hazards, `Sarcosuchus` & high-Index nodes, 30-min Mini-Boss + World Supply Drop pad, open-PvP Dock + Ferry (no Kiosk, **no Safe Zone**), perimeter `BorderWall`.
  - [ ] Configure `ShadowMap` / `Future` lighting, biome `Atmosphere`, `ZoneService` ring boundaries, and `DockTravelService` (`RequestStreamAroundAsync` → `PivotTo`).
- [ ] **`LawlessPvPE` Rules (`docs/pvp-and-zones.md`)**:
  - [ ] Enforce **Level >= 12** entry gate and `<= 8` level-gap guard for non-Bounty PvP.
  - [ ] **No Dock Safe Zone + 5-second Spawn Protection**: Start 5s invulnerability **after** `RequestStreamAroundAsync` finishes (or on Campfire respawn), cancel immediately on attack, render shield VFX/pooled `Highlight` (`<= 255` global client cap, reuse without add/destroy spikes) + danger horn stinger.
  - [ ] **30% per-stack drop & 10s Combat-Log guard**: Drop `math.floor(N * 0.3)` per stack from Bag & Saddle into a 3D `PvP Death Crate` (keeping equipped gear & Bank 100% safe); block Bank/Kiosk/Craft/Teleport during the 10s combat window and auto-drop on `PlayerRemoving` before `ProfileStore` flush; enforce 45-min victim cooldown.
- **Definition of Done**: 15 players can progress seamlessly from `01_Starter` → `02_FernForest` → `03_MistSwamp`, fight/extract/die in `LawlessPvPE` with accurate 30% crate drops, and never clip outside island borders.

---

## M8 — VFX/Audio Polish, 60-Second Onboarding Hook & Soft-Launch QA Gate

- [ ] **VFX & Audio Polish (`docs/vfx-and-audio.md`)**:
  - [ ] Verify 100% client-pooled emitters (`ClientVFXController`), `<= 100/s` mobile emitter rates, `<= 255` `Highlight` cap (no leftover disabled `Highlight` leaks), and **Reduce VFX** setting behavior.
  - [ ] Hook up dynamic multi-track `BGM` crossfades (calm coast → `Area 4–5` core tension → `LawlessPvPE` swamp danger), 3D `SFX_World` roll-offs (`<= 180` studs), and `SFX_UI` feedback via `src/config/Sounds.lua`.
- [ ] **60-Second Hook & Pacing Tuning (`docs/growth-and-retention.md`)**:
  - [ ] Tune starter spawn → first weapon craft & Dodo kill (`<= 2 min`) → first Compy passive tame (`<= 4 min`) → Fiber 3-piece armor (`<= 8 min`) → `02_FernForest` unlock (`~12–15 min`), plus `+10%` XP & `P-Stone` friend bonus.
- [ ] **Operational Telemetry & 15-Player Soak Test (`docs/security-and-performance.md`)**:
  - [ ] Instrument `Stats:GetTotalMemoryUsageMb()`, FPS (`TouchEnabled` segmented), `ProfileStore` lock latency, and failed teleports.
  - [ ] Run full 15-player + 120-wild-dino soak & anti-dupe stress test (rapid equip/bank/kiosk/combat-log/dock-teleport/cutscene-skip fuzzing) across 6–16 GB RAM mobile phones and PCs.
- **Definition of Done**: Zero data-loss or duplication bugs under stress, stable FPS/memory across target mobile & PC devices, EN + ID UI 100% localized, ready for Vertical Slice v1 soft launch.
