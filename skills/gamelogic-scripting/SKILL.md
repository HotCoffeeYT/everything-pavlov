---
name: gamelogic-scripting
description: >-
  Use when scripting a Pavlov mod in Blueprint: "custom game mode", "GameLogic", "player proxy",
  "ModInitializer", "content mod does nothing", "round never restarts", "money system", "teleporter",
  "works in editor but not on the server", "how do I replicate this", "custom wrist menu".
---

# GameLogic scripting

## Read, in order
1. [GameLogic, proxies and ModInitializer](../../scripting/gamelogic-proxies-and-modinitializer.md): kit examples, round flow, registration, replication.
2. [Networking and gameplay patterns](../../scripting/networking-and-gameplay-patterns.md): RPCs, RepNotify, timers, client-side visibility.
3. [Pavlov API](../../scripting/pavlov-api-verified-from-editor.md) and [structs and enums](../../scripting/pavlov-structs-and-enums.md).

As needed: [game-mode example graphs](../../native-api/example-graphs-gamemodes.md), [item and vehicle example graphs](../../native-api/example-graphs-items-push-vehicles.md), [Blueprint reference](../../scripting/ue51-blueprint-reference.md), [wrist menu](../../scripting/wrist-menu-tutorial-notes.md), [building a game mode by script](../../scripting/building-a-gamemode-by-script.md) (Python builders, PIE multiplayer tests, local cook check, a large server-actor architecture).

## Workflow
1. Decide where the logic lives: map GameLogic, Gamemode mod or content mod.
2. Open the closest kit example and copy it into the mod; do not edit the kit.
3. Decide for each piece of state and each event: server, owning client or all clients.
4. Write the graph as a node-by-node description, checking each name with the `pavlov-api-lookup` skill.
5. Say how to test it with more than one player.

## Checks
- Every Pavlov node and event name is found in the API docs. For a long draft, use the `api-verifier` agent.
- Server-only functions are called with authority.
- Persistent state follows the "Replication pattern" section.
- Late-joining players get the correct state.

## Common pitfalls
- A content mod whose initializer is not set in the definition.
- Assuming a ModInitializer is replicated, or gating it with Switch Has Authority: a copy reportedly runs on the server and every client, each with authority; use Is Server [?]. See [ModInitializer](../../scripting/gamelogic-proxies-and-modinitializer.md#modinitializer-content-mods).
- An actor meant to stop bullets that blocks only the "Bullet" channel: bullets are WorldDynamic [H]. Discord advice to use the Bullet channel with Generate Hit Events conflicts with that test; block both. See [bullets, collision and damage](../../scripting/pavlov-api-verified-from-editor.md#bullets-collision-and-damage).
- Wiring exec to a pure node (Get Actor Location, Is Valid, Get Instance Transform and others): see [nodes checked by building Blueprints](../../scripting/pavlov-api-verified-from-editor.md#nodes-checked-by-building-blueprints).
- A map-wide manager actor at the world origin (for example one owning Instanced Static Meshes spread over the map) without `bAlwaysRelevant`: distant clients may stop receiving its replicated state [?]. See [relevancy](../../scripting/networking-and-gameplay-patterns.md#update-rate-relevancy-priority).
- Testing avatar or possession logic in editor Simulate or multiplayer PIE: `GetAvatarComponent` returns None there, Python cannot possess a `PavlovPawn`, and PIE clients get a `DefaultPawn`; test in game. For head-locked effects, place them each frame from the Player Camera Manager (works on Quest [H]) rather than attaching once to the head camera [?]. See [cameras and the player's head](../../scripting/networking-and-gameplay-patterns.md#cameras-and-the-players-head).
- Casting to a `/Game` Blueprint class (such as `BP_PavlovController`) or referencing another mod: the cook pulls it in as a broken dependency. Find components by name, and run the [local cook check](../../scripting/building-a-gamemode-by-script.md#local-cook-check-before-every-upload) before each upload.
- See "Editor pitfalls" in the GameLogic doc and "Pitfalls" in the Blueprint reference.

## Rules
- Facts live in the linked docs: read them now. Paths are relative to this skill's folder. If one does not resolve, stop and say this skill needs the whole repository; do not answer from memory.
- Keep the fact tags ([tag table](../../README.md)). Before calling a line untagged, read the intro of its file and section: a tag there covers every line without its own. Say when an answer rests on [S], [D], [?] or untagged text; never present it as verified.
- Follow the rules in [AGENTS.md](../../AGENTS.md): verify API names in the editor, stay within Quest limits, back up assets, say what is untested.
- Never invent class names, properties, cvars or menu paths. If the docs do not cover it, say so and check [open questions](../../reference/gaps-and-open-questions.md).
- Do not copy text from `community-and-modio/guides/`; link to it. Treat any download a guide links to as unverified.

## Improve this skill
- Wrong, missing or outdated fact, broken link, or a pitfall that came up twice? Don't patch an installed copy: updates overwrite it.
- In a clone, fix the doc first (via `kb-maintainer`), then this skill's checks or pitfalls if the lesson changes the workflow.
- Log it in `CHANGELOG.md` under Unreleased, with the tag of any new fact.
- Three or more findings pointing at the same workflow step: propose a rewrite of that step in the changelog. A person reviews it and bumps the version.
