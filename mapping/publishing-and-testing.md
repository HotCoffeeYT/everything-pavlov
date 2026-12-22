# Publishing and testing

Cooking, uploading, updating and testing a Shack mod. Collected 2026-11-19 from mod.io guides, the pavlovwiki, tutorial videos and Epic documentation. Items marked "search snippet" were seen only in search results, not on the page itself.

## Upload to mod.io

1. **Save All**, then **Window → Pavlov Workshop → Upload Mod**. Maximise the window, or the mod list may be cut off. [D]
2. Select the mod, tick **Android** for Shack (Windows for PC, or both, one after the other) and upload.
3. A console cooks the content (the first cook is slow while shaders compile), then a bar uploads it.
4. A new mod is **hidden**. On mod.io (My Teams → your mod → edit pencil) set visibility to public; the status reads **Live**. Set the mod.io logo separately from the in-editor thumbnail. Only the name and summary show in the in-game browser.

Sources: [How to Upload in the Pavlov Modkit](https://mod.io/g/pavlov/r/how-to-upload-in-the-pavlov-modkit), videos [kg0hw5ni-O0](https://www.youtube.com/watch?v=kg0hw5ni-O0) (10:06–12:10) and [s31d9npfiOs](https://www.youtube.com/watch?v=s31d9npfiOs) (19:29–20:23).

Before uploading:
- The Shack level goes in the definition's **Quest Map** field. Keep the definition in its default location, and leave its Unique Id alone.
- Thumbnail: a 2023 video gives 512×288 px, other documentation 512×512.
- **Share mod assets** (offered for Mods, not maps) publishes the project files under the Download Source Plugin tab.
- Versioning is automatic: clients update when they see a new file.
- Slow cooks: turn off **Editor Preferences → Performance → Use Less CPU when in Background**. ([Modkit FAQ](https://mod.io/g/pavlov/r/modkit-faq))
- Unreal cooks every asset in the mod's folder, used or not (Pavlov Mod Studio guide claim [?]), so keep test content out of it. The FAQ suggests Project Settings → Packaging → **Directories To Never Cook**.

### Platform files [V]

| mod.io platform | Used by |
|---|---|
| Windows | PC client |
| Linux | PC server |
| Oculus | Quest client |
| Mac | Shack server (community servers and lobbies) |

A mod supports Shack when its file list shows Oculus and Mac ([Modkit 3.0 FAQ](https://mod.io/g/pavlov/r/modkit-30-faq-and-best-practices)). Shack server binaries are Linux only, so the "Mac" file is probably a Linux server cook under another tag [?].

## Dependencies [V]

- Both the mod and its dependency must be public and uploaded for the same platform, or the map fails to load.
- Moving stable assets into a dependency mod makes map uploads and player updates much smaller, and shared assets are downloaded once. ([Vankrupt, 2023](https://roadtovr.com/pavlov-shack-revamps-modding-official-meta-quest-store-launch/))

## Size limits

No Pavlov-specific limit was found.

- mod.io's single-request upload takes up to 500 MB and recommends multipart above 100 MB; no multipart maximum is documented. [V] ([Add Modfile](https://docs.mod.io/restapi/docs/add-modfile))
- Files are virus scanned; very large ones are marked "Too large to scan". [V]
- Observed in a mod.io API pull of 2026-11-10 (1,457 content mods and gamemodes; maps not included): median 0.4 MB, 10 above 100 MB, one above 500 MB ([CODzAssetPack](https://mod.io/g/pavlov/m/codzassetpack), 551.8 MB). Large Quest content mods: [Blood and Iron Assets](https://mod.io/g/pavlov/m/modification) 259.7 MB, [Zombies_PropMeshes](https://mod.io/g/pavlov/m/zombies-propmeshes) 200.5 MB, [a Boombox playlist](https://mod.io/g/pavlov/m/kingnebtgs-minecraft-parody-boombox-playlist) 170.5 MB.

## Updating a live mod

- Clients pick up a new version from mod.io; a server fetches it only when it next loads the map. Until both match, joins fail with **Network Checksum mismatch**. After each update, restart or rotate your servers; see [troubleshooting](../troubleshooting/troubleshooting.md#map-does-not-appear-or-load).
- The Quest cache does not always refresh. Delete the cached map and relaunch.
- The cache folder naming for Modkit 3.0 (`UGC<id>` rather than the old `SVR_<name>`) is unconfirmed [?].

## Testing on a headset

**There is no documented private test path for Shack.** A 2025 tutorial states a map must be public to load in game ([kg0hw5ni-O0](https://www.youtube.com/watch?v=kg0hw5ni-O0), 12:43) [D].

A practical loop:
1. Keep stable assets in a dependency mod so each map cook and upload is small.
2. Upload test builds to a second, "dev" mod with a vague name, or make the real one public only while testing.
3. If the old version still loads, delete the Quest cache.
4. Bake lighting at Preview quality while iterating, Production for release.

Untested possibilities [?]:
- mod.io has a "previews" option for hidden mods (`ALLOW_PREVIEWS`); it is unknown whether Pavlov enables it.
- The Workshop's **Stage** button builds a local `.pak`. Loading a staged pak in place of the online version is documented for PC only.
- The Pavlov Mod Studio guide describes "Retarget as", publishing a build to another of your mods.

**RC channel:** Shack's release-candidate channel is a game-build channel, not a mod test channel (Meta app → App Library → Pavlov Shack: Beta → channel). The wiki page was last edited 2023-08-16, before the Meta Store launch, so it may be stale. Switching back to Live may need a reinstall.

## Third-party uploader: Pavlov Mod Studio [?]

An unofficial desktop app that claims resumable uploads, size checks, rollback and "Retarget as" ([guide](https://mod.io/g/pavlov/r/pavlov-mod-studio)). Its GitHub repository returned 404 on 2026-11-19, so none of this could be checked. It asks for a one-year read/write mod.io token.

## Cooking details (UE 5.1, Android)

- **Local cook check:** a 30 s Android cook of the mod alone, plus a scan for references outside the mod, `/Script` and `/Engine`: [building a game mode by script](../scripting/building-a-gamemode-by-script.md#local-cook-check-before-every-upload) [E].
- **Textures:** the kit cooks ASTC only, at the engine default 6×6 blocks, with per-group size caps ([Quest constraints](../quest-and-performance/shack-quest-constraints-and-performance.md)).
- **What makes a mod large:** lightmaps (BuiltData), unused assets in the mod folder, uncompressed textures (`TC_EditorIcon`, HDR, vector displacement), audio, and heavy LODs or collision. One measured map had a 164 MB editor BuiltData file at 15.3M lightmap texels and 506 MB at 98.6M; cooked sizes are smaller.
- **Inspecting a pak:** stage the map and open the `.pak` with QuickBMS ([wiki method](https://pavlovwiki.com/index.php/Workshop_troubleshooting)), or list it with `UnrealPak <pak> -List`, repak or FModel. The Android mod pak's compression and container format are unknown [?].
- **Shader hitches:** a bundled pipeline-state cache is recorded for the game's own build, so a mod's materials probably compile on first draw on each headset, causing a one-time hitch [?]. Using few master materials, and showing important ones near spawn, may help. ([Epic PSO caching](https://dev.epicgames.com/documentation/en-us/unreal-engine/optimizing-rendering-with-pso-caches-in-unreal-engine?application_version=5.1))
- **Load time and memory:** no measured Shack load times were found. Occlusion culling is off, texture streaming settings cannot be changed by a mod, and only power-of-two textures mip and stream. The levers are fewer lightmap texels, fewer and smaller textures, and fewer unique materials. Memory tools: [hardware and profiling](../quest-and-performance/hardware-budgets-and-profiling.md).

## Upload errors

General packaging failures: [troubleshooting](../troubleshooting/troubleshooting.md#packaging-and-upload).

| Symptom | Cause / fix |
|---|---|
| Console repeats the same text | Not enough RAM; cancel [D] |
| "logtemp error 20489" | mod.io side: restart the editor, retry later, or try a VPN [D] |
| "failed for Linux Server" | Reported by one user; unanswered |
| A folder named `windows` | Reported to break packaging on 5.1.1 (user comment) |
| "You cannot upload mods for Pavlov VR here" on the website | Upload through the Modkit, signed in to the right mod.io account (search snippet) |

When reading logs (`Saved/Logs`), go to the end, find "error", then search upwards.

## Community notes (Pavlov Discord)
Community statements [?] from the Pavlov Discord #ue5-help and #shack-modding (Modkit Wizards, moderators and experienced members), paraphrased and not tested here. Added 2026-12-22. Month ranges give when they were said.

**Visibility.** mod.io may make a deactivated mod public on its own, per one member (2026-07..2026-12). Check the visibility of private test uploads after changing their status.

**Uploading**
- A troubleshooting order from a moderator: verify the Unreal install, clear the mod's AppData folder, Fix Up Redirectors, reopen (shaders recompile with EngineFix), bake lighting and reflections, upload (2025-08..2025-12).
- Upload stuck (for example at 24%) or failing after it worked before: restart the editor and upload without the map open, which also cut editor memory from about 2.5 GB to 0.9 GB for one member (2025-08..2025-09, 2025-03..2025-06).
- Cook or upload trouble: delete `Saved/Cooked`. Test the uploaded Oculus zip downloaded from mod.io with 7-Zip; a CRC error means the file is corrupt (2025-08..2025-12).
- mod.io "error 1": set an older file active, delete the newer one, upload again (2025-08..2025-12).
- Uploads from the UK sometimes took minutes to hours; a VPN to the US or Germany helped one member (2025-01..2025-05).
- Mods around 2.4 GB had upload trouble; move textures into a dependency mod (2025-08..2025-09).
- Fix Up Redirectors before saving after moving files; once a build with broken references is uploaded, fixing redirectors no longer helps (2025-08..2025-09).
- Re-uploading to an old mod.io page needs a UGC folder and definition matching the original. To fix a broken mod, do not change the definition's number: make a new UGC and move everything into it (2025-02..2025-03, 2025-06..2025-08).
- Source plugins often do not upload properly through the Modkit (2026-07..2026-12). Plugins work only if the game ships them, if they are editor-only, or if their content moves into your mod; the UE water plugin probably does not (2025-08..2025-12).
- Editor content not in the game (for example `BP_SkySphere`) is cooked into your mod (2026-07..2026-12).
- Day and night versions of one map: one main UGC with the assets, plus extra UGCs in the same project for the variants (2025-02).

**Dependencies**
- Reuse Vankrupt prop packs as dependencies with fake references instead of copying them into your mod (2025-06..2025-08).
- Custom items from other mods must be dependencies of the level, or spawners ask for something that is not loaded (2026-06..2026-09).
- A dependency not built for PC stops PavTV (the PC spectator) loading the map; the Modkit does not build both platforms automatically (2026-06..2026-09).
- Assets from mods installed on your headset load for you even when they are not dependencies, which hides missing-dependency bugs; a map that crashes only for other players often has this cause (2026-03..2026-06, 2025-12..2026-04).
- Find stray dependencies with the Content Browser's plugin filter: any other UGC that shows up is the problem (2026-04..2026-07).
- A mod.io dependency bug can take an hour to a day to clear; file a support ticket (2025-03..2025-06).

**Versions and testing**
- Pavlov uses dedicated servers, even for lobbies (2025-02..2025-03).
- A mod update does not reach a lobby until its match ends, and servers can keep loading an older version (2025-10..2025-11).
- To test an update, run your own server and vote to end the match, which reloads the mod (2025-06..2025-08).

## Open questions
- The exact cook commands, output paths and file names of the Workshop's Android and server builds. A local Android cook command that works for checking a mod before upload is in [building a game mode by script](../scripting/building-a-gamemode-by-script.md#local-cook-check-before-every-upload) [E]; whether it matches the Workshop's own settings is unknown.
- Whether Pavlov moderates files per platform, or imposes a size cap.
- Whether clients auto-download missing mods when joining a community server.
