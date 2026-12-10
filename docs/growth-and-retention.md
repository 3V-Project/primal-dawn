# Progression pacing, retention loops, and Roblox growth strategy

Target session pacing from the first 60 seconds through endgame, anti-tedium and
anti-boredom mechanics, Roblox Home Recommendations optimization, and phased launch rules.

## Progression pacing curve

Designed so players experience immediate momentum within one minute and a steady cadence of
new unlocks from session 1 through week 2+ *(note: Ranch access and offline Egg hatching
below activate once Phase 2 / v1.5 launches; see `docs/development-phase.md`)*:

| Stage | Cumulative Time | Concrete Player Milestone ("Hook") |
|---|---|---|
| **60-Second Hook** | 0 – 1 min | Land directly on `01_Starter` (no extra loading screen) with starter tools, an active quest compass, and a Compy immediately in sight. |
| **Early Hook (Island 1 — PvE)** | 1 – 15 min | Min 2: craft weapon & kill Dodo → Min 4: passive-tame first Compy → Min 8: complete 3-piece Fiber armor set → Min 12: meet Tier 1 Level/Index unlock & unlock Ranch access. |
| **Step Up (Island 2 — PvE)** | 15 – 45 min | Select `02_FernForest` via Dock Menu (local transition animation), tame a fast Raptor mount, craft Bone armor + Tranq Arrows, test Area 2 ring. |
| **Main World (Island 3+)** | 45 – 120 min | Unlock `03_MistSwamp` and enter first `LawlessPvPE` challenges (Level >= 12), chase Supply Drops & Index 2–3 materials, start first offline egg hatch (2h timer). |
| **Mid-Game (Islands 4–5)** | Days 1 – 3 | Tame Pteranodon (island-bounded flyer) and T-Rex/Ankylosaurus (auto-gatherer), craft Obsidian armor, chase weather mutations, Lawless extraction runs & Area 4 rings. |
| **Late-Game (Islands 6–7)** | Days 4 – 7 | Craft Fur armor for `06_BlueGlacier` + tame Mammoth → unlock `07_CoralAtoll`, Spinosaurus/Plesiosaurus, and farm Index 5 core materials. |
| **Endgame (Island 8, Events & Guild War)** | Week 2+ | Weekly Giganotosaurus co-op raids, Dinodex completion + 1:500 Shiny pity grind, PvP Bounty leaderboard, Ranch decorating, weekend Live Events, and long-term Guild War on Lawless islands. |

## Anti-tedium and anti-boredom loops

### Anti-tedium (respecting player time)

- **Dock Kiosks** on safe islands let players swap `ActiveDino`, check recovery timers,
  claim eggs, and use the Bank without place-teleport loading screens.
- **Auto-gather mounts** (e.g., Ankylosaurus) harvest resource nodes automatically while
  moving past or attacking.
- **Random island loot chests** reward exploration off the beaten path.
- **Visible Shiny Pity Counter** prevents invisible RNG frustration.
- **Encyclopedia Reverse Recipe Lookup**: Clicking any material (e.g., `Bone Index 2`)
  instantly lists every craftable weapon and armor piece that uses it, filtered by
  Level/Index (`docs/combat-and-gear.md`).
- **Single active quest compass** keeps the next objective obvious for young and mobile
  players without HUD clutter.

### Anti-boredom (dynamic world variety)

- **Global weather cycle** rotates every **15–30 minutes**, applying temporary stackable
  mutations (`Cosmic`, `Storm`, `Frost`, `Ember`) to wild dinosaurs.
- **World Supply Drops** occur every **30 minutes** on `LawlessPvPE` islands, creating
  organic PvP skirmishes and extraction tension (`docs/pvp-and-zones.md`).
- **Role & set diversity**: Distinct dinosaur roles (runner, fighter, auto-gatherer, flyer,
  swimmer) paired with 3-piece armor set bonuses keep loadout choices meaningful.

## Roblox discovery algorithm and viral strategy

### Four Home Recommendations signals

1. **Thumbnail CTR (target >= 2–4%)**: High-contrast, bright blocky-stud compositions (R6
   avatar riding a dinosaur near an island border or boss) with zero tiny text; A/B test at
   least 3 variants in Creator Hub.
2. **60-Second Hook & Session Time (target >= 12–18 min)**: Zero extra loading screens in
   the first 10 minutes; first quest completed in under 4 minutes.
3. **Retention (D1 >= 12–18%, D7 >= 4–6%)**: Offline 2–8 hour egg hatching, visible shiny
   pity, rotating weather mutations, and consistent weekend Roblox Events (*"Notify Me"*)
   for Admin Abuse sessions (`docs/live-events-and-admin.md`).
4. **Social Multiplier**: **+10% XP and `P-Stone` bonus** when playing alongside friends in the
   same Place B server, backed by frictionless *Join Friend* support.

### Three 10-second viral clip moments (TikTok / YouTube Shorts)

1. A player under-geared for the inner core sneaking into **Area 5** and panicking while
   chased by a Stegosaurus or T-Rex.
2. High-stakes extraction carrying risky loot back toward the dock across a `LawlessPvPE`
   island.
3. The entire sky snapping dark as a live **Admin Abuse Meteor Shower** or **Colossal Boss**
   begins.

### Phased soft-launch discipline

- Soft-launch **Vertical Slice v1** with **English and Indonesian** localization from day
  one.
- **Hold major ad spend** until Day-1 retention and real-device FPS/memory telemetry across
  target 6–16 GB RAM mobile and PC devices are proven stable
  (`docs/security-and-performance.md`).
