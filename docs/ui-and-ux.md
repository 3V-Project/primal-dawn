# UI architecture, HUD, menu suite, and cross-platform UX

ScreenGui standards, always-on Core HUD, 3D diegetic billboards, the complete Vertical Slice
v1 menu suite (including added survival/PvP UX modals), and cross-platform PC + mobile touch
layout rules for Primal Dawn.

## Roblox UI engineering standards

- **`ResetOnSpawn = false`**: Every persistent `ScreenGui` sets `ResetOnSpawn = false` and
   binds cleanly to character/profile state signals so respawning at a Campfire or docking at
  another island never wipes UI state or leaks connections.
- **Responsive scaling & safe areas**:
  - Build layouts with scale/flex (`UIListLayout`, `UIGridLayout`, `UIAspectRatioConstraint`,
    and resolution-adaptive `UIScale`) respecting mobile notch and thumbstick safe areas
    (`ScreenGui.ScreenInsets = Enum.ScreenInsets.CoreUISafeInsets`).
  - Keep touch tap targets **>= 48×48 px** on mobile while supporting standard PC hotkeys
    (`1–6` Hotbar, `Tab`/`B` Bag, `C` Craft, `J` Encyclopedia, `M` Island/Ring Info, `E`
    Interact, `F` Mount/Whistle).
- **Single active modal mutex**: Opening any full panel (Bag, Craft/Repair, Kiosk, Dock Ferry
  Map, Encyclopedia, Shop, Settings) closes other open modals cleanly and suppresses camera
  combat clicks.
- **Localization-ready (`EN` + `ID`)**: All UI strings resolve through centralized keys
  (English + Indonesian from soft launch) while internal code/item keys stay strictly in
  English (`docs/combat-and-gear.md`).

## Layer 1 — Core HUD (built first in M1 for early testing)

Kept uncluttered around the screen perimeter so dinosaur combat and scenery stay front and
center:

1. **Player Vitals & Currency Cluster (Top-Left / Bottom-Left)**:
   - `HP` bar and `Stamina` bar (flashes briefly when an action lacks stamina).
   - `Level` badge + compact `XP` progress bar.
   - `P-Stone` (`PStone`) live counter with floating `+P-Stone` delta feedback.
2. **Zone, Danger Ring & PvP Status Pill (Top-Center)**:
   - Displays current island name, concentric ring badge (**`Area 1–5 / Index 1–5`**), and
     zone contract (**`SAFE PvE`** green vs. **`LAWLESS PvP&E`** crimson).
   - **Status banners**:
     - **5-second Spawn Protection** countdown shield bar upon `LawlessPvPE` dock arrival or
       Campfire respawn (`docs/pvp-and-zones.md`).
     - **10-second Combat Tag** warning timer (`In Combat — Teleport & Bank Locked`) whenever
       hit in PvP.
3. **Single Active Quest Compass / Tracker (Top-Right)**:
   - Collapsible 1-objective tracker + directional compass marker guiding the 60-second
     onboarding hook without cluttering the screen (`docs/growth-and-retention.md`).
4. **Quick Hotbar & Durability Strip (Bottom-Center)**:
   - 5–6 quick-equip slots (`Weapon`, `Tool`, consumables/whistle) plus compact 3-slot R6
     Armor status icons (`Head`, `Body`, `Shoes`).
   - Each equipped gear icon renders a mini **Durability bar** (`green → amber → flashing red
     at < 15%`) so players receive clear visual warning before an item shatters permanently at
     `0/100` (`docs/combat-and-gear.md`).
5. **`ActiveDino` Mini-Widget (Left / Above Hotbar)**:
   - Shows deployed dinosaur portrait, HP bar, quick buttons (*Call / Recall Whistle*, *Open
     Saddle Storage*, *Mount*), or live **`RecoverAt` knockout cooldown** (`3–5m`) when KO'd.
6. **Mobile Touch Action Cluster (Bottom-Right, `TouchEnabled` only)**:
   - Ergonomic thumb buttons around the primary Attack/Use button: *Sprint*, *Aim /
     Secondary* (with soft aim-assist reticle), and context-sensitive *Mount Skill 1–4* +
     *Dismount* buttons when riding a dinosaur.
7. **Toast & Loot Feed (Right Edge)**:
   - Compact auto-fading stack pickup notifications (e.g., `+3 Bone (Index 2)`), Island/Ring
     entry banners, and system warnings.

## Layer 2 — World & Diegetic 3D UI (`BillboardGui`)

1. **Wild Dinosaur Overhead Tag & Spyglass Card**:
   - Compact overhead tag within close/mid range (and extended long-range card when aiming the
     **Spyglass**) displaying **Species**, **Level**, **`Index 1–5` ring tier**, **Gender
     (`M`/`F`)**, **`StatRoll` (`0.8x–1.5x`) quality badge**, active **Shiny/Mutation tags**,
     plus live **HP** and **Torpor** bars once engaged.
2. **Knockout Taming World Panel**:
   - Anchored above an unconscious dinosaur being tamed: live **Torpor decay bar** (with quick
     *Feed Narcotic* button), **Taming Progress bar**, **Tame Efficiency (`0–100%`)** with
     projected **`+TameBonusLv`**, preferred Kibble hint, and **2-Minute Ownership Lock**
     timer (`docs/dinosaurs-and-taming.md`).
3. **Custom Styled `ProximityPrompt` & Combat Floating Numbers**:
   - Stylized interaction prompts for Docks, Kiosks, Resource Nodes, Loot Chests, Campfires,
     and Passive Tame feeding; color-coded floating numbers for Normal Damage, Crit
     (`Sharpness`), and Torpor buildup.

## Layer 3 — Full Menu & Modal Suite (completed in M5)

1. **Bag & R6 Character Equipment Panel**:
   - 20-slot Bag grid (35 with Gamepass) showing `(Id, IndexTier)` stack badges, category
     filters, and quick trash/drop actions.
   - Classic R6 character preview with `Weapon`, `Tool`, and 3-slot Armor (`Head`, `Body`,
     `Shoes`) slots + active **3-Piece Set Bonus** indicator.
   - **Rich Item Tooltip**: Displays `Wear.Cur / Wear.Max` durability bar, all 4 English-keyed
     localized attributes (`Durability`, `Hardness`, `Flexibility`, `Sharpness`), and any
     rolled `RareTrait`.
2. **Crafting Bench & Gear Repair Panel**:
   - **Craft Tab**: Recipe list filterable by tier/slot; 2–3 material input slots with a
     highlighted **Slot 1 (Primary Attribute Source)** that shows a **live stat preview** of
     the resulting weapon/armor before confirming craft.
   - **Repair Tab**: One-click `P-Stone` repair list for all worn gear (`0 < Wear.Cur <
     Wear.Max`), highlighting `< 15%` critical items at the top.
3. **Dock Ferry Travel Map & Sailing Transition Screen**:
   - Stylized archipelago map showing all islands, clear **`SAFE PvE`** vs. **`LAWLESS
     PvP&E`** badges, Level/Index unlock requirements on locked islands, and featured
     resources/species.
   - **Lawless Confirmation Prompt**: Warns the player before departing to a `LawlessPvPE`
     island that **no Safe Zone exists at the Dock** (5s Spawn Protection only) and 30% of
     Bag/Saddle stacks drop on PvP death.
   - **2–3s Local Ferry Sailing Transition Overlay**: Smooth stylized ferry travel animation
     masking `RequestStreamAroundAsync` and `PivotTo` arrival (`docs/world-and-islands.md`).
4. **Safe-Dock Bank & Stable Kiosk Panel (`01_Starter`, `02_FernForest`)**:
   - **Bank Tab**: Fast 1-tap / split stack transfers between Bag and 100-slot PvP-safe Bank
     (300 with Gamepass).
   - **Stable Tab**: Browse owned dinosaurs (5 free / 20 Gamepass), inspect derived stats &
     mutations, view `RecoverAt` timers, swap `ActiveDino`, and manage **Saddle Storage**.
5. **Encyclopedia / Dinodex & Reverse Recipe Panel**:
   - **Dinodex Tab**: `Unseen` / `Seen` / `Owned` species entries, biome & favorite Kibble
     notes, milestone rewards, and the **Visible Shiny Pity Counter (`ShinyRolls / 500`)**.
   - **Materials & Reverse Lookup Tab**: Click any discovered material (e.g., `Bone Index 2`)
     to list every craftable weapon and armor recipe using it, filterable by Level/Index.
6. **NPC Outpost Shop & Quest Dialogue Panel**:
   - Sell surplus raw materials for `P-Stone`, buy starter consumables/recipes, and accept or
     turn in island quests.
7. **Death / PvP Drop Summary & Respawn Modal**:
   - Displays cause of death (species or attacker), itemizes **30% Bag/Saddle stacks lost**
     (on `LawlessPvPE`) alongside confirmation that **Equipped Gear & Bank stayed 100% safe**,
     and offers respawn at the **Island Campfire** or **Starter Safe Dock**.
8. **First-Join Loading Splash & Settings Modal**:
   - Fast non-blocking asset preloader with *Skip* button (preserving the 60-second hook).
   - Settings modal with independent **`BGM` / `SFX_World` / `SFX_UI`** volume sliders,
     **Reduce VFX** toggle (`docs/vfx-and-audio.md`), **Mobile Soft Aim-Assist** toggle, and
     **Language (`English` / `Bahasa Indonesia`)** selector.
