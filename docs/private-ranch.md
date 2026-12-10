# Private Ranch Island (Place A)

Design of Place A—the combat-free, kid-friendly personal sanctuary—along with its seven
functional zones and the hosting architecture trade-off. Scheduled for **Phase 2 (v1.5)**
(`docs/development-phase.md`).

## Purpose and safety rules

- Completely free of combat and PvP, enclosed by kid-friendly island borders.
- Gives casual and younger players a low-stress progression loop (feeding, breeding,
  fishing, gardening, decorating, museum collecting) without entering `LawlessPvPE` zones.
- Visiting friends have **read-only permissions**: guests can tour the island, fish, and
  socialize, but can never modify the owner's Bank, Stable, Breeding Nest, or placed decor.

## The seven connected zones

Connected by stone paths radiating from a central hub:

| Zone | Position | Function and mechanics |
|---|---|---|
| **Central Plaza** | Center | Arrival spawn point, Daily Quest Board, and *Invite Friend* button. |
| **1. Free-Roam Dino Pen** | North | Fenced pasture where collected dinosaurs (5 free slots; 20 via Gamepass) wander freely, can be fed for daily Mood/XP, and inspected for stats. Rendered client-side without `Humanoid` (`docs/security-and-performance.md`). |
| **2. House & Bank** | Northwest | 100% PvP-safe Bank chest (100 free slots; 300 via Gamepass). Includes 3 Armor Display Stands and Weapon Racks that act purely as **visual projections** of Bank items (never separate storage containers, preventing item-duplication edges). |
| **3. Egg Nest (Breeding)** | Northeast | Place 2 adult dinosaurs of the same species and opposite genders + breeding feed to produce an Egg that hatches offline (`os.time() + 2..8h`), with chances for color/stat mutations and Shiny rolls (`docs/dinosaurs-and-taming.md`). |
| **4. Workshop & Grid Decorator** | Southwest | Crafting bench for gear/kibble plus Grid Decoration Mode to place stylized-blocky Forma + Blender fences, lamps, and props. Hard cap: **400 objects free / 1,000 Ranch VIP**, stored as compact tuples `{ id, gx, gy, gz, rot }` to conserve DataStore budget. |
| **5. Fishing Pond & Garden** | Southeast | Relaxed, kid-friendly gathering: catch fish and harvest berries for feed/kibble ingredients without risking PvP islands. |
| **6. Dinodex Museum** | East | Displays miniature blocky statues of every owned species (`Dex[species] == 2`) and lets players claim Dinodex milestone rewards. |
| **7. Dock & World Portal** | South | Select any island in `UnlockedIslands` to return to Place B via `TeleportAsync`. |

## Hosting architecture options (open decision)

Two hosting topologies were evaluated for Place A. **Option 1 is the recommended technical
default**, while **Option 2 matches the initial pure-private preference**:

### Option 1 — Shared Ranch server with separated plots (recommended technical default)

- **How it works**: 6–8 players share one Place A server, each assigned an identical Ranch
  plot separated by **>= 1,500 studs**. With `StreamingEnabled` active, each player only
  streams and sees their own island (unless explicitly visiting a friend's plot).
- **Why recommended**:
  - Cuts server cold-start costs and teleport latency by ~80% compared to spinning up a fresh
    server per player.
  - Keeps Roblox's native *Join Friend* button working smoothly.
  - Preserves social-multiplier signals for Roblox's recommendation algorithm
    (`docs/growth-and-retention.md`).

### Option 2 — Pure 1-player `ReserveServer` (initial preference)

- **How it works**:
  - Allocates a dedicated private server per owner via
    `TeleportService:ReserveServer(RanchPlaceId)`.
  - Stores the access code in `MemoryStoreService` under `RanchSessions[OwnerUserId]` with a
    **120-second TTL refreshed every 45 seconds**.
  - Automatically evicts visiting guests **20 seconds** after the owner leaves.
  - Tracks `ReturnJobId` so players can attempt to return to their previous Place B server.
- **Trade-offs**: Higher teleport cold-start latency, smaller per-server `MessagingService`
  quotas (which is why live events rely on `MemoryStoreService`, see
  `docs/live-events-and-admin.md`), and extra session-lifecycle plumbing.

> **Decision trigger**: Lock Option 1 vs. Option 2 before beginning Phase 2 (v1.5)
> implementation.
