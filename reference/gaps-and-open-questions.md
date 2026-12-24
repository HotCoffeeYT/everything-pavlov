# Open questions

Things these docs could not establish. If you test one, please contribute the result with the game version and device.

## Needs a headset
**Rendering**
- Do precomputed visibility volumes cull in a mod map? Partly answered: a moderator reports them working on Shack maps, with cell size and height advice, but it is unclear whether this was seen in game or only in the editor [?] ([community report](../quest-and-performance/modkit-limits-and-workarounds.md#2-precomputed-visibility)). A headset `stat initviews` comparison would settle it.
- Does Execute Console Command accept render cvars such as `r.AllowOcclusionQueries 1`?
- Which device profile does Quest 3 get? Partly answered: a moderator gives a view distance scale of 0.75 on Quest 3 and 0.7 on Quest 2 after testing [?] ([limits](../quest-and-performance/modkit-limits-and-workarounds.md#limits)). The profile name and the rest of its settings are unknown.
- Did the developers raise the terrain heightmap and weightmap texture group caps, as relayed second-hand ([textures](../quest-and-performance/shack-quest-constraints-and-performance.md#textures))? **Disputed:** Modkit Wizards give the landscape limit as 256×256 in most cases, or as 512×512 with a newer `DefaultDeviceProfiles.ini` [?]. Which applies in the shipped game? A landscape at 256, 512 and 1024 compared on a headset would settle it.
- Does bullet collision on LOD1 and lower make shots miss on Quest but not on PC? Suggested by a moderator, disputed in the same thread [?] ([bullets, collision and damage](../scripting/pavlov-api-verified-from-editor.md#bullets-collision-and-damage)).
- Does blocking only the Bullet channel with Generate Hit Events make an object shootable, as a Modkit Wizard advises? A headset test here says blocking only that channel lets shots through [H]; Generate Hit Events was not part of that test ([bullets, collision and damage](../scripting/pavlov-api-verified-from-editor.md#bullets-collision-and-damage)).
- Does a lit custom master material render correctly? A normal-mapped one? A DefaultLit, Fully Rough material with an emissive floor on movable instanced static meshes cooks for Android; its headset rendering is untested.
- Which material quality level does the game use? Partly answered: a moderator says Quest uses the Low scalability level [?] ([community notes](../quest-and-performance/ue51-rendering-materials-and-lighting.md#community-notes-pavlov-discord)); whether that sets `r.MaterialQualityLevel` 0 is unchecked.
- Do static rect lights, dithered fades, translucent billboards and Texture2DArray materials behave?
- Are the texture group caps (for example Weapon 2048) applied by the game? Partly answered: Modkit Wizards say the caps are applied at cook time and larger textures are clamped [?] ([textures](../quest-and-performance/shack-quest-constraints-and-performance.md#textures)).
- Foveation level, Application SpaceWarp state and eye buffer size per headset.
- Does Update 34.3's shader pre-compilation cover mod materials?

**Cost**
- What do widget Redraw Time and switching off scene captures actually save?
- Draw call, GPU and memory figures for typical effects (fake bloom, planar shadows).
- What is the CPU cost on Quest of calling **Update Instance Transform** on Instanced Static Mesh components every frame (for example about 50 instances per frame, only the last call passing `bMarkRenderStateDirty`)? Unmeasured ([pitfalls](../scripting/ue51-blueprint-reference.md#pitfalls)).

**Gameplay**
- Do the old PC-era rules still hold: spawn flags, invisible wall minimum 45 cm and 76°, complex collision for bullets, kill volume under the map?
- Does the community `DOT_Volume` trigger when a pawn only touches its edge?
- Is there a call that tells Quest 2 from Quest 3?
- Does a bullet's Hit event on a non-pawn actor fire on the dedicated server? (Point damage does reach such actors [H].) ([bullets, collision and damage](../scripting/pavlov-api-verified-from-editor.md#bullets-collision-and-damage))
- Does shrinking the player's capsule at runtime (`SetCapsuleSize` on the pawn's `CollisionCylinder`, half height 88, not reduced by crouching) let a player through gaps under 176 cm on a Shack server, without correction or desync? Which walk speed does a player get in game, 600 or the Blueprint's 300? ([player capsule and crouching](../scripting/pavlov-api-verified-from-editor.md#player-capsule-and-crouching))
- Does **Launch Character** on a `PavlovPawn` launch the player on the Quest? It compiles and works in editor Simulate. Partly answered: a Modkit Wizard says it must run on the owning client while the player is alive, not on the server [?] ([PavlovPawn movement](../scripting/pavlov-api-verified-from-editor.md#bullets-collision-and-damage)). A headset test of an owning-client call is still needed. **Disputed:** another Modkit Wizard advises wrapping it in a Multicast [?]. Test owning client, server and multicast side by side.
- Should a mod teleport a player on the server (the community video method) or on the owning client (Modkit Wizards in the Discord) [?] ([spawning and respawn](../scripting/pavlov-api-verified-from-editor.md#spawning-and-respawn))? Test both on a Shack server and watch for snapping back.
- Do attachments and material changes on a pooled avatar really carry to the next player, as a Modkit Wizard believes [?] ([pooling](../scripting/networking-and-gameplay-patterns.md#tick-timers-pooling))?
- Does `SetPlayerVitality` change health, armour and helmet in game, and does `SpawnItem` with `bSpawnInWorld` place an item in the world? Both compile in the Modkit ([nodes checked by building Blueprints](../scripting/pavlov-api-verified-from-editor.md#nodes-checked-by-building-blueprints)).
- Does a camera attached to the avatar's `head` bone (the [death camera pattern](../scripting/networking-and-gameplay-patterns.md#cameras-and-the-players-head)) work in a Shack build? The avatar is None in the editor, so only a game test can tell.
- Does a component attached to `PavlovPawn.GetHeadCamera` follow room-scale walking on Quest? One player report says no [?]. Placing effects each frame from the Player Camera Manager works on Quest [H]; whether the `TG_PostUpdateWork` tick group is needed for it is untested ([effects that follow the head](../scripting/networking-and-gameplay-patterns.md#cameras-and-the-players-head)).
- Does a world-space WidgetComponent attached to the `Watch` component of the non-dominant controller draw on Quest ([display on the watch](../scripting/wrist-menu-tutorial-notes.md#display-on-the-watch))?
- Does setting `PavlovPlayerController.bRestoreEquipment` true in `OnPlayerSpawned` restore a player's last equipment in a custom game mode? (It is Blueprint-writable: a Set node compiles.) A Modkit Wizard instead calls Has Equipment Snapshot → Restore Equipment Snapshot on Player Spawned [?]; those node names are not checked in the editor yet ([spawning and respawn](../scripting/pavlov-api-verified-from-editor.md#spawning-and-respawn)).
- Do the item ids `ppsh_drum` and `thompson_drum` spawn on Shack ([item IDs](../servers-and-rcon/reference-ids-rcon-and-gamemodes.md#item-ids))? A Modkit Wizard says the drum SMGs and gas grenades are the ones missing from the wiki list [?], so the ids are still unconfirmed.
- Does setting `VehicleOccupant.IgnoreSeatRot` false (with `SeatRotationMax`) lock the head view in a seat, and true free it? Only the Willys driver occupant has it false, and a player reported the Willys locks the view and the ATV does not ([seat head lock](../native-api/example-graphs-items-push-vehicles.md#710-seat-head-lock-seat-values-entering-a-vehicle-e)).
- Does `EnterVehicle` work on a vehicle class never passed to `AddVehicleToList`, and can a Gamemode mod's GameLogic register a vehicle itself? Its definition has no ModInitializer property ([registration](../native-api/example-graphs-items-push-vehicles.md#710-seat-head-lock-seat-values-entering-a-vehicle-e)).
- What does `PavlovPawn.AddHitSlow()` do? Called every 0.2 s on the server it gave no noticeable slow (2026-12-08). How else can a mod slow a player? Partly answered: a community movement-speed component (source mod "mod-movementspeedcontroller") reportedly scales speed below the default without breaking animations [?] ([movement notes](../scripting/pavlov-api-verified-from-editor.md#bullets-collision-and-damage)).

## Needs a server
- Does the dedicated server build navmesh and run AI MoveTo or Behavior Trees for a mod map? Partly answered: moderators and a Modkit Wizard say navmesh AI works in Shack zombie modes, including runtime navmesh generation [?] ([AI and animation](../scripting/networking-and-gameplay-patterns.md#ai-and-animation)). Not tested here; whether dynamic navmesh rebuilds on a packaged Pavlov server is still open.
- Does a ModInitializer exist on the dedicated server and on every client, each with local authority? A Modkit Wizard says so [?] ([ModInitializer](../scripting/gamelogic-proxies-and-modinitializer.md#modinitializer-content-mods)). A server test with Is Server logging would confirm it. Moderators and members repeated it in 2026-09..2026-11 [?].
- Do HTTP requests really fail in Pavlov-hosted lobbies and work on community servers, as Modkit Wizards say [?] ([HTTP](../scripting/pavlov-api-verified-from-editor.md#http-jsonutils-plugin))?
- Can a mod map stream sublevels or level instances in sync?
- How to read each player's head pose on the server.
- Which Pavlov actors are client-owned and can carry Server RPCs. Known to work: a mod actor spawned per PlayerController and owned by it carried a reliable Server RPC on Shack [H] ([RPCs](../scripting/networking-and-gameplay-patterns.md#rpcs-epic)). Pavlov's own pawn, proxy and PlayerInfo are unchecked.
- What `bSecured` and the 2026 anti-cheat do on Shack.
- Does a map-wide manager actor at the world origin without `bAlwaysRelevant` actually stop replicating to distant clients on a Shack server, and does setting it fix that? ([relevancy](../scripting/networking-and-gameplay-patterns.md#update-rate-relevancy-priority))

## Publishing and platforms
- Can a hidden mod be loaded for private testing? Can the kit stage an Android pak locally?
- Does the mod.io upload cook with the same settings as the local kit (including ASTC block size)?
- Android mod pak format and cooked size.
- Which other material graph patterns compile on PC SM5 but fail for `SF_VULKAN_ES31_ANDROID`? Only one is known ([ComponentMask on a TextureSample's RGB output](../quest-and-performance/ue51-rendering-materials-and-lighting.md#compiles-on-pc-fails-for-android-e)). Can the cook be made to print the reason?
- Do edits to base `/Game` assets reach players, or only the mod folder's contents?
- Do Quest mods run on Steam Frame, and can those players join Quest servers?
- Does mod.io make a deactivated mod public on its own, as one member reported [?] ([community notes](../mapping/publishing-and-testing.md#community-notes-pavlov-discord))? Matters for private test uploads.

## Pavlov API
- Native function bodies are not readable; behaviour comes from reflection and example graphs.
- How GameLogic and round states map to UE GameMode and GameState.
- Which PC features and item IDs are missing on Shack (no official list).
- Do the kit config values in these docs, read in the older `Pavlov-Shack` branch, match the `5.1.1` branch ([kit platform settings](../getting-started/architecture-and-concepts.md#kit-platform-settings-v))?
- Which of the wiki's UE 4.21 frameworks have been ported.
- When the low-quality (`LQ`) effect variants are chosen, and how `P_*` and `P_*_Shack` particle systems differ.
- Real fire rates of vanilla guns: the Modkit stubs hold generic defaults and the public balancing table has none. Ported guns must be tuned by feel or by timing in game.
- Some example graphs are only partly read; see the [example graph notes](../native-api/example-graphs-gamemodes.md).

## Editor tooling
- How to test possession and avatar logic in the editor. `PlayerController.possess` from Python leaves a Simulate controller without a pawn, and `GetAvatarComponent` returns None outside the game ([pawn camera, avatar and head](../scripting/pavlov-api-verified-from-editor.md#pawn-camera-avatar-and-head)).
- How to screenshot a running Simulate (PIE) world from remote Python. `take_high_res_screenshot` and `HighResShot` captured the editor viewport instead ([editor pitfalls](../scripting/gamelogic-proxies-and-modinitializer.md#editor-pitfalls-e)). A single widget can be rendered to a PNG from C++ ([building by script](../scripting/building-a-gamemode-by-script.md#testing-in-the-editor)), but not the world.
- Why a Server RPC on an actor owned by a client's PlayerController never reached the server in a one-process PIE session (dedicated server plus clients), when the same pattern works in game.
- How to test Pavlov pawn and GameLogic logic in a multiplayer PIE session: its clients get a `DefaultPawn` ([testing in the editor](../scripting/building-a-gamemode-by-script.md#testing-in-the-editor)).
