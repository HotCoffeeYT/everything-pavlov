# GameLogic, proxies and ModInitializer

How to script Pavlov mods. Everything is Unreal Blueprint on the classes in the closed Pavlov modules; there is no text scripting. Function details: [API reference](pavlov-api-verified-from-editor.md). **The kit's example Blueprints are the best reference: open them.**

## Kit examples
In `Plugins/CustomMapTools/Content` (enable **Show Plugin Content**).

| Asset | Shows |
|---|---|
| `Blueprints/Pavlov_GameLogic_Example` | Calls almost every API once |
| `Examples/GL_Base` | Respawn loop; `RespawnTime` 5, `PlayersReqToStart` 1. Parent of most examples |
| `Examples/DeathMatch/GL_Deathmatch`, `GL_TeamDeathmatch` | Free-for-all and team scoring |
| `Examples/GunGame/GL_GunGame` | Progressive weapons; the cleanest round cycle |
| `Examples/KOTH/GL_KOTH`, `BP_HillObjective` | Scoring zones |
| `Examples/SingleRespawnMode/GL_SingleRespawn` | Round elimination |
| `Examples/Zombies/GL_Zombies` | Waves |
| `Examples/Advanced/GL_Advanced` | Advanced features |
| `Examples/Proxies/*` | `BP_PlayerProxyExample`, `BP_HandProxyExample`, `CMP_GlobalInfoExample`, `CMP_PlayerInfoExample` |
| `Examples/Items/FOB/` | `GL_FobExample`, `ModItem_FOB`: replicated custom item that is a respawn point (uses an EQS query) |
| `Examples/Items/Flashlight/ModItem_Flashlight` | Smallest custom item |
| `Examples/Items/CustomItemTableExample` | Item registration through a data table |
| `Examples/Items/HandPoses/` | `GM_PoseTester`, grip sequences |
| `Examples/PlayerSkinTable` | Skin data table |
| `Examples/TTTv2/Mod_Initializer_TTTRoles_Example` | Registering roles |
| `PavExamples/Mod_Initializer_Example` | Registering guns, skins, avatar skins; binding events |
| `PavExamples/Guns/`, `Attachments/`, `Grenades/`, `AvatarSkins/`, `Destructible/`, `Items/`, `Mines/`, `Vehicles/`, `Push/` | Custom content examples |

## A custom GameLogic
1. Create a Blueprint child of `Pavlov_GameLogic` (or of `GL_Base`).
2. In a map: assign it in the level and set Definition and the info and proxy classes. In a **Gamemode mod**: leave Definition blank in the Blueprint and assign the GameLogic in the mod's definition.
3. Drive the round yourself. Round states are Starting → Standby → Started → Ended, and **a new round begins only if you set the state again after Ended**.

Typical flow:

| Where | Do |
|---|---|
| `On Custom Game Mode Init` | Make and **Set Game Mode Properties** |
| `On Round State Changed` → Starting | Reset per-player data; wait for enough players |
| → Standby | Delay, **Spawn And Posess Pawns**, start the respawn loop, freeze movement if wanted |
| → Ended | Stop respawns, delay, **Post Round Clean Up**, set the next state |
| `On Player Spawned` | Set team, give items and cash |
| `On Player Killed` | Check remaining players per team. Do not spawn here |

The video [VM0ZFpByeMA](https://www.youtube.com/watch?v=VM0ZFpByeMA) (MaJerati) walks through this; their assets: https://github.com/MaJerati1/xplat_Pavlov_MaJerati-Assets [D].

### What the kit example does [E]
- **BeginPlay** (server): starts a match timer that ends the match, and a respawn loop.
- **Respawn loop:** for each `PlayerState`, if dead and `DeadTime` is past the delay, **Get Spawn Transform** then **Spawn**.
- **Round events:** `Round Interface Call` sends `Round Starting`, `Round Stand By`, `Round Started` and `Round Ended` to every actor implementing `BPI_MatchRounds`, so level actors can react.
- **Spawn setup:** a pawn tagged `Revived` gets 50 health; otherwise team 0, then **Spawn Item** for `flashlight` (slot 4), `ammo_smg` (slot 5), `grenade`, and `mp5` (back) with attachments `reddot`, `supp_rifle`, `grip_vertical`, plus cash and buying.
- Custom Player Info and Proxy components are attached with `Add Player Info` / `Add Player Proxy`.
- `Add Msg Handler` and `Assign On Message Received` handle messages.

## ModInitializer (content mods)
1. Add a `Pavlov_ModInitializer` Blueprint to the mod.
2. **Set it in the mod definition** (`mod_initializer`). If this is empty, the mod never runs.
3. Override **`OnModInitialized`**. Its `GlobalInfo` output is used for registration.

It exists on client and server and is not replicated.

Community statement [?] (Modkit Wizard, Pavlov Discord #ue5-help 2025-03 and #shack-modding 2025-07; Added 2026-12-22): the ModInitializer is spawned on the server **and on every client**, and each copy has authority locally, so **Switch Has Authority does not separate them; use Is Server**. Ticking Replicates adds the server's copy on clients on top of the local one. Item list registration (`Add Gun to List` and the like) therefore runs once on the server and once on every client. Moderators and members repeated this in 2026-09..2026-11: on Initialized, branch on Is Server and spawn replicated actors only on True, or every client spawns duplicates [?] (Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22).

**Registration** (as in `Mod_Initializer_Example`):

| Node | Registers |
|---|---|
| `Add Skin to List(AvatarId, PlayerSkin)` | Player skin |
| `Add Gun to List(GunDetails)` | Gun; `GunName` is the item id, `GunClass` your Blueprint |
| `Add Avatar Skin(name, AvatarSkin class)` on **Get Mod Proxy** | Avatar cosmetic |
| `Update Equipment Details` | Changes stats of an existing item |

**Reacting to the game without owning the GameLogic:** call `Pavlov_Library → Get Game Logic`, check Is Valid, then bind the GameLogic's delegates:

| Delegate | Event signature |
|---|---|
| On Player Spawned / Joined Server / Left Server | `(PlayerStatus: PavlovPlayerStatus)` |
| On Player Killed | `(PlayerStatus, Killer: PlayerState, bHeadshot, KilledByItem)` |
| On Round State Changed | `(OldState, NewState)` |
| On Assign Team | `(Status, TeamId)` |
| On Custom Rcon Command | `(RconCommand: String)` |

`OnZombieKilled` and `OnTTTKillWinCheck` also exist. These are native multicast delegates: use the **Bind Event to On … Delegate** nodes.

Keep the ModInitializer thin: put logic in components or an actor it spawns. Whether a ModInitializer-spawned actor runs on a dedicated server is untested here [?]; the community statement above says the ModInitializer itself exists on the server, so gate spawning with Is Server to avoid one copy per machine.

## Replication pattern
- Keep per-player state (money and so on) in a **Player Info** subclass with replicated variables; a tutorial found the Player Proxy unreliable for this [D].
- Persistent state uses RepNotify, not multicast ([networking patterns](networking-and-gameplay-patterns.md)).
- Server-side interaction: Begin Overlap → Switch Has Authority → cast to Pawn → Get Player State → Branch.
- **Flashlight example** [E]: `On Use` → Do Once → check owning pawn → toggle a replicated `LightOn` (OnRep updates the light) → Delay 0.5 → reset Do Once.

## Items
- Two routes: `Pavlov_CustomItem` children (registered by data table or Add To List, with `OnUse`), or raw `VRItem` Blueprints placed or spawned by class (the kit's `Item_RepairTool` and many tutorial items).
- Item ids work with RCON `GiveItem`, spawners and the buy menu. RCON `ItemList` lists built-in and current-map items (truncated). Mod authors usually list their ids on mod.io.

## Player skins
1. Make a `Pavlov_PlayerProxy` child. From BeginPlay: **Switch Has Authority → Delay 1 s → Set Player Skin**.
2. Copy `PlayerSkinTable` into your mod and add rows (name → skeletal mesh on the UE4 mannequin skeleton `SK_Mannequin`).
3. Set your proxy class in the GameLogic, and a Global Info class that references your table.

Proxy timing [?] (Moderator, Pavlov Discord #ue5-help, 2026-02; Added 2026-12-22): the older guides' 0.2 s delay is too short; use about 1 s on the client event too. Get the hands via **Get Pawn → cast to PavlovPawn → Get Left / Right Controller** (check the node names in the editor). A Modkit Wizard also called player proxies unreliable and best avoided (#ue5-help, 2026-04), in line with the Replication pattern note above.

## Money
Put functions (add, spend, check) on your Player Info class. A Run on Server event with PlayerState and amount calls **Set Player Cash**. Widgets cast to your Player Info. See video [aubVoeG8geQ](https://www.youtube.com/watch?v=aubVoeG8geQ) [D].

## In-world menus
From the pavlovwiki "Replacing the scoreboard" guide (by HTHazard) [V]:
- An interactor actor with a **Widget Interaction** component (pointer index 10, distance about 750), driven by the `ScoreBoardLeft` and `TriggerRight` inputs, pointer key left mouse button.
- A menu actor with a Widget component hosting your UMG.
- In the player proxy, a non-replicated event calls a **Run on Owning Client** event that spawns both and attaches them to the hands; destroy them on `OnPlayerDeath`. The GameLogic calls it from `OnPlayerSpawned`.

Also: [wrist menu](wrist-menu-tutorial-notes.md).

## More recipes
| Topic | Source |
|---|---|
| Teleporters, volumes, multi-use triggers | [MaJerati guide](../community-and-modio/video-notes/majerati-proxies-skins-teleports.md) |
| Money, keycards, skins, lighting | [MaJerati guide](../community-and-modio/video-notes/majerati-setup-money-keycards-skins.md) |
| GameLogic and publishing | [MaJerati guide](../community-and-modio/video-notes/majerati-gamelogic-and-publishing.md) |
| Round states and Global Info (UE4-era video) | [overview](../community-and-modio/video-notes/game-logic-and-global-info.md) |
| Audio and 3D audio | [video notes](../items-guns-skins/custom-guns-items-and-skins.md#level-audio) |
| Loot and vehicle spawner with previews (KENNITHH) | video [1TYkJzv6-XI](https://www.youtube.com/watch?v=1TYkJzv6-XI) |
| Hover highlight | mod.io guide on the `VRSelection` component: selection overlay material, Activate/Deactivate with haptics, interact box events |

## Community frameworks
Most are UE 4.21-era and may not work on Shack; check each: visual loot spawner (KENNITHH), Advanced Movement (Yoshi), Advanced Bomb Spot, Launch Pads (Xandon), Push Advanced Pack (Golden), Custom Shops (Zetch505), Skin Box, Bow and Arrow, Kill Confirmed, Zombies, Parkour, Custom CTF (supports Shack), Gravel Wars, VIP escort, Infection (Coomzy `Pavlov-PMF`, Skeedard), Prison Break; Shack: Showdown, PavZ/PavZ2 (PavlovScore Discord).

## Community notes (Pavlov Discord)
Community statements [?] from the Pavlov Discord #ue5-help and #shack-modding (Modkit Wizards, moderators and experienced members), paraphrased and not tested here. Added 2026-12-22. Month ranges give when they were said. Node names marked "reportedly" were not checked in the editor.

**GameLogic**
- The `Pavlov_GameLogic` class in the Modkit is a stand-in for the game's class; its behaviour in the editor is not accurate (2025-08..2025-09).
- Round states: Starting = match setup and waiting for players; Standby = pre-round (buy phase); Started = round in progress; Ended = post-round (2025-10..2025-11).
- Put the first spawns and the respawn loop on **On Round State Changed**. Collapse the Killed and Joined handlers into functions so simultaneous events do not trample each other, and prefer the GameLogic's function overrides to binding its events where one exists (2025-11..2026-03, 2026-07..2026-12).
- A custom pawn class breaks most other mods, which expect `PavlovPawn`; change how your GameLogic spawns players instead (2025-01..2025-05).
- If Get Game Logic fails (for example in TTT), Get Actor Of Class with the GameLogic class works. From a ModInitializer or another actor, if it is not valid at Begin Play, wait a tick and retry, with a retry limit (2025-08..2025-12, 2025-06..2025-08, 2025-12..2026-04).
- On the server, bind player events once per controller when the player joins (loop the player array), not on Player Controller 0 after each death (2025-06..2025-08).
- The game mode properties reportedly include an option to keep bodies, that is to turn off automatic corpse cleanup (2025-01..2025-05, 2026-06..2026-09).
- Ghost (dead) players: to stop them moving, set the ghost pawn's movement mode to none on the client, or give an input-enabled actor that consumes the thumbsticks (2026-06..2026-09).
- Team balance in a custom mode: disable team swap, check team sizes on join, and swap. Team IDs do not change when the teams swap attack and defence (2026-04..2026-07).
- Ban list in a map: Player Joined → a function checks the SteamID against your list → Kick Player. A whitelist: PlayerInfo Begin Play → Is Server → check the ID → set a replicated bool, which a widget reads via owning player → player state → player info (2026-09..2026-11, 2026-04..2026-07). Kicking without the node: run the console command `disconnect` on that player's client (2025-02..2025-03).
- Run a console command for one player with Execute Console Command and that player's PlayerController (2025-11..2026-03).
- Disable a player's radio: set a random radio channel, or destroy the radio collision on the player (2025-08..2025-12).

**Timing and latent nodes**
- Player info is not valid the moment a player joins, and arrives late; your own spawned actors come up faster. Run per-player setup one tick after Player Spawned (2025-01..2025-05, 2025-11..2026-03, 2025-08..2025-12).
- A Delay or other latent node in Player Joined, Player Spawned or an overlap event runs only for the last of several close calls: with several joiners or overlaps at once, the earlier ones are dropped. Use functions or per-player timers (2025-01..2025-05, 2025-02; repeated 2025-08..2025-12 and 2026-07..2026-12). See also the For Each pitfall in the [Blueprint reference](ue51-blueprint-reference.md#pitfalls).
- Store references from an overlap or event in a variable; a cast's output is overwritten by the next overlap (2025-02..2025-03).

**Players, pawns and death**
- Player info sits on the player state (one per player, kept across deaths); the player proxy sits on the pawn and is new each respawn. Put per-player values that should reset on death on the proxy, lasting ones in player info (2025-05..2025-08, 2025-03..2025-06). Player info can also be added without the GameLogic's Add Player Info, or replaced by your own component on the player state (2025-08..2025-12).
- Content mods must assume there is no player proxy, and cannot change it (the GameLogic sets it). Pavlov's player proxy and interact box were called "mostly deprecated": use your own actor or component and VR handles (2025-01..2025-05, 2025-03..2025-06, 2025-05..2025-08). The proxy cannot be damaged (it has no health) (2026-09..2026-11).
- **Possessed Pawn Changed** fires on death and on spawn: cast New Pawn to PavlovPawn; success means spawned, failure means the ghost (dead) pawn. Its old pawn is the dead body. The player state reportedly has a similar "possessed new pawn" dispatcher (2026-09..2026-11, 2025-06..2025-08, 2025-12..2026-04).
- In On Player Killed the pawn may already be the ghost pawn. The ghost pawn is not skeletal and has no `head` socket; attach to it after a tick, or check each tick until the controlled pawn is the spectator (2025-11..2026-03, 2025-06..2025-08).
- Spawning a player who is alive gives them a new pawn; what happens to the old one is unknown (2026-04..2026-07).
- Deaths inside a zone: on overlap bind the PavlovPawn's Killed event (reportedly), unbind on end overlap (2025-01..2025-05).
- Throwing a corpse: on kill, take the direction from the killer's pawn to the dead pawn and apply an impulse to the dead player's avatar (2025-02..2025-03).
- Bots: spawning PavlovPlayerControllers on the server gives full players, counted in the server browser. A fake reference to `Content/Gameplay/Bots/BP_BotAIController` (an AIController) spawned with Spawn Actor From Class gives bots that roam and react to sound and sight. Per-player settings normally made on a client must be made on the server for bots (2025-01..2025-05, 2025-03..2025-06, 2026-07..2026-12).
- VR handles: get the pawn from the VR handle, not Get Player Pawn 0; VR handle interaction runs on the client only (2025-02).
- Interact boxes need player proxies. A player's name from an interact box: player proxy → pawn → Pavlov player status → SteamID. Damage from one: instigator (the controller) → pawn (2026-06..2026-09, 2026-07..2026-12).

**Buy menu and item lists**
- Item list from a DataTable, in Global Info: Get Data Table Row Names → For Each → Get Data Table Row → add (2025-08..2025-09).
- Items can be hidden from the buy menu but not removed; duplicate IDs are skipped silently; add each item on the server and on every client; **Update Equipment Details** after a team swap refreshes team-only items (2025-02..2025-03).
- Turning buying off: Get Gamemode Type → Set Buy Item Enabled per item, or the GameLogic's buy-menu enable call per player state with all values 0. The Can Buy bool in the buy-menu details is an output copy and cannot disable buying (2025-02, 2025-03..2025-06, 2025-08..2025-12).
- Several buyable items of one class cannot be told apart when bought; make empty child classes so each has its own item name. To get a class from an item name, Spawn Item With Ref, read its class, destroy it (2025-02..2025-03, 2025-03..2025-06).

**ModInitializer**
- Making a mod incompatible with another: Get All Actors Of Class (ModInitializer) and look for the other mod's UGC id in each one's path name (2025-05..2025-08).
- Items and other actors can find your ModInitializer with Get Actor Of Class (2025-02..2025-03).
- Debug sounds from a ModInitializer: tick Replicates, Always Relevant and Net Load On Client, then multicast (2025-02..2025-03).
- Input: a ModInitializer takes no input by default. Begin Play → Is Server false → Enable Input (Player Controller 0); input fires only on the owning client. Untick Consume Input and Override Parent Binding on the input events. On a custom item, unticking the consume and block options lets any client send input into that actor. Input on a pawn: add a component with the input action to the pawn (2025-02..2025-03, 2025-03..2025-06, 2025-08..2025-12, 2025-12..2026-04).

**Menus and UI**
- The vanilla UI is CoHTML on components that you can move or hide and attach your own widgets to (2026-06..2026-09).
- A menu attached to the pawn disappears on death: attach it from the Possessed Pawn Changed dispatcher, and set the component's world scale to 1,1,1 before attaching (2026-09..2026-11).
- Cursor on a custom menu: line trace against the widget collision type, then show a cursor at the hit location and normal. A Widget component can be a cylinder for a curved menu (2025-06..2025-08, 2025-03..2025-06).
- Widget interaction that does not depend on the pawn: read the VR controller's tracking location and rotation each tick, as the Pavlov menu does (search "xr tracking" in the node list) (2025-10..2025-11, 2026-11..2026-12).
- `PavlovPointerComponent`, from a community source mod: move only the component into your mod; the owning actor needs input enabled; Activate and Deactivate show and hide it (2025-10..2025-11).
- Button interactions: On Released rarely fires, and timelines sometimes start about 3 s late (observed by one member, 2026-04..2026-07).

**Fake references**
- A fake reference is an asset you create in the project at the same path, name and class as a game asset, so your Blueprints can point at it and the game's real asset is used in game. Grey entries in the reference viewer are C++ classes (2025-01..2025-05). Changing values on a fake reference often crashes, because of serialisation (2025-11..2026-03). The cook check flags these `/Game` references ([troubleshooting](../troubleshooting/troubleshooting.md#packaging-and-upload)).
- Uses named in the channels: a vanilla particle effect (an empty particle system at the game's path, then spawn it); a sound class named `Music` in `Content/Sound/NEWAudio/SoundClasses/`, so the in-game music slider controls your music; `ABP_Character_Shack` to change character animation; the gas grenade class, added to the item list to make it buyable (2026-03..2026-06, 2026-06..2026-09, 2026-04..2026-07, 2025-12..2026-04).

## Editor pitfalls [E]
- Blueprints using Pavlov game nodes compile cleanly in the Modkit.
- Reparenting an Actor Blueprint (such as a ModInitializer) to `ActorComponent` leaves graphs that cannot be removed; deleting that copy crashed the editor once. Make a new asset instead.
- After changing a variable's type on an exposed-on-spawn value, rebuild the `Spawn Actor` node; refreshing keeps the old pin.
- Python: `set_collision_response_to_channel` on a Blueprint component template (from the SCS) did not carry into spawned actors. Set the responses at runtime instead, in BeginPlay with **Set Collision Response to Channel**, which works. Added 2026-12-08, UE 5.1.1 Modkit.
- **Scripted Blueprint builds can stack duplicate locals.** `FBlueprintEditorUtils::AddLocalVariable` does not fail when the function entry node already has a local of that name; it appends another. Rebuilding a function graph by script (clearing its nodes, keeping the graph) therefore adds a copy of every local on each rebuild. One actor Blueprint reached about 6,000 duplicate locals across 80 functions, and every call of those functions became slow (a small update function took about 1.2 ms per call, roughly 100× similar functions), seen in game as a hitch when many instances updated in one frame. Check: export the function entry node and count repeated `VarName` entries. Fix: keep one entry per name in `UK2Node_FunctionEntry::LocalVariables` and recompile; check for an existing local before adding one. Added 2026-12-09, UE 5.1.1 Modkit.
- Python `unreal.AutomationLibrary.take_high_res_screenshot` and the `HighResShot` console command, run from a script, captured the editor viewport, not the Simulate (PIE) world. They are not a reliable way to screenshot a running Simulate from remote Python. Added 2026-12-09, UE 5.1.1 Modkit.
- **Editor memory.** Building several large Blueprints by script twice in one editor session ran out of memory; restart the editor between builds, and clear the undo buffer every few hundred scripted edits ([building a game mode by script](building-a-gamemode-by-script.md#tooling)). A local cook started while the editor held about 10 GB went into a garbage-collection loop near the end (`MemoryMinFreePhysical` < 2048 MiB); cook right after a fresh editor restart ([troubleshooting](../troubleshooting/troubleshooting.md#packaging-and-upload)). Added 2026-12-10, UE 5.1.1 Modkit.
