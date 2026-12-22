# Quest hardware, budgets and profiling

Quest 2 and Quest 3 specifications, Meta's published budgets, and how to measure a Shack mod. Researched 2026-11-19 from Meta, Qualcomm and press sources. **Nothing here was measured on a headset running Pavlov.** The game, not a mod, chooses clock levels, refresh rate, render scale and foveation: a mod can only reduce work per frame.

## Hardware

| | Quest 2 | Quest 3 / 3S |
|---|---|---|
| SoC | XR2 Gen 1 (Adreno 650) | XR2 Gen 2 (Adreno 740v3) |
| Default eye buffer (per eye) | 1440×1540 | 1680×1760 |
| App memory limit (PSS) | 4.4 GiB | 5.75 GiB |
| GPU clock range | 305–587 MHz | 285–640 MHz |
| Pavlov refresh rate (July 2023) | 72 Hz | 90 Hz |

- Panel resolution: Quest 3 2064×2208, Quest 3S 1832×1920 per eye; both 8 GB RAM, up to 120 Hz ([Meta](https://developers.meta.com/horizon/resources/device-optimization-comparison/)).
- Qualcomm claims up to 2.5× the GPU performance of Gen 1 and over 33% more CPU, a peak figure ([UploadVR](https://uploadvr.com/snapdragon-xr2-gen-2), [Qualcomm](https://www.qualcomm.com/products/mobile/snapdragon/xr-vr-ar/snapdragon-xr2-gen-2-platform)). Third-party phone listings suggest about 2.3× compute and 1.5× bandwidth ([comparison](https://hmc-tech.com/gpus/qualcomm-adreno-740-vs-qualcomm-adreno-650)).
- Refresh rates: [UploadVR, 2023-07-17](https://uploadvr.com/pavlov-shack-refresh-rate-quest-3). No newer source was found.
- Quest 3 renders about 1.33× the pixels per eye and, at 90 Hz, about 1.67× the pixels per second of Quest 2 at 72 Hz. Per-pixel headroom is therefore only about 1.2–1.5×, with a shorter frame. **Budget for Quest 2.**
- No known Pavlov API distinguishes Quest 2 from Quest 3.

### Frame budgets ([Meta](https://developers.meta.com/horizon/documentation/native/android/po-perf-opt-mobile/))

| FPS | 60 | 72 | 90 | 120 |
|---|---|---|---|---|
| ms | 16.6 | 13.9 | 11.1 | 8.3 |

Apps must hold at least 72 FPS. Meta suggests any app logic over 2 ms can probably be optimised.

### Clock levels ([Meta](https://developers.meta.com/horizon/documentation/unity/os-cpu-gpu-levels))

| Level | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 8 |
|---|---|---|---|---|---|---|---|---|
| Quest 2 CPU (GHz) | 0.71 | 0.94 | 1.17 | 1.38 | 1.48 | 1.86 | 2.15 | 2.42 |
| Quest 2 GPU (MHz) | 305 | 400 | 442 | 490 | 525 | 587 | | |
| Quest 3 CPU (GHz) | 0.69 | 1.09 | 1.38 | 1.65 | 1.92 | 2.05 | 2.21 | 2.36 |
| Quest 3 GPU (MHz) | 285 | 350 | 456 | 492 | 545 | 599 | 640 | |

The default is CPU 4, GPU 3–5. Higher levels have conditions (dynamic resolution, passthrough off). Thermal throttling lowers the ceilings, so measure again after 20–30 minutes of play.

For development: `setprop debug.oculus.gpuLevel N` and `setprop debug.oculus.cpuLevel N` pin levels until reboot; `cat /sys/class/kgsl/kgsl-3d0/devfreq/cur_freq` reads the GPU clock.

## Draw call and triangle budgets

Two sources disagree. Both are guidance, not engine limits.

**Meta** ([Unreal debugging](https://developers.meta.com/horizon/documentation/unreal/unreal-debug-android)), per frame, by how busy the simulation is:

| | Busy | Medium | Light | Triangles |
|---|---|---|---|---|
| Quest 2 draw calls | 80–200 | 200–300 | 400–600 | 750k–1M |
| Quest 3 draw calls | 200–300 | 400–600 | 700–1000 | 1.3M–1.8M |

**Community Pavlov guide** ([optimization](../community-and-modio/guides/optimization.md)):

| | Draw calls | Triangles |
|---|---|---|
| Quest 2 | about 400 | about 680k |
| Quest 3 | about 500 | about 740k |

A multiplayer shooter is a busy simulation, so Meta's figures suggest being stricter on draw calls than the community number, leaving room for players, guns and effects.

**Community reports** [?] (Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22):
- Frame rate does not fall evenly with draw calls: it stays stable below a threshold, then drops fast (moderator, 2025-10..2025-11).
- Draw calls run out long before triangles. Quest GPUs remove hidden opaque surfaces in hardware, so opaque geometry causes no overdraw; tiny or sliver triangles waste work because pixels are shaded in 2×2 quads (Modkit Wizard, 2025-11..2026-03).
- One map holds about 70 draw calls with thousands of objects, using merged meshes and unlit materials (moderator, 2026-03..2026-06). Switching trees to HISM cut about 100 draw calls even after doubling the tree count (moderator, 2025-03..2025-06).
- One member ran 700 draw calls and 1.5M triangles on Shack around the RC3 build, and saw later updates make it worse (2025-08..2025-09).
- Aim for a steady 72 or 90 fps (Modkit Wizard, 2025-11..2026-03), matching the refresh rates in the [history](../reference/shack-history-and-official-statements.md).

## Tile-based GPU, foveation, SpaceWarp
- Both headsets render in tiles. Full-screen overdraw (translucent and masked layers) is the expensive case.
- **Fixed foveated rendering** lowers peripheral tile resolution; Meta's example gains about 6.5% (Low), 11.5% (Medium), 21% (High) ([Meta](https://developers.meta.com/horizon/documentation/unreal/os-fixed-foveated-rendering/)). The kit sets level 4 with dynamic foveation in `DefaultEngine.ini`; what the shipped game applies is unmeasured.
- **Application SpaceWarp** needs app support and, before UE 5.7, Meta's engine fork ([Meta](https://developers.meta.com/horizon/documentation/unreal/unreal-asw/)). Whether Shack uses it is unknown; if it does, custom materials without support could show artefacts.

## Texture memory

The kit cooks ASTC only, at the 6×6 default. Size "top mip / with mips", computed from 16-byte ASTC blocks:

| Size | 4×4 | 5×5 | 6×6 (default) | 8×8 | Uncompressed RGBA8 |
|---|---|---|---|---|---|
| 256 | 64 / 85 KiB | 42 / 57 KiB | 29 / 39 KiB | 16 / 21 KiB | 256 / 341 KiB |
| 512 | 256 / 341 KiB | 166 / 222 KiB | 116 / 155 KiB | 64 / 85 KiB | 1.0 / 1.33 MiB |
| 1024 | 1.0 / 1.33 MiB | 657 / 879 KiB | 457 / 612 KiB | 256 / 341 KiB | 4 / 5.33 MiB |
| 2048 | 4 / 5.33 MiB | 2.6 / 3.4 MiB | 1.8 / 2.4 MiB | 1 / 1.33 MiB | 16 / 21.3 MiB |

Lightmaps are often the largest texture cost: one measured map used about 4.5 bytes per texel in the editor (68 MB for 15.3M texels).

The app can exceed the memory limit without being killed at once; Android kills it under pressure ([Meta](https://developers.meta.com/horizon/documentation/unreal/po-memory-ram/)). A mod shares the budget with Pavlov; compare PSS on a stock map and yours.

## Profiling

### What works on a store app

| Tool | Gives | Notes |
|---|---|---|
| **OVR Metrics Tool** | FPS, stale frames, CPU/GPU level and utilisation, app GPU time, foveation level, eye buffer size, memory; CSV recording | Install **before** launching Pavlov ([Meta](https://developers.meta.com/horizon/documentation/native/android/ts-ovrmetricstool/)) |
| `adb logcat -s VrApi` | Once-per-second performance line | |
| `adb logcat` filtered for `lowmemorykiller` | Memory kills | |
| `adb shell dumpsys meminfo <package>` / `dumpsys procstats` | Memory use | Find the package with `adb shell pm list packages` |
| [`gpumeminfo`](https://developers.meta.com/horizon/documentation/unreal/ts-gpumeminfo/) | Graphics memory detail | |
| [`ovrgpuprofiler -r`](https://developers.meta.com/horizon/documentation/native/android/ts-ovrgpuprofiler/) | Live GPU counters | Whether its trace mode works on a non-debuggable app is untested |
| `stat unit`, `stat scenerendering`, `stat initviews` | Frame times, draw calls, triangles, culling | Run from a debug Blueprint with Execute Console Command; display in Shack's build is unverified [?] |

OVR Metrics can also be opened with `adb shell am start omms://app`; its overlay and CSV recording are toggled in the app or by the `ENABLE_OVERLAY` / `ENABLE_CSV` broadcasts. `ovrgpuprofiler -e <package>` enables detailed profiling for apps started afterwards (untested on a store app).

CSV files: `/sdcard/Android/data/com.oculus.ovrmonitormetricsservice/files/CapturedMetrics/`.

**RenderDoc Meta Fork cannot capture the store app** on a stock headset running Android API 34 or later ([Meta](https://developers.meta.com/horizon/documentation/unreal/ts-renderdoc-capture/)). Unreal Insights and the Android debuggers need a debuggable build too. A Modkit Wizard nevertheless names a RenderDoc capture from the Quest (Meta fork) as the only accurate tool, and says the editor's shader complexity view is wrong for Quest, whose tiled renderer handles overdraw worse; the Android Vulkan preview is closer but still not accurate [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-11..2026-03; Added 2026-12-22). How they captured the store app is not stated.

### Method
1. Enable developer mode, install OVR Metrics, turn on the overlay and CSV recording.
2. Walk the same route in each area; note app GPU time, FPS, stale frames, levels and PSS.
3. Compare builds on the same route.

**GPU- or CPU-bound?** App GPU time near the frame budget (13.9 ms at 72 Hz, 11.1 ms at 90 Hz) means GPU-bound, usually fill or overdraw. Low GPU time with dropped frames means CPU-bound: draw calls or game logic. ([Meta on the metrics](https://developers.meta.com/horizon/blog/ovr-metrics-tool-vrapi-what-do-these-metrics-mean/))
