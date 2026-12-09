# Economy, currencies, monetization, and PolicyService compliance

Currency sinks and sources, non-pay-to-win Gamepasses, idempotent Robux receipt handling,
and strict Roblox `PolicyService` compliance (zero paid random items).

## Currencies

Vertical Slice v1 starts with `Coins` only (`docs/development-phase.md`), expanding to four
purpose-separated currencies across v1.5 and v2 so PvP, live events, and cosmetics never
distort core survival progression:

| Currency | Primary Sources | Primary Uses |
|---|---|---|
| `Coins` | Selling materials, island & daily quests, kills/bounties, fishing | Crafting/buying recipes, feed, long-term gear repairs (`docs/combat-and-gear.md`), basic Ranch decor |
| `PvPTokens` | Valid kills on `LawlessPvPE` islands, claiming Bounties, Supply Drops, future Guild War | Cosmetic PvP armor sets, weapon/travel-vessel skins |
| `EventTokens` | Live "Admin Abuse" events, `99_EventIsle`, Raid Bosses | Limited-edition Ranch decor, event skins, event kibble |
| `Gems` | Dinodex milestones, login streaks, achievements, Robux (non-RNG) | Stat-free cosmetics (vessel/ranch skins), non-RNG convenience speedups |

## Non-P2W Gamepasses

Gamepasses sell convenience, storage capacity, and cosmetic headroom—**never best-in-slot
weapons, armor, or combat stats**:

| Gamepass | Effect | Fair-play guardrail |
|---|---|---|
| **+Bank Storage** | Expands Bank from 100 → 300 slots | Convenience only; Bank is safe for everyone |
| **+Bag Capacity** | Expands Bag from 20 → 35 slots | Still subject to 30% per-stack PvP drop |
| **+Dino Slots** | Expands Stable capacity from 5 → 20 dinos | Still limited to **1 `ActiveDino`** in world |
| **Large Saddle** | +50% Saddle storage slots | Still subject to **30% per-stack PvP drop** (`docs/pvp-and-zones.md`) |
| **Ranch VIP** | Expands Grid Decor cap from 250 → 500 + themes | Purely cosmetic on Place A |

## Roblox `PolicyService` compliance

Roblox enforces regional legal restrictions on paid random items (loot boxes) and trading
paid items. Primal Dawn enforces compliance structurally:

- **Join-time policy lookup**: Call `PolicyService:GetPolicyInfoForPlayerAsync(player)` on
  `PlayerAdded` (wrapped via `PolicyServiceWrapper`) and cache the player's policy flags for
  the session.
- **Hard ban on Paid Random Items**:
  - Robux and `Gems` may **never** be used to buy, roll, or accelerate any randomized
    outcome (eggs, Shiny rolls, dinosaur weather mutations, kibble mutation odds, or rare
    craft-time gear traits).
  - All RNG loops strictly consume gameplay-earned materials and gameplay/offline timers.
- **Idempotent `ProcessReceipt` for DevProducts**:
  - Every `MarketplaceService.ProcessReceipt` callback checks whether the transaction's
    `PurchaseId` already exists in the player's rolling `ProcessedReceipts` list.
  - On first receipt, the server grants the reward, records `PurchaseId`, and **waits for
    `ProfileStore`'s `OnAfterSave` confirmation** before returning
    `Enum.ProductPurchaseDecision.PurchaseGranted`.
- **v2 Trading policy gate**:
  - When player-to-player trading launches in Phase 3 (v2), the trade service must check
    `IsPaidItemTradingAllowed` for both participants and mark paid/Robux-sourced items as
    non-tradable.
