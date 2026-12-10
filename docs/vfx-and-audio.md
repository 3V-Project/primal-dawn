# VFX, shaders, and audio architecture

Client-side visual effects pooling, Roblox engine `Highlight` limits, `SoundGroup` audio
routing, critical gameplay telegraph cues, and DMCA-safe audio registry rules for Primal
Dawn on 6–16 GB RAM mobile and PC devices.

## Client-only pooled VFX (`ClientVFXController`)

- **Zero server-side emitters (network & server CPU invariant)**:
  - The server **never** instantiates `ParticleEmitter`, `Beam`, `Trail`, or temporary VFX
    parts in `Workspace`.
  - Server services fire compact event payloads (or embed state flags inside the 8–10 Hz
    dinosaur `UnreliableRemoteEvent` snapshot), and `ClientVFXController` spawns effects
    locally only for observers within view range (`<= 400 studs`).
- **Burst pooling over continuous emitters (`100/s` mobile cap)**:
  - Store reusable VFX `Attachment`s and templates under `ReplicatedStorage/Assets/VFX`
    (never rely on local `rbxasset://textures/vfxpreview/...` paths—upload every texture).
  - Trigger one-shot impacts, sparks, **4×4 / 8×8 Flipbooks (`OneShot`)**, and shatter bursts
    via `ParticleEmitter:Emit(count)` on pooled `Attachment`s (never exceed Roblox's
    **100 particles/s** mobile per-emitter cap; layer emitters or size curves instead).
  - For `Trail`s on pooled weapons/projectiles, call **`Trail:Clear()`** right after
    teleporting or reassigning `CFrame` so streaks never span the map.
- **Roblox engine `Highlight` hard cap (`<= 255` active per client)**:
  - Roblox silently stops rendering `Highlight` instances beyond **255 simultaneous** per
    client, and **disabled `Highlight`s still count toward that cap**. Adding/destroying
    `Highlight`s also triggers geometry rebuild spikes, so **reuse and restyle** pooled
    instances instead of spamming `Destroy()`.
  - Never attach permanent `Highlight` instances to every wild dinosaur or resource node.
    Reserve `Highlight` strictly for:
    1. Brief local hit-flash feedback (`~0.1s` pooled).
    2. Current soft aim-assist / Spyglass inspection target (`1` instance).
    3. Active **5-second Spawn Protection** indicator on players at `LawlessPvPE` docks/spawns
       (`<= 15` players max).
- **Juice, Impact Frames & Trauma² Screen Shake (client-only)**:
  - Layer **local Hitstop** (`0.04–0.1s` animation/speed pause) + **Impact Frame** (brief
    `ColorCorrectionEffect` contrast/saturation flash + `BloomEffect` burst) on crits and
    heavy dinosaur slams.
  - Drive camera shake via **`trauma²`** summed sine waves (decaying in real time) applied
    in `RenderPriority.Camera`, removing the offset before Roblox's default camera step and
    re-applying after so camera aim never drifts.
- **`Reduce VFX` accessibility & comfort setting**:
  - Provide a player-togglable **Reduce VFX** switch in Settings that halves burst particle
    counts, disables screen shake, and softens weather/event overlays without hiding
    gameplay-critical telegraphs (such as boss AoE rings or Spawn Protection shields).

### Required VFX roster

| Category | Effect | Trigger & Gameplay Purpose | Phase |
|---|---|---|---|
| **Combat & Gathering** | Weapon swing `Trail` (`Trail:Clear()` on reuse), `4×4` Flipbook slash/impact bursts, squash & stretch projectiles, local Hitstop + Impact Frame (`ColorCorrectionEffect`), Trauma² shake, harvest chips | Immediate melee/ranged hit confirmation and tactile gathering feel | v1 |
| **Gear Durability** | Warning crack sparks (`< 15%` durability) + **Gear Shatter burst** (`0/100`) | Clear visual warning before permanent gear destruction (`docs/combat-and-gear.md`) | v1 |
| **Taming & Torpor** | Tranquilizer impact puff, unconscious dizzy/sleep (`Zzz`) loop on head bone, Tame Success burst | Distinguishes knocked-out taming targets from active/recovering dinosaurs (`docs/dinosaurs-and-taming.md`) | v1 |
| **PvP Spawn Protection** | Translucent shield shimmer / pooled `Highlight` (`5 seconds`) | Unmistakable visual contract on `LawlessPvPE` docks (where no Safe Zone exists) that an arriving player is temporarily invulnerable (`docs/pvp-and-zones.md`) | v1 |
| **Rarity & Mounts** | **Shiny** sparkle aura (Attachment particles, zero `Highlight`), mount dust/splash trails | Celebrates 1:500 Shiny tames and gives weight to Raptor/Stego/Sarco movement | v1 |
| **Weather & Live Events** | Stackable `Cosmic`, `Storm`, `Frost`, `Ember` dinosaur auras; Meteor Shower sky darkening & impact craters | Signals active weather mutation windows and weekend Admin Abuse events (`docs/live-events-and-admin.md`) | v1.5 |

## Audio architecture (`ClientAudioController`)

### `SoundService` routing (`SoundGroup` hierarchy)

All game audio routes through three `SoundGroup`s under `SoundService` so players can balance
levels independently in Settings:

1. **`BGM`**: Dynamic multi-track background music and biome ambience (crossfading smoothly
   between calm island exploration, `Area 4–5` inner-core tension, `LawlessPvPE` danger, and
   boss encounters).
2. **`SFX_World`**: 3D positional gameplay audio parented to pooled `Attachment`s in
   `Workspace.Terrain` (or active rig root parts) with bounded roll-off
   (`RollOffMode = InverseTapered`, `RollOffMaxDistance <= 180 studs`) and subtle
   `PlaybackSpeed` pitch variation (`0.94–1.06`) layered across multi-sample variations.
3. **`SFX_UI`**: 2D interface feedback (inventory equip, crafting anvil strike, Encyclopedia
   lookup, Dock travel whoosh, Shiny Pity milestone chime).

### Gameplay-critical audio telegraphs (v1)

- **Heavy attack telegraph (`Attack 3–4`)**: Distinct wind-up roar / stomp cue **0.4–0.6s
  before** high-Index dinosaur heavy attacks (`Area 2–5`) so riders and melee players can
  react.
- **Low-durability warning (`< 15%`) & break shatter (`0/100`)**: Metallic/wooden stress
  crack cue when equipped weapon or armor drops below 15% durability so players know to
  repair with `P-Stone` before permanent breakage.
- **Torpor knockout & taming**: Crisp tranquilizer thwack, heavy collapse thud on Torpor KO,
  and celebratory stinger on tame completion.
- **`LawlessPvPE` arrival stinger**: Low danger horn when docking at an open-PvP island to
  reinforce that no Safe Zone protects the dock beyond the 5-second Spawn Protection window.

### Centralized registry and DMCA compliance

- Store all `rbxassetid://` audio references in `ReplicatedStorage/Config/Sounds.lua` keyed
  by logical English identifiers (never scatter raw asset IDs across scripts).
- Every BGM track and SFX file must be authored in-house, commissioned, CC0/royalty-free with
  commercial Roblox clearance, or sourced from official Roblox-licensed audio catalogs
  (`docs/game-identity.md`).
