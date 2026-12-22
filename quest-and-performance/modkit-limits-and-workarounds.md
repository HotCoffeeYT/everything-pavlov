# Modkit limits and workarounds

What the Shack Modkit does not allow, and what mod content can do instead. Limits are **[V]** (kit config and Epic documentation). **Workarounds are untested on a headset** unless marked [H]. Written 2026-11-19.

## Who controls a limit
A mod ships content only: no `Config/` files and no changes to the closed game binary.

| Tier | What | Can a mod change it? |
|---|---|---|
| 1. Project settings and shader permutations | Mobile HDR off, no local lights in the forward shader, no GPUScene, no custom depth | **No.** Guides telling you to enable these are for game developers |
| 2. Runtime console variables | Blueprint **Execute Console Command** | Unknown which render cvars Shack accepts. A changed value persists on the client until reset. Never send `quit`: it closes the player's game, and a user in the Discord called it against the terms of service [?] (Pavlov Discord #ue5-help, 2026-04; Added 2026-12-22) |
| 3. Mod content | Materials, parameter collections, meshes, Blueprints, World Settings, lighting and visibility builds | **Yes. Reliable workarounds live here** |

## Limits

| Limit | Setting | Workaround |
|---|---|---|
| No dynamic occlusion culling | Android profile: `r.AllowOcclusionQueries=0`, `vr.RoundRobinOcclusion=0`, `r.HZBOcclusion=0`, `r.mobile.AllowSoftwareOcclusion=0` (overriding `DefaultEngine.ini`) | Precomputed visibility, draw distances, zone hiding ([below](#draw-calls)) |
| View distance scaled to 0.5× (base Android) or 0.7× (`Android_Adreno6xx`) | `AndroidScalability.ini` | Account for it in Max Draw Distance. Quest 3 gets **0.75×** and Quest 2 0.7×, per a moderator who corrected an earlier figure after testing [?] (Pavlov Discord #ue5-help, 2026-10; Added 2026-12-22). Which device profile gives Quest 3 its value is unknown |
| No movable local lights | `r.Mobile.Forward.EnableLocalLights=False`, `r.MobileNumDynamicPointLights=0` | [Fake flashlight](#fake-flashlight) |
| No dynamic shadows | `r.ShadowQuality=0` | Baked shadows; blob or planar shadow meshes |
| No post-processing (bloom, grading, post-process materials) | `r.MobileHDR=False`; Android also `r.DefaultFeature.Bloom=0` | Fake bloom, material tint, camera quads ([patterns](../scripting/networking-and-gameplay-patterns.md#visual-effects-without-post-processing)) |
| No night-vision post-process | The kit's `NVGBlue` uses a post-process material | Probably does nothing on Quest [?]; use a material-parameter tint or camera quad. A Modkit Wizard confirms post-process night vision does not work on Quest and suggests a night-vision material on an inverted sphere at the head; a Custom material node can render differently per eye [?] (Pavlov Discord #ue5-help or #shack-modding, 2026-03..2026-06; Added 2026-12-22) |
| No custom depth or stencil | `r.CustomDepth=0` | Inverted-hull outlines; overlay with Disable Depth Test [?] |
| No deferred decals | Epic's XR feature matrix | Mesh decals (thin planes) |
| Fog is per-vertex | `r.Mobile.DisableVertexFog=False` | Per-pixel fog in your master material; height fog bands on large triangles |
| No lightmap directionality | `AndroidEngine.ini`: Vulkan quality levels 0–2 force it off, so normal maps do nothing on baked lighting | Paint detail into base colour; fake specular |
| No reverb | `au.DisableReverbSubmix=1` | Bake "wet" sound variants |
| Single-threaded physics at 20 Hz async | `DefaultAndroidEngine.ini` | Few simulating props |
| No scene-capture scopes | `Gun.low_end_sight_replacement` | Replacement sight; throttle any camera captures |
| No C++ | Closed game module | Blueprints; branch with `is_shack` |
| Level streaming / procedural layout | Untested for mods [?] | See [streaming](../scripting/networking-and-gameplay-patterns.md#streaming-and-procedural-layouts); baked lighting cannot move with spawned rooms |

## Draw calls
With occlusion off, everything inside the view distance and view cone is drawn, **including what is behind walls**. Each visible mesh section (material slot) is a draw call, so large maps exceed the [budgets](hardware-budgets-and-profiling.md#draw-call-and-triangle-budgets) quickly. In order:

### 1. Measure
A debug-switched actor running `stat scenerendering`, `stat unit` and `stat initviews`. Read several spots on the headset and repeat after each change.

### 2. Precomputed visibility
Built offline, does not use occlusion queries ([Epic](https://dev.epicgames.com/documentation/unreal-engine/precomputed-visibility-volumes-in-unreal-engine?application_version=5.1)). Whether Shack honours it in a mod map is unconfirmed [?], though it is reported to work on Quest 2 with UE 5.1.1.
1. World Settings → **Precompute Visibility**.
2. Add **Precomputed Visibility Volumes** over walkable space only.
3. Build lighting, then **Build → Precompute Static Visibility**.

Only **static** actors are culled, and only static, opaque, shadow-casting triangles occlude. Movable actors and masked or translucent meshes are never culled. Check with Show → Advanced → Precomputed Visibility, and `stat initviews` (Statically Occluded Primitives); `r.ShowPrecomputedVisibilityCells 1` shows the cells.

**Community report** [?] (a moderator's tests on Shack maps, Pavlov Discord #shack-modding, 2026-05 and 2026-06; Added 2026-12-22). Their editor showed it working; whether they measured it on a headset is not clear:
- The default cell height sits too close to the player's camera height, so a tall player or a jump leaves the cells and culling falls back to the defaults. Raise the volume's cell height.
- On an outdoor village map, cells 3000 units wide worked better than small ones: fewer cell decodes, some distant hidden objects culled, roughly 25% fewer triangles at a time. Very small cells mean constant decoding.
- Only shadow-casting surfaces occlude (matches the rule above).
- Their instanced foliage setup did not work with the volumes.
- They checked the result with `r.ShowPrecomputedVisibility 1`.
- Later in the same discussion (2026-03..2026-06): cells only populate on the top surfaces of static meshes that have Cast Shadow on; to fix the cell height for the player's camera they changed it in `BaseLightmass.ini`; results were poor on organic, outdoor maps. A Modkit Wizard took part.

### 3. Max Draw Distance
Set it on small and movable things (door parts, buttons, props); one edit in a Blueprint covers every placed copy. Remember the 0.5×/0.7× scaling (Quest 3 0.75× [?]). Cull Distance Volumes can only lower distances.

### 4. Zone hiding
Hide whole areas the local player is not in, switched by triggers at doorways, lifts or floors. Do it per client with component-level Set Visibility ([how and why](../scripting/networking-and-gameplay-patterns.md#client-side-visibility)). Show the next zone before it can be seen. This also covers movable actors.

### 5. Merge and instance
- Merge small static pieces that share a material, keeping rooms separate so culling still works.
- Instancing (ISM/HISM) helps only where one mesh and material repeat many times. Automatic instancing needs GPUScene (`r.Mobile.SupportGPUScene=1`, a cook-time setting), which a mod cannot enable ([Epic](https://dev.epicgames.com/documentation/unreal-engine/auto-instancing-on-oculus-in-unreal-engine?application_version=5.1)).

### 6. Experiment: re-enable occlusion queries
`Execute Console Command "r.AllowOcclusionQueries 1"` on Quest clients, reset on EndPlay. Unknown whether it works, and it was disabled for a reason. A moderator also noted that the Quest 2 device profile turns occlusion queries off while the project enables round robin occlusion, matching the table above [?] (Pavlov Discord #shack-modding, 2025-09; Added 2026-12-22). Keep it only if headset numbers improve.

## Custom materials
Custom master materials render on Quest [H, unlit], which opens these:

### Fake flashlight
A Material Parameter Collection holds the flashlight's position, direction, cone and state, set each frame by a client-only Blueprint. The master material adds `BaseColor × cone × distance × N·L` to emissive. There are no shadows, so keep the range short (about 6–10 m) and start with one light. Without a custom material: trace each frame and place an additive "light pool" disc on the hit surface.

### Mood
Per-pixel fog, global tint and brightness driven by the same collection give alarm pulses, blackouts or night vision without post-processing. Fake bloom is an additive camera-facing quad; keep it small.

### HLSL
**HLSL works inside materials through the Custom node** [H]; a custom sky using `atan2`, `asin` and `SampleLevel` renders on Quest.
- Use it for custom lighting, fog, procedural patterns, mask packing and UV maths. Prefer vertex-stage work (World Position Offset, Customized UVs, VertexInterpolator).
- Inputs and outputs are `MaterialFloat`, which is **half precision on Android**. Set the material's Float Precision Mode to full for UV and world-position maths.
- The node blocks constant folding; use explicit `float4` types.
- Not possible: your own `.usf` files, compute or global shaders, new passes, post-processing.
- Scene colour and depth reads are probably unavailable [?].
- Texture samples are the most expensive part; check instruction counts and measure.

Blueprints can drive materials with parameter collections, dynamic instances and `Draw Material to Render Target` (cost on Shack untested).

## Headset tests still needed
1. Baseline `stat` numbers.
2. Precomputed visibility on and off.
3. Whether `r.AllowOcclusionQueries 1` has any effect.
4. Whether a movable spot light renders (expected: no).
5. A lit custom master material, including DefaultLit, Fully Rough, emissive-floor materials on movable instanced static meshes (these cook for Android [?]).
6. Whether the night-vision post-process does anything (expected: no).

Background: [advanced modder statements](../reference/modder-statements-2026-11.md); [community optimisation guide](../community-and-modio/guides/optimization.md).
