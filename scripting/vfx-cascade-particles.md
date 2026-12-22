# Particle effects on Shack (Cascade and Niagara)

Both systems work in the UE 5.1.1 Modkit. The kit's own effects are all **Cascade**; **Niagara also runs on Quest** [H, 2026-11-19]. The job is keeping effects cheap. Cascade facts come from Epic's UE 4.27 documentation.

## Kit effects to copy
| Folder under `/Game` | Systems |
|---|---|
| `impacteffects/Shack` | `P_Explosion_Shack`, `P_Impact_Generic_Shack`, `P_RocketExplosion_Shack`, `P_TankExplosion_Shack` |
| `impacteffects/Particles` | `P_Explosion`, `P_Blood_XLarge` |
| `Muzzles/Particles`, `Effects/ShackMuzzleFlash` | `P_Muzzle14`, `P_Muzzle35`, `P_Muzzle512`, `P_Muzzle_b_loop_01` |
| `Guns/RocketLaunchers/Particle` | `P_RocketTrail`, `P_RocketTrail_Shack` |
| `Vehicles/Particles` | `P_OptimizedFire`, `P_OptimizedFire_Shack`, `P_DestroyedTankSmoke` |
| `Weapons/BlowTorch/Particle`, `Items/TTTv2/Pipe` | `P_BlowTorch`, `P_BlowTorchSparks`, `P_PipeSmoke` |

**For Shack, start from a `_Shack` variant** where one exists. What differs from the PC version has not been compared [?].

Gun effects plug in at the gun's `MuzzleParticle` and the bullet and shell `SurfaceFX` ([custom guns](../items-guns-skins/custom-guns-items-and-skins.md)).

## Rules for Quest
- **CPU emitters.** GPU sprites have been reported not to render on Quest [?].
- **No particle lights** (deferred only, [Epic](https://dev.epicgames.com/documentation/unreal-engine/rendering-features-for-mobile-games-in-unreal-engine?application_version=5.1)) and no deferred decals. Fake glow with additive sprites.
- Do not rely on particle collision; depth and distance field collision are unavailable.
- **Overdraw is the main cost:** few, small, short-lived sprites; unlit or additive materials; SubUV flipbooks instead of many particles; no full-screen smoke.
- The Android profile sets `r.ParticleLODBias=20`, which should push Cascade to its lowest LOD [?]. Check how the lowest LOD of your effect looks on a headset.
- Occlusion culling is off, so set distance culling.
- Rain: one particle whose texture holds many drops gives density without a high particle count. A vanilla effect can be played through a [fake reference](gamelogic-proxies-and-modinitializer.md#community-notes-pavlov-discord) [?] (moderator, Pavlov Discord #ue5-help or #shack-modding, 2026-06..2026-09 and 2026-03..2026-06; Added 2026-12-22).
- Keep every asset in your mod folder, and test on a headset: the editor viewport does not show Quest limits.

## Cascade basics
- **Module** (one behaviour) → **Emitter** (one particle type) → **Particle System** (asset) → Emitter actor.
- Every emitter has **Required** (material, duration, loops) and **Spawn** (rate, bursts). Without **Lifetime**, particles never die.
- Emitters evaluate left to right, modules top to bottom.
- **Initial** modules set a value at spawn; **Over Life** modules change it.
- A **TypeData** module sets the emitter type: Sprite (default), Mesh, Ribbon, Beam, AnimTrail or GPU Sprites.
- Values can be constants, ranges, curves or **parameters** set from Blueprint.
- Lit particles need a lit material **and** Lit ticked in the system's LOD settings.

### Editor
Create with the Content Browser's Add menu (Particle System). Right-click empty space to add an emitter, right-click an emitter to add modules. **Solo** previews selected emitters. Shift+drag shares a module between emitters, Ctrl+drag copies it. The viewport has a Shader Complexity mode and particle count overlays.

### LODs
1. Finish the highest LOD first; modules can only be added or removed there.
2. **Regenerate Lowest LOD** makes a reduced copy (it deletes intermediate LODs).
3. In lower LODs, right-click a locked module → Duplicate or Share from Higher.
4. Cut spawn rate, secondary emitters and material cost.

System settings (select no emitter): **LODMethod** (Automatic, DirectSet, ActivateAutomatic), **LODDistances**, **LODDistanceCheckTime**. Shack scales view distances down, so check where switches happen on the headset.

## Niagara
- CPU simulation for small effects; give emitters **fixed bounds**.
- Use **Effect Types** for distance culling and instance limits.
- No Light renderer.
- Pool frequent effects (Spawn System → Pooling Method: Auto Release).

## Workflow
1. Duplicate the closest kit system into your mod.
2. Reduce emitters, spawn rates, lifetimes, sprite size and material cost.
3. Add LODs.
4. Hook it to the gun, bullet or Blueprint (Spawn Emitter at Location).
5. Measure on the headset ([profiling](../quest-and-performance/hardware-budgets-and-profiling.md#profiling)).

## Sources
Epic UE 4.27 documentation, base https://dev.epicgames.com/documentation/unreal-engine/ with `?application_version=4.27`: key-particle-concepts, cascade-particle-editor-reference, particle-system-level-of-detail-lod, vfx-optimization-guide, particle-lights.
