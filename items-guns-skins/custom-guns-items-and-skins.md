# Custom guns, items, attachments and skins

Overview and everything that is not the gun walkthrough. Registration APIs: [Pavlov API](../scripting/pavlov-api-verified-from-editor.md); gun properties: [gun and item properties](../scripting/pavlov-gun-and-item-properties.md).

## Custom guns, in order
1. [Rig the mesh](rigging-guns.md).
2. [Build and register the gun](building-a-gun.md).
3. [Add LODs and hand poses](gun-lods-and-hand-poses.md).

Start from the kit's `PavExamples` (AK47 is the simplest). Other guides: [bolt-action rifles](../community-and-modio/guides/how-to-create-your-own-better-bolt-action-rifles.md).

## Custom items
Concepts from an older (UE4-era) [video guide](../community-and-modio/video-notes/custom-items-overview.md) that still match the kit's `ModItem_*` examples:
- Make a child of `Pavlov_CustomItem` in your mod.
- Set pickup offset and rotation, hold animation, inventory offset and slot rules.
- Override `OnUse`, `Un Use`, `On Pickup`, `On Drop`, `Can Pick Up Item`.
- Collision: Grabbable object type, block WorldStatic, overlap WorldDynamic, overlap events on.
- Replicate state with a Run-on-Server event and a **RepNotify** variable.
- Register in a data table with row struct `CustomItemData` (row name = item ID, column `CustomItemClass`) and spawn by ID.

## Attachments and grenades [V]
Subclass `CustomSightBase`, `CustomCantedBase`, `CustomGripBase`, `CustomSuppressorBase`, `CustomBayonetBase` or `CustomGrenadeBase`. Kit examples include a red dot, a scope with `ZeroingTableExample`, canted sight, vertical grip, suppressor, bayonet and grenades.

In game (wiki): hold the gun level in front of your chest to remove attachments; a rifle laser and flashlight cannot be combined; zeroing is red dot 25 m, holo 35 m, ACOG 75 m, 8× 100 m.

## Changing stock guns
A Mod Initializer can edit existing guns' stats ([video](https://www.youtube.com/watch?v=0eJ1j0JRF2Y)). Servers can use a balance table: `BalanceTableURL="vankruptgames/BalancingTable/main"` ([repository](https://github.com/vankruptgames/BalancingTable)).

## Texture sizes [V]
The Android profile caps the Weapon group at 2048 and WeaponNormalMap at 1024. 1024 colour and normal is a sensible gun budget; keep other items and props at 512.
- UV packing matters as much as resolution: automatic unwraps can use only about a quarter of the texture. Repack, shrink hidden faces, and stack mirrored parts.
- Packed masks (G = roughness, B = metallic): import with Masks compression, sRGB off.

## Skins
- **Gun skins:** paint in Substance Painter, Quixel Mixer or Blender using the community bake maps; see [SmallDvrkOne's skin system](../community-and-modio/guides/how-to-do-custom-weapon-skins.md). A grey checkerboard means the material lacks **Used with Skeletal Mesh**. Some guns (AK12, AK47) have two materials. Ship skins as content mods; never edit the game client.
- **Player skins:** rig to the UE4 Mannequin skeleton and register them ([proxies and Mod Initializer](../scripting/gamelogic-proxies-and-modinitializer.md)). Editing the default skin breaks when gore triggers.
- Skin and weapon boxes: [video](https://www.youtube.com/watch?v=Tti273LnaHc).

## Level audio
From [MaJerati's video](https://www.youtube.com/watch?v=SehhU3-X5fM) **[D]**:
- UE 5.1 imports **WAV**; convert MP3 or OGG first. Corrupt audio is a known cause of "Failed to Package for Android".
- Ambience: drag the wave into the level and tick **Looping**.
- Positional sound: make a **Sound Cue** with a looping Wave Player and place it.
- Attenuation: override per sound, or share a **Sound Attenuation** asset.
- Keep files small for Quest.
- Community statements [?] (Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22): footstep sounds come from a SurfaceFX data asset set on the PavlovPawn, and volumes can swap it (2026-04..2026-07); fall sounds can reportedly only be turned off through player info (2025-06..2025-08). More audio notes: [networking patterns](../scripting/networking-and-gameplay-patterns.md#audio).

## Community notes (Pavlov Discord)
Community statements [?] from the Pavlov Discord #ue5-help and #shack-modding (Modkit Wizards, moderators and experienced members), paraphrased and not tested here. Added 2026-12-22. Month ranges give when they were said.

**Guns**
- "Can fire" and "can load chamber" are functions, not variables: override the Use event and call the parent only when firing is allowed (2025-01..2025-05).
- Six-chamber revolver: add a gun state with 6 chambers, parent the sixth chamber to its socket, and add the references in the Blueprint. A gun that fires extra shots has the wrong chamber count in its gun state (2025-05..2025-08, 2025-12..2026-04).
- A gun without a charging-handle socket puts the handle on the root bone (for example a laser gun); disable its collision. The charging-handle socket cannot change at runtime, and a child Blueprint's components cannot change a parent's socket: set the socket from a variable in the parent's construction script (2025-10..2025-11, 2026-07..2026-12, 2026-04..2026-07).
- Defaults left on make custom guns eject the round when the handle is racked, or allow loading and ejecting by button. Unticking the "cock charging handle by button" option reportedly still allows it (2026-04..2026-07, 2026-07..2026-12).
- Custom bullet visuals: the first shot fired is cached, so every gun uses it (2026-04..2026-07).
- Recoil behaves differently in the editor and in game (2025-02..2025-03).
- Animation Blueprint: make a custom ABP a child of the Pavlov one. Preview it by changing its variables (for example slide time from 0 to 1); Generic Scalar 1 and 2 do not preview in the ABP but work in game. A shotgun pump that moves wrongly usually has the slide or pump time on the wrong axis (2025-12..2026-04, 2025-03..2025-06, 2026-07..2026-12).
- Do not move the game's (VSS) animations into your mod folder (2025-12..2026-04).
- Duplicate a physics asset before editing it: adding shapes can freeze the editor, and shapes have a minimum size (2025-08..2025-12).
- Recompute Normals on import made guns look like plastic, per a moderator. Import at scale 1.0; fix a wrong scale with Reimport Base Mesh (2025-02, 2025-03..2025-06).
- Shell ejection lives in the kit's custom gun base; copy that into your mod to extend it, for example for LMG links (2026-07..2026-12).
- A material per owner: a replicated actor component on the gun sets the material from its owner. Reapply weapon skins only on a skin change or a new weapon spawn, not on a timer (2025-12..2026-04, 2026-07..2026-12).
- A custom trigger sound on a VRGun whose cue has no attenuation crashes the game (2025-08..2025-09).
- Scopes work only when attached to a gun. Per-hand hold sequences for items are not possible yet (2025-08..2025-09, 2025-02..2025-03).

**Attachments, grenades and the kill feed**
- Attachments appear in the buy menu's Upgrades tab when their category is Upgrade (2025-08..2025-09).
- Vanilla guns take an attachment only with the matching compatibility flag; GP25 and M203 grenades are attachment items. A shotgun suppressor: a child of the Pavlov shotgun with changed attachment flags, registered as your own gun (2026-07..2026-12).
- A custom grenade does no damage until registered with Add Gun To List with damage set (2025-02..2025-03).
- The kill-feed icon is the buy-menu icon of the item linked to a custom Pavlov damage type, looked up by the damage type's ID. It follows your damage type only if you apply the damage yourself (2025-05..2025-08, 2025-03..2025-06, 2025-10..2025-11).

**Custom items**
- A VRItem whose physics is on while held cannot attach to the hand. Held skeletal physics items: simulate physics on every body below the root bone. Physics shields: enable physics and attach to the hand with a physics constraint or physics handle (2025-02, 2025-08..2025-12, 2025-12..2026-04).
- Pavlov can switch off overlap events on items at runtime: set Generate Overlap Events yourself if you need them; a sell box should be WorldDynamic. Item overlap to server: overlap → Switch Has Authority (Remote) → a server event with a controller parameter (2025-12..2026-04).
- Destroying a held item without dropping it first can crash; get the holder first. Forcing a drop: Event Grabbed → Delay Until Next Tick → Ungrab with that hand (2025-12..2026-04, 2026-07..2026-12).
- An item's attach parent is the inventory logic when stored, the controller when held, else none; "in inventory" = attach parent valid and IsA PavlovPawn. Inventory reportedly: PavlovPawn → inventory logic → item array; hands: Get Left/Right Controller → cast to the item controller → pickup (2025-02..2025-03, 2026-04..2026-07, 2025-12..2026-04).
- A Blueprint can force a reload but cannot set the ammo count directly (2025-03..2025-06).
- Melee: blade collision overlap → cast to PavlovPawn → not the owning pawn → Do Once → Apply Damage (a custom damage type gives the kill-feed icon) → delay → reset. Check that the item has a controller so dropped blades do no damage. It can run on the owning client and send the damage to the server (2025-12..2026-04).
- A trigger item with an animated hand: base it on a gun instead of VRItem to get the trigger animation (2025-12..2026-04).

**Loot spawners**
- A spawner with a custom item ID that has no model set can crash the map. Custom guns in loot spawners also need Add Loot Mesh To List (2025-05..2025-08, 2026-07..2026-12).
- Spawners giving the wrong items: many mod dependencies or many custom items reportedly shift item indexes, so mod guns spawn as vanilla or random items; past about 50 custom items spawners showed no mesh. Delaying the initial spawn helped one member (2025-11..2026-03, 2025-02..2025-03, 2025-08..2025-12, 2026-07..2026-12).
- LSWCM (`KENNITHHH/LSWCM` on GitHub, built on the official loot spawners) takes custom items through your own DataTable and enum, tested with over 100 custom items. Copy its Blueprints with Advanced Copy, or move them and Fix Up Redirectors ([video notes](../community-and-modio/video-notes/majerati-setup-money-keycards-skins.md)) (2025-11..2026-03, 2026-03..2026-06, 2026-07..2026-12).

**Vehicles**
- Vehicles may need registering on the server only; items on every machine. Get Vehicle List gives vanilla vehicles first and modded ones after, and does not return modded vehicles on clients (2025-08..2025-09, 2025-02..2025-03, 2026-09..2026-11).
- Spawning another mod's vehicles: add that mod as a dependency and its vehicle ID to the spawner's enum. A vehicle spawner fails when there is no room; raise it slightly above the ground (2026-07..2026-12, 2025-08..2025-12).
- Wheels do not register on instanced static meshes with complex collision (they sink). Chaos vehicles on meshes without simple collision drop the frame rate hard (2025-11..2026-03, 2026-06..2026-09).
- Bots cannot enter vehicles: Enter Vehicle is on the player controller (2025-02).
- Damage states: "Critical" means the vehicle cannot move and is on fire, and players can still get out. The despawn timer reportedly starts only after a player has been in the vehicle (2025-02).
- Chaos vehicles support two wheels (bikes). Boats: a PavlovVehicle for the seats, engine simulation and suspension off, and forces at points under the water inside a water volume (2025-10..2025-11, 2026-03..2026-06).
- Vehicle input such as a joystick: the vehicle is a pawn, so a component on the player's pawn takes the input and passes it on through an interface the vehicle implements; aim with azimuth and elevation from the joint (2026-03..2026-06, 2026-07..2026-12).

**Player skins and avatars**
- The Player Skin Table route was replaced by GlobalInfo **Add Skin To List** (2025-02).
- Advanced avatar skins: see `CustomMapTools/PavExamples/AvatarSkins`, copy the vest sockets from the example mesh, and add the skin with the avatar node; or copy `CMP_SoldierAvatar_Example` into your mod and register it with the Add Avatar / Skin To List node (2025-08..2025-09, 2026-07..2026-12).
- Changing a skin needs authority: call it on the server, for example widget → controller → player state → player info → your player info. There are two Set Player Skin functions, on the player proxy and on PavlovPawn: cast to PavlovPawn and use its one. Add Player Proxy returns an existing proxy if there is one (2025-08..2025-09, 2025-02, 2025-12..2026-04).
- Team skins: validate the GameLogic from Begin Play, then On Player Spawned → branch on team ID → Set Player Skin (2026-03..2026-06; repeated 2025-08..2025-12 and 2026-04..2026-07).
- A skin added on Global Info Initialized may be requested before it is in the list, so the fallback skin shows (2026-06..2026-09).
- Skins cannot change the skeleton or the physics asset. The pawn has four meshes swapped by armour: none, helmet, vest, both. The PavlovPawn's `Mesh` component is not used, so overlay materials must go elsewhere (2026-04..2026-07, 2026-07..2026-12).
- A material set on a player's avatar is reset when the player takes damage: reapply it from the pawn's take-damage event on each client (avatars are pooled), or make a real skin (2025-01..2025-05, 2025-03..2025-06).
- Skin-specific logic: a child of the soldier or avatar skin class. The avatar component does not replicate, so add your own replicated component on the server; the avatar component has Get Pawn (2025-08..2025-12).
- Ported characters: each bone must match the rotation of the MovementAnimsetPro mannequin's bones, or the skin breaks in game though it looks right in the editor (2026-06..2026-09).
- The character mesh does not take overwritten animations well; use a separate look-alike mesh for custom animations (2026-06..2026-09). Another Modkit Wizard uses a fake reference to `ABP_Character_Shack` instead ([fake references](../scripting/gamelogic-proxies-and-modinitializer.md#community-notes-pavlov-discord)).
- Blender skeletal export scale: scale the mesh ×100 and apply, set the armature to 0.01, then export (2025-01..2025-05).
- The push loadout extras component reportedly sets skins per class (2026-07..2026-12).
