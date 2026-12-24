# Architecture and concepts

How Pavlov mods are structured: variants, mod types, folders, the definition asset and the core classes.

## Variants [V]

| Variant | Platform | Engine | Modkit branch | Definition field | mod.io platform tags |
|---|---|---|---|---|---|
| Pavlov VR (PC) | Windows/Linux, Steam | UE 5.1.1 | `5.1.1` | `Map` | Windows (client), Linux (server) |
| **Pavlov Shack** | Meta Quest (Android, arm64, Vulkan) | UE 5.1.1 | **`5.1.1`** (same as PC) | **`Quest Map`** | **Oculus** (client), **Mac** (Shack dedicated server) |
| Legacy PC | Steam Workshop | UE 4.21 | `Pavlov-Legacy` | `Map` | obsolete, Workshop-based |

- **One Modkit branch for PC and Shack:** `5.1.1`, the repository's default; mods built in it run on Quest [H]. `Pavlov-Shack` is deprecated according to an experienced modder [?] ([setup](environment-setup.md#modkit)) (Added 2026-12-24).
- Shack moved from UE4 to UE5 (Chaos physics) and gained mod.io support with an in-game mod browser. Some features were removed for performance. Dates and sources: [Shack history](../reference/shack-history-and-official-statements.md).
- Quest has **no crossplay** with PC or PS5.
- The Modkit is a full UE project (`Pavlov.uproject`, `EngineAssociation` 5.1) with a `Pavlov` runtime module. Project plugins include `CustomMapTools` (example Blueprints and editor tools), `VRFramework`, `JsonUtils` and `modio_ue4`; engine plugins include ApexDestruction, SteamAudio and ChaosVehiclesPlugin.
- The Pavlov Workshop window is under **Window → Pavlov Workshop**.
- The pavlovwiki "Getting Started" page still has UE 4.21 sections (Steam Workshop upload, FAQ). Follow the UE 5.1.1 sections.

## Mod types (Modkit 3.0) [V]

Source: mod.io guide "Modkit 3.0 FAQ and Best Practices" by Juntistik99, plus patch notes.

| Type | What it is | Can depend on |
|---|---|---|
| **Map** | Level plus definition. Either all-in-one (map and its own game logic) or only a level, in which case a Gamemode's logic replaces the level's. Ticking **Custom** in the definition locks the map to its own GameLogic. | Mods |
| **Gamemode** | Replaces the GameLogic for a level. Its definition points to a `Pavlov_GameLogic`. | Mods |
| **Mod** (content mod) | Standalone assets, items, guns or level geometry, with a `Pavlov_ModInitializer`. Must not rely on maps or game modes and should not change the gameplay loop. | Other content mods (since Update 30.1, May 2024) |

- A lobby can load up to 10 content mods (since Update 32, February 2025).
- Dependencies are one-way and are set on the mod.io page (edit pencil → Dependencies). Both mods must be **public (Live)** and published for the **same platform**: a Shack map that depends on a PC-only mod fails to load. Players download dependencies automatically before joining.

## Folder layout [V]

- Each mod is a **plugin folder**, `Plugins/UGC<id>/`, with its assets in its `Content/` folder. **Pavlov Workshop → Create Mod** generates it; the `UGC<id>` number is the mod.io id.
- Old 4.21 documents mention `SVR_<name>` folders for Shack.
- **Every asset you use must be inside the mod folder**, or it is not packaged. Do not nest mod folders (path-length problems).
- The definition is a Data Asset of class `Pavlov_Map`, named `definition` (lowercase), placed directly in the mod's content root.

## Definition fields [V]

| Field | Meaning |
|---|---|
| Unique Id | `UGC<id>`. Do not change. |
| Label | Display name |
| Version | Bump when you update |
| Thumbnail | 512×512 |
| Map | PC level |
| **Quest Map** | **Shack level** |
| Hidden | Hides the map from in-game map lists. This is not mod.io visibility. |
| Compatibility | Game-mode tags that filter the map browser (Custom, Deathmatch, Team Deathmatch, …). Tick only modes the map is built for. |
| Custom Game Mode / Label | Forces a bare mode handled entirely by your GameLogic; the label shows in the server browser. |
| (Gamemode / Mod types) | The `Pavlov_GameLogic` (Gamemode) or `ModInitializer` (Mod) class |

## Core classes

Class names are [V] (wiki and kit asset names); behaviour descriptions are [D] unless noted.

| Class | Role | Kit examples and notes |
|---|---|---|
| `Pavlov_GameLogic` | Server-side match controller: round state, player join/leave/kill, spawning, team assignment, win checks. Placed in the level with Definition, Global Info Class, Player Info Class and Player Proxy Class set. | `Pavlov_GameLogic_Example`, `GL_Base`, `GL_Deathmatch`, `GL_TeamDeathmatch`, `GL_GunGame`, `GL_KOTH`, `GL_Zombies`, `GL_SingleRespawn`, `GL_Advanced`, `GL_FobExample` |
| `Pavlov_GlobalInfo` | Match-wide data: custom item table, player skin table. Spawned even if unset. | `CMP_GlobalInfoExample` |
| `Pavlov_PlayerInfo` | Per-player persistent data (cash, custom variables) | `CMP_PlayerInfoExample` |
| `Pavlov_PlayerProxy` | Per-player logic: loadout, skins (`Set Player Skin`), UI and interactor attach, `OnPlayerDeath`. Server-authoritative; on BeginPlay use Switch Has Authority plus a delay. | `BP_PlayerProxyExample` |
| Hand proxy | Per-hand logic, used by widget-interaction menus | `BP_HandProxyExample` |
| `Pavlov_ModInitializer` | Content-mod entry point. Created on client and server, **not replicated**. Override `OnModInitialized` to register guns and items and to reach GlobalInfo and GameLogic. | `Mod_Initializer_Example`, `Mod_Initializer_TTTRoles_Example` |
| `Pavlov_Spawn` | Player spawn (see [map-making workflow](../mapping/map-making-workflow.md)) | |

Replication is standard Unreal multiplayer: game logic runs on the server, and client-only work (menus, widgets) goes through run-on-owning-client events from the proxy. Details: [GameLogic, proxies and ModInitializer](../scripting/gamelogic-proxies-and-modinitializer.md).

## Kit platform settings [V]

Read from the older `Pavlov-Shack` branch `Config/`; not compared with the `5.1.1` branch. Do not change them: a mod cannot ship project settings.

- Renderer: `r.ForwardShading=True`, `r.MobileHDR=False`, `r.MobileMSAA=4`, `vr.MobileMultiView=True` (and `vr.MobileMultiView.Direct=True`).
- Lighting: `r.Mobile.AllowMovableDirectionalLights=False`, `r.MobileNumDynamicPointLights=0`, `r.Mobile.EnableStaticAndCSMShadowReceivers=False`.
- Android: `MinSDKVersion=26`, `TargetSDKVersion=28`, `bBuildForArm64=True`, Vulkan on, ES3.1 off, `PackageForOculusMobile=Quest2`, ASTC textures.
- Device-profile overrides (occlusion, bloom, texture caps) are covered in [Quest constraints](../quest-and-performance/shack-quest-constraints-and-performance.md).
