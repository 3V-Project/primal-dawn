# Primal Dawn — Vertical Slice v1 Walkthrough & Master TODO

Test-first, dependency-ordered execution roadmap (**M0 → M8**) for **Vertical Slice v1**
(`docs/development-phase.md`). Development starts in a **Flat Greybox Testbed** and flows
strictly along build dependencies:
**Toolchain, R6 & Data/Vitals → Base UI, Core HUD & VFX/Audio Pools → R6 Locomotion Pipeline
→ Starter Gear & Core Gather/Craft/Combat Loop → Archetype Dinosaurs (`Dodo` + `Raptor`) &
ARK Taming/Mount Loop → Master 3D Content, Vessels & Cutscene Rigs → Remaining v1 Services,
Cutscene Bridge & Complete Production UI Suite → 3-Island Assembly & `LawlessPvPE` → Polish,
Pacing & 15-Player Soak Gate**.

> **Deferred on purpose (do not build in v1)**: Place A Private Ranch, offline Egg Breeding,
> Islands 4–8 + Event Isle, Cargo Extraction, Live "Admin Abuse" Events, Weather Mutations,
> `Gold` top-up shop, non-P2W Gamepasses, Player Trading, and Guild War
> (`docs/development-phase.md`).

---

## Pre-Milestone Design Locks (Gated by Milestone)

Resolve each open design decision from `docs/development-phase.md` **before** starting the
milestone it unblocks:

- [ ] **[Before M0] Toolchain & v1 schema lock**: Confirm Rojo workflow (`rojo`, `selene`, `stylua`, `wally` / vendored `ProfileStore`) and trim/lock the v1 Studio hierarchy & `ProfileStore` keys (`docs/technical-architecture.md`).
- [ ] **[Before M2 / M3] Scale & export calibration**: Lock `1 unit` scale between **Forma** (`units("m")`), **Blender** (`Apply Scalings = FBX Unit Scale` or `roblox_gltf`, `Add Leaf Bones = off`), and **Roblox Studio** against a reference **Classic R6** rig + mount saddle height.
- [ ] **[Before M3 / M4] v1 numeric formulas (`docs/combat-and-gear.md`)**: Lock `IndexScaling[1..5]`, `SpeciesMaxLvCap` (5 v1 species), 4-attribute (`Durability`, `Hardness`, `Flexibility`, `Sharpness`) → weapon/armor stat conversion formulas, rare craft-trait odds, and `P-Stone` repair cost curve.
- [ ] **[Before M7] `LawlessPvPE` island & small-stack drop lock (`docs/pvp-and-zones.md`)**: Confirm `03_MistSwamp` = `LawlessPvPE` inside unified Place B (15-player server) and finalize owner call on `1 <= N <= 3` small-stack drops under `math.floor(N * 0.3)`.
- [ ] **[Before M8 / Soft Launch] Final public experience title (`docs/game-identity.md`)**: Confirm launching as **Primal Dawn** or an SEO-safe alternative before Creator Hub / storefront setup.

---

## M0 — Toolchain, Classic R6 Base, Data/Vitals Foundation & Flat Greybox Testbed

Establish the build pipeline, enforce Classic R6 on spawn, stand up `ProfileStore` + server
vitals, and create a greybox arena so every subsequent milestone is immediately playable:

- [ ] **Rojo & Repository Skeleton (`docs/technical-architecture.md`)**:
  - [ ] Initialize `default.project.json`, `selene.toml`, `stylua.toml`, `.gitignore`, and vendored `ProfileStore`.
  - [ ] Create `src/server/Services`, `src/client` (`UIControllers`, `ClientDinoRenderer`, `ClientMountController`, `ClientVFXController`, `ClientAudioController`, `ClientCutsceneController`), `src/shared` (`InventoryUtil`, `StatFormula`, `ZoneUtil`, `SchemaMigrator`), and `src/config` (`Items`, `Dinos`, `Islands`, `Quests`, `Sounds`).
  - [ ] Add nested `AGENTS.md` files once `src/` directories exist (`AGENTS.md`).
- [ ] **Classic R6 Enforcement & Equipment Attachment Rig (`docs/game-identity.md`)**:
  - [ ] Force **Classic R6** avatar on spawn (`Game Settings` + server guard), setup standard `WeldConstraint` attachment sockets for right-hand `Weapon`/`Tool` and 3-slot Armor (`Head`, `Body`, `Shoes`), and auto-hide conflicting Roblox avatar accessories.
- [ ] **`DataService`, `StateMutex` & `PolicyServiceWrapper` (`docs/security-and-performance.md`)**:
  - [ ] `ProfileStore` session lock (`StartSessionAsync`, `Reconcile`, `SchemaVersion = 1`, clean `EndSession`), `StateMutex` (`Idle | Trading | Teleporting | Dead`), `0.3s` per-remote rate limiter, and join-time `PolicyService` cache.
- [ ] **Core Server Vitals & Progression State (`docs/combat-and-gear.md`)**:
  - [ ] Server-authoritative player `HP`, **`Stamina`** (sprint drain/regen + action cost API), `Level` + `XP` progression curve, and `P-Stone` (`PStone`) currency ledger with clean state replication.
- [ ] **Flat Greybox Testbed Arena**:
  - [ ] Build a lightweight flat test arena in Studio with spawn pads for dummy resource nodes, combat test dummies, a tame/mount paddock, mock `Area 1` / `Area 2` ring pads, and station triggers so M1–M6 can be tested without waiting for full island maps.
- **Definition of Done**: `rojo build` + `selene` pass with zero errors; player joins the Testbed as Classic R6 with `ProfileStore` saving/loading cleanly and live server HP/Stamina/XP/`P-Stone` replicating.

---

## M1 — Base UI Framework, Core HUD & Shared Client VFX/Audio Foundation

Build the *Fisch*-inspired clean UI shell and shared client VFX/Audio pools up front so
every character, weapon, dinosaur, and world system plugs straight into live HUD feedback
and pooled effects from day one:

- [ ] **UI Framework, Localization & Theme Tokens (`docs/ui-and-ux.md`)**:
  - [ ] `ScreenGui` root manager (`ResetOnSpawn = false`, `CoreUISafeInsets`, resolution-calibrated `UIScale`, `>= 48×48 px` mobile tap targets, single active modal mutex, EN/ID localization lookup helper).
  - [ ] Clean style tokens: warm muted high-contrast palette, consistent `UICorner` (`12–16px`), crisp `1.5–2px` `UIStroke`, `UIPadding`, `UIListLayout`/`UIGridLayout` (`AutomaticCanvasSize = Y`), event-driven signal updates (zero `Heartbeat` polling), and `TweenService` (`Quad Out ~0.2s` cancelling stale tweens and honoring `ReducedMotionEnabled`).
- [ ] **Core HUD (Layer 1 — Always-On)**:
  - [ ] **Player Vitals & Currency Cluster**: Wired live to M0 server `HP`, `Stamina` (with low-stamina flash), `Level + XP` bar, and `P-Stone` (`PStone`) counter with `+P-Stone` delta feedback.
  - [ ] **Zone & Danger Ring Pill**: Current island name, `Area 1–5 (Index 1–5)` badge, `SAFE PvE` vs `LAWLESS PvP&E` indicator, plus ready banner slots for **5s Spawn Protection** & **10s Combat Tag** timers.
  - [ ] **Single Active Quest Compass / Tracker**: Collapsible 1-objective tracker + directional compass slot (driven by `QuestService` in M6).
  - [ ] **Quick Hotbar (5–6 slots) + Mini 3-Slot Armor Strip**: Slot selection (`1–6` PC / tap mobile) with per-item mini **Durability bar** (`green → amber → flashing red < 15%`).
  - [ ] **`ActiveDino` Mini-Widget**: Portrait, Dino HP bar, quick *Whistle Call/Recall*, *Saddle*, *Mount*, and `RecoverAt` cooldown timer slot (wired in M4).
  - [ ] **Mobile Touch Action Cluster (`TouchEnabled`)**: Attack/Use, Sprint, Aim/Secondary (soft aim-assist reticle), and contextual Mount Skill 1–4 / Dismount buttons.
  - [ ] **Custom `ProximityPrompt`, Pickup Toast Feed & Floating Numbers**: Styled interaction prompt, pickup toast feed (`+Item (Index X)`), and color-coded Damage / Crit / Torpor floating numbers.
- [ ] **Shared Client VFX & Audio Engine Foundation (`docs/vfx-and-audio.md`)**:
  - [ ] **`ClientVFXController` pool manager**: Reusable `Attachment` pool, `Emit(count)` burst wrapper enforcing `<= 100/s` mobile emitter cap, `Trail:Clear()` reuse helper, pooled `Highlight` manager enforcing Roblox's `<= 255` global cap (reuse/restyle without add/destroy spikes), `Reduce VFX` flag, plus reusable local Hitstop (`0.04–0.1s`), **Impact Frame** (`ColorCorrectionEffect` + `Bloom`), and non-drifting **Trauma² Screen Shake** (`RenderPriority.Camera` remove/re-apply).
  - [ ] **`ClientAudioController` & `SoundGroup` hierarchy**: Route all audio through `BGM`, `SFX_World` (pooled `Attachment`s, `InverseTapered`, `<= 180` studs, `0.94–1.06` pitch variance), and `SFX_UI`, backed by centralized `src/config/Sounds.lua`.
- **Definition of Done**: Core HUD scales cleanly on 16:9 PC and 19.5:9 mobile in Studio Device Emulator; sprinting drains/regens real server Stamina live on the HUD; pooled VFX/Audio test cues play cleanly with zero server-side emitters.

---

## M2 — Classic R6 Animation Pipeline & Core Locomotion Animations

Lock the Blender → Roblox R6 animation pipeline and mesh-independent movement/state clips
before plugging in weapons and mounts *(weapon, tool, and saddle riding clips are authored
right alongside their actual 3D meshes in M3, M4, and M6 to eliminate grip/posture rework)*:

- [ ] **Animation Standards (Blender → Roblox)**:
  - [ ] Author pose-to-pose (`CONSTANT` blocking → Graph Editor `BEZIER` curves with snappy post-anticipation slopes & moving holds/follow-through), **zero bone scale animation**, **1 clip per `.fbx`**, matching first/last loop frames (bake `CYCLES`).
- [ ] **Client R6 Animation Controller**:
  - [ ] Load exclusively via `Animator:LoadAnimation()` and **cache tracks** per character (`<= 64` track limit per `Animator`), layered by priority (`Core < Idle < Movement < Action..Action4`), binding `GetMarkerReachedSignal` cues straight into M1's `ClientVFXController` & `ClientAudioController`.
- [ ] **Core R6 Locomotion & State Animations (Mesh-Independent)**:
  - [ ] `Idle`, `Walk`, `Sprint` (tied live to M0 server Stamina drain & M1 HUD), `Jump`, `Fall / Land`, `Swim Idle` & `Swim Stroke`.
  - [ ] `Hit Flinch / Knockback`, `Death / Collapse`, and `Interact / Pickup / Hand-Feed`.
- **Definition of Done**: All core R6 locomotion and state animations trigger, blend by priority, and fire marker VFX/SFX cleanly on PC and mobile controls in the Testbed.

---

## M3 — Starter Items, Basic Weapons/Tools, Starter Armor & Core Gather/Craft/Combat Loop

Build the early-game catalog, basic 3D gear with fitted R6 animations, and the server-authoritative
gather → craft → equip → combat → repair/shatter loop:

- [ ] **Starter Catalog & Shared Math (`src/config/Items.lua`, `src/shared/StatFormula.lua`, `src/shared/InventoryUtil.lua`)**:
  - [ ] **Starter Raw Materials** (stacking strictly by `(Id, IndexTier)`): `Wood`, `Stone`, `Fiber`, `Berries`, `RawMeat`, `Hide`, `Bone`, `Resin`.
  - [ ] **Starter Consumables & Ammo**: `SedativeHerb / Narcotic`, `StarterKibble`, `WoodenArrow`, `TranqArrow`.
  - [ ] Implement locked 4-attribute (`Durability`, `Hardness`, `Flexibility`, `Sharpness`) → weapon/armor stat formulas, rare craft-time trait odds, and `P-Stone` repair curve.
- [ ] **Starter 3D Gear, Test Nodes & Fitted R6 Tool/Weapon Animations (Forma → `.glb` → Blender → `MeshPart`)**:
  - [ ] **Starter Tools**: `Axe`, `Pickaxe`, `Dino Whistle`, `Spyglass` (+ `Berry / Meat / Kibble / Narcotic` hand-feed props).
  - [ ] **Basic Weapons**: `Wooden Club` (blunt Torpor), `Stone Spear` (early melee reach), `Bow` + `Quiver` + `Arrow / TranqArrow` projectiles (with mobile soft aim-assist).
  - [ ] **Starter 3-Slot R6 Armor**: `Fiber` Armor Set (`Fiber_Head`, `Fiber_Body`, `Fiber_Shoes`, weighted 100% rigid + 3-piece Set Bonus; `CollisionFidelity = Box`, `Massless = true`, non-colliding, `WeldConstraint`).
  - [ ] **Basic Test Nodes**: 1 Tree node + 1 Stone node (intact + depleted stump `MeshPart`) for Testbed gathering.
  - [ ] **Fitted Starter R6 Tool/Weapon Clips**: `Axe Chop`, `Pickaxe Mine`, `Club Overhead Slam`, `Spear Thrust`, `Bow Draw → Aim Hold → Release`, `Spyglass Hold/Inspect`, and `Dino Whistle Blow`.
- [ ] **Core Gameplay Services (`InventoryService`, `ResourceService`, `CombatService`)**:
  - [ ] **20-slot Bag & 100-slot PvP-safe Bank backend** (`(Id, IndexTier)` stacking, synchronous 1-tick debit/credit mutations, `StateMutex` + `0.3s` rate limit).
  - [ ] Node harvesting with `Index 1..5` test attribute drops and `task.delay` respawns.
  - [ ] Server-authoritative melee/ranged combat using filtered server **`Raycast` / `GetPartBoundsInBox`** (never `.Touched`) with distance/angle/LOS/stamina validation.
  - [ ] 2–3 slot crafting logic (**Slot 1 Primary** inherits `Durability`, `Hardness`, `Flexibility`, `Sharpness` + rare craft-time trait roll).
  - [ ] Active **Gear Durability & Repair**: Wear decreases per hit/harvest (`Wear.Cur / Wear.Max`), **shatters permanently (trash) at `0/100`**, and repairs with `P-Stone` anytime while `> 0`.
  - [ ] Minimal Testbed Craft / Equip / Repair test menu (upgraded to production UI in M6).
- [ ] **Combat & Durability VFX/SFX (via M1 pools)**:
  - [ ] Weapon `Trail` (`Trail:Clear()` on reuse), `4×4` Flipbook (`OneShot`) slash/hit bursts, squash-and-stretch projectiles, harvest chips, `< 15%` crack warning VFX/SFX, `0/100` **Gear Shatter**, local Hitstop, Impact Frame, and Trauma² Screen Shake.
- **Definition of Done**: In the Testbed, player harvests starter nodes → crafts & equips `Wooden Club`, `Stone Spear`, `Bow`, and 3-piece `Fiber` armor → hits dummies with fitted R6 swings, VFX, Hitstop, and SFX → repairs worn gear with `P-Stone` or shatters it at `0/100`.

---

## M4 — Archetype Test Dinosaurs (`Dodo` + `Raptor` Mount), ARK Taming & Mount Loop

Validate the entire zero-`Humanoid` Skinned `MeshPart` + `Bone` simulation, combat, ARK
Passive/Torpor taming, diegetic taming UI, and constraint-based mount controller using **2
archetypes** before modeling the full v1 roster:

- [ ] **2 Archetype Dinosaurs, Saddle & Fitted R6 Riding Pose (Forma + Blender Skinned `MeshPart` + `Bone`, `AnimationController`, zero `Humanoid`)**:
  - [ ] Enforce Roblox rig invariants: `<= 4` bone weights per vertex, **`0` weights on `Root`**, frozen scale/rot, bake control rig → `DEF`-only game skeleton, **zero bone scale animation**, `AnimationController` + `Animator` + designated `PrimaryPart` root.
  - [ ] **`Dodo`** (Passive starter archetype): model, UV/color-block texture, armature & animations (`Idle`, `Walk/Flee`, `Hit`, `Eat/Tame`, `KO/Death`).
  - [ ] **`Raptor` + `Raptor Saddle`** (Torpor knockout + fast runner mount archetype, clean chunky planar beast silhouette without fantasy clutter): model, armature (`25–40` bones, `2,000–6,000` tris) & animations (`Idle`, `Walk`, `Sprint`, `Attack 1 Bite`, `Attack 2 Pounce`, `Hit`, `Torpor Collapse`, `Unconscious Loop`, `Eat`).
  - [ ] **Fitted R6 Riding Clip**: `Ride_MediumSaddle` posture calibrated directly to the `Raptor Saddle`.
- [ ] **Zero-`Humanoid` Simulation & Rendering (`DinoSimService`, `ClientDinoRenderer`)**:
  - [ ] Server pure-Luau state-table AI (`0.15–0.25s` tick, 450-stud sleep, `8–10 Hz` `UnreliableRemoteEvent` snapshots, dynamic stat derivation from `DinoConfig + Index + BaseLv + TameBonusLv + StatRoll`).
  - [ ] Client pooled Skinned `MeshPart` interpolation & `<= 400`-stud frustum/distance culling (pausing `Animator` tracks beyond range).
- [ ] **ARK Taming, Companion & Mount Services (`TameService`, `PetService`, `ClientMountController`)**:
  - [ ] **Passive Tame** (`Dodo` with Berries) + **Knockout Torpor Tame** (`Raptor` with `Wooden Club` / `TranqArrow`, Kibble/Meat + Narcotic maintenance, `TameEfficiency` + bounded `SpeciesMaxLvCap`, **2-min ownership lock**, 1:500 Shiny roll & `ShinyRolls` Pity Counter).
  - [ ] **Constraint-Based Mount & Watchdog**: Deploy 1 `ActiveDino` (UUID single-location invariant: `Stable | Active`), drive smooth mount physics via **`LinearVelocity` + `AlignOrientation` + `ApplyImpulse`** (zero legacy BodyMovers) reading `Player.Character.Humanoid.MoveDirection` + mobile skill buttons, register player/mount `CollisionGroup`s once at boot, **Stable swap & Saddle storage** server operations, zero-permadeath `RecoverAt` (`3–5m`), and server **2–4 Hz Kinematic Watchdog** (`<= MaxSpeed * 1.25`, rubber-band via `PivotTo`).
- [ ] **Diegetic Dino UI (`BillboardGui`) & Taming/Mount VFX/SFX (`docs/ui-and-ux.md`, `docs/vfx-and-audio.md`)**:
  - [ ] Overhead Wild Dino tag (Species, Level, `Index`, `StatRoll 0.8x–1.5x`, `M`/`F`, Shiny tag, live HP/Torpor bars) + long-range **Spyglass** card.
  - [ ] **World Knockout Taming Panel**: Live Torpor bar + quick *Feed Narcotic* button, Taming Progress bar, live **Tame Efficiency % + projected `+TameBonusLv`**, preferred Kibble hint, and 2-min ownership lock countdown.
  - [ ] Taming & Mount VFX/SFX (via M1 pools): Tranq impact puff & thwack, heavy KO collapse thud, unconscious `Zzz` head-bone loop, Tame Success burst & stinger, **Shiny** sparkle aura (Attachment particles, zero `Highlight`), and Raptor sprint dust trails.
- **Definition of Done**: Complete core loop works smoothly in the Testbed from bare hands → gather → craft → passive tame `Dodo` → knockout, maintain Torpor via World Taming UI, & ride saddled `Raptor` at 60 FPS with zero `Humanoid` on dinosaurs and active 2–4 Hz watchdog.

---

## M5 — Master 3D Modeling Pass: Ferry, Stations, Cutscene Rigs & Complete v1 Roster

Complete all remaining v1 3D assets, cutscene `CameraBone` FBX clips, gear tiers, fitted R6
animations, and dinosaur species **before** building the cutscene bridge and production UI
so M6 tests against real assets and clips (Forma `.glb` blocking → Blender polish/UV → Roblox `MeshPart`):

- [ ] **Ferry Vessels, Docks & Blender `CameraBone` Cutscene Clips**:
  - [ ] **`TravelVessel_T1` (Starter Wooden Raft / Ferry)** & **`TravelVessel_T2` (Outrigger / Swamp Ferry)** — docked props + animated transition vessels.
  - [ ] **Blender `CameraBone` Cutscene FBX Clips**: 2–3s Ferry departure/arrival shot + `Area 5` / Mini-Boss dramatic reveal shot (strictly 1 clip per `.fbx`, zero bone scale animation).
  - [ ] **Modular Landing Dock / Pier** (`Atomic`/`Persistent` landmark `< 100` parts/meshes: pier, mooring posts, ropes, boarding stairs, lanterns), **3D Dock Ferry Menu Board**, and **Safe-Island Bank & Stable Kiosk Booth** (`01_Starter` & `02_FernForest`).
- [ ] **Interactive World Stations, Chests & Ring Landmarks**:
  - [ ] **Island Campfire Checkpoint**, **Crafting Bench & Repair Anvil**, and **NPC Outpost Hut / Stall** (with R6 NPC outfit accessories).
  - [ ] **Loot Containers**: `Wooden Loot Chest` (outer rings), `Reinforced Bone Chest` (inner rings, hinged open animation), and **`Dropped Loot Sack / PvP Death Crate`** (world drops & 30% PvP death drops).
  - [ ] **Concentric Ring Totems / Gates (`Area 1–5`)**: Distinct warning pillars/totems marking deeper `Area 2–5` transitions.
- [ ] **Complete 3-Biome Resource Nodes (Intact + Depleted States)**:
  - [ ] Flora: `Beach Palm Tree`, `Fern Hardwood Tree`, `Swamp Mangrove Tree`, `Fiber Bush`, `Berry Bush`, `Swamp Mushroom Cluster`, `Sedative Herb Plant`.
  - [ ] Mineral: `Coastal Rock`, `Dense Bone / Ore Vein`, `Resin / Mud Mound`.
- [ ] **Remaining v1 Weapons, Armor & Fitted R6 Animations**:
  - [ ] Mid-tier Weapons: `Bone Sword` (`02_FernForest`), `Crossbow` + `Bolt / TranqBolt`, plus optional starter `Fishing Rod` prop.
  - [ ] Mid-tier 3-Slot R6 Armor Sets (`Head`, `Body`, `Shoes`): **`Hide` Set** and **`Bone` Set** (+ 3-piece Set Bonuses, `Massless = true`, `CollisionFidelity = Box`, non-colliding).
  - [ ] **Fitted Mid-Tier R6 Weapon Clips**: `Sword 2-Hit / 3-Hit Combo` and `Crossbow Aim → Fire → Reload`.
- [ ] **Remaining v1 Dinosaurs, Saddles & Fitted R6 Mount Poses (`<= 4` weights/vert, `0` Root weight, `2,000–6,000` tris, `25–40` bones)**:
  - [ ] **`Compy`** (tiny starter pack/passive dino — `01_Starter` 60-second hook).
  - [ ] **`Stegosaurus` + `Stego Heavy Saddle & Storage Chest`** (`02_FernForest` — full `Attack 1–4` escalated moveset: `TailSwipe_1`, `Stomp_2`, `SpikeVolley_3`, `Charge_4` + `0.4–0.6s` heavy telegraph roar & Impact Frame).
  - [ ] **`Sarcosuchus` + `Sarco Saddle`** (`03_MistSwamp` — amphibious coastal/swamp ambush predator & swimmer mount).
  - [ ] **Fitted R6 Riding Clips**: `Ride_LargeSaddle` (wide posture for `Stegosaurus`) and swimmer saddle adjustments for `Sarcosuchus`.
  - [ ] Register all remaining v1 items, recipes, species, and audio entries in `src/config/{Items, Dinos, Sounds}.lua`.
- **Definition of Done**: Every v1 3D asset, dinosaur rig, fitted R6 animation, and `CameraBone` cutscene clip is imported under `ReplicatedStorage.Assets`, scale-verified against Classic R6, passes rig/physics invariants, and spawns cleanly in the Testbed.

---

## M6 — Remaining v1 Services, Cutscene Bridge & Complete Production UI Suite (`EN` + `ID`)

Wire up all remaining world/progression services, connect `ClientCutsceneController` to real
M5 `CameraBone` clips, and upgrade all temporary Testbed menus into the complete localized
(`EN` + `ID`) Layer 3 production UI suite (`docs/ui-and-ux.md`):

- [ ] **Remaining v1 Backend Services**:
  - [ ] **`ZoneService` & `DockTravelService`**: `ZoneType` (`PvE | LawlessPvPE`) decoupled from island IDs, concentric `Area 1–5` ring boundary detection & `IndexScaling[1..5]`, border clamping, `UnlockedIslands` Level/Index validation, `StateMutex`, and `RequestStreamAroundAsync` → `PivotTo` intra-place teleport flow (tested between Testbed dock pads before M7).
  - [ ] **`DinodexService`, `ShopService` & `QuestService`**: Track `Dex[species] = 1 (Seen) | 2 (Owned)` + milestone claims + material reverse-recipe lookup; NPC Outpost buy/sell (`P-Stone`); onboarding/island quests feeding M1's **Single Active Quest Compass** + **`+10%` XP & `P-Stone` friend bonus**.
  - [ ] **World Spawner Modules**: Reusable server modules for Loot Chests, 30-min island Mini-Boss spawns, and 30-min `LawlessPvPE` World Supply Drops (instantiated in M7).
- [ ] **`ClientCutsceneController` (`CameraBone` Pipeline)**:
  - [ ] Playback bridge for real M5 Blender `Armature` `CameraBone` FBX clips (`AnimationController` + `BindToRenderStep` at `RenderPriority.Last` to eliminate default camera snap-back), `GetMarkerReachedSignal` cues (FOV, letterbox, VFX, SFX, subtitles), `RequestStreamAroundAsync` pre-streaming, and guaranteed clean camera/HUD restore on `Stopped`, **Skip**, or character respawn.
- [ ] **Complete Production UI & Modal Suite (Layer 3 — Single Modal Mutex, 100% `EN` + `ID`)**:
  - [ ] **Bag & R6 Character Equipment UI**: 20-slot grid, category filters, R6 character preview (`Weapon`, `Tool`, `Head`, `Body`, `Shoes` + active 3-piece Set Bonus badge), and **Rich Item Tooltip** (4 localized attributes, `RareTrait`, `Wear.Cur / Wear.Max` bar).
  - [ ] **Crafting Bench & Gear Repair UI**: Tier/slot recipe filters, highlighted **Slot 1 (Primary Attribute)** with **live pre-craft stat preview**, and dedicated **Repair Tab** (`P-Stone` 1-click repair for `0 < Wear < Max`, flagging `< 15%` items).
  - [ ] **Safe-Dock Bank & Stable Kiosk UI**: Fast Bag ↔ 100-slot Bank transfers + Stable collection viewer (derived stats, `RecoverAt` timers, swap `ActiveDino`, Saddle storage transfer).
  - [ ] **Dock Ferry Travel Map & Sailing Cutscene UI**: Stylized island map, `SAFE PvE` vs `LAWLESS PvP&E` badges, Level/Index unlock requirements, **Lawless No-Safe-Zone Warning Confirmation**, and real **2–3s Ferry Sailing Cutscene** driven by `ClientCutsceneController` + M5 `TravelVessel` & `CameraBone` clips.
  - [ ] **Encyclopedia / Dinodex & Reverse Recipe Lookup UI**: `Unseen / Seen / Owned` cards for all 5 v1 species, milestone claims, **Visible Shiny Pity Counter (`ShinyRolls / 500`)**, and clickable material → craftable weapon/armor reverse lookup.
  - [ ] **NPC Outpost Shop & Quest Dialogue UI**: Sell surplus materials for `P-Stone`, buy basic consumables/recipes, accept/turn in quests synced with the HUD Quest Compass.
  - [ ] **Death / PvP Drop Summary & Respawn Modal**: Cause of death, itemized **30% Bag/Saddle stacks lost** vs **100% protected Equipped Gear & Bank**, and respawn choice (*Island Campfire* vs *Starter Safe Dock*).
  - [ ] **First-Join Loading Splash & Settings Modal**: Non-blocking asset preloader with *Skip*, `BGM` / `SFX_World` / `SFX_UI` sliders wired to M1 `SoundGroup`s, **Reduce VFX** toggle, **Mobile Soft Aim-Assist** toggle, and live **English / Bahasa Indonesia** switch.
- **Definition of Done**: Every v1 backend service and production menu works end-to-end under the single-modal mutex with real M5 assets; the real Ferry `CameraBone` cutscene plays and restores camera control cleanly (including mid-cutscene Skip); EN/ID switches live.

---

## M7 — 3-Island World Assembly & `LawlessPvPE` (`03_MistSwamp`) Activation

Assemble the 3 full islands using completed M5 assets and M6 services/UI (`8,000–12,000`
objects/island budget, `StreamingEnabled`, `15` players/server) and enforce open-PvP rules:

- [ ] **3 Islands Assembly (`docs/world-and-islands.md`)**:
  - [ ] Configure `StreamingEnabled` (`ModelStreamingMode = Default` per island, `Atomic`/`Persistent` `< 100` parts for Docks & Campfires only), `ShadowMap` / `Future` lighting, biome `Atmosphere`, real `ZoneService` concentric `Area 1–5` volumes, and `DockTravelService` cross-island routes.
  - [ ] **`01_Starter` (Starter Beach — `PvE`, Lv 1–5 coast + `Area 1–5` rings)**: Spawn beach with immediate `Compy` & `Dodo` sightlines, Dock + Ferry + Kiosk, Campfire, Crafting/Repair bench, NPC Outpost, no aggressive mini-boss, perimeter `BorderWall`.
  - [ ] **`02_FernForest` (Fern Forest — `PvE`, Lv 5–12 + `Area 1–5` rings)**: Dense fern canopy, `Raptor` packs & `Stegosaurus` (`Attack 1–4` in inner rings), 30-min Mini-Boss + Loot Chests, Dock + Ferry + Kiosk, perimeter `BorderWall`.
  - [ ] **`03_MistSwamp` (Mist Swamp — `LawlessPvPE`, Lv 12–20 + `Area 1–5` rings)**: Volumetric swamp fog, poison-pool hazards, `Sarcosuchus` & high-Index nodes, 30-min Mini-Boss + 30-min **World Supply Drop** pad, open-PvP Dock + Ferry (no Kiosk, **no Safe Zone**), perimeter `BorderWall`.
- [ ] **`LawlessPvPE` Combat & Anti-Exploit Enforcement (`docs/pvp-and-zones.md`)**:
  - [ ] Enforce **Level >= 12** entry gate and `<= 8` level-gap guard for non-Bounty PvP.
  - [ ] **No Dock Safe Zone + 5-second Spawn Protection**: Start 5s invulnerability **after** `RequestStreamAroundAsync` finishes (or on Campfire respawn), cancel immediately on attack, render pooled shield VFX/`Highlight` + danger horn stinger + HUD countdown banner.
  - [ ] **30% per-stack drop & 10s Combat-Log guard**: Drop `math.floor(N * 0.3)` per stack from Bag & Saddle into a 3D `PvP Death Crate` (keeping Equipped gear & Bank 100% safe) and populate M6's Death Summary Modal; block Bank/Kiosk/Craft/Teleport during the 10s combat window and auto-drop on `PlayerRemoving` before `ProfileStore` flush; enforce 45-min `(killer, victim)` Bounty/`PvPTokens` cooldown.
- **Definition of Done**: 15 players can progress seamlessly from `01_Starter` → `02_FernForest` → `03_MistSwamp` via Dock Ferry cutscenes, fight Mini-Bosses/Supply Drops, engage/extract/die in `LawlessPvPE` with accurate 30% crate drops & Death Summary, and never clip outside island borders.

---

## M8 — Audio/VFX Mixing, 60-Second Onboarding Tuning, Telemetry & 15-Player Soak QA Gate

- [ ] **Dynamic BGM & VFX/Audio Budget Audit (`docs/vfx-and-audio.md`)**:
  - [ ] Hook up dynamic multi-track `BGM` crossfades across all 3 islands (calm coast → `Area 4–5` core tension → `LawlessPvPE` swamp danger → Mini-Boss).
  - [ ] Audit 100% client-pooled emitters (`ClientVFXController`), `<= 100/s` mobile emitter cap, `<= 255` `Highlight` cap (zero disabled `Highlight` leaks), `<= 180`-stud 3D `SFX_World` roll-offs, and **Reduce VFX** setting behavior across all 5 dinos & 3 islands.
- [ ] **60-Second Hook & Pacing Tuning (`docs/growth-and-retention.md`)**:
  - [ ] Playtest and tune exact session timings: spawn → immediate Compy/Dodo sightline & quest compass (`0–1 min`) → first weapon craft & Dodo kill (`<= 2 min`) → Compy passive tame (`<= 4 min`) → Fiber 3-piece armor (`<= 8 min`) → `02_FernForest` Tier 1 unlock (`~12–15 min`), verifying `+10%` XP & `P-Stone` friend bonus.
- [ ] **Operational Telemetry & 15-Player Soak / Anti-Dupe Stress Test (`docs/security-and-performance.md`)**:
  - [ ] Instrument `Stats:GetTotalMemoryUsageMb()`, FPS (`TouchEnabled` segmented), `ProfileStore` lock acquisition latency, and failed teleports.
  - [ ] Run full 15-player + 120-wild-dino soak & anti-dupe fuzzing (rapid equip / bank / kiosk / combat-log / dock-teleport / cutscene-skip / gear-shatter edge cases) across 6–16 GB RAM mobile phones and PCs.
- [ ] **Soft-Launch Compliance Sign-Off**:
  - [ ] Verify 100% **EN + ID** localization coverage, IP/DMCA hygiene (zero forbidden trademarks, zero unverified Toolbox assets), and `PolicyService` zero-paid-RNG compliance; hold major ad spend until real-device telemetry & D1 retention confirm stability.
- **Definition of Done**: Zero data-loss or duplication bugs under stress, stable FPS/memory across target mobile & PC devices, EN + ID UI 100% verified, ready for Vertical Slice v1 soft launch.
