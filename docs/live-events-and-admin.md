# Live events ("Admin Abuse") and staff RBAC

Architecture for cross-server live events, whitelisted event presets, staff role boundaries,
and tamper-resistant audit logging. Scheduled for **Phase 2 (v1.5)**
(`docs/development-phase.md`).

## Cross-server event synchronization (technical default)

- **Why `MessagingService` alone was rejected**: `MessagingService` is fire-and-forget,
  drops messages for servers that boot mid-event, and has tight per-server publish/subscribe
  quotas—especially if 1-player Ranch servers are used (`docs/private-ranch.md`).
- **Adopted pattern (`MemoryStoreService` + wake-up ping)**:
  - `MemoryStoreService` holds the authoritative `ActiveGlobalEvent` record:
    `{ EventId, Preset, StartsAt, EndsAt, Seed }`.
  - `MessagingService` is used **only** as an instant wake-up ping so running servers react
    immediately.
  - Newly booted servers and players returning from Place A read `ActiveGlobalEvent` on
    startup and poll `MemoryStoreService` every **30–60 seconds** as a self-healing fallback.
- **Runtime Kill-Switch**: Live events can be halted globally within 30 seconds via the
  runtime kill-switch flag (`docs/security-and-performance.md`).

## Whitelisted event presets

Live "Admin Abuse" sessions run on predictable weekend schedules (paired with Roblox Events
*"Notify Me"* announcements, `docs/growth-and-retention.md`) using strictly bounded,
pre-tested presets so events create memorable spectacle without breaking island progression:

| Preset | Gameplay Effect | Economy Guardrail |
|---|---|---|
| **Meteor Shower** | Sky darkens and meteors fall across islands; dinosaurs tamed during the window gain the **`Cosmic`** mutation tag. | Cosmetic/collectible mutation; no direct currency inflation. |
| **Golden Crate Rain + Area 5 Frenzy** | Golden loot crates rain across islands while mutated Index 5 dinosaurs spawn in inner rings. | Per-`UserId` / per-`EventId` claim cap. |
| **Colossal Dino Spawn** | A giant boss spawns inside a `CoopRaidNoPvP` zone; all contributors earn `EventTokens`. | Friendly fire disabled; bounded contributor reward. |
| **Short World Mutators (15–20 min)** | Fun temporary physics/scale twists such as Low Gravity or 3× Giant Dinosaurs. | Strict per-`UserId` / per-`EventId` claim cap so players cannot leapfrog island tiers. |

## Staff RBAC and operational security

- **Owner**: May trigger **whitelisted event presets only**. Arbitrary `loadstring`
  execution and open production Command Bars are strictly banned.
- **Moderators**: Scoped strictly to **Kick**, **TempBan** (mandatory reason string), and
  **Mute / Unstuck**. Moderators have zero permissions to spawn items, currencies (`P-Stone`,
  `Gold`), dinosaurs, or XP.
- **Audit logging**:
  - Every staff moderation action and live-event trigger is recorded in a batched audit log.
  - Logs are flushed either to a dedicated external proxy endpoint or to a daily rotated
    `DataStore`—**never** directly to raw Discord webhook URLs (which Discord blocks from
    Roblox `HttpService`).
