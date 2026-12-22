# Wrist menu

A basic wrist menu, from the video [Modkit Tutorials Pt. 5](https://youtu.be/vuOMaY9G9KQ). Values were read from video frames (01:38–02:49, 04:05–04:32) and are untested [D]. Another approach (a pointer-driven world menu) is in [GameLogic and proxies](gamelogic-proxies-and-modinitializer.md#in-world-menus).

## Widget (UMG)
Set the canvas to **Custom**, 400×250. The author stresses this.

## Actor (`BP_WristActor`)
One `WidgetComponent` named `Widget` using that widget.

| Setting | Value |
|---|---|
| Relative location | X -17.554755, Y 4.751627, Z 8.636362 |
| Relative rotation | Pitch 11.650526, Yaw 76.850348, Roll -59.159908 (the Details panel lists Roll, Pitch, Yaw) |
| Relative scale | X 0.062230, Y 0.025811, Z 0.025811 |
| Space | World |
| Draw Size | 500×500 |
| Pivot | 0.5, 0.5 |
| Geometry Mode | Plane |
| Timing Policy / Tick Mode | Real Time / Enabled |
| Window Focusable | On |
| Window Visibility | Self Hit Test Invisible |
| Material | `Widget3DPassThrough_Masked` |

## Spawn and attach (`GiveMenu`)
1. Spawn the wrist actor at the left hand component's world transform and store it as `WristMenu`.
2. **Attach Actor To Component**: parent = left hand, socket `hand_l` (partly cut off on screen; check in the editor).
3. Location and rotation: Snap to Target. Scale: Keep World. Weld Simulated Bodies on.

## Health and armour text
On widget construct, set a looping 2 s timer that calls **Get Pavlov Player Status by Pawn** on the owning pawn and writes the values to text blocks.

## Display on the watch
Added 2026-12-10, UE 5.1.1 Modkit. A variant of the pattern above that puts a world-space widget on the player's watch instead of a separate wrist actor. Names and setup [E]; whether it draws on Quest is not yet confirmed [?].
- `/Game/Gameplay/BP_PavlovController` has an SCS `StaticMeshComponent` named **`Watch`**, plus **`WatchFlash`** point lights.
- On the local client, take `PavlovPawn.GetNonDominantController()` and find the `Watch` component by name (`GetComponentsByClass`, then `GetObjectName`). Do not cast to `BP_PavlovController`: it is a `/Game` class and adds a broken cook reference ([cook check](building-a-gamemode-by-script.md#local-cook-check-before-every-upload)).
- Attach a **WidgetComponent** to it: Space **World**, a fixed Draw Size (Draw at Desired Size off), manual redraw with **`RequestRenderUpdate`** (`RequestRedraw` is deprecated), a transparent blend mode, no input. Turn it to face the camera each frame.
- Show it only when the watch is raised: distance from the camera under 75 cm and the dot product of the view direction and the camera-to-watch direction over 0.72.
- Widget cost settings: [world-space UI](networking-and-gameplay-patterns.md#world-space-ui).
- Community statement [?] (Modkit Wizard, Pavlov Discord #ue5-help or #shack-modding, 2026-03..2026-06; Added 2026-12-22): use the off-hand controller, because the watch swaps sides with the left-handed setting. They cast to `BP_PavlovController` and call Get Watch; finding it by name as above avoids the cook reference. Another route given in the Discord: Get Hands → Get Children Components (with descendants) → display name contains "Watch" (2025-03..2025-06).
