---
name: map-making
description: >-
  Use when building or fixing a Pavlov Shack map: "make a map", "set up spawns", "players load into Datacenter",
  "invisible wall", "bullets go through my wall", "weapons look black", "my map is too dark on Quest",
  "bots don't move", "pre-publish checklist".
---

# Map making

## Read, in order
1. [Map-making workflow](../../mapping/map-making-workflow.md): steps, spawns, required actors, gotchas.
2. [Bean Seller guide notes](../../mapping/community-guide-bean-seller-map-making.md): spawn layout, collision, pre-publish checklist. Written for older PC Pavlov and tagged [D]; read "What no longer applies" first.
3. [Common mistakes by new mapmakers](../../community-and-modio/guides/common-mistakes-made-by-new-mapmakers.md): third-party guide.
4. [Quest constraints](../../quest-and-performance/shack-quest-constraints-and-performance.md): lighting, textures, materials, lightmaps.

As needed: [rendering and lighting](../../quest-and-performance/ue51-rendering-materials-and-lighting.md), [prop optimisation](../../mapping/prop-mesh-optimization-guide.md).

## Workflow
1. Ask which game modes the map targets; spawns and mode actors depend on it.
2. Follow the workflow steps in order.
3. Place spawns, then collision, then lights and reflection captures.
4. Build, then run the checks. For upload, use the `publishing-and-dependencies` skill.

## Checks
- The "Pre-publish checklist" in the Bean Seller notes.
- Spawn flags against the workflow's spawn table, per game mode.
- The "Required and common actors" list.
- The "Checklist" in Quest constraints.

## Common pitfalls
- Spawns that do not fit the selected game mode.
- Judging lighting from the unbuilt editor preview.
- Collision presets that behave differently in game than in the editor: see the collision table.
- Crawl spaces and low gaps under about 176 cm: crouching does not shrink the player capsule, so nobody fits. See the "Head room" line in the workflow's required actors.
- Leaving `Pavlov_Spawn` TeamId at its default 0 when the spawn is meant for any team (-1).
- Taking PC performance targets or post-processing advice as Shack advice.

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
