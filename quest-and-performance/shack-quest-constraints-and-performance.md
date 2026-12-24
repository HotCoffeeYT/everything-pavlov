# Shack and Quest constraints

The rules a Shack mod has to follow, with the kit settings behind them. Config values are **[V]** (read in the older `Pavlov-Shack` kit branch; not compared with `5.1.1`, the [branch to use](../getting-started/environment-setup.md#modkit)). Related: [limits and workarounds](modkit-limits-and-workarounds.md), [budgets and profiling](hardware-budgets-and-profiling.md), [rendering reference](ue51-rendering-materials-and-lighting.md).

## Checklist
- All lights **Static**. No dynamic shadows, movable local lights or post-processing.
- Level textures **512 px**; UVs within **0–1**.
- Prefer the kit's Shack materials.
- Low draw calls and triangles ([budgets](hardware-budgets-and-profiling.md#draw-call-and-triangle-budgets)).
- Everything inside the mod folder; keep the download small.
- 10 or fewer players recommended per server (maximum 24).

## Renderer
Mobile forward, Vulkan, arm64, MSAA 4×, mobile HDR **off**, multiview on, ASTC. Mods cannot change project settings.

### Android scalability settings

| Setting (levels 0 to 3) | Value |
|---|---|
| MSAA | 4× at every level; post-process AA off (`r.PostProcessAAQuality=0`) |
| Shadows | `r.ShadowQuality=0`, 1 cascade, `r.Shadow.MaxResolution=512`, distance field shadows off |
| View distance scale | 0.5 / 0.7 / 1.0 / 1.0 |
| Skeletal mesh LOD bias | 0 / 1 / 0 / 0 |
| Resolution | 50 / 80 / 90 / 100% |

The Windows and Android device profiles both set `pv.GunTransformOptimizations=1`; Android also sets `pv.GunOptimizations=1`. A member also names the console commands `GunOptimizations`, `AvatarMinLOD` and `AvatarDistanceScale` in Shack [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-01..2025-05; Added 2026-12-22); the last two are not in the kit configs read here.

## Lighting
- `r.MobileNumDynamicPointLights=0`, `r.Mobile.Forward.EnableLocalLights=False`, movable directional lights off, `r.ShadowQuality=0`.
- The "Dynamic Shadows 2" mod is **PC only**. A Modkit Wizard says the earlier "dynamic shadows 1" mod fakes shadows with an orthographic scene capture projected onto a plane at each player's feet, which gets costly with many players [?] (Pavlov Discord #ue5-help or #shack-modding, 2026-06..2026-09; Added 2026-12-22).
- Static light count is not limited, but bake time grows.
- Reflection captures are required (weapons render black without them); use a reasonable number, such as one box per room.

## Textures
The community rule is **512×512** for world textures. Keep UVs in 0–1, or surfaces look pixelated.

The Android device profile sets these maximum sizes per texture group:

| Group | Max | Group | Max |
|---|---|---|---|
| World | 512 | Weapon | 2048 |
| WorldNormalMap | 256 | WeaponNormalMap | 1024 |
| WorldSpecular | 128 | WeaponSpecular | 512 |
| Character, CharacterNormalMap | 1024 | UI | 512 |
| Project01 | 4096 | Project02 / 03 / 04–10 | 2048 / 1024 / 512 |

- The official Shack material guide puts level textures in **Project Group 01**, which the profile barely caps, so set **Maximum Texture Size** yourself.
- Whether the shipped game applies these caps is untested [?].
- Big landscapes: a Modkit Wizard relayed that the developers said they would raise the maximum size of the terrain heightmap and weightmap texture groups. A second-hand statement of intent, undated; whether it shipped is unknown [?] (Pavlov Discord #ue5-help; Added 2026-12-22).
- **Landscape size (disputed)** [?] (Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22). A Modkit Wizard says texture group maximum sizes come from the Modkit's project config, and a landscape over 256×256 gets blocky because several vertices share one heightmap pixel (2026-03..2026-06); later, that landscape total resolution cannot exceed 256×256 in most cases (2026-07..2026-12). Another Modkit Wizard says the limit was 128 or 256, that a newer `DefaultDeviceProfiles.ini` shared by a moderator raises it to 512×512, and that landscapes looking like "puke" in game are this limit (2026-09..2026-11). A mod cannot ship project settings, so whether that ini reached players' games is unclear. Unresolved.
- Texture group limits are applied at cook time, and textures above a group's cap (for example 4096) are clamped; the lightmap texture group's cap is 4096, set by the developers, per Modkit Wizards [?] (Pavlov Discord #ue5-help or #shack-modding, 2026-04..2026-07, 2026-06..2026-09; Added 2026-12-22).
- Rule of thumb: props and items at 512 or below; larger only for firearms and large map surfaces.
- **ASTC:** neither project config sets a quality, so the engine default applies: 6×6 blocks, 3.56 bits per pixel (512² ≈ 116 KiB, 155 KiB with mips). A per-texture Compression Quality can pick smaller blocks (4×4 is visibly sharper at 2.25× the memory).

## Materials
- Kit Shack materials (`CustomMapTools/Content/Materials/Shack`): `M_Shack_Rough_Simple`, `M_Shack_Rough_Precise`, `M_Shack_Rough_Emmisive`, `M_Shack_OnlyEmmisive`, `M_Shack_PlainColor`, `M_Shack_Masked`, `M_Shack_Translucent`. Make instances; do not edit the base.
- Names are swapped for two: `M_Shack_Masked` uses the **Translucent** blend mode and `M_Shack_Translucent` the **Masked** one [E]. Choose by blend mode.
- Using them is recommended, not required: a custom unlit master material renders in Shack [H, 2026-11-19]. A lit custom master has not been checked [?]. Lit custom materials (DefaultLit, Fully Rough, emissive floor) on movable instanced static meshes in a gamemode mod cooked for Android without `Failed to compile Material`; headset rendering untested [?] (Added 2026-12-09, UE 5.1.1 Modkit).
- Official cost rules ([Best practices for Shack materials](../community-and-modio/guides/best-practices-for-shack-materials.md)): base colour only, Fully Rough, shared samplers, Project Group 01, VertexInterpolator for UV maths, "Time" nodes with a period.

### Masked materials
Masked is expensive on Quest unless you use these ([guide](../community-and-modio/guides/masked-materials-shack.md), Marco_G17):
1. **Use Alpha to Coverage** (material → Mobile → Advanced). Most important.
2. Texture **Scale Mips for Alpha Coverage**, threshold about 0.75.
3. **Adjust Max Alpha** 1–10 (not for binary alpha).

Translucent and masked layers cause overdraw; use them sparingly. Masked-out pixels are still processed, so trim the unused area of foliage cards in the mesh, per a Modkit Wizard [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-11..2026-03; Added 2026-12-22).

### Material features reported not to work
Community statements [?] (Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22): **PerInstanceRandom** does nothing in Shack materials (2025-05..2025-08); **SceneDepth** does not work (2026-07..2026-12), which fits the [HLSL note](modkit-limits-and-workarounds.md#hlsl) that depth reads are probably unavailable.

## Collision and physics
- "Use Complex as Simple" is a quick fix for player collision; check with the Player Collision view mode.
- Chaos physics runs on one thread at a 20 Hz async step (`AsyncFixedTimeStepSize=0.05`). Use few simulating props; animate doors with timelines. A Modkit Wizard calls Chaos in 5.1.1 buggy: thrown items lag and teleport [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-12..2026-04; Added 2026-12-22).

## Culling
Dynamic occlusion culling is **off**, and view distances are scaled down (0.5× or 0.7×; Quest 3 0.75× per a moderator [?], Pavlov Discord #ue5-help, 2026-10, Added 2026-12-22). See [draw calls](modkit-limits-and-workarounds.md#draw-calls), including a [community report on precomputed visibility](modkit-limits-and-workarounds.md#2-precomputed-visibility).

Community statements [?] (Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22):
- Text render components get a draw distance from the **Set Max Draw Distance** node in Blueprint; an editor utility can set many at once (2025-12..2026-04).
- Many LODs on reused, non-instanced meshes (guns, items, skins) may cost more than they save; a Modkit Wizard's theory. Instances of one HISM share one LOD (2025-08..2025-09).
- Painted foliage batches into one draw call per mesh; set distance culling on the foliage instanced mesh (2025-10..2025-11).

## Effects and audio
- Cascade (used by the kit, with `_Shack` variants of heavy effects) and Niagara both work; keep to CPU simulation, no particle lights. See [VFX](../scripting/vfx-cascade-particles.md).
- Reverb is disabled (`au.DisableReverbSubmix=1`).

## Lightmap budget
- The Lightmap Density view treats 0.2 texels/cm as ideal (green) and 0.8 as too dense (red). On Quest budgets most real rooms will read blue.
- Set resolution per component and cap large surfaces around 128; small props 32–64.
- Measured on one large map: about 4.5 bytes per texel in the editor; Production bake 17 minutes at 15.3M texels and 45 minutes at 98.6M.
- To undo a bake, restore the matching `.umap` and `_BuiltData.uasset` pair with the map unloaded.

## Blueprint and widget cost
- **World-space widgets redraw every frame by default.** Set Redraw Time to how often content changes: 0.05 s countdown, 0.1–0.2 s status panel, 0.5 s name tag, 0.033 s pointed-at menu.
- A **Scene Capture 2D** is an extra render of the level each time it captures. Remove any whose render target is unused. Community advice [?] (Pavlov Discord #ue5-help 2025-02, #shack-modding 2025-08; Added 2026-12-22): leave captures deactivated by default, activate one from a trigger only when a player can see its result, lower its capture rate (for example 30 fps), and ideally keep only one active.
- **Per-player server timers multiply by player count.** Test cheaply first and do expensive work (Get All Actors Of Class, trace loops) behind that test.

Common graph bugs: [Blueprint pitfalls](../scripting/ue51-blueprint-reference.md#pitfalls).

## Devices
Quest heat throttles performance. Players can lower render scaling in Pavlov's settings. Release channels: [publishing and testing](../mapping/publishing-and-testing.md#testing-on-a-headset).
