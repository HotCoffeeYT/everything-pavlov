# Building a custom gun in the editor

Step 2, after [rigging](rigging-guns.md). From British Colonist's [video](https://www.youtube.com/watch?v=nxw2cP2fICQ) and its pinned comment **[D, captions only]**, plus editor checks **[E]**. Prerequisite: a [content mod with a Mod Initializer](https://www.youtube.com/watch?v=0eJ1j0JRF2Y). Written guides: [pre-setup](../community-and-modio/guides/custom-gun-guide-pre-setup.md), [custom gun guide](../community-and-modio/guides/custom-gun-guide.md).

## 1. Meshes
- Gun: **skeletal mesh** with a physics asset.
- **Static** meshes: full magazine, empty magazine, bullet, shell.

## 2. Physics asset
- Add boxes on the root bone covering the gun; delete the default capsule.
- Set **Simulation Generates Hit Events** on every box (drop sounds).
- [E] Automatic creation fails on bones under 20 cm: create a body for all, delete all but the root's, then add boxes.

## 3. Textures
Colour map: Texture Group **Weapon**. Normal map: **WeaponNormalMap**. Without this the gun can look glossy or white on Shack. The kit's Shack materials have no normal-map input, so a normal-mapped gun needs its own material (untested on Quest [?]).

## 4. Sockets (exact names)
| Socket | Bone | Placement |
|---|---|---|
| `Magazine` | root | Fully inserted magazine (add the magazine as preview asset) |
| `MagInsert` | root | Where the insert slide starts |
| `ShellEjectionSocket` | root | Ejection port, X forward and angled slightly up |
| `Muzzle` | root | Barrel tip, **X forward** |
| `Suppressor` | root | Slightly inside the barrel |
| `Chamber` | charging handle | Bolt face (use a preview mesh) |
| `ChargingHandle` | charging handle | Centre of the handle |

## 5. Animation Blueprint
Create it from the mesh and set Parent Class to **`VRGunAnimInstance`**. In the AnimGraph: Local Space Ref Pose → Modify Bone nodes → output. On each Modify Bone use **Replace Existing** in **Bone Space**.

| Bone | Driven by |
|---|---|
| Slide / charging handle | `SlideTime` (0–1) × travel distance, on your rig's axis |
| Trigger | `TriggerRatio` |
| Fire selector | `FireMode` |

The kit MP5 example moves the slide by `SlideTime` × -7.5 on Z, and the handle by `ChargingHandleTime` × -7, adding -55 yaw when `bBoltLocked` [?]. Set preview values back to 0 when done. Press **F** to frame a small mesh.

Other variables [E]: `bLoaded`, `bBoltLocked`, `RecoilTime`, `SlideBackDuration`, `HammerTime`, `ChargingHandleTime`, `ChamberState`, `ActiveChamber`, `SnapTrigger`, `SnapTriggerSmooth`, `GripRatio`, `bGripped`, `bRightHand`, `bHideIronSight`, `bHideCompensator`, `GenericScalar1/2`, `GenericVector1/2`, `bGenericFlag1/2/3`.

A **folding stock** in the kit is a constant pose, not a variable: `/CustomMapTools/PavExamples/Guns/MP40/ABP_MP40_Example` sets `b_gun_stock` rotation 0,0,-179.5 and `b_gun_stock_2` 0,0,89 [E].

## 6. Duplicate an example
In `CustomMapTools Content → PavExamples/Guns`, duplicate the closest gun's four Blueprints (gun, magazine, shell, bullet, for example `Gun_AK47_Example`) into your mod.
- **Never duplicate `CustomGunBase` or `CustomHandgunBase`**; the examples are children of them. Pistols use the handgun base.
- Rifles with a charging handle: start from the M4. SMGs: the MP5 (it adds slap-bolt logic) [E].

## 7. Magazine, shell, bullet
- **Magazine:** mesh; Empty Mesh, Normal Mesh, **Max Bullets**, bullet type; hand sequences; Allow Mag Slap. After changing third-person animation, run **Scripted Asset Actions → VR Item Update Avatar Anims**.
- **Shell:** mesh and Mesh Live; **Right Vector Impulse** if it ejects right.
- **Bullet:** defaults work; customise tracers and impacts if wanted.

## 8. Gun components
- **Mesh:** your mesh and Anim Class (set the mesh first; changing it drops the Anim Class). If it flickers, raise its bounds scale (about 10).
- **ReloadHandle:** on the charging handle. Set its hand sequences under VR Handle. Temporary hand meshes help you preview (Hidden In Game, No Collision, Y scale -1 for the left).
- **VRMagazineSlot:** at the magazine well. With slide insert, keep it slightly inside the gun or a removed magazine re-inserts.
- **TwoHandGrip:** where the off hand holds.
- `DominantHand` and `OffHand` are editor-only grip previews [E].

## 9. Gun class defaults
- **Magazine, shell and bullet classes**, Chamber Mesh Live and Shell.
- **StateClass:** `VRGunState` for most guns; others are `RifleGunState` (Kar98), `RevolverGunState`, `PumpActionGunState` ([gun states and generic fields](../community-and-modio/guides/pavlov-shack-custom-gun-development-guide.md)).
- **Inventory:** allowed slot and offsets.
- **Fire modes:** Semi-automatic, Automatic, Manual, Burst (3 rounds, fixed).
- **Hand sequences:** first-person and avatar, grip and off hand ([making them](gun-lods-and-hand-poses.md#hand-poses)).
- **Muzzle Zero Bias** aligns sights with bullets. **Grip Offset VAR** sets the off-hand position. **Bullet Spray** is projectiles per shot.

### Behaviour flags
| Flag | Effect |
|---|---|
| Eject Shell, Show Chambered Mesh | Visuals |
| Lock Bolt | Bolt stays back after the last round |
| Bolt Lock Till Ammo | Handle stays locked until a loaded magazine is in |
| Bolt Lock Manual | Hold the handle back to lock it |
| Chamber On Magazine | Inserting a magazine releases the bolt |
| Open Bolt | Chambers on pulling the handle (avoid for a first gun) |
| Auto Unchamber | Unchambers on magazine release |
| Two Hand Support Only | Off hand does not affect rotation (pistol handling) |
| Disable Two Hand Reload | Magazine only released by button |
| Support To Mag Release | Drop the magazine with the mag button |

### Attachments
Five slot types: sight rail (Picatinny), Grip, Suppressor, Accessory, Canted. Each names a **skeleton socket** and compatibility **flags 1–32**; an attachment fits only if both type and flag match. Attachment Mode Range and Hold Time control how attachment mode is entered.

| Slot | Vanilla flags |
|---|---|
| Sight | 1 red dot, 2 holo, 3 ACOG, 4 scope, 5 Kar98, 6 Lee-Enfield, 7 Mosin, 8 Springfield scopes, 9 pistol red dot |
| Grip | 1 vertical, 2 angled |
| Suppressor | 1 rifle, 2 pistol |
| Accessory | 1 rifle laser, 2 pistol laser, 3 rifle flashlight, 4 M1 Garand, 5 Mosin, 6 Kar98, 7 Lee-Enfield, 8 trench gun, 9 Springfield bayonets |
| Canted | 1 canted red dot |

### Sounds
Slots are in the **VR Gun Effects** category and take **Sound Cues** (wrap each wave in a cue) [E]:

| Slot | Use |
|---|---|
| `ShotFPPSound`, `ShotFPPStereoSound`, `ShotTPPSound` | Shot: first person at the muzzle, first person 2D layer, heard by others |
| `SupShotFPPSound`, `SupShotFPPStereoSound`, `SupShotTPPSound` | Suppressed |
| `LowAmmoSound`, `TriggerSound`, `ReleaseTriggerSound` | |
| `BoltReleaseSound`, `BoltLockSound`, `CockSound`, `ReloadSound`, `EjectMagazineSound`, `CycleFireModeSound` | |
| `ReloadHandle.GrabSound` / `UngrabSound` | Handle pull and release |
| `VRMagazine.StartMagSlideSound` | Magazine insert |

Duplicate the M4 or MP5 cues to keep attenuation (MP5 cues use volume 0.75). A copied gun keeps the example's sounds until you replace them. Vanilla cues are fake references and silent in the editor.

### Recoil
Copy values from a similar example. The kit AK, M4 and MP5 share the same curve assets and differ by `RecoilMul`, `RecoilAngleMul`, `RecoilTraslationMul`, `RecoilPerBullet`, `RecoilAngleLateralMul` and `FireRate` [E].

**Reported bug:** custom guns have no horizontal recoil because the recoil curve is wrong. Fix: duplicate the M4's vector curve, name it exactly `recoil curve` (a misspelling may crash) and assign it [D].

Preview with the **RecoilSimulator** actor: set Gun Class, Enable Simulation, Fire Weapon.

## 10. Register it
In the Mod Initializer's list, add an element under **Guns** (`Add Gun to List`):
- **ID:** one lowercase word, no symbols (others have gone missing from the buy wheel); avoid clashes with other mods.
- Gun class; buy menu section, teams, price and icon; loot mesh; magazine count; damage values ([vanilla stats](https://github.com/vankruptgames/BalancingTable/blob/main/BalancingTable.csv)).

A map can do the same from its own GlobalInfo in `OnGlobalInfoInitialized`; the structs are `/Script/PavlovProxy.GunDetails` and `BuyMenuItem` [E, in-game spawn untested].

Mod Initializer details [E, 2026-12-19]: parent `Pavlov_ModInitializer`, event `OnModInitialized(GlobalInfo)` calls `Pavlov_GlobalInfo.AddGunToList` with a `GunDetails` that holds `BuyMenuDetails`. The mod definition's `mod_initializer` must point at the initializer class.

## 10b. Building by Python: pitfalls [E]
Added 2026-12-19, UE 5.1.1 Modkit editor.
- **Inherited components edit the parent.** For components that come from a parent Blueprint (`Mesh`, `ReloadHandle`, `VRMagazineSlot`, `TwoHandGrip`), `SubobjectDataSubsystem.get_object` returns the **parent class's** template (for example `CustomGunBase`), so the edit lands on the kit base class in memory. The child's own override is `unreal.find_object(child_generated_class, "<Name>_GEN_VARIABLE")`. Verify by spawning the actor (`EditorLevelLibrary.spawn_actor_from_class`) and reading its components. Reload dirtied kit packages with `EditorLoadingAndSavingUtils.reload_packages(pkgs, ReloadPackagesInteractionMode.ASSUME_POSITIVE)`.
- **Mesh sockets cannot reuse a skeleton socket's name** (the add is silently ignored). `SocketName` and `BoneName` are read-only in Python: set them with `ClaudeBPToolsLibrary.set_property_text` before `add_socket`, and use `set_property_text` on `RelativeLocation` for later moves. Workaround: add uniquely named mesh sockets and point the gun's string properties `MuzzleSocket`, `MagazineSocket`, `ChamberSocket`, `PicatinnySocket`, `SuppressorSocket`, `AccessorySocket` (likewise `GripSocket`, `CantedSocket`) at them.
- **Chamber socket:** put it on the slide bone with the kit's rotation (Pitch 90). `ChamberMeshLive` and `ChamberMeshShell` lie along the barrel only if the socket's X axis points forward. On the root with an identity-style rotation the round points straight up through the slide.
- **Kit meshes have no materials.** `SM_M9_Shell`, `SM_M9_Bullet` and similar render grey or black. Duplicate the mesh into the mod and assign a material.
- **Shells:** kit `CustomShellBase` BeginPlay calls Set Life Span 2.0 s, yet the stock `/Game/Guns/M9/Shell_M9` casings never despawned in game on Quest [H, one test]. Duplicate a kit `Shell_*_Example` into the mod, set its `initial_life_span`, and assign it through the gun's `ShellClass`.
- **Modify Bone pins:** pins shown on the node (Translation, Rotation) hold their own defaults and override the node's `Node` struct. Edit them with `ClaudeBPToolsLibrary.set_pin_default(abp, 'AnimGraph', node, 'Translation', '0.000,0.000,-3.000000')` (vector X,Y,Z; rotator Pitch,Yaw,Roll). Properties not shown as pins: `set_node_property(abp, 'AnimGraph', node, 'Node', <struct text>)`. Set the ABP preview mesh with `set_property_text(abp, 'PreviewSkeletalMesh', path)`. Keep the preview variable `HammerTime` at 0 for the cocked pose.
- **Magazine meshes:** `NormalMesh` and `EmptyMesh` (class defaults) are reachable only through `set_property_text`. Python names for the cap are `max_bullets` / `bullets`.
- **Physics asset boxes** are not readable as properties, but `get/set_property_text(SkeletalBodySetup_0, 'AggGeom')` takes and returns text such as `(BoxElems=((Center=(X=..,Y=..,Z=..),Rotation=(Pitch=..),X=..,Y=..,Z=..,Name="..")))`.

## 11. Test
Spawn it by ID with RCON, or use a test map that depends on your mod: the buy wheel, or `PavExamples/BP_TestItemSpawner` (reported to need a custom Global Info).
