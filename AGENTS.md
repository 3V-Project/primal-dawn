# Primal Dawn

Roblox stylized-blocky dinosaur survival, ARK-style taming, concentric danger-ring
progression (`Area 1–5 = Index 1–5`), and personal ranch-management game built for modern
mobile and PC devices (6–16 GB RAM, max 15 players per Adventure World server).

Core direction: Stylized blocky/planar 3D `MeshPart` assets authored via **Forma + Blender**
(with Skinned `MeshPart` + `Bone` `AnimationController` dinosaur rigs and Classic R6 player
avatars), Dock-only teleport travel with local client transitions and bordered islands (no
manual ocean boat physics), dedicated PvE leveling islands separated from Lawless
(`LawlessPvPE`) islands (long-term Guild War foundation), four English-keyed material
crafting attributes (`Durability`, `Hardness`, `Flexibility`, `Sharpness`) with
`(Id, IndexTier)` stacking and primary-slot inheritance, and strict Roblox `PolicyService`
compliance (zero paid random items).

Current phase: **pre-production / design refinement** (no Roblox codebase or live player
profiles yet). Because Vertical Slice v1 implementation has not started, the Roblox Studio
folder hierarchy, service boundaries, and `ProfileStore` schema in
`docs/technical-architecture.md` remain **provisional** and will evolve with scope. What
each area defers on purpose is recorded in its doc under `docs/` and summarized in
`docs/development-phase.md`.

Decisions across `docs/` carry three commitment levels:

- **Owner-locked**: Explicit product/design decisions fixed by the project owner.
- **Technical default**: Recommended engineering or gameplay defaults protecting mobile
  performance, economy integrity, child safety, or anti-exploit invariants.
- **Provisional / open**: Working drafts expected to change as Vertical Slice v1 scope is
  finalized (folder layout, `ProfileStore` schema, exact numeric tuning formulas).

## Where the rest of the rules live

This file holds project-wide rules and the documentation index. Topic-specific design
decisions—what was chosen, what was rejected, and why—live in `docs/`, one file per area.
Once code directories exist, area-specific implementation rules will live in nested
`AGENTS.md` files; before touching an area, read its `AGENTS.md` and every file above it.

| When you… | Read |
|---|---|
| check game vision, core loop, Forma + Blender stylized-blocky visual rules, R6 rig standard, rejected complexity, or IP/copyright guardrails | `docs/game-identity.md` |
| work on the 2-place world layout, island roster, Dock-only teleport travel, island borders, or concentric Area 1–5 rings | `docs/world-and-islands.md` |
| design or build Place A (Private Ranch Island), its 7 zones, or compare Ranch hosting options | `docs/private-ranch.md` |
| touch dinosaur kill drops, ARK-style torpor taming, Tame Efficiency, mounts, saddles, recovery, breeding, or mutations | `docs/dinosaurs-and-taming.md` |
| touch player stamina, weapons, tools, 3-slot R6 armor, material attributes & stacking, Encyclopedia reverse recipes, or gear durability/repair | `docs/combat-and-gear.md` |
| touch `ZoneType` rules, PvE leveling vs. Lawless PvP&E islands, 30% death drops, combat-log penalties, co-op raids, or long-term Guild War | `docs/pvp-and-zones.md` |
| touch currencies, Gamepasses, `PolicyService` compliance, anti-paid-RNG rules, or `ProcessReceipt` | `docs/economy-and-monetization.md` |
| work on live "Admin Abuse" events, cross-server event sync, staff RBAC, or audit logging | `docs/live-events-and-admin.md` |
| review progression pacing, anti-tedium loops, Roblox discovery signals, viral hooks, or launch strategy | `docs/growth-and-retention.md` |
| build or modify the Core HUD, 3D billboards, full menu panels, mobile touch controls, or Ferry travel/death modals | `docs/ui-and-ux.md` |
| work on client-side pooled VFX, `Highlight` limits, `SoundGroup` architecture, gameplay audio cues, or Reduce VFX settings | `docs/vfx-and-audio.md` |
| enforce anti-dupe invariants, server/client performance budgets, kinematic anti-exploit, or operational telemetry | `docs/security-and-performance.md` |
| inspect the provisional Roblox Studio layout, service boundaries, or draft ProfileStore schema | `docs/technical-architecture.md` |
| check roadmap phases (v1 / v1.5 / v2), current stage, or open decisions to lock before implementation | `docs/development-phase.md` |

## Layout

```text
AGENTS.md                   Project-wide rules and docs index (this file)
TODO.md                     Vertical Slice v1 milestone walkthrough and execution checklist (M0–M8)
docs/                       Refined design decisions, invariants, and why — read via the index above
```

> Roblox/Rojo source directories are not yet created; see `docs/technical-architecture.md`
> for the provisional Studio hierarchy and `docs/development-phase.md` for Vertical Slice v1
> scoping.

## Rules for every task

- **Read every `docs/*.md` file related to the task IN FULL, from the first line to the
  last, before you build, change, review, or discuss anything.** Related means every file
  the index above points to for what the task touches, and every doc those files send you
  to. A partial read, grep hit, or relying on memory is not reading it. When you report,
  name the docs you read in full.
- **`docs/` is the single source of truth.** Any earlier brainstorming notes outside `docs/`
  are superseded; resolve conflicts using `docs/`.
- **Record design decisions in `docs/`.** Any new decision made with the owner—what was
  chosen, what was rejected, and why—goes in `docs/`, one file per area, with a row in the
  index above. `AGENTS.md` says *what to do*; `docs/` says *why*.
- **Respect deferred scope.** Features explicitly scoped to Phase 2 (Place A Private Ranch,
  Live Events, Weather Mutations) or Phase 3+ (Player Trading, Guild War) are deferred on
  purpose—do not build them unless the owner asks.
- **Keep internal identifiers in English.** Code, config, and save keys use English (for
  example: `Durability`, `Hardness`, `Flexibility`, `Sharpness`); player-facing UI copy is
  localized (English + Indonesian).
- **Never violate hard invariants.** Forma + Blender stylized-blocky `MeshPart` pipeline &
  Classic R6 player avatars (`docs/game-identity.md`), zero `Humanoid` on wild/ranch
  dinosaurs and anti-dupe guards (`docs/security-and-performance.md`), client-only VFX &
  `<= 255` `Highlight` budget (`docs/vfx-and-audio.md`), and `PolicyService` anti-paid-RNG
  rules (`docs/economy-and-monetization.md`) are non-negotiable.
- **Push back on a design decision you disagree with** instead of implementing it silently.
  Name the problem, explain what you would do instead and why, and let the owner make the
  final call; once they have, follow what they chose.
