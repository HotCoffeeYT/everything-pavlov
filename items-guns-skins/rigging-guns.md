# Rigging a custom gun in Blender

Step 1 of a custom gun. Next: [building the gun in the editor](building-a-gun.md). From British Colonist's [video](https://www.youtube.com/watch?v=J5u3qoJXzD0) (Blender 3.6 or newer) **[D, captions only]**; technique credited to [torskeravn](https://youtu.be/7Vr1YFqxPmE).

**Goal:** one rigged mesh whose **bone names exactly match its vertex group names**, exported as FBX.

## 1. Get a scale reference
1. Export `SK_M4v2` from `CustomMapTools Content → PavExamples/Guns/M4`.
2. Import it into an empty Blender scene, delete the mesh and set the remaining rotation to 0.
3. Import your gun and match the reference's scale and orientation.

## 2. Vertex groups
- One group per moving part (body, charging handle, trigger, fire selector). Each face belongs to **one** group; overlaps cause warping.
- In Edit Mode, press **L** to select linked faces, then Mesh → Separate → Selection. Add a vertex group to each part, assign all, then join with **Ctrl+J**, selecting the body last.
- Magazines, bullets and shells are separate static meshes, not rigged. Centre them before export.

## 3a. Rig from scratch
1. Add an armature and turn on **In Front**.
2. Make the root bone behind the gun, extrude (**E**) bones for the moving parts and clear their parent (Disconnect Bone).
3. Name each bone exactly like its vertex group.
4. **Ctrl+A → All Transforms** on mesh and armature, then parent the mesh to the armature **With Empty Groups**. Test in Pose Mode.

## 3b. Or reuse a kit skeleton
Better for complex guns, because you can copy the example's Anim Blueprint. Export a similar gun from `PavExamples/Guns`, keep its skeleton, move bones (such as `b_gun_slide`, `b_gun_trigger`) onto your parts, and rename your vertex groups to match.

To centre a bone: select the geometry → Shift+S → Cursor to Selected, then select the bone → Shift+S → Selection to Cursor.

## 4. Export FBX
Select Hierarchy on the rig, then File → Export → FBX:

| Setting | Value |
|---|---|
| Include | Selected Objects only; no empties, cameras, lamps |
| Forward / Up | X Forward / Z Up |
| Scale | 0.1 for a scene built around the exported reference (check the result) |
| Geometry → Smoothing | Faces |
| Armature → Add Leaf Bones | Off |

## Scale and skeleton pitfalls [E]
- **Kit convention:** component space is X forward, Z up, in cm; `b_gun_Root` is at the origin, behind and below the trigger. Guns are centred on Y = 0, so keep sights centred or shots will not match them.
- A **metre-scale** FBX (scale 1.0, Apply Scalings = FBX All) imports 100× too small. Import Uniform Scale 100 looks right but leaves **every bone scaled 100**, so sockets and bone moves are 100× too large. Instead scale the mesh data and armature rest bones by 100 in Blender (not object scale plus apply), set unit scale to 0.01 and import at scale 1.
- A re-import keeps the asset's stored import scale. Change it on the asset first. Re-importing over a mesh keeps skeleton, sockets, physics asset and materials.
- Name the armature object `Armature`, or it becomes an extra root bone.
- Static meshes (no bones) can simply use Import Uniform Scale 100.

## Reusing the kit pistol skeleton [E]
Added 2026-12-19, UE 5.1.1 Modkit editor. A custom mesh imported onto `SK_M9_Skeleton` (bones `b_gun_Root`, `b_gun_slide`, `b_gun_hammer`, `b_gun_trigger`, `b_gun_lock`) works only if your bone frames match the kit's. In UE component space each bone has local **Z = forward, Y = down, X = lateral (left)**. The M9 Anim Blueprint then drives:
- Slide: translation along local Z (negative = backwards), blended by `SlideTime`.
- Trigger: roll about local X, blended by `TriggerRatio`.
- Slide stop (`b_gun_lock`): roll about local X, blended by `bBoltLocked`.
- Hammer: additive roll of -55 × (1 - `HammerTime`), applied only when `ChamberState` is not Empty or `SlideTime` > 0.2. The hammer mesh must therefore rest in the **fallen** pose.
- Positive roll tips the +Z (forward) axis down; for a hammer spur above its pivot that rotates the spur forward.

**Blender to UE bone frames** (FBX forward X, up Z, 1 Blender unit = 1 cm via scene unit scale 0.01, Add Leaf Bones off). With flipY meaning "negate the Y component": UE local X = flipY(Blender bone X), UE local Y = -flipY(Blender bone Y), UE local Z = flipY(Blender bone Z). Roll the Blender bones until the result matches the frame above.

**Winding:** clockwise-wound triangles (for example from Source-engine models) import inside-out, so the gun looks hollow because backfaces are culled. Reverse the triangle winding. Blender's workbench view hides the problem.
