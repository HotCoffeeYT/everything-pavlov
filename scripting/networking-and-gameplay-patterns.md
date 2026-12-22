# Networking and gameplay patterns (UE 5.1 Blueprint)

Multiplayer, client-side effects and common gameplay building blocks for Blueprint-only mods on Quest clients and Pavlov dedicated servers. Researched 2026-11-19 from Epic documentation and forum reports. **None of this was tested on a headset unless tagged [H].**

Source weight: unmarked facts come from Epic UE 5.1 pages; **(current docs)** means no 5.1 page exists; **(report)** means a forum post, issue or search summary; **Recommendation** is advice built on the facts, not a source.

## Replication

### RPCs ([Epic](https://dev.epicgames.com/documentation/unreal-engine/rpcs-in-unreal-engine?application_version=5.1))
- Custom events become RPCs through their Replication setting: **Run on Server**, **Run on Owning Client**, **Multicast**. The actor must replicate.

| Called by | Multicast | Server RPC | Owning-client RPC |
|---|---|---|---|
| Server | server and all clients | server | the owning client (server if no client owns it) |
| Client | that client only | server **only if that client owns the actor**, else **dropped** | that client only |

- So a placed, unowned door or button **cannot** receive a Server RPC from a player. Either route the request through something the player owns (pawn, controller, proxy), or detect the interaction on the server (overlap or trace, then Switch Has Authority) with no RPC at all.
- One pattern that worked on Shack: the server spawns a small actor per PlayerController with that controller as owner, and the client sends gameplay events (such as hits) through a Server RPC on it [H] (Added 2026-12-10). Make it **Reliable** for events that must arrive, such as hits [E]. See [architecture for one large server actor](building-a-gamemode-by-script.md#architecture-for-one-large-server-actor).
- A multicast replicates at most twice per actor net update.
- RPCs are unreliable unless **Reliable** is ticked. Too many reliable calls overflow the queue and **disconnect players**.

### State belongs in variables
- Epic prefers **RepNotify** over RPCs. Late joiners and players who regain relevancy receive replicated variables but never a multicast that already fired. Use multicasts only for one-off cosmetic events.
- In Blueprint, setting a RepNotify variable also runs OnRep on the server. Changing array elements or passing the variable by reference does not fire it. (report)
- Replication converges but may skip intermediate values (100 → 200 → 300 can arrive as 300). Replicate a final state or a counter.
- Meshes, materials, AnimBPs, particles, sounds and physics do not replicate: replicate the variables that drive them.

### Update rate, relevancy, priority
- `NetUpdateFrequency` examples from Epic: player characters 10 Hz, slow AI 5 Hz, background actors 2 Hz.
- Adaptive update frequency is off by default (`net.UseAdaptiveNetUpdateFrequency 1`, a server setting a mod does not control).
- Relevancy, in order: always relevant / owned by or instigated by the viewer; use owner relevancy; only relevant to owner; attached to a skeleton (follow the base); **hidden with a non-colliding root → not relevant**; distance (`NetCullDistanceSquared`).
- **A map-wide manager actor should be Always Relevant.** An actor spawned at the world origin that owns, for example, Instanced Static Mesh components spread over the whole map is judged by distance from its own location. Clients far from the origin may then stop receiving its replicated arrays. Set `bAlwaysRelevant` (Python `always_relevant`, default False on `Actor`) on it. Derived from UE relevancy rules; not tested in multiplayer, on a server or on a headset [?] (Added 2026-12-10, UE 5.1.1 Modkit).
- Net Priority is a ratio. Defaults: Actor 1.0, Pawn 3.0, PlayerController 3.0.

### Dormancy (current docs)
Dormant actors are skipped by replication, which Epic says can save milliseconds of server CPU when many actors rarely change.

| State | Use |
|---|---|
| `DORM_Never`, `DORM_Awake` | Not dormant |
| `DORM_Initial` | **Actors placed in the map only**. Never set it again after waking |
| `DORM_DormantAll` | Dormant on all connections (use for spawned actors) |
| `DORM_DormantPartial` | Not recommended |

- Wake **before** changing replicated properties: **Flush Net Dormancy** or **Force Net Update** (both exist as 5.1 Blueprint nodes, as does Set Net Dormancy).
- Setting a replicated variable in an Actor Blueprint flushes automatically; in an ActorComponent it does not (unconfirmed for 5.1; flushing explicitly is safe).
- Debugging: `net.DormancyValidate`, `LogNetDormancy`.
- **Replication Graph** needs C++ and engine config, so it is not available to mods.

### Recommendation: many doors
- Replicates on, **Replicate Movement off**, Net Update Frequency about 1–2, cull distance sized to the area.
- One replicated `DoorState` with RepNotify that plays the Timeline locally on every machine.
- `DORM_Initial`; the server calls Force Net Update, then sets the variable.
- No Tick and no per-door timers.

For private data (only the owner should see it), use a replication condition such as Owner Only on a client-owned actor (verify the dropdown in the editor [?]), or an owning-client RPC.

## Client-side visibility
- **`bHidden` replicates.** A client's `Set Actor Hidden In Game` on a replicated actor can be overwritten by the server ([UE-149710](https://issues.unrealengine.com/issue/UE-149710)), and a server-hidden actor with a non-colliding root stops being relevant.
- **Recommendation:** on replicated actors, hide **components** (Set Visibility) on the local client. Actor-level hiding is fine for non-replicated decor.
- For zone hiding, trigger on overlaps gated by "is this the locally controlled pawn", and skip the dedicated server with Is Dedicated Server. Do **not** gate on "not Has Authority": a non-replicated placed trigger has authority on every client.
- Tag zone actors and collect them into arrays once at BeginPlay.
- **Owner No See / Only Owner See** work per client by ownership (report).

## Tick, timers, pooling
- Tick order: `TG_PrePhysics`, `TG_DuringPhysics`, `TG_PostPhysics`, latent actions and timers, camera update, `TG_PostUpdateWork`. Use the last for effects that follow the final camera or hand pose.
- Timers are cancelled when their object is destroyed; setting a timer on the same handle replaces it; a rate of 0 clears it.
- **Recommendation:** timers or events for logic; a server-owned end time replicated for countdowns, with clients computing the remainder from Get Server World Time Seconds; disable Tick on idle actors.
- **Pooling:** pre-spawn cosmetic, non-replicated actors and reuse them. Pavlov pools its own shells.
- **Player avatars are pooled too** (Update 30, [history](../reference/shack-history-and-official-statements.md)). Attachments and material changes made to a player's avatar stay on it and carry over to the next player given that avatar, so undo them (on death or when the player leaves). Modkit Wizard, who said not to quote them on it [?] (Pavlov Discord #shack-modding, 2025-07; Added 2026-12-22).

## Visual effects without post-processing
Quest runs without mobile HDR, so full-screen and lighting effects must be geometry and materials. See also [Modkit limits and workarounds](../quest-and-performance/modkit-limits-and-workarounds.md).

- **Material Parameter Collections:** the cheapest global driver. A material can use at most **two**; each holds 1024 scalars and 1024 vectors. Changing the parameter count recompiles referencing materials; renaming a parameter breaks Blueprints that use it. ([Epic](https://dev.epicgames.com/documentation/unreal-engine/using-material-parameter-collections-in-unreal-engine?application_version=5.1))
- **Blink, flash, blackout:** `Start Camera Fade` needs mobile HDR (report). Options:
  - a global "darkness" scalar in an MPC read by your master materials (no extra overdraw);
  - a small inverted sphere or quad parented to the camera: unlit translucent, Disable Depth Test, opacity from one scalar, hidden when invisible. It costs a full-screen translucent pass per eye while shown, and one report saw frame rate halve (older engine).
- **Outlines (inverted hull):** a slightly larger copy of the mesh with flipped normals (made in Blender) and a one-sided unlit emissive material, or a World Position Offset push along normals. One extra draw call per outlined mesh. Untested.
- **Glow:** an additive camera-facing quad. Translucent Material Billboards reportedly vanish at some angles on mobile; a plane with a camera-facing material is safer.
- **Fake shadows:** a radial-gradient plane under characters (deferred decals do not exist here), or a flattened planar copy on flat floors.
- **Dither fades** show artefacts with forward MSAA (reports). Test first, or swap to a translucent instance during the fade.
- **Render targets:** `Draw Material to Render Target` re-binds the target on every call; batch with Begin/End Draw Canvas to Render Target. Scene captures render the scene again and are not usable for scopes on Quest.

## Line of sight ("is anyone looking?")
Do this on the **server**. `Was Actor Recently Rendered` is not a visibility test: it follows the frustum, returns true behind walls, and a dedicated server renders nothing.

Recommendation:
1. Run on a timer (about 0.1 s), not Tick.
2. For each player, compare `Dot(Normalize(Target - Head), Forward)` with the cosine of the half view angle plus a generous margin.
3. If inside, line trace from the head to a few points on the target; any clear trace means seen.

Reading each player's head pose on the server through Pavlov's API is unconfirmed [?].

## AI and animation
- AI controllers and Behavior Trees run only on the server.
- A door that blocks pathing needs a dynamic navmesh or a nav modifier. One report found dynamic navmesh not rebuilding on packaged dedicated servers, so a static navmesh plus a server-side door check is safer. Whether Pavlov servers build navigation for mod maps is untested here [?].
- **Community statements** [?] (Pavlov Discord #shack-modding; Added 2026-12-22): navmesh AI is used in Shack mods such as zombie modes (Moderator, 2026-12). A Nav Mesh Bounds Volume that covers the whole map height also builds valid "floor" outside the playable area, so do not spawn AI at random navmesh points; pick a random point reachable from a random player spawn instead (same source). For maps that change at runtime, a Modkit Wizard uses runtime navmesh generation around each AI (2025-04). A moderator adds: GameLogic **Get Spawn Transform** with a random player's controller also gives a usable point; spawn only if the call succeeds, or the AI lands at 0,0,0 [?] (Pavlov Discord #ue5-help or #shack-modding, 2026-11..2026-12; Added 2026-12-22).
- Animation: enable **Update Rate Optimizations** (15 Hz or lower at distance), fixed skeletal bounds, Fast Path in Anim Graphs, no Blueprint anim notifies. ([Epic](https://dev.epicgames.com/documentation/unreal-engine/animation-optimization-in-unreal-engine?application_version=5.1))
- On a dedicated server, skeletal meshes stop animating by default. Change **Visibility Based Anim Tick Option** only if hit detection or notifies need bones. (report)

## Audio
- **Sound Concurrency** assets cap voices: Max Count, Limit to Owner, Retrigger Time, ducking, and resolution rules (Prevent New, Stop Oldest, Stop Farthest…, Stop Lowest Priority…, Stop Quietest). ([Epic](https://dev.epicgames.com/documentation/unreal-engine/sound-concurrency-reference-guide?application_version=5.1))
- The reverb submix is disabled on Android (`au.DisableReverbSubmix=1`): bake reverb into the clips.
- Attenuation occlusion traces are available (`bEnableOcclusion`); no 5.1 cost figure was found.
- **Community statements** [?] (Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22):
  - Play sounds for everyone through a Multicast, pass the world location in the event, and give the sound an attenuation; without one every player hears it at full volume (2025-05..2025-08, 2025-08..2025-12).
  - A sound that stopped because the listener left its audible range does not resume by default; drive play and stop from a replicated bool (2025-03..2025-06).
  - Gunshots ignore audio volume filtering; environmental sounds do not (2025-08..2025-09).
  - When many shots play at once, the game kills sounds that have no priority set (2025-12..2026-04).

## World-space UI
Widget Components: raise **Redraw Time** (0 redraws every frame) to 0.1–0.5 s, use Manually Redraw for static panels, avoid Draw at Desired Size.

## Streaming and procedural layouts
- `Load Stream Level` / `Unload Stream Level` work from a trigger; the sublevel must be listed in the Levels window.
- `Load Level Instance (by Name)` can place several copies of a level at runtime. Use the full package path, and give each instance the **same Optional Level Name Override on server and clients**. Load on the server first; replicate the room list so late joiners can rebuild.
- Editor **Level Instances** do not stream outside World Partition; **Packed Level Blueprints** merge static meshes into one efficient actor.
- Alternative: spawn replicated room Blueprints from the server. Simpler to network, but baked lighting cannot follow them and precomputed visibility ignores them.
- Whether a Pavlov mod can stream its own sublevels on Shack is **unknown** [?]. Prototype on a hosted server before relying on it.

## AI characters and cameras
From two community tutorials ([AI](https://www.youtube.com/watch?v=bvfHtrbH4Ao), [camera](https://www.youtube.com/watch?v=b2DugtGIzCw)) [D].

**Chasing AI:** use a **Character** parent (capsule, mesh and movement included) with Replicates and Replicate Movement on. On the server, find the nearest living player, get points with **Find Path to Location Synchronously**, and walk them with **AI MoveTo** so the Anim Blueprint sees a velocity. Point 0 is the AI's own position. Apply damage when close, with a cooldown.

**Camera views:** a non-replicated actor with a Camera (**Lock to HMD off**) and **Set View Target with Blend** on the local player controller; switch back to the pawn to exit. Show overlays with a world-space Widget component: a viewport widget showed in only one eye in VR.

## Cameras and the player's head
Added 2026-12-10. Pawn camera and avatar facts are in [pawn camera, avatar and head](pavlov-api-verified-from-editor.md#pawn-camera-avatar-and-head) [E].

**First-person death camera** [S]: how "First Person Death (RnL Deathmod Remake)" by SinisterJared (mod.io source mod UGC5903642) does it, read from its assets; not tested here.
1. A ModInitializer adds a component to each player controller. The component binds **OnPossessedPawnChanged**, casts the old pawn to `PavlovPawn` and checks **IsDead**.
2. On death it spawns a Pawn holding a `VRCameraComponent` with **Lock to HMD off**, relative location (0, 20.3, 0), relative rotation yaw 90, roll -90.
3. **AttachActorToComponent** to `GetAvatarComponent(old pawn)`, socket `head`: location and rotation SnapToTarget, scale KeepRelative, weld true.
4. **SetViewTargetWithBlend** (blend time 0) on the controller, re-applied every tick for 1 s (a DelayUntilNextTick loop).
5. When a new `PavlovPawn` is possessed, set the view target back to it.

**Effects that follow the head**: effects attached once to `PavlovPawn.GetHeadCamera` were reported by a player not to follow them as they walked around their real room on Quest (one report) [?]. The fix being tried: place the effects every frame from `GetPlayerCameraManager(0)` → `GetCameraLocation` / `GetCameraRotation`, in an actor ticking in `TG_PostUpdateWork` (after the camera update) [?] (Added 2026-12-10; not yet confirmed on a headset). Setting the tick group from Python: [Python limits](building-a-gamemode-by-script.md#tooling).

## Community notes on Pavlov networking
Community statements [?] from the Pavlov Discord #ue5-help and #shack-modding (Modkit Wizards, moderators and experienced members), paraphrased and not tested here. Added 2026-12-22. Month ranges give when they were said.

**Authority and ownership**
- Authority belongs to the machine that created the actor: an actor spawned on a client has authority on that client, and so does a client in standalone. **Switch Has Authority is therefore a filter, not a server check**; use **Is Server** when you mean the server (2025-02..2025-03, 2025-11..2026-03, 2026-09..2026-11). This matches the zone-hiding note in [client-side visibility](#client-side-visibility).
- **Is Server** is true on a listen host and offline; **Is Dedicated Server** only on a dedicated server (2026-03..2026-06).
- **Get Player Controller** returns only locally controlled controllers, and a player controller is relevant only to its owner (2025-08..2025-12). On the server **Get Player Pawn [0]** is the first player in the game, not a host; on a client it is the local player (2025-03..2025-06).
- Editor play defaults to the Standalone net mode; set it to Client to test replication as in game (2025-02..2025-03).

**Client-to-server calls: a per-player component**
- When a player spawns (bound from the ModInitializer), the server adds a replicated actor component to that player's PlayerController, with a replicated, expose-on-spawn PlayerState variable. The player owns it, so it can carry Server RPCs from that client; find it again with Get Owning Player Controller → Get Component By Class. Components replicate with their owner, and helpers prefer a component to a separate actor. This replaces Pavlov's player proxy (2025-05..2025-08, 2026-03..2026-06, 2026-04..2026-07). It matches the [H] pattern in [RPCs](#rpcs-epic).
- For a per-player visual state, a RepNotify variable on a replicated component added to the pawn also works (2026-03..2026-06).

**Spawning and destroying**
- Spawn replicated actors on the server only. A replicated actor spawned from a Multicast gives each client two copies, the replicated one and its own local one (2025-01..2025-05).
- Destroy replicated actors on the server; destroying one on a client leaves a floating ghost (2025-01..2025-05).
- A replicated projectile needs Replicate Movement; a Projectile Movement component only smooths it (2025-08..2025-09).
- Floating or bobbing props: compute the motion on each machine from Get Server World Time Seconds instead of replicating movement all the time; physics props can use Replicates Movement with a server-side spline (2025-08..2025-12).
- Physics-simulating actors such as vehicles detach from their parent: Attach Actor to Actor does not hold them (2025-08..2025-09).

**Movement and collision are client-owned**
- The owning client moves its pawn, so collision changes on a pawn must be made on every client (2025-05..2025-08). A wall that blocks only some players: on each affected player's client, set the wall's collision response to Pawn = Ignore (2025-02).
- Teleports are reportedly done on the owning client (a Run on Owning Client event, or an overlap filtered to the locally controlled pawn) for the same reason; this conflicts with the server-side Teleport in [spawning and respawn](pavlov-api-verified-from-editor.md#spawning-and-respawn) (2025-02..2025-03, 2025-08..2025-12, 2026-04..2026-07).
- Per-player effects in a trigger: overlap → IsA PavlovPawn (cheaper than casting to the whole Blueprint) → is it the locally controlled pawn (or equals Get Player Pawn 0 on a client) → health above 0 → play (2025-02..2025-03, 2025-03..2025-06).
