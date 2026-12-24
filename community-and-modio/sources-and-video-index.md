# Sources and videos

Where the information in these docs comes from, and how to fetch more.

## Primary sources
| Source | Notes |
|---|---|
| [pavlovwiki](https://pavlovwiki.com/index.php/Main_Page) | Raw wikitext: `https://pavlovwiki.com/index.php?title=<Page>&action=raw` |
| [Modkit repository](https://github.com/vankruptgames/PavlovVR-ModKit) | Use branch `5.1.1` for PC and Shack ([setup](../getting-started/environment-setup.md#modkit)). Others: `Pavlov-Shack` (reportedly deprecated), `Pavlov-Legacy`; [class overview playlist](https://www.youtube.com/playlist?list=PLsnITcSCPeMo37POY0NSJWHZ8qfH7tWHD) |
| [Balancing table](https://github.com/vankruptgames/BalancingTable) | Vanilla gun stats |
| [mod.io guides](https://mod.io/g/pavlov/r) | The website list does not show all guides; the [API](../native-api/modio-api/README.md) does |
| [Official Discord](https://discord.gg/pavlov-vr) | `#workshop-help`, `#shack-mapping-help`; modding channels `#ue5-help` and `#shack-modding` (read 2025-01 to 2026-12 for the [?] community statements added 2026-12-22) |
| [Bean Seller's map guide](../mapping/community-guide-bean-seller-map-making.md) | UE 4.21 era |
| `DamageVolumeExample.zip` | Shared in the Discord, 2025-10-06 ([notes](../scripting/community-damage-over-time-volume-example.md)). Pinned in the modding channels; unvetted download |
| `ModCoreExample.zip` | Pinned in the Discord modding channels (#ue5-help, #shack-modding). Unvetted download, contents not read here [?] (Added 2026-12-22). Install like the damage volume: copy into the project's `Content` folder in Explorer, move into your mod folder in the editor, Fix Up Redirectors |

On 2026-11-10 mod.io held 6,797 Pavlov mods: 5,200 maps, 1,460 content mods and 128 gamemodes. Public source plugins: [list](../native-api/modio-api/source-plugins.md).

## Video series
Watch at `https://www.youtube.com/watch?v=<id>`. Notes were made from captions, usually without viewing frames, so check node wiring on screen.

### MaJerati, "Pavlov Modding Tutorials" (UE 5.1.1, from 2023)
[Playlist](https://www.youtube.com/playlist?list=PLYnjmKV0nHWGAfzKYR40Ahx8G1D6TsT9D). Notes: [GameLogic and publishing](video-notes/majerati-gamelogic-and-publishing.md), [proxies, skins, volumes, teleports](video-notes/majerati-proxies-skins-teleports.md), [remaining episodes](video-notes/majerati-setup-money-keycards-skins.md), [audio](../items-guns-skins/custom-guns-items-and-skins.md#level-audio).

| ID | Topic |
|---|---|
| `4NXrmgKthq4` | Setting up the Modkit |
| `ED8MG83XFTg` | Basic map, spawns, kill zones |
| `s31d9npfiOs` | GameLogic, GlobalInfo, proxy, publishing |
| `R_NpSnUqS2k` | Player proxies, spawning guns, skins |
| `Tti273LnaHc` | Skin boxes, weapon boxes, variables |
| `F7bzjno2A08` | Building lighting, restoring old files |
| `7kL7k7nwOW8` | Teleports and interact boxes |
| `UnKNe8L-P0g` | Custom skins and tables |
| `Zp8d4JYgDLs`, `t--gr9uJR1o` | Spawning actors, multi-use Blueprints |
| `hjrBEUrNhV4` | Custom skins (Auto-Rig Pro) |
| `SehhU3-X5fM` | Music and 3D audio |
| `aubVoeG8geQ` | Money system |
| `VM0ZFpByeMA` | Custom GameLogic: rounds, spawning, reset |
| `9PrRyTpZhPk` | Keycard door (replaces `TOHa12MQ6mQ`) |
| `1TYkJzv6-XI` | Loot and vehicle spawners (replaces `4rGOKs-sP2A`) |

### British Colonist, 2025 series (PC and Shack)
[Playlist](https://www.youtube.com/playlist?list=PLl8BNAEpjVUHTO5kJgLSHP05eHeLYDedO). Notes: [first map, content mods, push](video-notes/first-map-content-mods-push-map.md), [rigging](../items-guns-skins/rigging-guns.md), [guns](../items-guns-skins/building-a-gun.md), [LODs and hand poses](../items-guns-skins/gun-lods-and-hand-poses.md).

| ID | Topic |
|---|---|
| `kg0hw5ni-O0` | First map |
| `0eJ1j0JRF2Y` | Content mods |
| `J5u3qoJXzD0` | Rigging guns |
| `nxw2cP2fICQ` | Creating guns |
| `tyzYy1YMMbk` | Gun LODs |
| `txxWu3t-ROg` | Hand poses |
| `jJfGH65y1J8` | Push map |

### Older Vankrupt overviews (pre-UE5 kit)
`g6qwk1vJ488` (Game Logic), `XvDfRuYXI10` (Global Info), `KlxXufos_-M` (Custom Items). Notes: [logic and info](video-notes/game-logic-and-global-info.md), [items](video-notes/custom-items-overview.md).

### Others from the wiki
`tv1Oof5MoQA`, `FGcqxa5ZGdU` (setup), `tdfxZ2XUYGE` (black lightmap areas), `NP7XnnIvkOs` (Substance 3D). More recent videos: [mod landscape](mod-landscape.md#videos).
