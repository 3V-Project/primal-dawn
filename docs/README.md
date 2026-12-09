# Primal Dawn documentation

Design, gameplay, architecture, and roadmap documentation for **Primal Dawn**, a Roblox
blocky dinosaur survival, taming, concentric zone progression, and ranch-management game
optimized for low-end mobile devices (2–3 GB RAM).

These documents refine and split the original brainstorming blueprints (`proposal.md` and
`xdlands-privot-analisis.md`) into topic-focused engineering and design references. Each
file records what has been decided, what was rejected or superseded, and why.

## Decision status conventions

Decisions across `docs/` carry three levels of commitment:

- **Owner-locked**: Explicit product and design decisions fixed by the project owner (for
  example: classic blocky Roblox `Part` visuals, Dock Teleport travel instead of manual
  sailing, and ARK-style Torpor taming).
- **Technical default**: Recommended architecture or gameplay defaults chosen to protect
  low-end mobile performance, economy integrity, child safety, or anti-exploit guarantees.
  They stand unless the owner overrides them.
- **Provisional / open**: Working drafts expected to change as Vertical Slice v1 scope is
  finalized—most notably the Roblox Studio folder layout, service split, ProfileStore
  schema, and exact numeric balancing formulas.

## Documentation index

| When you… | Read |
|---|---|
| check game vision, core loop, blocky visual rules, R6 rig standard, rejected complexity, or IP/copyright guardrails | `docs/game-identity.md` |
| work on the 2-place world layout, island roster, Dock-only teleport travel, island borders, or concentric Area 1–5 rings | `docs/world-and-islands.md` |
| design or build Place A (Private Ranch Island), its 7 zones, or compare Ranch hosting options | `docs/private-ranch.md` |
| touch dinosaur kill drops, ARK-style torpor taming, Tame Efficiency, mounts, saddles, recovery, breeding, or mutations | `docs/dinosaurs-and-taming.md` |
| touch player stamina, weapons, tools, 3-slot R6 armor, material attributes & stacking, Encyclopedia reverse recipes, or long-term durability/repair | `docs/combat-and-gear.md` |
| touch `ZoneType` rules, PvE leveling vs. Lawless PvP&E islands, 30% death drops, combat-log penalties, co-op raids, or long-term Guild War | `docs/pvp-and-zones.md` |
| touch currencies, Gamepasses, `PolicyService` compliance, anti-paid-RNG rules, or `ProcessReceipt` | `docs/economy-and-monetization.md` |
| work on live "Admin Abuse" events, cross-server event sync, staff RBAC, or audit logging | `docs/live-events-and-admin.md` |
| review progression pacing, anti-tedium loops, Roblox discovery signals, viral hooks, or launch strategy | `docs/growth-and-retention.md` |
| enforce anti-dupe invariants, low-end mobile optimization, kinematic anti-exploit, or operational telemetry | `docs/security-and-performance.md` |
| inspect the provisional Roblox Studio layout, service boundaries, or draft ProfileStore schema | `docs/technical-architecture.md` |
| check roadmap phases (v1 / v1.5 / v2), current stage, or open decisions to lock before implementation | `docs/development-phase.md` |
