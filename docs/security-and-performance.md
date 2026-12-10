# Security, anti-dupe invariants, performance, and observability

Non-negotiable engineering invariants covering data integrity, anti-duplication, server and
client performance budgets (6–16 GB RAM modern mobile & PC target, 15-player servers),
kinematic anti-exploit checks, and operational telemetry. Unlike the provisional folder
layout and schema in `docs/technical-architecture.md`, these invariants hold regardless of
how code and tables are organized.

## Eight layers of anti-dupe and data integrity

1. **Safe cross-place teleport sequence**:
   - Lock `PlayerState = "Teleporting"` (reject all inventory, bank, craft, and pet
     mutations immediately).
   - Call `Profile:EndSession()` and wait until `OnAfterSave` completes.
   - Invoke `pcall(TeleportAsync)` with a `TeleportService.TeleportInitFailed` listener that
     retries up to 3 times, then either cleanly re-acquires the profile session or kicks
     safely. Never leave an active player interacting without a locked session.
2. **Per-player State Mutex (`Idle | Trading | Teleporting | Dead`)**:
   - Bank, Dock Kiosk, Craft, and Teleport transactions mutually exclude one another and are
     blocked whenever `os.clock() - LastCombatTime <= 10` (`docs/pvp-and-zones.md`).
3. **Synchronous 1-tick mutations + rate limiting**:
   - Every item or dinosaur debit and credit runs synchronously within a single tick with
     zero `task.wait()` yields in between, paired with a **0.3-second per-remote rate
     limit**.
4. **UUID single-location invariant**:
   - Every owned dinosaur has a globally unique UUID and exists in exactly **one**
     `Location` at a time (`"Stable"`, `"Active"`, `"Breeding"`, or `"TradeEscrow"`).
   - State transitions update the location pointer in place; never clone dinosaur tables.
5. **Zero-trust `TeleportData`**:
   - Cross-place `TeleportData` carries only `TargetIsland` and a logging `CorrelationId`.
   - The destination server always re-validates destination access against the player's
     loaded `Profile` (`UnlockedIslands`) from DataStore.
6. **Two-phase Trade Escrow Receipt (Phase 3 / v2)**:
   - Dual simultaneous saves are rejected.
   - When both players confirm a trade, both lock into `"Trading"`, the server writes a
     `TradeId` escrow record to DataStore/MemoryStore first, debits the sender and waits for
     `OnAfterSave`, and only then credits the recipient.
   - Enforce a **>= 15-second cooldown** between trades to stay clear of Roblox's 6-second
     per-key DataStore write throttle.
7. **Runtime Kill-Switch (30-second cache)**:
   - Configuration flags stored in MemoryStore/DataStore allow staff to disable `Trade`,
     `QuickSend`, `AdminEvents`, or `RanchTeleport` across live servers within 30 seconds
     without shutting down the entire experience if an exploit surfaces.
8. **Material stacking by `(Id, IndexTier)` (inventory & DataStore anti-bloat)**:
   - Raw materials never store randomized per-drop stats; they stack strictly by
     `(Id, IndexTier)` (`docs/combat-and-gear.md`) so the 20–35 slot Bag and `ProfileStore`
     JSON stay strictly bounded.

## Six layers of server & client performance (6–16 GB RAM target)

1. **Ban `Humanoid` on wild and Ranch dinosaurs (Roblox server CPU guard)**:
   - Server simulates all dinosaur AI in pure Luau state tables: max **90–120 active wild
     dinosaurs per server**, sleeping automatically when no player is within **450 studs**,
     ticking at **0.15–0.25 seconds**.
   - Server broadcasts compact position/state snapshots via `UnreliableRemoteEvent` at
     **8–10 Hz** with smooth client interpolation.
   - Client instantiates pooled Skinned `MeshPart` + `Bone` (`AnimationController` +
     `Animator`) rigs (`2,000–6,000 tris`, `25–40 bones`) and plays animations only for
     dinosaurs visible within **<= 400 studs** (local visibility/frustum + distance culling,
     pausing `Animator` tracks beyond range).
2. **Scoped `StreamingEnabled`**:
   - Islands use `ModelStreamingMode = Default` (never `Atomic` on a whole island).
   - Use `Atomic` / `Persistent` only for compact critical landmarks (**< 100 parts/meshes**),
     such as the Dock teleport point and island Campfires.
   - Before intra-place `PivotTo` island travel, hold the player character and call
     `player:RequestStreamAroundAsync(targetPos, timeout)`.
3. **Island geometry, `MeshPart`, and lighting budget**:
   - Target budget of **8,000–12,000 static parts / Forma+Blender `MeshPart`s per island**
     with `RenderFidelity = Automatic`.
   - Pair clean color-blocked textures / `SurfaceAppearance` and `MaterialVariant` slabs
     with atmospheric lighting (`ShadowMap` / `Future`, `Atmosphere`, biome fog, and
     emissive accents) rather than spamming hundreds of per-face `Texture` instances.
4. **Lightweight physics flags**:
   - Every non-colliding decorative prop, R6 armor piece, and dinosaur saddle/chest
     `MeshPart` must set `CollisionFidelity = Box`, `Massless = true`, `CanCollide = false`,
     `CanTouch = false`, and `CanQuery = false`.
5. **Event- and timestamp-driven timers (no polling loops)**:
   - Resource node respawns use `task.delay`.
   - Egg hatching (`HatchAt`), baby growth (`GrowAt`), and dinosaur knockout recovery
     (`RecoverAt`) compute elapsed time via `os.time()` deltas.
6. **Focused server cap**:
   - Adventure World (Place B) is capped at **15 players per server**.

## Kinematic anti-exploit and observability

### Kinematic Watchdog (2–4 Hz)

- The client retains `NetworkOwnership` of its ridden mount so mobile touch controls stay
  responsive.
- Server runs a **2–4 Hz** watchdog verifying:
  - Horizontal speed (`<= MaxSpeed * 1.25`)
  - Flight altitude (rejects sustained elevation if the mount is not an authorized flyer such
    as a Pteranodon, and enforces island border clamping)
- Violations trigger a server-side rubber-band (`PivotTo`) back to the last valid position.
- Dedicated `CollisionGroup` rules separate player/mount collisions to eliminate Roblox
  physics fling bugs.

### Critical operational telemetry

Track and alert on four production health signals:
- Failed `TeleportResult` rates (especially cross-place Place B ↔ Place A teleports)
- `ProfileStore` session lock acquisition latency
- `ProcessReceipt` errors or retries
- Client memory (`Stats:GetTotalMemoryUsageMb()`) and FPS, segmented explicitly for touch
  devices (`UserInputService.TouchEnabled`) so mobile regressions are caught before ad spend
  (`docs/growth-and-retention.md`).
