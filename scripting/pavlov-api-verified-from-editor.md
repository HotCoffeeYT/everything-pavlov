# Pavlov Blueprint API

The modding API, read from the UE 5.1 editor by reflecting on the kit's classes (2026-11-10, extended 2026-11-21). Everything is **[E]** unless noted, and nothing was tested in game unless tagged [H]. Descriptions come from the developers' tooltips, which are occasionally wrong or copy-pasted.

- Full function and property lists: [native API compact reference](../native-api/native-api-compact.md) (268 classes and structs).
- Structs and enums: [structs and enums](pavlov-structs-and-enums.md). Gun and item settings: [gun and item properties](pavlov-gun-and-item-properties.md).
- How to put it together: [GameLogic, proxies and ModInitializer](gamelogic-proxies-and-modinitializer.md).

Python names in the compact reference are snake_case; the Blueprint node uses the same words in Title Case (`spawn_item_w_ref` is **Spawn Item WRef**).

## Native code and Blueprint

Pavlov's nodes are **native C++** in the closed modules `/Script/PavlovProxy` (modding API) and `/Script/Pavlov` (game). There are no function bodies to open; only signatures, defaults and tooltips. Edit-only C++ properties do not appear in Python's `dir()`, but `unreal.get_default_object(unreal.<Class>).get_editor_property('<name>')` reads them if you know the name.

The kit's `/Game` Blueprints (76 assets) are thin shells:

| Blueprint | Native parent | Own logic |
|---|---|---|
| `Gun_Base`, `HandGun_Base` | `/Script/Pavlov.Gun` | none |
| `Bullet_Base` | `/Script/Pavlov.Bullet` | ProjectileMovement stop/bounce stubs |
| `Magazine_Base` | `/Script/Pavlov.Magazine` | `bDestroyOnRelease`, `EmptyMesh`, `NormalMesh`, `PackMagSound`; `UpdateMesh` and `TryBreakDownMag` stubs |
| `Grenade_Base` | `/Script/Pavlov.Grenade` | none |
| `Item_PushBomb` | `/Script/Pavlov.PushBomb` | none |
| `BP_PavlovPawn` | `/Script/Pavlov.PavlovPawn` | `SetOnFire`, `IsOnFire`, loot events |
| `BP_PavlovController` | `/Script/Pavlov.PavlovItemController` | watch mesh (SCS `StaticMeshComponent` named `Watch`) and `WatchFlash` point lights; see [display on the watch](wrist-menu-tutorial-notes.md#display-on-the-watch) |
| `CMP_PushPlayerData` | `/Script/Pavlov.PushPlayerDataComponent` | none |
| `BP_PushBombObjective` | `/Script/Pavlov.PushBombObjective` | marker material variables |
| `CustomGameMode`, `PushGamemode` | Engine `GameMode` | `PushGamemode`: `PlayerEnteredBattle(PavPawn, bTPToBattle)`, `GetSpawnPoint(PavPawn)`, `EndPush(EPushWinCondition)` stubs |
| `MED_ReviveToolModern` | `MED_ReviveToolWW2` | empty child |
| `BP_BuyMenu` | `Actor` | has compile errors in this kit copy |

The real Blueprint logic to learn from is in `/CustomMapTools` (about 148 assets).

## Classes

| Class | Notes |
|---|---|
| `Pavlov_GameLogic` | `/Script/PavlovProxy.Pavlov_GameLogic` (not `/Script/Pavlov.`); parent `Info`; replicated, hidden in game |
| `Pavlov_GlobalInfo`, `Pavlov_PlayerInfo`, `Pavlov_PlayerProxy`, `Pavlov_ModInitializer` | `/Script/PavlovProxy` |
| `Pavlov_CustomItem` | Parent of custom non-gun items such as `ModItem_Flashlight` |
| `Pavlov_PushSettings` | Parent of `BP_PushSettings_Example` |
| `/Script/Pavlov.Gun` | Parent chain `Gun` → `VRGun` → `VRItem`; custom guns derive from it |

## `Pavlov_GameLogic`

Editable: `Definition`, `GlobalInfoClass` (default `Pavlov_GlobalInfo`), `PlayerInfoClass`, `PlayerProxyClass`, `EditorPostProcess`.

### Events to override

| Event | Notes |
|---|---|
| `on_custom_game_mode_init` | One-time setup |
| `on_assign_team(status) -> int` | Return a team id other than -1 to override assignment |
| `on_player_spawned` | |
| `on_player_killed(status, killer, headshot, killed_by_item)` | Suicide if `killer` is the player's own state. **Do not spawn here** |
| `on_player_joined_server`, `on_player_left_server` | Not called for bots |
| `on_round_begin` | Server and client; includes standby/prep |
| `on_round_end` | Called immediately; excludes end time |
| `on_round_state_changed(old, new)` | |
| `on_zombie_killed(killer, zombie, auto_spawned)` | |
| `on_custom_rcon_command` | |

### Main functions (server only)

| Function | Notes |
|---|---|
| `Spawn(Controller, Transform, bAsGhost) -> Pawn` | Custom game mode only |
| `GetSpawnTransform(Controller)` | Standard Pavlov spawn choice |
| `SpawnAndPosessPawns()` (engine spelling) | Default round-start spawning; custom only |
| `PostRoundCleanUp()` | Removes items, weapons and bodies, usually before spawning, with a delay; custom only |
| `GetRoundState()`, `SetRoundState(State)` | Set is custom only (tooltip: "ONLY available in custom gamemode"). See [round state nodes](#round-state-nodes) |
| `Get/SetGameModeProperties` | Custom only |
| `SpawnItem(Params)`, `SpawnItemWRef(Params)` | Hand, inventory or world; the WRef form returns the actor and `bSuccessful`, so a failed id can fall back to another. `SpawnItem` takes one `PavlovItemSpawnParams` struct ([built by script](#nodes-checked-by-building-blueprints)) |
| `SpawnAttachments(Params) -> bool` | By gun reference, or gun item id plus player |
| `SpawnVehicleAsync(OnSpawnComplete, VehicleID, SpawnTransform, TeamID, DespawnTime) -> bool` | Replaces the deprecated `spawn_vehicle` |
| `SpawnChicken(Transform)`, `spawn_loot_crate(id)`, `spawn_loot_crate_at_transform(id, transform)` | |
| `GivePlayerCash`, `SetPlayerCash`, `GiveTeamCash`, `SetTeamCash`, `GiveEveryoneCash`, `SetEveryoneCash` | One pin is spelled `CashAmmount` |
| `SetPlayerTeam(PlayerState, TeamId)` | Kills the pawn if needed |
| `SetPlayerBuyingEnabled(PlayerState, Duration, BuyZoneMaxDistance)` | Cannot be permanent |
| `increment_player_score`, `increment_team_score` | Custom only |
| `SetPlayerVitality(PlayerState, Health, Armour, Helmet)` (Python `set_player_vitality`) | -1 leaves a value unchanged |
| `set_movement_disabled` | Used for S&D freeze time; custom only |
| `KickPlayer(PlayerState, Reason, bBan)` | Ban lasts the session; custom only. A Modkit Wizard says the ban lasts only the round; use RCON or the admin menu for real bans [?] (Pavlov Discord #ue5-help or #shack-modding, 2026-04..2026-07; Added 2026-12-22) |
| `set_player_gag(player_state, enabled)`, `use_legacy_spawn_logic(bool)`, `SetFallDamage(bEnabled)` | |
| `get_player_hand(player_state, dominant)`, `get_pavlov_game_mode_type(world)` | |

### Round state nodes
Added 2026-12-09. Read in the UE 5.1.1 Modkit editor (branch 5.1.1) with Python and Blueprint tooling; not played on a headset [E].
- The enum is `/Script/PavlovProxy.EPavlovRoundState` (Python `unreal.PavlovRoundState`): STARTING 0, STAND_BY 1, STARTED 2, ENDED 3. See [structs and enums](pavlov-structs-and-enums.md#enums).
- **`Get Round State`** puts its result on an output pin named **`State`**, not `ReturnValue`. Scripts that wire Blueprint pins by name must use `State`.
- **`Set Round State`** enum pin defaults are stored as the display names: `Starting`, `Started`, `Ended` (seen in the kit's GL_Deathmatch-derived graph), not the Python names.
- Its tooltip says it is "ONLY available in custom gamemode".

### Nodes checked by building Blueprints
Added 2026-12-10. Found by building Blueprints with Python in the UE 5.1.1 Modkit editor (branch 5.1.1); they compile, but none was played on a headset [E].
- **`Pavlov_GameLogic.SetPlayerVitality(PlayerState, Health, Armour, Helmet)`** is the Blueprint function name (`set_player_vitality` is only the Python spelling). -1 keeps a value. Effect in game untested [?].
- **`Pavlov_GameLogic.SpawnItem`** takes one struct, `PavlovItemSpawnParams` ([fields](pavlov-structs-and-enums.md)); a script finds its pins by name when it builds the node. World spawning (`bSpawnInWorld`) untested on a headset [?].
- **`GetNonDominantController`** is impure (has exec pins) and returns a `PavlovItemController`.
- **`GetAllActorsOfClass`** and **`GetActorOfClass`** are impure too: wire them into the exec chain (Added 2026-12-10).
- **Pure nodes** (no exec pins; wiring exec to them fails): `Actor.K2_GetActorLocation`, `MakeTransform`, `IsValid`, `PavlovPawn.IsDead`, `PavlovPawn.GetHealth`, `Pawn.GetBaseAimRotation`, `Array_Find`, `NavigationSystemV1.K2_GetRandomReachablePointInRadius` (outputs `RandomLocation`, `ReturnValue`), `InstancedStaticMeshComponent.GetInstanceTransform`.
- Engine nodes found the same way: [scene and instanced mesh nodes](ue51-blueprint-reference.md#pitfalls).
- The whole scripted workflow: [building a game mode by script](building-a-gamemode-by-script.md).

### Spawning and respawn
Added 2026-12-10, UE 5.1.1 Modkit editor [E] unless tagged.
- Map spawns are `Pavlov_Spawn`, a child of `PlayerStart`, so **`GetAllActorsOfClass(PlayerStart)`** finds them ([properties](../native-api/editor-properties-remaining.md)).
- To move a pawn, call Actor **Teleport** (`K2_TeleportTo`) on the server, the community method in [MaJerati's teleporter notes](../community-and-modio/video-notes/majerati-proxies-skins-teleports.md) [D]. **Disputed:** Modkit Wizards and a member in the Discord say to teleport on the **owning client** instead, because the client owns its movement (a Run on Owning Client event needs no proxy) [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-02..2025-03, 2025-08..2025-12, 2026-04..2026-07; Added 2026-12-22). Neither was tested here; check which one holds on a Shack server.
- Keeping a player's loadout after death: On Player Spawned → **Has Equipment Snapshot** (on `PavlovPlayerController`) → **Restore Equipment Snapshot**, per a Modkit Wizard [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-02 and 2025-08..2025-09; Added 2026-12-22). Node names as given; the snapshot property is below.
- **Spawn Item** slot index, per a Modkit Wizard: 0 left hand, 1 right hand, 2 back, 3–11 vest [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-11..2026-03; Added 2026-12-22). The kit example's slots 4 and 5 fit this.
- `PavlovPlayerController` has `bHasEquipmentSnapshot` (read-only) and `bRestoreEquipment`, which a 2026-12-10 check found Blueprint read-write (set through an external-member `VariableSet` node, see [Python limits](building-a-gamemode-by-script.md#tooling)). The older [property dump](../native-api/editor-properties-remaining.md#pavlovplayercontroller-parent-playercontroller-scriptpavlov) lists it as read-only. They look like the deathmatch "respawn with your last equipment" feature; whether setting `bRestoreEquipment` true in `OnPlayerSpawned` works in a custom mode is untested [?].
- `PavlovPawn` equipment functions: `LoadEquipment(EquipmentDefinition)`, `DropEquipment`, `GiveItem(GiveItemParams)`, `GiveItemInventory`, `GetItemOfClass`, `GetHoldingItemByName` (signatures in the [compact reference](../native-api/native-api-compact.md)).
- `PavlovPlayerStatus` fields: [structs](pavlov-structs-and-enums.md#structs).

**Zombies:** `SetZombiesToAutoSpawn`, `AddZombiesToAutoSpawn`, `GetZsToAutoSpawn`, `SetZombieAutoSpawnProperties` (defaults: batch time 2.5–4.0 s, batch 5, max 25), `ManuallySpawnZombies(Transforms, Amount)`, `KillAllZombies`, `GetZAliveCount`, `CleanupZombieBodies`, `set_z_body_count` (default 5), `SetCashPerZombieKill`.

**TTT:** `TTTPreventNormalRoundEnding`, `TTTRoundEndSoundEnabled`, `end_ttt_round_by_role(role)`.

## `Pavlov_PlayerProxy`

- **Inventory and ammo:** `AddAmmo`, `remove_ammo`, `HasAmmo`, `HasItem`, `get_all_items`, `get_all_inventory_items`, `get_held_item(dominant)`, `get_compatible_slot(item_id)`, `DropItem`, `DropHeld`, `DropAll`, `DisablePickup`.
- **Custom limited-ammo mode** (implement these): `custom_add_ammo`, `custom_get_ammo_amount`, `custom_give_ammo_for_buy`, `custom_remove_ammo`.
- **Health:** `get_player_vitality`, `revive_player`, `CanRevive`. A revived player's PlayerState has the tag `Revived` when OnSpawned fires. `set_painkiller_details(bottle, pills=25, heal_per_pill=2)`, `set_num_of_syringe_revives(syringe, n=2)`.
- **Skins:** `SetPlayerSkin(name)` takes a row from the Global Info skin table or a built-in name (`russian`, `nato`, `clown`, `prisoner`, `farmer`, `naked`). `GetPlayerSkin`, `GetSkinSkeleton`, `get_custom_hand`.
- **Other:** `GetPawn`, `set_player_cull_distance(15000)` (raising it costs performance), `set_voice_attenuation`, `leave_vehicle` (server), `is_lobby_leader`, `is_in_vehicle`.
- `BP_PlayerProxyExample` implements `ReceiveBeginPlay`, `OnSkinChanged`, `OnPlayerDeath` and `GetVoiceAttenuation`.

## `Pavlov_GlobalInfo`

Editable: `custom_item_table`, `player_skin_table`, `can_revive_enemies`, `disable_attachment_mode`, `disable_killfeed_beep`, `disable_voting`, `limited_ammo_type`.

- **Registration:** `AddGunToList(GunDetails)`, `AddSkinToList(AvatarId, PlayerSkin)`, `AddVehicleToList`, `AddItemToList`, `AddLootMeshToList` (call at BeginPlay on client and dedicated server).
- **Buy menu:** `set_buy_item_enabled(item_name, enabled)`: **run on the client**; the item must have been added first, and it also works on built-in items.
- **World:** `SetGrav` (default -981), `enable_prone`, `enable_vehicle_eject`, `set_limited_ammo_type`, `get_loot_mesh`, `get_name_from_item_class`, `on_global_info_initialized`.
- **TTT / Prop Hunt:** `AddTTTRole`, `AddTTTBuyItem`, `AddTTTFeedAlert`, `SetTTTPlayerRole`, `SetTTTEndScreenSubText`, `SetPHTaunt`, `SetPHTauntAttenuation`.

## `Pavlov_PlayerInfo`
An actor component: `GetPlayerState`, `GetTeam`, `GetVRDevice` (client only). Subclass it for per-player replicated data such as money.

## `Pavlov_CustomItem`
- Functions: `GetOwningPawn`, `GetItemState` (in world, hand or inventory), `Drop(bDestroy)`, `SetPickDisabled`.
- Events: `on_use` (trigger down), `on_used(just_picked)` (trigger released), `on_pickup(pawn, dominant)` and `on_drop` (**run on the owning client**), `can_pickup_item(pawn)` (client-side check).

## `ModBindingProxy` (`Get Mod Proxy`)
`add_avatar_skin(name, class)`, `get_avatar_skin_list`, `get_item_list`, `get_vehicle_list`, **`is_shack(world)`**, `is_comp_mode`, `is_team_switch_enabled`, `set_team_switch_enabled`, `update_equipment_details` (changes an already added item, except its buy-menu image and class), `skeletal_mesh_to_soft_path`, `vehicle_class_to_soft_path`. Delegates: `on_ttt_body_searched`, `on_ttt_role_assigned`.

## `Pavlov_Library` (static)
- `GetGameLogic` (can be invalid in rare cases), `GetGlobalInfo` (valid only if the GameLogic sets a class), `GetPlayerInfo`, `HasPlayerInfo`, `GetPlayerProxy(Pawn)`.
- Messages: `GetMsgHandler`, `add_msg_handler`, `SendMsg(Message, PlayerState)`, `SendAllMsg(Message)`.
- `GetCustomItemByClass`, `GetDayOfWeek` (use UTC), `log_to_console`, `fix_texture_guid` (engine upgrade bug), `is_community_server` (true in the editor).
- `PavlovProxyStatics`: `get_pavlov_player_status`, `get_pavlov_player_status_by_pawn`, `get_team_score`.

### Files (community dedicated servers only)
`save_string` / `load_string` and `save_string_array` / `load_string_array` (nodes **Save String to File**, **Load String from File**, …), stored in `Saved/Config/ModSave/`. `GetModerators` reads `mods.txt`; `GetWhitelist` reads `whitelist.txt` (`steamID #comment`).
- The `String` input of **Save String to File** is by reference, so a typed literal does not compile; connect a variable or node.
- Whether a file name may include a subfolder is unknown [?].

## `Pavlov_MsgHandler`
A component on a PlayerState. `local_send_message` (server or client), `get_messages` and `get/set_max_messages` (client only), `get_player_state`, delegate `on_message_received`. `send_message_to_team` is "not currently implemented". These messages are in-game only.

## HTTP (JsonUtils plugin)
HTTP comes from Vankrupt's `JsonUtils` plugin, not from Pavlov.

1. `Make Http Request` returns a `JsonUtilsRequest`. It is a pure node, so **store it in a variable**; each read creates a new request.
2. `Set URL`, `Set Verb` (`ERequestType`), `Set Content Type` (`EContentType`) or `Set Custom Content Type`, then `Set Content as String`, `Set Content as Json` or `Set Content` (bytes).
3. Bind **On Response Received** `(RequestObject, bSuccessful)`, then `Process Request`.
4. Read `Get Response Code` and `Get Response as String` from the response.

Whether requests leave a Shack dedicated server, or work from a client, is untested [?]. Modkit Wizards say HTTP requests are **blocked in Pavlov-hosted lobbies**, on server and client, and work on community dedicated servers (a Discord webhook from a mod was given as an example), while local file saving works [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-05..2025-08, 2025-06..2025-08, 2026-09..2026-11; Added 2026-12-22).

## Scoreboard and kill feed [D]
Both are actors. The scoreboard class is `/Game/UI/ScoreBoard/Scoreboard_Base.Scoreboard_Base_C`; it is game content absent from the Modkit's asset registry, so load it at runtime from a soft class path. The kill feed is `BP_Killfeed`.

## Bullets, collision and damage
Added 2026-12-08. Read in the UE 5.1.1 Modkit editor with Python, by spawning actors in the editor world; headset results are marked [H] (Quest, Shack, game version not recorded).

**`/Script/Pavlov.Bullet`** (parent `/Script/VRFramework.VRBullet` → `Actor`) [E]
| Component | Setup |
|---|---|
| `Collision` | `SphereComponent`, root, radius 1, profile Custom, object type **WorldDynamic**, QueryAndPhysics, blocks WorldDynamic and WorldStatic |
| `BuzzingVolume` | `SphereComponent`, profile OverlapAllDynamic |
| `ProjectileMovement` | `ProjectileMovementComponent`, `initial_speed` 16000 |
| `TracerMesh` | No collision (exposed as `sphere_mesh` / `GetBulletMesh`) |

Properties include `damage`, `armour_penetration`, `penetration`, `penetrates_thin_surfaces`, `impact_force`, `use_custom_tracer`; events `on_bullet_hit` and `on_impact`. Full lists: [gun and item properties](pavlov-gun-and-item-properties.md#vrbullet-base-of-bullet) and the [compact reference](../native-api/native-api-compact.md).

**Making your own actor stop bullets**
- The project's collision channel named **Bullet** (`ECC_GameTraceChannel1`, an object channel in `DefaultEngine.ini`; Python `unreal.CollisionChannel.ECC_BULLET`) is **not** the object type of the bullet projectile [E]. The projectile is **WorldDynamic**.
- So a custom actor that should stop bullets must **Block WorldDynamic**. Blocking only the Bullet channel lets shots pass straight through [H]: an instanced static mesh set up that way did not stop bullets on the Quest (2026-12-08). **Conflicting advice:** a Modkit Wizard says a shootable object should block the bullet channel and have Generate Hit Events on [?] (Pavlov Discord #ue5-help or #shack-modding, 2026-09..2026-11; Added 2026-12-22). The headset test above is the stronger evidence; blocking both WorldDynamic and the Bullet channel covers both.
- **LOD collision (disputed):** for an object that bullets miss on Quest but hit on PC, a moderator suggested checking the collision settings on LOD1 and lower; others in the same thread disagreed. A Modkit Wizard separately advises disabling collision on every LOD level [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-12..2026-04, 2026-04..2026-07; Added 2026-12-22). Untested.
- A bullet sweeping into a blocking component fires that actor's **Hit** event (`ReceiveHit`), with Other = the `Bullet` actor [E] (tested by spawning a `Bullet` and sweeping its root in the editor).
- Bullets also reach a mod's own (non-pawn) actor through **Event Point Damage** (`ReceivePointDamage`), which gives the hit location [H] (Added 2026-12-11; played on a Quest in a Shack Gamemode mod, game version not recorded). Whether the Hit event also fires on a dedicated server is untested [?].
- A `Bullet` spawned with **Spawn Actor from Class** has zero velocity and does not fly [E]: the gun sets the velocity, not `initial_speed`. A Modkit Wizard adds that such bullets need your own damage handling; this was disputed in the same thread [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-08..2025-09; Added 2026-12-22).

**Community notes on bullets and damage** [?] (Pavlov Discord #ue5-help or #shack-modding, Modkit Wizards and moderators; Added 2026-12-22; not tested here):
- Apply damage on the server (2025-02..2025-03). Applying point damage without a Pavlov bullet class as the damage causer crashes the game (2025-02, 2026-11..2026-12).
- Bullets despawn after some time by default. To get the bullet a gun fired, use a custom bullet class with a dispatcher; the bullet's Owner is the gun only on the shooting client (2025-05..2025-08).
- Bullets pass through a skeletal mesh that has no physics asset (2026-11..2026-12). Headshot-only: disable bullet collision on every physics body except the head (2025-02..2025-03).
- Headshots: no helmet = a flat 100 damage; a helmet with 100% helmet penetration = a kill; otherwise the helmet-penetration percentage of current health (2025-03..2025-06).
- Can Be Damaged = false makes bullets pass through unhelmeted heads and do 0 damage on helmets. God mode: Can Be Damaged false, health at the integer maximum, and an instant revive if the player dies anyway (2025-03..2025-06, 2025-06..2025-08).
- No team damage from explosions: pass teammates in the radial damage Ignore Actors array. For bullets, set teammates' meshes to ignore bullets on each client (2025-05..2025-08).
- Zombies appear to be immune to radial damage (one Modkit Wizard, unverified, 2025-08..2025-09).

**Radial damage on large components** [E]
- UE radial damage on an `InstancedStaticMeshComponent` spread over a large area measures distance from the component's bounds centre. A blast far from that centre deals zero damage and **Radial Damage** does not fire.
- Workaround: add small query-only sphere components (object type WorldDynamic, ignore all channels) spread over the area. Radial damage uses the actor's closest hit component.

**Matching bullet hits to points on an instanced mesh** [E] (Added 2026-12-10, UE 5.1.1 Modkit; found from a Quest play report)
- Point damage gives the hit location. If hits are matched by radius to logical points stored along a mesh, the radius must be **more than half the spacing** between points, or shots between two points hit nothing.
- A 30 cm radius with points 55–88 cm apart missed shots in the middle of a segment. Fix: if no point is within the radius, fall back to the nearest point within about 60 cm.

**`PavlovPawn` movement**
- Uses a standard `CharacterMovementComponent`: `MaxWalkSpeed` 600, `MaxWalkSpeedCrouched` 300, `MaxAcceleration` 2048 [E]. The `CharMoveComp` of `/Game/Gameplay/BP_PavlovPawn` read on 2026-12-11 has `max_walk_speed` 300 and crouched 180 instead [E]; the two reads probably came from different objects (native class default vs the Blueprint), not confirmed. Which one a player gets in game is unmeasured [?]. See [player capsule and crouching](#player-capsule-and-crouching).
- `PavlovPawn.AddHitSlow()` called on the server every 0.2 s gave no noticeable slow on the Quest [H] (2026-12-08, one test). What it does is unknown [?].
- `PavlovPawn` (`/Script/Pavlov.PavlovPawn`) derives from `Character`, so **Launch Character** compiles on it and moved a stand-in `PavlovPawn` in editor Simulate [E] (Added 2026-12-09, UE 5.1.1 Modkit). Whether it launches a player on the Quest or on a dedicated server is untested [?]. A Modkit Wizard says it must run on the **owning (controlling) client**, and only while the player is alive [?] (Pavlov Discord #ue5-help, 2025-02 and 2026-04; Added 2026-12-22). **Disputed:** another Modkit Wizard advised wrapping it in a **Multicast** [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-12..2026-04; Added 2026-12-22). Neither has been tested here.
- **Community notes on movement** [?] (Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22):
  - Crouching on landing counts as a four-point landing, which multiplies the fall speed needed for fall damage (2025-08..2025-09).
  - Crouching resets the PavlovPawn's component transforms relative to the capsule (observed, 2025-06..2025-08).
  - Player movement is not simulated physics, and Pavlov sends no up or down movement input, so physics volumes do not move players as expected. Directional gravity does not work: character movement is hard-coded to the world axes (2026-09..2026-11, 2026-07..2026-12).
  - Speed: the source mod "mod-movementspeedcontroller" on mod.io changes the bindings without breaking animations; its component scales speed but cannot exceed the default. Setting movement speed by hand does not change the walk animation rate (2026-11..2026-12, 2026-04..2026-07, 2026-07..2026-12).

## Pawn camera, avatar and head
Added 2026-12-10. Read in the UE 5.1.1 Modkit editor with Python [E]; nothing here was tested on a headset.

- `/Game/Gameplay/BP_PavlovPawn`: `HeadCamera` (`VRCameraComponent`, child of `Pivot`) has `lock_to_hmd` = True. Defaults: `HeadCamera` relative location z 160.44, `Pivot` at z -88.
- `VRPawn.GetAvatarComponent()` returns a `VRAvatarComponent` (`/Script/VRFramework`). On a `BP_PavlovPawn` spawned in the editor, and on the pawn in a Simulate session, it returns **None**: the avatar is assigned at runtime (pooled). Attachments to the avatar (ragdoll, head bone) can only be tested in game.
- Player mesh `/Game/Characters/NATO_Set_01/SK_Shack_Soldier_NT`: bones include `head` and `neck_01`; the mesh faces +Y.
- Python cannot make a Simulate session's `PlayerController` possess a `PavlovPawn`: `PlayerController.possess` leaves the controlled pawn None. Test possession-driven logic in game.

For a death camera and head-following effects built on these, see [cameras and the player's head](networking-and-gameplay-patterns.md#cameras-and-the-players-head).

### Player capsule and crouching
Added 2026-12-11. Read in the UE 5.1.1 Modkit editor (branch 5.1.1) with Python [E] unless tagged; nothing here was tested on a headset.

- `/Game/Gameplay/BP_PavlovPawn` class chain: `PavlovPawn` → `PavlovPawnBase` → `VRPawn` → `Character`.
- Root capsule `CollisionCylinder`: half height **88**, radius **34**, so the player is 176 cm tall and 68 cm wide for collision.
- `CharMoveComp` (`CharacterMovementComponent`): `crouched_half_height` is also **88**, so crouching does **not** shrink the capsule. `max_step_height` 45, `walkable_floor_angle` 75, `max_walk_speed` 300 (crouched 180). Pawn `base_eye_height` 64, `crouched_eye_height` 32.
- `VRPawn` has a `Pivot` `SceneComponent` property at relative z -88 (the floor) and the functions `IsCrouching`, `IsProne` and `GetCrouchRatio`.
- **Consequence:** a space with less than about 176 cm of head room cannot be entered however low the player crouches in real life, unless a mod changes the capsule at runtime. `CapsuleComponent.SetCapsuleSize` is Blueprint-callable ([pitfalls](ue51-blueprint-reference.md#pitfalls)), but shrinking a player's capsule on a server is untested [?].

## Player identity
`PavlovPlayerStatus.SteamId` is the only string player id. It holds the SteamID64 on Steam and the Oculus username on Quest, per a moderator [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-05..2025-08; Added 2026-12-22). `PlayerState → Get Unique Id` returns `UniqueNetIdRepl`, which has no Blueprint to-string node.

## Definition assets
| Class | Properties |
|---|---|
| `Pavlov_Map` | `label`, `map`, `quest_map`, `thumbnail`, `compatibility`, `custom`, `custom_game_mode`, `custom_game_mode_label`, `map_url`, `unique_id`, `version` |
| `Pavlov_Mod` | `mod_initializer`, `unique_id`, `version` |
| `Pavlov_GameMode` | `game_logic_class`, `label`, `unique_id`, `version` |

## Other classes
Interaction: `Pavlov_InteractBox`, `Pavlov_InteractStaticMesh`, `Pavlov_InteractSkeletalMesh`, `Pavlov_InteractInterface`, `Pavlov_HandProxy`. Volumes and map actors: `Pavlov_AudioVolume` (reverb), `Pavlov_OutOfBoundsVolume`, `Pavlov_KillVolume`, `Pavlov_Ladder`, `Pavlov_BombSpot`. Push: `Pavlov_PushSettings`, `Pavlov_PushLoadoutProxy`, `Pavlov_PushSpawn`, `Pavlov_PushBombObjective`, `PushBomb`. Vehicles: `PavlovVehicle`, `_4w`, `_Simple`, `_Tank`, `Pavlov_VehicleSpawnerProxy`. Players: `PavlovPawn`, `PavlovPawnBase`, `PavlovPlayerController`, `PavlovItemController`, `AvatarSkin`.

## Community helper library [E]
DarkAt26's source plugin includes `FL_DarkAt26`, a Blueprint function library: webhook senders, `Get Players` (it returns `GameState.PlayerArray`), player-count helpers, item spawn and drop helpers, kill-feed and name-tag visibility, game-mode checks, `RotateMap`, `EndMatch` and delegate-binding wrappers. Using it makes your mod depend on that plugin. Read a helper's graph before relying on it.

## More nodes [E]
Names seen in the editor or example graphs; check signatures there.

| Area | Nodes |
|---|---|
| Players | Get Connected Pawns, Get Number of Players, Get Human Players, Get Number of Human Players, Get Display Name, Get Player Skin Id, Get Hands, Get Hand Controllers (LR), Drop Player Items, Set Player Input |
| Items and mods | Get Item Id, Get UGC Id, Get Map UGC Id |
| Rounds | Is First Round?, RestartGame, Init Spawned Player (PavlovPlayerStatus) |
| UI and sound | Set Killfeed Visibility, Set NameTag Visibility, Play Sound FX 2D |
| Events and data | Bind to OnCustomRconCommand, Make / Set / Get / Break PavlovGameModeProperties, Make GunDetails, Make BuyMenuItem |

## More kit example assets [E]
`PavExampleMap`, `BP_MGSpawner`, `RL_M1A1_Example`, `Rocket_M1A1_Example`, `Bullet_39mm_M4`, `CustomRocketBase`, `BP_BulletTester`, `BP_ScopeZeroing`, `BP_TriggerDiscipline`, `CMP_SoldierAvatar_Example`, `BP_FlyingHelmet_Example`, `BP_DestructibleWindow_Example`, `EditorTools/BP_ItemVisualizer`, `SM_PistolGrip`, `SM_RifleGrip`, `ModItem_Flashlight`, `ModItem_FOB`.
