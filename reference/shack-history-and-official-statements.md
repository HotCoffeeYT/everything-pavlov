# Shack history and official statements

What Vankrupt has shipped or said that affects Shack mods, as of 2026-11-19. **[V]** from patch notes, pavlovwiki, the Modkit's GitHub history and press. Check newer patches yourself.

Sources: Steam news for [Pavlov (app 555160)](https://api.steampowered.com/ISteamNews/GetNewsForApp/v2/?appid=555160&count=100&maxlength=0&feeds=steam_community_announcements) and [Pavlov Shack on Steam Frame (app 3504270)](https://api.steampowered.com/ISteamNews/GetNewsForApp/v2/?appid=3504270&count=100&maxlength=0); [Modkit commits](https://github.com/vankruptgames/PavlovVR-ModKit/commits/Pavlov-Shack); [Update_Changelog](https://pavlovwiki.com/index.php?title=Update_Changelog&action=raw).

## Game updates

| Date | Change relevant to mods |
|---|---|
| May 2022 | Quest 1 support dropped for performance on the new engine ([UploadVR](https://uploadvr.com/quest-pavlov-shack-full-release/)) |
| Jun 2023 | **Update 29** (PC): UE 5.1, OpenXR, Chaos physics, mod.io replaces Steam Workshop; CustomItems deprecated for VRItems |
| Jul 2023 | CEO: 72 Hz on Quest 2, 90 Hz on Quest 3, no Quest 3 graphics upgrade planned ([UploadVR](https://uploadvr.com/pavlov-shack-refresh-rate-quest-3)) |
| Aug 2023 | Shack release candidate merged into live (31 Aug); community server cap set to 24 |
| Nov 2023 | Meta store launch (14 Nov); Modkit 3.0 shipped on Shack first ([Road to VR](https://roadtovr.com/pavlov-shack-revamps-modding-official-meta-quest-store-launch/)) |
| Apr 2024 | **Update 30**: content mods download when a map, mode or server calls them; `IsShack`; **player avatar is pooled, so attaching a PlayerProxy to it no longer works properly** |
| May 2024 | **Update 30.1**: content mods can depend on content mods; source sharing through mod.io; server replays |
| Dec 2024 | **Update 31**: server keys tied to the host's account |
| Feb 2025 | **Update 32**: up to 10 content mods per lobby |
| Dec 2025 | **Update 33**: fixed mods staying loaded in memory and blocking updates |
| Aug 2026 | **Update 34**: Steam Frame version; bots on community servers; networking CPU and bandwidth reductions |
| Oct 2026 | **34.2**: anti-cheat added; collision fixes on several Shack maps |
| Nov 2026 | **34.3** (Quest 1.0.32): new .pak update system, better shader pre-compilation and caching |

Quest store details on 2026-11-19: download 11.71 GB, build 1.0.32 ([vrdb.app](https://vrdb.app/game/2443267419018232)).

**Re-test mods on a headset after each game patch.** The game changes; the `Pavlov-Shack` kit branch has not since December 2024 (the `5.1.1` branch's history was not checked).

Whether Steam Frame players use the Quest (`oculus`) mod files, or can join Quest servers, is not stated publicly [?].

## Modkit history (`Pavlov-Shack` branch)
This is the history of the older Shack branch, last commit **6 December 2024**. For new work use the `5.1.1` branch, for PC and Shack ([setup](../getting-started/environment-setup.md#modkit)); an experienced modder says `Pavlov-Shack` is deprecated [?] (Added 2026-12-24). The two branches' histories have not been compared here.

| Date | Change |
|---|---|
| 2023-02 | UE 5.1.1 update: mod.io, VRItems, HandProxy parented to the controller; engine DLL fix for lighting builds (`EngineFix`) |
| 2023-05 to 06 | Gun, item and push examples (`PavExamples`) |
| 2023-08 | Android (Shack) support added |
| 2023-10 | Mod / Map / Gamemode split |
| 2023-11 | [Shack material config fix](https://github.com/vankruptgames/PavlovVR-ModKit/commit/935d335ff0): occlusion queries and local lights off, foveation level 4, lightmap directionality off |
| 2024-05 | Content-mod dependencies and source downloads; [Quest material fix](https://github.com/vankruptgames/PavlovVR-ModKit/commit/ce48f1a9df): dynamic point lights 0, MSAA 4×, tonemapper values (`r.Color.Max=0.7`, `r.Color.Mid=0.4`, sharpen 1) |
| 2024-11 | [Vertex fog re-enabled](https://github.com/vankruptgames/PavlovVR-ModKit/commit/3cc9b4c826) |
| 2024-12 | `GetVehicleList`, `GetAvatarSkinList`, `GetItemList` include modded objects |

Resulting limits: [constraints](../quest-and-performance/shack-quest-constraints-and-performance.md).

## Official statements
- **Removed features** ([Quest_Troubleshooting](https://pavlovwiki.com/index.php?title=Quest_Troubleshooting&action=raw)): consistent performance came first, and the move to Chaos physics ("pretty fragile at this time") forced changes. Removed features may return.
- **Textures and materials** ([Getting_Started](https://pavlovwiki.com/index.php?title=Getting_Started&action=raw)): 512×512 on Shack, UVs within 0–1, material instances recommended but not required.
- **Crossplay:** Quest does not cross-play with PC or PS5. PS5 mod support was dropped in April 2024.
- **Budgets:** no official Shack figures for draw calls, triangles, texture memory, lightmap or download size were found.
- No modding roadmap has been published.

Community claims from outside Vankrupt: [advanced modder statements](modder-statements-2026-11.md).
