# Technical architecture (provisional)

> **Provisional status**: Neither the Roblox Studio folder layout nor the ProfileStore data
> schema below is locked. Both will evolve as Vertical Slice v1 scope is finalized and
> refined (`docs/development-phase.md`). Use this file as a starting blueprint, and treat
> `docs/security-and-performance.md` as the source of fixed engineering invariants.

This file records the initial proposed Roblox Studio hierarchy, server/client service
boundaries, and an illustrative `ProfileStore` template cleaned of superseded pre-pivot
elements (manual boat physics, dropped rodeo minigame, and removed inland Teleport Stones).

## Provisional Roblox Studio hierarchy

```text
Workspace
├─ Islands
│  ├─ 01_Starter ... 08_SkullRaid / 99_EventIsle
│  │  ├─ Geometry          (Anchored Forma+Blender MeshParts & MaterialVariant slabs, ModelStreamingMode = Default)
│  │  ├─ BorderWall        (Physical/visual island perimeter boundary)
│  │  ├─ Landmarks         (DockMenu / Teleport Point, Campfire — Atomic/Persistent, < 100 parts/meshes)
│  │  ├─ AreaRings         (Concentric Area 1..5 danger ring definitions)
│  │  ├─ ResourceNodes     (Tree_*, Rock_*, Ore_* — respawn via task.delay)
│  │  ├─ DinoSpawnZones    (Transparent parts with Species, IndexArea, MaxCount attributes)
│  │  └─ NPCs              (Quests, Shop, Dock Bank/Stable Kiosk)
└─ WildDinoAnchors         (Optional lightweight position anchors; 3D rigs rendered client-side)

ReplicatedStorage
├─ Config                  (ModuleScripts: Items, Dinos, Islands, Quests, Sounds, Gamepasses, AdminPresets)
├─ Assets                  (Forma+Blender MeshParts: DinoRigs, Saddles, ArmorR6, Weapons, Tools, TravelVessels, Stations, Nodes, Props, VFX)
├─ Remotes                 (RemoteEvent, RemoteFunction, UnreliableRemoteEvent for dino snapshots)
└─ Shared                  (InventoryUtil, StatFormula, ZoneUtil, SchemaMigrator)

ServerScriptService
├─ Services
│  ├─ DataService          (ProfileStore session lifecycle, Reconcile, Migrations, ProcessedReceipts, StateMutex)
│  ├─ PolicyServiceWrapper (Join-time PolicyService lookup & cached player flags)
│  ├─ InventoryService     (Bag, Bank, Equip, synchronous 1-tick mutations, Dock Kiosk transfers)
│  ├─ ZoneService          (ZoneType PvE / LawlessPvPE / CoopRaidNoPvP, Area 1–5 Index, border clamp, RequestStreamAroundAsync)
│  ├─ DockTravelService    (Dock Menu teleport point validation, UnlockedIslands check, PivotTo / Place B <-> Place A)
│  ├─ DinoSimService       (Humanoid-free Luau AI tables, 90–120 active cap, 8–10 Hz snapshots)
│  ├─ TameService          (Passive & ARK Torpor/Kibble/Narcotic taming, Tame Eff, 2-min ownership lock)
│  ├─ PetService           (1 ActiveDino, Stable, RecoverAt, Saddle storage)
│  ├─ BreedingService      (Offline os.time() HatchAt & GrowAt, Shiny Pity & Mutations)
│  ├─ CombatService        (Server-authoritative hit/LOS, Stamina, LawlessPvPE 30% stack drop, combat-log guard)
│  ├─ ResourceService      (Node harvesting, mount auto-gather, task.delay respawns)
│  ├─ AdminEventService    (MemoryStore active event + MessagingService ping + RBAC + AuditLog)
│  └─ MonetizationService  (Gamepasses + idempotent ProcessReceipt + 30s Runtime Kill-Switch)

StarterPlayer.StarterPlayerScripts
├─ ClientDinoRenderer      (Pools & animates Skinned MeshPart+Bone rigs <= 400 studs + frustum culling)
├─ ClientMountController   (Player.Character.Humanoid.MoveDirection + mobile action buttons + flyer VFX)
├─ ClientVFXController     (Client-only pooled Flipbooks/Trails, Impact Frames, Trauma² shake, <= 255 Highlight guard, Reduce VFX)
├─ ClientCutsceneController(Blender CameraBone + BindToRenderStep RenderPriority.Last + Marker VFX/SFX/FOV sync)
├─ ClientAudioController   (SoundGroups BGM/SFX_World/SFX_UI, biome/Area-5 crossfades, 3D positional SFX)
└─ UIControllers           (CoreHUD, BagEquipUI, CraftRepairUI, DockFerryMapUI, KioskUI, EncyclopediaUI, TamingBillboardUI, ShopQuestUI, DeathModalUI, SettingsUI)
```

> **Note on scope trimming for Vertical Slice v1**: Services belonging strictly to Phase 2+
> (`BreedingService`, `AdminEventService`, Place A Ranch sync) and Phase 3 (`Trade` escrow,
> Guild War) do not need to exist in the initial Vertical Slice v1 build.

## Provisional `ProfileStore` schema draft

Illustrative starting template showing the domain concepts each profile needs to persist.
All internal keys use **English** (UI text is localized for EN + ID). Keys and nesting
remain provisional until implementation starts:

```lua
-- Illustrative draft (e.g., ReplicatedStorage/Shared/ProfileTemplate.lua)
return {
	SchemaVersion = 1,
	Level = 1,
	XP = 0,
	PStone = 0,                       -- In-game economy currency (P-Stone)
	Gold = 0,                         -- Top-up / premium non-RNG currency (Gold)
	PvPTokens = 0,
	EventTokens = 0,

	-- Classic R6 slots; unique gear stores UID or recipe ID
	Equip = {
		Weapon = nil,
		Tool = nil,
		Head = nil,
		Body = nil,
		Shoes = nil,
	},

	-- Raw materials stack by (Id, IndexTier): { Id = "bone", Index = 2, N = 14 }
	-- Crafted unique gear stores English attribute keys and active Wear/Durability (breaks at 0, repairable while > 0):
	-- { Uid = "g_991", Id = "bone_spear", Wear = { Cur = 100, Max = 100 }, Traits = { Durability = 13, Hardness = 12, Flexibility = 8, Sharpness = 10 }, RareTrait = nil }
	Bag = {},
	Bank = {},

	-- Each dinosaur has a unique UUID and exactly one Location at a time.
	-- Runtime stats are derived from DinoConfig + Index + BaseLv + TameBonusLv + StatRoll.
	Dinos = {
		-- [uuid] = {
		--     S = "stego",
		--     Index = 2,             -- Origin ring Index (1..5)
		--     BaseLv = 25,
		--     TameBonusLv = 12,      -- Result of TameEff formula (capped by species max)
		--     StatRoll = 1.35,       -- Natural wild variance (0.80 - 1.50)
		--     G = "M",               -- "M" | "F"
		--     Location = "Stable",   -- "Stable" | "Active" | "Breeding" | "TradeEscrow"
		--     Mutations = {},        -- e.g., { Shiny = true, Weather = { Cosmic = true, Storm = true } }
		--     Mood = 100,
		--     LastFed = 0,           -- os.time()
		--     RecoverAt = 0,         -- os.time() recovery timestamp (0 = healthy)
		--     GrowAt = 0,            -- os.time() adulthood timestamp (0 = adult)
		--     Saddle = {},           -- items stored in mount saddle
		-- }
	},
	ActiveDino = nil,                 -- UUID of currently deployed dinosaur

	-- Island unlocks keyed by Level/Index progression (replaces legacy BoatTier)
	UnlockedIslands = {
		["01_Starter"] = { Unlocked = true, MaxIndex = 1 },
	},
	RanchUnlocked = false,
	RanchAccessCode = nil,            -- Only needed if Place A uses ReserveServer (Option 2)

	Dex = {},                         -- [species] = 1 (seen) | 2 (owned)
	Pity = {
		ShinyRolls = 0,
	},
	Eggs = {
		-- [eggUid] = { S = "stego", ParentA = uuid1, ParentB = uuid2, HatchAt = 0 }
	},
	RanchDecor = {
		-- Hard cap: 400 (free) / 1000 (VIP); compact tuple: { id, gx, gy, gz, rot }
	},

	Quests = { Daily = {}, Weekly = {} },
	Streak = { Day = 1, Last = 0 },
	PvP = {
		Bounty = 0,
		Kills = 0,
		Deaths = 0,
		VictimCooldowns = {},         -- [victimUserIdStr] = lastRewardOsTime
	},
	ProcessedReceipts = {},           -- Rolling PurchaseId list for idempotent ProcessReceipt
}
```

## Schema evolution and migration rules (fixed once live)

- **Pre-release (current phase)**: Because no live player profiles exist yet, the draft
  template above may be reshaped freely as scope changes.
- **Once live (Production / Soft Launch)**:
  - On profile load (`StartSessionAsync` + `Reconcile`), run sequential, idempotent
    migration functions keyed off `SchemaVersion`.
  - **Never rename or change the type of an existing key in place.** Always add new fields
    additively and migrate values forward safely.
