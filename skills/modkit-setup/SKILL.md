---
name: modkit-setup
description: >-
  Use when setting up the Pavlov Modkit or starting a new Pavlov Shack mod: "which Modkit branch do I need",
  "install the modkit", "which Unreal version", "create a new mod", "what is the UGC folder",
  "where does the definition asset go", "map vs gamemode vs content mod", "port my 4.21 mod".
---

# Modkit setup

## Read, in order
1. [Environment setup](../../getting-started/environment-setup.md): accounts, engine, Modkit branch, mod.io login, upgrading old content.
2. [Architecture and concepts](../../getting-started/architecture-and-concepts.md): variants, mod types, `UGC<id>` folders, the `definition` asset.
3. [Mods, dependencies and servers](../../getting-started/mods-dependencies-and-servers.md): creating each mod type, sharing assets.

## Workflow
1. Ask the target (Shack, PC or both) and what the user is making.
2. Pick the branch and engine version from the variants table.
3. Pick the mod type from the mod types table before creating anything.
4. Walk through the setup steps, then mod creation and the definition.
5. For an existing UE 4.21 project, use the upgrade steps instead.

## Checks
- Branch and engine version match the variants table.
- Folder layout matches the "Folder layout" section.
- Definition name, class, location and fields match the architecture doc.

## Common pitfalls
- Sending Shack modders to the `Pavlov-Shack` branch, as older videos do. See [Modkit](../../getting-started/environment-setup.md#modkit) for the branch to use.
- Following UE 4.21 or Steam Workshop instructions. Check which era a source is from.
- Putting assets outside the mod folder.
- Choosing a mod type that cannot do the job.
- Setup or cook failures: see [troubleshooting](../../troubleshooting/troubleshooting.md).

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
