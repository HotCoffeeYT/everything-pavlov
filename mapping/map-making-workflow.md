# Map-making workflow

Building a Shack map from an empty level to an upload. Sources: pavlovwiki (Getting Started, Workshop_troubleshooting, Bot_Navigation), mod.io guides, MaJerati episodes 1–3 and the video [kg0hw5ni-O0](https://www.youtube.com/watch?v=kg0hw5ni-O0). [V] unless noted.

## Steps
1. **Pavlov Workshop → Create Mod**: type, name, description. This generates `UGC<id>`.
2. In that folder, create a level and save it **inside the mod folder**.
3. Add `BP_Sky_Sphere` (Engine content, or copy the sky from the `CustomMapTools` example map), a Directional Light and a Sky Light.
4. Open `definition`: set Label, link **Quest Map** to the level, set the Compatibility tags.
5. Place a **Pavlov Game Logic** actor: Definition = your definition; Global Info, Player Info and Player Proxy classes = the `Pavlov_*` classes or your subclasses.
6. Place `Pavlov_Spawn` actors.
7. Add the actors below, **Build** lighting, save.
8. Upload and go live: [publishing and testing](publishing-and-testing.md).

Field and class details: [architecture](../getting-started/architecture-and-concepts.md).

## Spawns (`Pavlov_Spawn`)

| Flag | Meaning |
|---|---|
| TeamID | -1 any; 0 Blue (defenders; Allies in WW2 TDM); 1 Red (attackers; Wehrmacht) |
| Dynamic | For Deathmatch: avoids spawning inside players |
| Only Team | Restricts the spawn to TeamID; needed for Search and Destroy |
| Special | Marks the S&D team spawn. **One per team**; it can spawn 5–10 players |

- The `TeamId` property defaults to **0** (Blue), not -1: set -1 on each spawn meant for any team. Python names on a placed `Pavlov_Spawn`: `team_id`, `dynamic`, `only_team`, `special` [E] (Added 2026-12-11, UE 5.1.1 Modkit editor).
- A "Bad size" label means the spawn clips geometry: press **End** to snap to the floor, then raise it slightly.
- Missing or wrong spawns send players to the `Datacenter` map.
- A recommended layout is in the [Bean Seller guide](community-guide-bean-seller-map-making.md#spawns).

## Required and common actors

- **Lights:** all **Static**. Sky/Directional "Indirect Lighting Intensity" of 2–6 reads well in VR. The editor preview is inaccurate until you build.
- **Reflection captures** (required, or weapons render black): cover the playable area, with a large sphere capture plus smaller ones per room. Fallback trick: a very bright hidden room (about 10 m, 200k–300k light units).
- **S&D:** at least one bomb plant, up to two (`Is B`). The bomb sits at the base of the red arrow; leave about 5 units from walls.
- **KOTH:** `BP_KOTHObjectiveProxy` and optionally `BP_KOTHSettingsProxy` (enable "Show Plugin Content").
- **Materials:** physical materials set bullet behaviour (a **thin** variant lets bullets through). The Shack materials (`M_Shack_*`) are recommended, not required; custom master materials render on Quest [H].
- **Physical surface types** [E] (Added 2026-12-11, read in the UE 5.1.1 Modkit editor): 1 Dummy, 2 Headshot, 3 Flesh, 4 Glass, 5 Metal, 6 Wood, 7 Concrete, 8 Carpet, 9 Fabric, 10 Water, 11 Dirt, 12 Mud, 13 Snow, 14 WorldFlesh; 33–41 are the `*_Thin` variants. The kit's physical materials are `/CustomMapTools/PhysicalMaterials/PM_Default_*` and `/CustomMapTools/PhysicalMaterials/Thin/PM_Default_*_Thin` (there is no `Mud_Thin`). `PM_ForceNone` uses SurfaceType1.
- **Bots:** a **Nav Mesh Bounds Volume** over all walkable space; do not edit its details. **P** shows the navmesh. `Nav Link Proxy` joins separate areas (optionally one-way).
- **Blocking volumes:** invisible walls, ramps over stairs (stops VR camera hopping), smoothing narrow spots.
- **Pavlov Kill Volume:** 1000–2000 units below the map, and for hazards. `Pavlov_KillVolume` derives from `TriggerVolume`, so it is a brush volume: size it with its brush [E] (Added 2026-12-11).
- **Pavlov Ladder Volume:** players stick to collidable surfaces inside it. Rectangular only; do not overlap. `Pavlov_Ladder` is an **Actor**, not a Volume, with components `Pivot` (`SceneComponent`) and `Volume` (`BoxComponent`): size it with the box extent, not a brush [E] (Added 2026-12-11).
- **Head room:** the player capsule is 176 cm tall and crouching does not shrink it, so gaps lower than about 176 cm cannot be entered ([player capsule](../scripting/pavlov-api-verified-from-editor.md#player-capsule-and-crouching)) [E] (Added 2026-12-11).
- **Level Instances:** select actors → right-click → Level → Create Level Instance. Editing one updates every copy.

## Mode Blueprints in the kit [V]
`CustomMapTools/Content/Blueprints`: `BP_CTFProxy`, `BP_CTFSettings`, `BP_HNTObjectiveProxy` (Hide), `BP_PropVolume`, `Util_PropHuntOrganizer`, `BP_LootSpawnerProxy`, `BP_Door` ([how it works](../native-api/example-graphs-items-push-vehicles.md#8-bp_door-custommaptoolsblueprintsbp_door-e)), `BP_Destructible`, `BP_FireExtinguishVolume`, `BP_InstanceTool`, `BP_TraitorActionProxy`, `BPI_MatchRounds`, `BPFL_PavlovTemplate`, `TTTv2/ExampleTTTv2Items`, and the `Push` folder (`BP_PushSettings_Example`, `BP_PushLoadoutProxy_Example`, `BP_PushObjective_Example`, advanced and capture-area objectives).

Push walkthrough video: [jJfGH65y1J8](https://www.youtube.com/watch?v=jJfGH65y1J8) [D].

## Moving a map from another project
1. Right-click the level → **Migrate**, into the mod folder.
2. Right-click the content root → **Fix Up Redirectors**.
3. Open and recompile **all** Blueprints, restart, check the Output Log.

Move files in small groups. To copy a mod to a new id: rename the folder, fix up redirectors, recompile, then copy its `Content`.

## Gotchas
- The definition sits directly in the mod's content root. If you replace it, update every reference, including the level's Game Logic.
- Keep UV0 within 0–1 or textures look pixelated on Quest. Black patches after Build mean lightmap UV problems ([rendering](../quest-and-performance/ue51-rendering-materials-and-lighting.md); video [tdfxZ2XUYGE](https://www.youtube.com/watch?v=tdfxZ2XUYGE)).
- Errors in game or while packaging: [troubleshooting](../troubleshooting/troubleshooting.md).

## Community notes (Pavlov Discord)
Community statements [?] from the Pavlov Discord #ue5-help and #shack-modding (Modkit Wizards, moderators and experienced members), paraphrased and not tested here. Added 2026-12-22. Month ranges give when they were said.

**Physical materials**
- Surfaces with a `_Thin` physical material are shot through by higher calibres but not by 9 mm. If the options are missing, validate the CustomMapTools physical materials folder; assign the physical material on the material, or override it on the mesh's collision (2025-01..2025-05, 2025-08..2025-12).
- Physical materials also set the hit sound, particles and footsteps. Copy vanilla ones into your mod before editing them: edits outside the mod folder do not upload. For several physical materials on one texture, use separate material slots or material instances (2025-03..2025-06, 2026-07..2026-12).

**Collision**
- Use Complex as Simple collides against the full LOD0 triangles, not a reduced LOD (512k collision triangles made vehicles unplayable for one member), and such a mesh cannot simulate physics (2025-11..2026-03, 2026-09..2026-11).
- Merged box brushes have no simple collision: use Complex as Simple or add collision by hand. Simple collision: `UCX_<meshname>` boxes from Blender, boxes duplicated and scaled in the Static Mesh Editor, or convex hulls modelled in Blender (2025-12..2026-04, 2025-02..2025-03).
- Scaling a static mesh up hugely in the level breaks its physics; import it at size (2025-11..2026-03).
- Oversized ladder volumes let players zoom across the map (2025-05..2025-08).
- Head-room check: drop a Pavlov spawn in the doorway; it shows invalid when the player volume does not fit (2026-06..2026-09).

**Spawns**
- The Hide: Team 0 = Soldiers, 1 = the Hide; spawns with Dynamic and Only Team unticked and Special ticked (2026-04..2026-07).
- With several Search and Destroy spawns for one team, index 0 is used; spawn points are destroyed when the match starts (2026-04..2026-07).

**Landscapes**
- Convert landscapes to static meshes, preferably split into several (2025-06..2025-08). Size limits are disputed: see [textures](../quest-and-performance/shack-quest-constraints-and-performance.md#textures).
