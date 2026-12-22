# UE 5.1 Blueprint reference

Generic Blueprint and gameplay-framework knowledge that the Pavlov pages assume, from Epic's UE 5.1 documentation (read 2026-11-10 through summaries). Pavlov logic is Blueprint on [Pavlov's classes](gamelogic-proxies-and-modinitializer.md); where Pavlov differs, Pavlov wins. The Modkit has **no C++**.

## Blueprint types
| Type | What it is |
|---|---|
| Blueprint Class | Asset extending a class (Actor, Pawn, Character, PlayerController, Game Mode or another Blueprint) |
| Data-only Blueprint | Only changes inherited values; adding code, variables or components makes it a full Blueprint |
| Level Blueprint | One per map; level events and references to placed actors. Open from the toolbar's Blueprints menu |
| Blueprint Interface | Function declarations only |
| Macro Library | Macros expanded into callers at compile time; recompile callers to pick up changes |
| Blutility | Editor-only tools; parameterless events become buttons |

A Blueprint has components, a **Construction Script** (runs when an instance is created or edited), an **Event Graph**, functions, macros, variables and event dispatchers.

## Execution
- Events start execution. White wires are execution order; coloured wires are data, pulled when a node runs.
- **Impure** nodes (with exec pins) store their outputs. **Pure** nodes recompute for every node that reads them.
- **Functions** can be overridden and called on other objects. **Macros** can contain latent nodes (Delay) and several exec outputs.

## Pitfalls
- **A pure node runs once per reader.** One Random Integer wired into two Branches gives two rolls. Store it with a Set node.
- **A Delay inside a For Each body does not space the passes.** The loop finishes at once and the code after the Delay runs once. Use a looping timer or a self-calling event.
- **An event with a Delay or Timeline can be re-entered during the wait,** so variables read afterwards may come from the newer run. Guard with a flag or Do Once.
- **Spawning an actor inside a trigger does not fire Begin Overlap**; check Is Overlapping Actor after spawning [?] (Modkit Wizard, Pavlov Discord #ue5-help or #shack-modding, 2025-02..2025-03; Added 2026-12-22).
- **Casting creates a hard reference,** which loads the target class and its assets. Interfaces avoid that.
- **A local variable whose name differs from a member only by case clashes with it,** because FNames are case-insensitive. A local `Fr` next to a member `FR` gives the compile warning `Can't parse default value '0.000000' for FR . Property: FR.` Types need not match: a local int `Fb` next to a member int array `FB` gives `Can't parse default value '0' for FB`. Pick local names that match no member ignoring case [E] (Added 2026-12-09, UE 5.1.1 Modkit).
- **"Infinite loop detected" with no real loop.** A PIE error naming a different function each run (Branch, Assign, Outputs...) came from an exec chain that wired a node back into itself (the same node appearing twice in one chain). Look for an exec cycle [E] (Added 2026-12-10, UE 5.1.1 Modkit, script-built Blueprint).
- **`SceneComponent.SetAbsolute(bNewAbsoluteLocation, bNewAbsoluteRotation, bNewAbsoluteScale)`** is the Blueprint node; `SetUsingAbsoluteLocation` is not exposed [E] (Added 2026-12-10, UE 5.1.1 Modkit).
- **`ActorComponent.MarkRenderStateDirty` is not Blueprint-callable.** After batch instance edits, pass `bMarkRenderStateDirty` = true on the last **Update Instance Transform** instead [E] (Added 2026-12-10, UE 5.1.1 Modkit).
- **A Select node with only literal options does not compile.** If every option pin of a Select (`K2Node_Select`) has only a typed-in default and nothing wired, compile fails with `Option 1: Unsupported type Wildcard`. Wire at least one option from a typed node or variable, or use a Branch [E] (Added 2026-12-10, UE 5.1.1 Modkit, compile error in the editor).
- **`CapsuleComponent.SetCapsuleSize(InRadius, InHalfHeight, bUpdateOverlaps)`** is Blueprint-callable on a spawned actor's capsule at runtime to shrink or grow it [E] (Added 2026-12-10, UE 5.1.1 Modkit; compiles and works in editor Simulate, not tested on a headset or server).
- Pure Pavlov and engine nodes that look impure (Get Actor Location, Is Valid, Get Instance Transform and others): [list](pavlov-api-verified-from-editor.md#nodes-checked-by-building-blueprints).
- Keep Tick light, especially on Quest.

## Communication between Blueprints
| Method | Use |
|---|---|
| Direct reference | One actor holds another (a switch and its door) |
| Cast | Access a specific class; fails on others |
| Interface | Shared function set; non-implementers ignore the message |
| Event Dispatcher | One broadcasts, any bound listeners react |

**Event Dispatchers:** create in My Blueprint; nodes are Bind, Unbind, Assign and Call. In a Level Blueprint the Target must be a specific instance.

**Interfaces:** create a Blueprint Interface (prefix `BPI_`), add it under **Class Settings → Interfaces**, implement with **Implement Event**, and call with the **(Message)** node on a target actor.

## Events
| Event | Note |
|---|---|
| Begin Play | Spawned actors get it on spawn |
| End Play | Gives an End Play Reason |
| Tick | Every frame, with Delta Seconds |
| Actor Begin/End Overlap | Both need overlap events and compatible collision |
| Hit | Needs hit event generation |
| Any / Point / Radial Damage | **Server only** |

## Gameplay framework
- **Actor:** its transform comes from the root Scene Component. Only Scene Components attach to each other (one parent, no cycles). Destroy marks it for garbage collection.
- **Game Mode** holds rules and exists on the **server only**. **Game State** is replicated to everyone (`GetServerWorldTimeSeconds`, `PlayerArray`). **Player State** is per-player data.
- **Controllers** possess Pawns: PlayerController for humans, AIController for AI.
- **Timers:** Set Timer by Event or Function Name; destroying the target cancels its timers.
- How Pavlov's round states and proxies map onto these classes is unverified [?].

Replication: [networking patterns](networking-and-gameplay-patterns.md).

## Collision and traces
- Traces are line, box, capsule or sphere, **By Channel** or **By Object**, **Single** or **Multi**.
- Physics uses simple shapes (box, sphere, capsule, convex hull) unless a mesh uses complex collision.
- In Pavlov, bullets are WorldDynamic, not the project's "Bullet" channel; radial damage on a spread-out instanced mesh measures from the bounds centre. See [bullets, collision and damage](pavlov-api-verified-from-editor.md#bullets-collision-and-damage).

## Data tables
A Data Table holds rows of one struct, keyed by row name, and can be imported from CSV. Reference a row with a **Data Table Row Handle** (table + row name); soft object references load assets on demand. Curve Tables do the same for float curves. The Pavlov kit registers items with data tables ([custom items](../items-guns-skins/custom-guns-items-and-skins.md)); reuse Pavlov's row structs.

## Editor shortcuts
| Keys | Action |
|---|---|
| Right-drag / wheel / Home | Pan / zoom / frame selection |
| F2, Ctrl+W | Rename, duplicate |
| Alt+click pin, Ctrl+drag pin | Break links, move links |
| C | Comment box around selection |
| F7, F9, Ctrl+Shift+F9 | Compile, breakpoint, clear breakpoints |
| Ctrl+F, Ctrl+Shift+F, Ctrl+B | Find in Blueprint, in all Blueprints, in Content Browser |

Hold a key and left-click to place a node: **B** Branch, **S** Sequence, **D** Delay, **F** For Each, **A** Get (array), **G** Gate, **M** MultiGate, **N** Do N, **O** Do Once, **P** BeginPlay.

## Reference pages
Base: https://dev.epicgames.com/documentation/unreal-engine/ with `?application_version=5.1`: overview-of-blueprints-visual-scripting-in-unreal-engine, blueprint-communication-usage-in-unreal-engine, event-dispatchers-in-unreal-engine, blueprint-interface-in-unreal-engine, events-in-unreal-engine, blueprint-editor-cheat-sheet-in-unreal-engine, game-mode-and-game-state-in-unreal-engine, data-driven-gameplay-elements-in-unreal-engine.
