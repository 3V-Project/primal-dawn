# Dinosaurs, taming, mounts, and breeding

Core dinosaur lifecycle: kill rewards, ARK-style taming, mount controls and saddle storage,
knockout recovery (zero permadeath), breeding, shiny pity, and weather mutations.

## Kill vs. tame

Players choose how to interact with every wild dinosaur:

- **Kill**: Drops meat, hide, bone, biome-specific materials, and crafting/player XP.
- **Tame**: Captures the dinosaur as a persistent companion stored by unique UUID
  (`docs/security-and-performance.md`).

Wild dinosaurs display clear overhead info tags showing **species**, **Index tier**,
**StatRoll (`0.8x–1.5x`)**, **gender (`M`/`F`)**, and any active **mutation tags**.

## ARK-style taming (owner-locked)

> **Rejected**: The early draft's one-thumb rodeo minigame was dropped in favor of ARK-style
> Torpor + Tame Efficiency taming.

Two taming methods cover early-game onboarding through endgame apex species:

### 1. Passive Tame (small / starter dinosaurs)

- Feed berries or preferred food directly without knocking the dinosaur unconscious.
- Used for early onboarding (e.g., Compy and Dodo on `01_Starter`) so players achieve their
  first tame within the first 4 minutes (`docs/growth-and-retention.md`).

### 2. Knockout / Torpor Tame (medium and large dinosaurs)

1. Fill the wild dinosaur's **Torpor** bar using blunt weapons (e.g., Wooden Club) or
   Tranquilizer Arrows until it collapses unconscious.
2. Supply its favorite **Kibble** (highest efficiency) or regular food.
3. Maintain its Torpor using **Narcotics / Sedative Herbs** over the taming window
   (**~20–90 seconds** depending on species/Index).
4. **Tame Ownership Lock (2 minutes)**: Once a player initiates a knockout tame, the server
   locks taming ownership for 2 minutes so other players cannot steal or snipe the tame.

### Tame Efficiency (`0–100%`) and bounded level cap

- Starts at 100% on a clean knockout and drops sharply if the dinosaur takes extra damage
  while unconscious, or drops faster when fed regular food instead of its favorite Kibble.
- Computes post-tame level under a controlled species cap:

$$\text{TameBonusLv} = \lfloor \text{WildBaseLv} \times 0.5 \times \text{TameEff} \rfloor$$

$$\text{FinalLv} = \min(\text{WildBaseLv} + \text{TameBonusLv},\; \text{SpeciesMaxLvCap})$$

- **Why bounded bonus + `StatRoll` (`0.8x–1.5x`)**: An earlier sketch allowed extreme level
  gaps (such as `30 + 200` vs. `+10`), which would lock casual players out of bosses and
  Lawless PvP&E. Pairing a bounded `0.5 * TameEff` level bonus with a `0.8x–1.5x` natural
  `StatRoll` keeps hunting 95–100% Tame Efficiency / `1.5x` rolls highly rewarding without
  making standard tames obsolete.
- **Dynamic stat derivation (provisional architecture)**: Rather than snapshotting mutable
  `Stats` tables into player saves, a dinosaur's runtime stats are derived from its species
  config (`DinoConfig`) plus its saved `Index`, `BaseLv`, `TameBonusLv`, and `StatRoll`
  (`docs/technical-architecture.md`), keeping balance patches clean across existing tames.
  See `docs/world-and-islands.md` for the provisional `IndexScaling[1..5]` baseline.

## Mounts, roles, and saddle storage (owner-locked)

> **Removed**: Manual `PEDAL` mount controls were removed in favor of native directional
> movement.

- **Active limit**: Each player may deploy at most **1 `ActiveDino`** in the world at a
  time; all other owned dinosaurs remain safely in the Stable (or Ranch/Breeding).
- **Cross-platform controls**: Mount movement reads the rider's
  `Player.Character.Humanoid.MoveDirection` (never adding a `Humanoid` to the dinosaur rig),
  automatically supporting PC WASD, mobile virtual thumbstick, and gamepad, paired with
  dedicated action skill buttons on screen.
- **Distinct species roles**:
  - **Fast runner** (e.g., Raptor) for rapid island traversal.
  - **Fighter** (e.g., T-Rex, Carnotaurus, Spinosaurus) for high-Index combat and bosses.
  - **Auto-gatherer** (e.g., Ankylosaurus) that automatically harvests resource nodes while
    moving past or attacking them (`docs/growth-and-retention.md`).
  - **Flyer** (e.g., Pteranodon) constrained within island borders and storm/altitude limits.
  - **Aquatic swimmer** (e.g., Plesiosaurus, Sarcosuchus) for coastal/lagoon zones.
- **Stylized-blocky saddle & storage attachments**: Saddles and storage chests (authored as
  Forma + Blender `MeshPart`s) attach to the dinosaur's back bone/anchor via
  `WeldConstraint` (`CollisionFidelity = Box`, `Massless = true`, `CanCollide = false`,
  `CanTouch = false`, `CanQuery = false`). Items placed inside the saddle travel with the
  mount (subject to PvP drop rules on `LawlessPvPE` islands; see `docs/pvp-and-zones.md`).

## Knockout recovery (zero permadeath)

- Dinosaurs **never die permanently**.
- When an `ActiveDino` reaches 0 HP, it is knocked out and enters a recovery cooldown
  (`RecoverAt = os.time() + 3..5 minutes`) before automatically recovering.
- Players can check recovery timers or swap to another healthy dinosaur at Safe-island Dock
  Kiosks without returning to the Ranch.
- Items stored in a knocked-out dinosaur's Saddle remain accessible to the owner.

## Breeding, growth, shiny pity, and weather mutations

- **Breeding**: Pair 2 adult dinosaurs of the same species and opposite genders (`M` + `F`)
  with special breeding feed at the Ranch Egg Nest (`docs/private-ranch.md`).
- **Offline timers**:
  - Eggs hatch offline using wall-clock timestamps (`HatchAt = os.time() + 2..8 hours`),
    driving Day-1 and Day-7 return visits without requiring server loops.
  - Hatched babies grow into adults on an offline timer (`GrowAt`).
- **Shiny rolls and Pity Counter**:
  - Base Shiny probability is **1:500**, paired with a **visible Pity Counter** in the UI so
    players always see tangible progress toward a guaranteed shiny.
- **Stackable weather mutations**:
  - Global weather cycles and live events apply temporary mutation traits to wild dinosaurs
    — **`Cosmic`**, **`Storm`**, **`Frost`**, and **`Ember`** — which can **stack** on a
    single dinosaur.
- **Anti-paid-RNG boundary**: Neither Robux nor `Gold` may ever be spent to buy eggs, roll
  shinies, or speed up RNG mutation outcomes (`docs/economy-and-monetization.md`).
