# Environment setup

Setting up a Windows PC to author Pavlov Shack content. [V] unless noted.

## Accounts
1. An **Epic Games** account and the Epic Games Launcher.
2. A **mod.io** account (https://mod.io/g/pavlov). **Verify the email**, or you cannot create mods.

## Hardware
- 16 GB RAM is the practical minimum for cooking and uploading; close other programs. If the cook console keeps repeating the same text, you are likely out of memory. [D] ([2025 tutorial](https://www.youtube.com/watch?v=kg0hw5ni-O0))

## Unreal Engine
- Install **Unreal Engine 5.1.1** (exactly) from the Epic Launcher.
- Tick **Starter Content, Engine Source, Android** (required for Shack) and **Linux**.

## Modkit
- Download the ZIP of the **`5.1.1`** branch, for **both PC and Shack**: https://github.com/vankruptgames/PavlovVR-ModKit/tree/5.1.1 (the repository's default branch). A gamemode mod and content mods built in a `5.1.1` checkout were uploaded with Android included and played on a Quest [H] (December 2026). The separate `Pavlov-Shack` branch, which these docs used to recommend, is deprecated according to an experienced modder [?] (Added 2026-12-24).
- Extract to a **short path** and open `Pavlov.uproject`. The first load sits around 45% while shaders compile.
- Community statements [?] (Modkit Wizards, Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22): to update the Modkit, move your UGC folders into the new copy (2026-07..2026-12). Only the 4.15, 4.21 and 5.1 Modkits were ever released; old Shack 4.27 projects are on the repository's `Pavlov-Legacy` branch (2025-10..2025-11). The game and mods run under Proton on Linux, the Modkit not without workarounds (2026-03..2026-06).
- The repository README links a "class overviews" YouTube playlist (not reviewed): https://www.youtube.com/playlist?list=PLsnITcSCPeMo37POY0NSJWHZ8qfH7tWHD

### EngineFix: actors vanish after Build All
Copy `EngineFix/UnrealEditor-UnrealEd.dll` over `<UE_5.1>/Engine/Binaries/Win64/UnrealEditor-UnrealEd.dll`. It fixes actors being hidden after **Build → Build All Levels**.

### Log in to mod.io
**Window → Pavlov Workshop → Account**, accept the mod.io terms, enter your email and paste the emailed code. If **Send** does nothing, antivirus software may be blocking it.

## Upgrading 4.21 content
Source: mod.io "4.21 to 5.1.1 Upgrade Guide".

1. Install UE 5.1.1 and extract the new kit.
2. Copy only your old `Content` over the new `Content`.
3. Log in, then **Create Mod**.
4. **Move** the old UGC folder into `Plugins/UGC<id>/Content`, then Fix Up Redirectors.
5. Set up the new definition (level, name, game modes) and rename the old UGC folder (no nesting).
6. **Build All Levels** with UE5 Lightmass.
7. Replace references to the old definition, including the one in the level's Game Logic. Check the game-mode tags and fix up redirectors again.
8. In **Upload Mod**, pick the UGC, add change notes, choose the platform and upload.

## Quest notes
- A Shack build is the **Android** target in the Workshop's Upload tab. For cook failures see [troubleshooting](../troubleshooting/troubleshooting.md).
- Legacy 4.21 only: if the Workshop says "Pavlov installation not found", create an empty `steamapps\common\PavlovVR\Pavlov.exe` in any Steam library and restart the editor.
- Downloaded maps on the headset are under `Android\data\com.vankrupt.pavlovbeta\files\maps\`. The old kit named the folders `SVR_<MapName>`; the Modkit 3.0 folder name is unconfirmed [?].
- Testing options and release channels: [publishing and testing](../mapping/publishing-and-testing.md).

## Other tools
- **Blender** for modelling. Export FBX with Z up; if sizes are wrong, check unit scale (see [custom guns](../items-guns-skins/custom-guns-items-and-skins.md)). The kit ships `Blender/AnimConverter`.
- Textures: ambientcg.com, polyhaven.com. Painting: Substance Painter, Quixel Mixer, Blender.
- Auto-Rig Pro (Blender add-on) is used by a tutorial author for character skins. [D]
- QuickBMS can open a staged `.pak` to find oversized files, which Size Map misses after texture resizing. [D]
