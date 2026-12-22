# UE 5.1 rendering, materials and lighting on Quest

Engine behaviour behind the Shack rules, from Epic's UE 5.1 documentation (read 2026-11-10 and 2026-11-19, partly through summaries). Shack corresponds to Epic's **"Mobile Forward with HDR disabled" (mobile XR)** column. Where this page and [Shack constraints](shack-quest-constraints-and-performance.md) differ, the Shack page wins. "(report)" marks forum evidence.

## What mobile XR supports ([Epic](https://dev.epicgames.com/documentation/unreal-engine/rendering-features-for-mobile-games-in-unreal-engine?application_version=5.1))

| Area | Supported | Not supported |
|---|---|---|
| Anti-aliasing | MSAA | TAA, TSR |
| Post | Manual exposure | All post-process materials, bloom, grading, motion blur, DOF |
| Lighting | One directional light; baked lighting; point, spot and sky lights (no dynamic shadows for movable ones) | Rect lights at runtime, Lumen, ray tracing, SSR, SSGI, virtual shadow maps, light functions, distance fields |
| Environment | Sky Atmosphere, exponential height fog | Volumetric fog and clouds |
| Reflections | Box and sphere captures, planar, scene captures | Screen-space reflections |
| Materials | Surface and UI domains; most inputs | Deferred decal, post-process, volume and virtual-texture domains; refraction; anisotropy |
| Geometry | LODs, HLOD, mesh decals, precomputed visibility, cull distance volumes | Nanite |
| Particles | CPU and GPU simulation, CPU collision | Particle lights, GPU depth collision |

Shack narrows this further: no movable local lights, no shadows.

## Low dynamic range rendering
With mobile HDR off ([Epic](https://dev.epicgames.com/documentation/unreal-engine/performance-guidelines-for-mobile-devices-in-unreal-engine?application_version=5.1)):
- Scene colour is gamma-space and **clamped to 0–1**, so very bright emissives just read as white.
- Translucency blends in gamma space: additive glows look harsher than in the PC viewport.
- No post-processing. It is a read-only, cook-time setting.
- Epic's advice: prefer Unlit, do work in the vertex shader (Customized UVs).

## Previewing
**Settings → Preview Rendering Level → Android Vulkan** previews mobile shading without cooking; the Play menu has Mobile Preview. **Alt+8** shows shader complexity. It approximates a headset: always check on hardware.

## Textures
- Use **power-of-two** sizes; other sizes get no mips and never stream.
- Pack masks into channels (up to four per texture). **Turn sRGB off** on packed masks, and set the sampler to Linear Color.
- Use few samplers; avoid altering UVs in the pixel shader.

## Materials

### Properties ([Epic](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-material-properties?application_version=5.1))
- **Blend modes:** Opaque, Masked, Translucent, Additive, Modulate, AlphaComposite, AlphaHoldout.
- **Shading models:** Unlit uses only Emissive and Opacity and is cheapest; Default Lit is the normal lit model.
- **Two Sided** flips the normal on back faces; baked lighting is the same on both sides.
- **Translucent** has no dynamic lighting by default; Disable Depth Test is expensive.
- **Editor:** Window → Stats shows instruction counts and compile errors.
- **Usage flags:** a missing flag (for example "Used with Skeletal Mesh") makes the game show the default grid material. Materials on Instanced Static Mesh components need **Used with Instanced Static Meshes** (`bUsedWithInstancedStaticMeshes`; Python `used_with_instanced_static_meshes`), else the log warns and the default material shows [E] (Added 2026-12-10, UE 5.1.1 Modkit).
- **Mobile:** Float Precision Mode, Use Lightmap Directionality, Mobile High Quality BRDF, Use Alpha to Coverage (needs MSAA).
- **PBR ranges:** Metallic is 0 or 1; Roughness 0 mirror to 1 matte; Specular 0.5 (leave it); non-metal albedo about 0.02–0.81.
- **Quality levels** (`r.MaterialQualityLevel`): 0 Low, 1 High, 2 Medium, 3 Epic. A Quality Switch node branches on it. Which level Shack runs is unconfirmed.

### Compiles on PC, fails for Android [E]
A material that compiles in the editor (PC SM5) can still fail for `SF_VULKAN_ES31_ANDROID` at cook time. The cook log gives no reason, only `Failed to compile Material for platform SF_VULKAN_ES31_ANDROID, Default Material will be used in game`, and the mesh shows the grey checker default material (brownish-grey under map lighting; seen in game on a Quest [H]).
- **Known cause:** a **ComponentMask** taking **A** from a TextureSample's default (RGB) output. PC tolerates it; Android does not. Fix: wire the TextureSample's **A** pin directly.
- **Check:** after every cook, search the cook log for `Failed to compile Material`.
- **Bisect:** put cut-down copies of the material in a scratch folder inside the mod, cook once and see which copies fail. Delete the scratch folder afterwards, or it gets packaged.

Added 2026-12-09. Found by experiment in the UE 5.1.1 Pavlov Modkit, local Android (ASTC) cook.

### Instances
Instances override parameters only. Static switches add a shader permutation per combination, so use few. A **Dynamic Material Instance** changes parameters at runtime. Prefixes: `M_` parent, `MI_` instance.

### Useful nodes
- **Panner** scrolls UVs; expose speed as a parameter.
- **Material Functions** package reusable graph pieces.
- **Material Parameter Collections:** at most two per material ([details](../scripting/networking-and-gameplay-patterns.md#visual-effects-without-post-processing)).
- **Custom** (HLSL): see [HLSL on Quest](modkit-limits-and-workarounds.md#hlsl).

## Lighting

### Mobility
| Mobility | Meaning |
|---|---|
| **Static** | Baked. No runtime cost. **Use this on Shack** |
| Stationary | Baked indirect, dynamic direct; at most 4 overlapping. On Shack its direct light probably does not appear [?] |
| Movable | Fully dynamic. Local lights do not render on Shack |

- Baked static rect lights should show like any lightmap [?].
- Movable and dynamic objects are lit by the **volumetric lightmap, sampled once per object** at its bounds centre on mobile ([Epic](https://dev.epicgames.com/documentation/unreal-engine/volumetric-lightmaps-in-unreal-engine?application_version=5.1)). A long moving mesh gets one value; split it if that looks wrong.

### Building
- **Build → Build All Levels**; Preview quality while iterating, Production for release.
- Use CPU Lightmass. **GPU Lightmass** needs DX12, ray tracing and virtual-texture lightmap project settings, and ignores Lightmass World Settings ([Epic](https://dev.epicgames.com/documentation/unreal-engine/gpu-lightmass-global-illumination-in-unreal-engine?application_version=5.1)), so treat it as unavailable.
- Use a Lightmass Importance Volume around the playable area. A coarser Volumetric Lightmap Detail Cell Size saves memory (`stat MapBuildData` shows it).

### Lightmap UVs
A lightmap UV needs **no overlapping charts** and padding between them. In the Static Mesh Editor's Build Settings: Generate Lightmap UVs, Min Lightmap Resolution, Source index 0, Destination index 1. Then set Light Map Resolution and Light Map Coordinate Index to match.

### Reflections
Box and sphere captures are static and cheap and blend where they overlap. One large capture per area plus small ones near important surfaces. On mobile forward each object appears to use only its nearest capture [?], so a box capture per room works well.

## LODs and culling
- LODs switch by **screen size**, not distance; each can have its own materials.
- Culling, cheapest first: distance, frustum, precomputed visibility, dynamic occlusion (off on Shack).
- Cull Distance Volumes match actors by size and apply only if shorter than the actor's own Max Draw Distance.
- `stat initviews` shows culling; `FreezeRendering` freezes it for inspection.
- Precomputed visibility settings and limits: [workarounds](modkit-limits-and-workarounds.md#2-precomputed-visibility).

## Reported UE 5.1 problems on Quest (reports)
- 5.1.1 development builds crashing on Quest 3 with a Vulkan render-target assertion ([thread](https://communityforums.atmeta.com/discussions/dev-unreal/crash-on-assertion-failed-texture-getformat-vulkanrendertarget-cpp1439-on-quest-/1096090)).
- Decals failing with forward rendering and HDR off.
- GPU particles not rendering on standalone Quest ([thread](https://forums.unrealengine.com/t/niagara-gpu-particles-sim-on-meta-quest-2-3/1646543)).

These depend on Pavlov's own build; the practical exposure for a mod is missing features.

## Community notes (Pavlov Discord)
Community statements [?] from the Pavlov Discord #ue5-help and #shack-modding (Modkit Wizards, moderators and experienced members), paraphrased and not tested here. Added 2026-12-22. Month ranges give when they were said.

**Baking and lightmaps**
- Lightmaps from 4.21 maps upgraded to 5.1: too bright on some meshes, change the minimum lightmap resolution and back, or reimport; corrupted, export the mesh, reimport it and regenerate lightmap UVs (2025-05..2025-08, 2025-10..2025-11).
- A mesh baking black: the Light Map Coordinate Index must equal the destination index (usually 1); split big meshes by material; double the resolution. For meshes inside Blueprints check mobility (Static, not Movable) and set Override Light Map Res to 128 or more (2026-04..2026-07, 2026-07..2026-12).
- Merging a whole map into one mesh makes its lightmap too small and black; Pavlov's own maps are close to one mesh plus props (2026-06..2026-09; repeated 2025-08..2025-12).
- A moderator's lightmap resolutions run from 64 on small meshes to 512 on large ones, higher than the 128 cap in [Shack constraints](shack-quest-constraints-and-performance.md#lightmap-budget). Auto UV on the texture channel breaks textures, and point lights must be Static to bake (2025-08..2025-12).
- Dynamic objects black: add a Lightmass Importance Volume. One volume over everything forces the densest volumetric lightmap everywhere; better a low-density cover plus importance volumes only where needed. Check with Show → Visualize → Volumetric Lightmap (2026-03..2026-06).
- **Use Emissive for Static Lighting** lets emissive meshes light the bake without lights. Indoors: raise Indirect Lighting Intensity on lights, tune Source Radius, Soft Source Radius and Attenuation, mind the bounce count; one member used emissive ×15 with that option (2025-08..2025-12, 2025-12..2026-04).
- Half see-through meshes need **Shadow Two Sided** to block light (2025-11..2026-03).
- Force No Precomputed Lighting gives vertex lighting without lightmaps, which looks bad without realtime shadows (2025-06..2025-08). Lighting cannot be built in preview mode (2025-08..2025-12).
- Swapping lightmaps mid-game reportedly works with lighting scenarios and level streaming (2025-08..2025-09).
- Unlit scenery (texture into Emissive) looks the same in game and skips shadow bakes; keep one light for players and guns (2025-11..2026-03).
- **PrecomputedAOMask**, multiplied into base colour or emissive, restores contrast lost in the Android Vulkan look (2026-06..2026-09).
- Mobile sky atmosphere and height fog show only with a huge skybox mesh to render in front of. Exponential height fog does not tint muzzle flashes (2026-03..2026-06).

**Materials and textures**
- Quest uses the Low scalability level: enable material and feature scalability options for Low, and preview with the viewport's scalability set to Low (2025-05..2025-08). This bears on the open question of the material quality level.
- Sampler source **Shared: Wrap** lets a material go past 16 texture samplers; fine when the textures share settings (2025-05..2025-08).
- World Aligned Texture samples each texture three times, which is costly on Quest; avoid it on moving meshes. Tile with TextureCoordinate × a value into the UVs instead (2025-08..2025-09, 2025-12..2026-04).
- Drive snow and terrain parameters with constants rather than textures (2025-10..2025-11).
- Pixelated or jittery textures on large meshes: put a VertexInterpolator between the UV maths and the texture UVs, else use full precision (mod.io guide "how-to-fix-pixelated-textures") (2025-06..2025-08; repeated 2026-09..2026-11).
- Compression: keep defaults; Masks for ORM, BC5 for normals, BC1 or BC3 for base colour; blurry textures come from memory or the texture group, not compression. Compression settings carry over to Android: DXT5 normal maps looked clearer there too (2025-12..2026-04, 2025-11..2026-03).
- Packing: normal XY in RG, metallic in B, roughness in A, Z reconstructed in the material or not at all (2025-11..2026-03).
- Material parameter caching matters only for dynamic material instances changed at runtime. One setup: two master materials (static, and WPO wind) with instances and texture parameters (2026-09..2026-11).
- Vertex animation textures (OpenVAT from Blender) work in 5.1 for cheap animated effects such as snow, instanced in one draw call. Use HDR compression (RGBA16F, sRGB off); a tiny build scale from Blender breaks the animation (2025-08..2025-09, 2025-10..2025-11).
- Grass WPO fade with distance reportedly uses a node named DistanceFadeCamera (2026-03..2026-06; check the name in the editor).
- Scene capture with transparency: use 1 − x of the render target's alpha (2025-06..2025-08).
- On Quest screens pure black reads as backlit grey; dark purple or blue reads darker (2025-08..2025-09).

## Reference pages
Base: https://dev.epicgames.com/documentation/unreal-engine/ with `?application_version=5.1`: textures, unreal-engine-materials, physically-based-materials, instanced-materials, light-types-and-their-mobility, generating-lightmap-uvs, creating-and-using-lods, visibility-and-occlusion-culling, cull-distance-volumes, reflections-environment, using-the-mobile-previewer, custom-material-expressions.
