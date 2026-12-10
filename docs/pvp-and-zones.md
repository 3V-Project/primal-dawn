# PvP, zone types, Lawless islands, and Guild War direction

Zone classification decoupled from island IDs, the separation of **PvE Leveling Islands**
from **Lawless (PvP&E) Islands**, death-drop and combat-logging enforcement, co-op boss
rules, and the long-term Guild War foundation.

## Decoupled `ZoneType` model

Combat and PvP rules are driven by `ZoneType` rather than hardcoding checks on island IDs,
allowing safe docks, PvE leveling zones, co-op raid arenas, and Lawless PvP&E battlegrounds
to coexist cleanly:

| `ZoneType` | Where it applies | Rules |
|---|---|---|
| `PvE` (`Safe`) | Dedicated PvE leveling islands (`01_Starter`, `02_FernForest`, and designated PvE mid-tier islands), **`PvE` island docks**, `99_EventIsle`, and Place A Private Ranch | Zero PvP. Safe onboarding, leveling, taming, banking, swapping dinos, and casual Dinodex progression. |
| `CoopRaidNoPvP` | `08_SkullRaid` (Giganotosaurus raid arena) and the active radius of live Colossal Dino spawns | Friendly fire is automatically disabled so all 15 server players cooperate against raid bosses without griefing. |
| `LawlessPvPE` | Dedicated **Lawless (PvP&E)** islands (`docs/world-and-islands.md`) | Open PvP + PvE high-risk/high-reward zones. Entry requires **Level >= 12** (blocks invincible low-level alt mules). Hosts Supply Drops, Cargo Extraction gates, Bounty hunting, and future **Guild War** objectives. |

## PvE Leveling vs. Lawless (PvP&E) islands (owner-locked)

- **Why separate islands instead of mixing PvP everywhere**:
  - Earlier drafts used an Opt-In Raider Flag across all islands 3–7. Separating **dedicated
    PvE leveling islands** from **dedicated Lawless (PvP&E) islands** gives both audiences a
    clearer contract:
    - Casual and younger players level, tame, and farm safely on PvE islands (and Place A
      Ranch) without ever stumbling into surprise PvP.
    - Competitive players enter Lawless islands knowing the entire island (including its
      landing Dock, with **no Safe Zone**) is an active PvP&E arena with richer materials,
      Supply Drops, Cargo Extraction tension, and `PvPTokens`.
- **Long-term Guild War foundation (Phase 3 / post-v2)**:
  - Dedicated `LawlessPvPE` islands are explicitly designed to support **Guild War** in the
    long term (e.g., territory/ring control, contested extraction gates, guild supply drops,
    and seasonal guild leaderboards). Guild mechanics are deferred until core survival,
    Ranch, and trading systems are stable (`docs/development-phase.md`).

### Guardrails inside `LawlessPvPE`

- **Level >= 12 entry gate**: Prevents throwaway Level-1 alt accounts from acting as loot
  mules or body-blockers.
- **No Safe Zone on Lawless Docks**: `LawlessPvPE` island docks do **not** have a Safe Zone;
  arriving players rely on **5-second Spawn Protection** (see below) to load in and orient.
- **Non-Bounty level-gap guard (technical default)**: Limit non-Bounty open-world PvP
  engagement spread (e.g., **<= 8 levels**, revisited when Guild War launches so guild
  fights remain fair and clear).
- **Cargo Extraction**: High-value Lawless loot is carried out through designated extraction
  gates or back to the island Dock, creating high-stakes extraction runs.

## Death penalties and anti-exploit guards

### 30% per-stack loot drop

- On a valid PvP death inside `LawlessPvPE`, the player drops **`math.floor(N * 0.3)` per
  stack** from both their **Bag** and their **non-equipped dinosaur Saddle**.
- **Why per-stack instead of random slots**:
  - Closes the "junk-slot dilution" exploit (filling a bag with single sticks/berries so
    valuable stacks rarely get picked).
  - Prevents the *Large Saddle* Gamepass from turning mounts into PvP-immune loot vaults
    (`docs/economy-and-monetization.md`).
- **What stays 100% safe**: All equipped gear (`Weapon`, `Tool`, `Head`, `Body`, `Shoes`)
  and everything stored in the **Bank** are never dropped.
- **Open edge case (`1 <= N <= 3`)**: Small stacks where `math.floor(N * 0.3) == 0` are
  tracked as an open balancing item under owner review (`docs/development-phase.md`).

### Combat-log penalty

- Every PvP hit updates `LastCombatTime` (`os.clock()`).
- If a player disconnects (`PlayerRemoving`) while `os.clock() - LastCombatTime <= 10`, the
  server automatically applies the 30% per-stack Bag/Saddle drop **before** `ProfileStore`
  flushes the player's save.
- Bank, Kiosk, Craft, and Dock Teleport transactions are also blocked during the 10-second
  combat window (`docs/security-and-performance.md`).

### Anti-farming and spawn protection

- **Victim cooldown (45 minutes)**: `PvPTokens` and Bounty increases enforce a 45-minute
  cooldown per `(killerUserId, victimUserId)` pair to prevent win-trading and alt-account
  token farming.
- **Spawn protection (5 seconds)**: Players receive **5 seconds** of PvP invulnerability
  upon respawning at a Campfire or arriving at a `LawlessPvPE` Dock. On dock arrival, the
  5-second timer starts **after** `RequestStreamAroundAsync` completes so arriving players
  are never killed while island geometry is streaming in, and cancels immediately if the
  player attacks first.
