# Building a game mode by script

How to build and test a large Blueprint game mode from Python and a small editor plugin instead of by hand. Added 2026-12-10, from building a large Gamemode mod over several days in the UE 5.1.1 Modkit (branch 5.1.1), tested on Quest. Everything is **[E]** (done in the editor) unless tagged; [H] means played on a Quest headset (game version not recorded).

Related: [editor pitfalls](gamelogic-proxies-and-modinitializer.md#editor-pitfalls-e) (duplicate locals, SCS collision, screenshots, editor memory), [Blueprint pitfalls](ue51-blueprint-reference.md#pitfalls) and [nodes checked by building Blueprints](pavlov-api-verified-from-editor.md#nodes-checked-by-building-blueprints).

## Tooling

**Remote Python into the open editor**
- Enable the **Python Editor Script Plugin** and, in Project Settings (Plugins → Python), **Enable Remote Execution**.
- The engine ships `remote_execution.py` in `Engine/Plugins/Experimental/PythonScriptPlugin/Content/Python`. An outside script can import it to find the running editor and send it commands.

**An editor-only helper plugin**
- Python's graph access is limited. A small **editor-only** C++ plugin of `BlueprintCallable` static functions (add a node, link two pins, set a pin default, add variables, functions and components, compile) lets a Python builder create whole Blueprints.
- Keep the plugin **outside the mod folder** (for example in the project's `Plugins` folder, not under `Plugins/UGC<id>`), so it is never cooked into the mod.
- Back up assets before a scripted rebuild, and check what a rebuild leaves behind: rebuilding a function can stack [duplicate locals](gamelogic-proxies-and-modinitializer.md#editor-pitfalls-e).

**Editor memory**
- Every scripted graph edit is an undo transaction. Full rebuilds of large Blueprints filled memory until the editor ran out. Clear the undo buffer every few hundred edits (from C++: `GEditor->Trans->Reset(...)`).
- Restart the editor between big rebuilds and before a local cook ([editor memory](gamelogic-proxies-and-modinitializer.md#editor-pitfalls-e), [cook stall](../troubleshooting/troubleshooting.md#packaging-and-upload)).

**Python limits in UE 5.1**
- `SkeletalMesh` sockets are protected from Python. Use a `SkeletalMeshComponent`'s `does_socket_exist` instead.
- Python graph tools only make **self** member variable nodes. A Get or Set of another class's property (for example `PavlovPlayerController.bRestoreEquipment`) needs a `VariableGet`/`VariableSet` node whose `VariableReference.SetExternalMember(Name, OwnerClass)` is called from C++.
- To change an actor class's tick group, read `primary_actor_tick` from the class default object, set its `tick_group` to `TG_POST_UPDATE_WORK` (or another group) and write the struct back.
- Python cannot give a placed Volume a brush: 5.1 Python has no `CubeBuilder` or `ActorFactoryBoxVolume`. A C++ editor helper calling `UActorFactory::CreateBrushForVolumeActor` with a `UCubeBuilder` works (Added 2026-12-11).
- `SystemLibrary.line_trace_single` returns a `HitResult` whose fields can only be read through `to_tuple()` (`blocking`, `initial_overlap`, `time`, `distance`, `location`, `impact_point`, `normal`, ...). `get_editor_property` and `GameplayStatics.break_hit_result` are not available on it (Added 2026-12-11).
- Copying a kit skeletal mesh (for example `SK_ATV`) into a UGC plugin (Added 2026-12-18): `EditorAssetLibrary.duplicate_asset` leaves the copy pointing at the original skeleton, and `SkeletalMesh.skeleton` is read-only from Python. `AssetTools.migrate_packages([<mesh path under /CustomMapTools>], "<plugin>/Content", unreal.MigrationOptions())` copies the mesh with its skeleton and physics asset into the same relative folder (for example `/UGC<id>/PavExamples/Vehicles/ATV`). `AssetTools.rename_assets` can then move them and fixes the references, but **save each moved asset** (`EditorAssetLibrary.save_asset(path, only_if_is_dirty=False)`) before deleting the old folder's redirectors; otherwise the mesh keeps imports of the deleted paths and logs "Failed to load ... Can't find file" on the next load.
- A `SkeletalMeshComponent` has no `simulate_physics` property in Python; read or set it through `body_instance.simulate_physics` (Added 2026-12-18).
- A generic Break node on a `Rotator` in a scripted graph compiles with a warning; call `KismetMathLibrary.BreakRotator` instead (Added 2026-12-18).

**Reading another mod's Blueprints**
- Source mods added through the Workshop land in their own `UGC` folder. Their graphs, nodes and pins can be listed from Python or C++ in the editor to learn their method.
- **Do not reference them** from your own mod (no casts, variables or spawns of their classes): the cook then pulls them into your mod.

## Local cook check before every upload

A local Android cook of only the mod takes about 30 s and catches cook errors before an upload. From the engine's `RunUAT`:

```
RunUAT BuildCookRun -project=<path>/Pavlov.uproject -dlcname=<UGCid> -basedonreleaseversion=PavlovShack_1.0.0 -targetplatform=Android -cookflavor=ASTC -DLCIncludeEngineContent -nodebuginfo -noP4 -cook -AdditionalCookerOptions=-NeverCookDir=/Game+/CustomMapTools+/JsonUtils+/VRFramework+/modio+<other UGC folders> -CookDir=/<UGCid>/
```

- List every other `UGC` folder in the project in `-NeverCookDir`, joined with `+`.
- Then scan the cooked packages' import tables. Every import should start with `/<UGCid>`, `/Script` or `/Engine`. A reference to `/Game` or to another mod's folder is a broken dependency in game.
- **Casting to a `/Game` Blueprint class** (for example `BP_PavlovController`) adds such a reference. Find components by name instead: `GetComponentsByClass`, then compare `GetObjectName`. Imports from `/Script` (native classes) are allowed by the check above.
- Restart the editor first if it has been running large builds ([cook stall](../troubleshooting/troubleshooting.md#packaging-and-upload)).

## Testing in the editor

**Multiplayer in one editor process**
- Python cannot start a multiplayer Play In Editor session. A C++ editor call can: duplicate the `ULevelEditorPlaySettings`, call `SetPlayNetMode(PIE_Client)`, `SetPlayNumberOfClients(N)` and `SetRunUnderOneProcess(true)` on it, put it in an `FRequestPlaySessionParams`, then call `GEditor->RequestPlaySession`. This starts a dedicated server plus N clients in one process.
- `unreal.EditorLevelLibrary.get_pie_worlds(True)` lists the worlds. The server world is the one where `GetGameMode` is valid.
- **Save the test level first.** Actors placed in an unsaved `/Temp` level do not replicate (the log says "NOT Supported").
- PIE clients get a `DefaultPawn`, not a `PavlovPawn`, and there is no Pavlov GameLogic flow. Anything that needs a Pavlov pawn or GameLogic events must be tested in game.
- Unexplained: in this setup, a Server RPC on an actor owned by a client's PlayerController never reached the server [?]. The same pattern worked in game (see [architecture](#architecture-for-one-large-server-actor)).

**Python in Simulate**
- Python cannot spawn actors into a PIE world (no deferred spawn). It can call Blueprint functions on existing actors with `call_method` and read their properties.
- `PlayerController.possess` from Python leaves the pawn unpossessed in Simulate ([pawn camera, avatar and head](pavlov-api-verified-from-editor.md#pawn-camera-avatar-and-head)).
- An actor spawned in the editor world with `transient=True` is not copied into Simulate.
- Look actors up with `GameplayStatics.get_all_actors_of_class(world, unreal.Actor)` and filter by class name. Filtering by a loaded Blueprint class returned nothing.

**Rendering a widget to a PNG**
- From C++: `FWidgetRenderer::DrawWidget` on a `UUserWidget` into a render target (draw it twice; the first pass lays it out), then `FImageUtils::ExportRenderTarget2DAsPNG`.
- `HighResShot` and editor viewport captures do not show Simulate or world-space widgets ([editor pitfalls](gamelogic-proxies-and-modinitializer.md#editor-pitfalls-e)).

## Architecture for one large server actor

A pattern for one server actor that holds and draws thousands of instances spread over the map. It was built and run in the editor [E] and the mod was played on Quest; only the owned-actor RPC below is tagged [H] as individually checked.
- **The server owns the state** in replicated arrays. Keep each array at or under 2048 entries, UE's default replicated array limit (`net.MaxRepArraySize`) [?].
- **Every machine draws its own** Instanced Static Mesh from that state: one draw call per look.
- **Per-player client effects run on one "owner" instance per machine.** If several copies of the actor exist, only that one runs them, so effects are not duplicated.
- **Client-only code** is gated with `IsDedicatedServer`.
- **Client-to-server calls** go through a small actor spawned per PlayerController and owned by it, carrying a Server RPC. Server RPCs of this kind reached the server on Quest [H]; mark them **Reliable** for gameplay events such as hits [E]. Placed, unowned actors cannot receive Server RPCs ([RPCs](networking-and-gameplay-patterns.md#rpcs-epic)).
- **Map-wide managers set `bAlwaysRelevant`** ([relevancy](networking-and-gameplay-patterns.md#update-rate-relevancy-priority)).
- Matching bullet hits to points on such a mesh: [bullets, collision and damage](pavlov-api-verified-from-editor.md#bullets-collision-and-damage).

Open questions: [editor tooling](../reference/gaps-and-open-questions.md#editor-tooling).
