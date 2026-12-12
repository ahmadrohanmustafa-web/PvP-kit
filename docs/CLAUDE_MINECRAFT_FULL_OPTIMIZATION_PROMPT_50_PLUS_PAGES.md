# Claude Master Prompt — Full Minecraft Optimization Project
## 50+ page engineering specification

**Repository:** https://github.com/ahmadrohanmustafa-web/PvP-kit
**Purpose:** Instruct Claude to develop a complete Minecraft Java performance optimization mod, not a PvP-kit feature mod.
**Target to verify:** Minecraft Java 26.3, Fabric, Java 25; verify exact compatibility before coding.
**Hardware context:** HP ProBook 450 G3, Intel Core i5-6200U, Intel HD Graphics 520, 16 GB RAM, Windows 10 64-bit.

> This document corrects the previous mistake: it is specifically a Minecraft optimization prompt. The repository name is PvP-kit, so Claude must inspect it and preserve unrelated PvP work. The 57 page-marked chapters below are substantive engineering requirements. Export with page breaks preserved and verify pagination.

## PRIMARY INSTRUCTION TO CLAUDE

Read this entire specification before editing. Audit the repository, Git history, branches, and working tree. Determine whether this repository is actually the Minecraft optimization project or an unrelated PvP project. Do not overwrite existing PvP features or change repository identity without explicit authorization. If it is unrelated, preserve it and add this prompt as documentation only; ask before turning the repository into a different product.

Your goal is a real, buildable Minecraft Java Fabric optimization mod that improves the full client lifecycle and rendering/simulation pipeline while preserving vanilla appearance and mechanics. Do not return only a plan. Implement coherent changes, build, test, profile where possible, inspect the actual JAR, and report evidence.

## NON-NEGOTIABLE REQUIREMENTS

- Cover startup, menus, resources, world entry, chunks, terrain, blocks, block entities, entities, AI, lighting, GPU work, textures, particles, physics, fluids, redstone, simulation, player/camera, memory, threading, audio, GUI, networking, saving, and shutdown.
- Preserve visible blocks, entities, particles, lighting, transparency, animations, world generation, and gameplay mechanics.
- No Sodium or OptiFine dependency; no Sodium-like UI, overlay, or extra optimization button.
- Do not automatically lower render distance, simulation distance, particle quality, or graphics quality.
- Do not change combat, movement, AI, collision, redstone timing, or server-authoritative behavior.
- Prefer Fabric public APIs and events; justify every mixin.
- Measure before and after. Never invent FPS gains or promise 500+ FPS.
- Optimize for the i5-6200U and Intel HD 520; do not assume modern GPU features.
- Do not apply risky Windows, registry, BIOS, driver, launcher, or user-data tweaks.
- Deliver the complete source project as a ZIP. The user will extract it and build the JAR locally with Gradle; do not make a JAR the required handoff. You may run a local Gradle build to validate the project when possible, but the primary deliverable must be the ZIP source project. Report exact tested versions and limitations.

## REQUIRED USER HANDOFF: COMPLETE ZIP SOURCE PROJECT

The user explicitly wants Claude to create a ZIP project and will personally build that project into a JAR. Follow this exact workflow:

1. Finish the implementation in the repository.
2. Ensure the project is a complete, self-contained Gradle/Fabric source project.
3. Create one clearly named ZIP of the project (for example, `Minecraft-Optimization-Mod-Source.zip`).
4. Inspect the ZIP listing and confirm that required files are present and paths are correctly rooted in one project folder.
5. Provide the ZIP artifact or a working repository release/download link, plus a short inventory of its contents.
6. Give the user simple Windows instructions to extract the ZIP, open the extracted project folder in a terminal, and run the included Gradle wrapper: `.\gradlew.bat build` (PowerShell/CMD). The exact command must match the wrapper and build scripts actually included.
7. Explain that the built mod JAR will normally appear under `build\libs\`; tell the user to copy the correct mod JAR into the Minecraft `.minecraft\mods` folder after checking the filename and version.

ZIP contents must include, when applicable:
- Complete `src/main/java` source tree and `src/main/resources` assets/metadata.
- `fabric.mod.json`, mixin configuration, access wideners, and other required mod resources.
- `build.gradle` or `build.gradle.kts`, `settings.gradle`, and `gradle.properties`.
- `gradlew`, `gradlew.bat`, and the complete `gradle/wrapper/` files.
- Tests, documentation, license/notice files, and any required non-secret configuration.
- A README with prerequisites, exact Windows build steps, expected output path, Minecraft/Fabric version compatibility, and troubleshooting.

Do not include:
- A prebuilt JAR as the required deliverable; the user wants to build it.
- `.gradle/`, build caches, IDE metadata, temporary logs, unrelated PvP-kit files, local absolute paths, user worlds, credentials, API keys, or secrets.
- Missing or placeholder source files, empty folders pretending to be implementations, or instructions to rename a ZIP to JAR.

Important terminology: the user is not manually converting an archive by renaming its extension. Gradle compiles the extracted source project and packages the mod into a JAR. If Gradle cannot be run in Claude's environment, state that clearly; still provide the complete ZIP and exact local build steps. Never claim the user's local build succeeded before they run it.

## KNOWN PERFORMANCE CONTEXT

The user previously observed about 100 FPS at render/simulation distance 12 and about 130 FPS at distance 8 in one test. These are historical observations, not a current baseline. The user prefers high, vanilla-like visual quality, VSync off, and a 120 FPS cap in some tests. Re-measure current performance. Do not claim the laptop can guarantee 500 FPS.

## REQUIRED EXECUTION ORDER

1. Audit repository identity and preserve existing work.
2. Verify Minecraft/Fabric/Java/Gradle compatibility.
3. Build untouched project and record baseline.
4. Profile each subsystem separately.
5. Identify bottlenecks with evidence.
6. Implement isolated behavior-preserving optimizations.
7. Build and test after each coherent subsystem.
8. Run visual/gameplay regression checks.
9. Benchmark identical scenes and settings.
10. Inspect JAR and produce an honest report.

## CONTENTS

\newpage

# PAGE 01 — Mission and performance objective

## Scope and detailed requirements

**Mission and performance objective.** Build a full Minecraft Java client optimization mod that improves the complete lifecycle and runtime pipeline. Cover startup, menus, resources, world entry, chunks, terrain, blocks, block entities, entities, AI, lighting, GPU work, textures, particles, physics, fluids, redstone, simulation, player/camera, memory, threading, audio, GUI, networking, saving, and shutdown. Optimize unnecessary work while preserving vanilla behavior and visual quality.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 02 — Repository audit and protection

## Scope and detailed requirements

**Repository audit and protection.** Inspect every file, branch, build script, source folder, resource, mixin, test, CI workflow, README, and recent commit before editing. The repository is named PvP-kit and may be unrelated to Minecraft optimization. Do not overwrite PvP features or change repository identity without explicit authorization. Preserve all existing work and record a baseline build.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 03 — Hardware and test environment

## Scope and detailed requirements

**Hardware and test environment.** Use the known target context: HP ProBook 450 G3, Intel Core i5-6200U, Intel HD Graphics 520, 16 GB RAM, SSD, Windows 10 64-bit, OpenGL 3.3-class graphics. Verify actual runtime details rather than assuming. Keep CPU thread count, memory, GPU features, and thermal headroom realistic for this older laptop.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 04 — Supported versions and dependency verification

## Scope and detailed requirements

**Supported versions and dependency verification.** Verify Minecraft 26.3, Fabric Loader 0.20.1, Java 25, Fabric API, Loom, Gradle, and mappings from the checked-out project and authoritative compatibility metadata. These are known recent values, not permission to assume compatibility. Pin versions and report the exact tested matrix.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 05 — Optimization philosophy and visual contract

## Scope and detailed requirements

**Optimization philosophy and visual contract.** Preserve vanilla appearance and mechanics. Do not depend on Sodium or OptiFine. Do not add a Sodium-like UI, overlay, or optimization button. Do not hide visible blocks/entities, lower render or simulation distance, reduce particles, or degrade graphics by default. Prefer algorithmic, scheduling, caching, and allocation improvements.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 06 — Measurement and baseline methodology

## Scope and detailed requirements

**Measurement and baseline methodology.** Measure cold startup, menu arrival, world join, chunk generation/loading, steady FPS, frame-time percentiles, CPU/GPU use, memory, allocations, save time, and shutdown. Use identical worlds, positions, settings, resource packs, Java runtime, and mod list for comparisons. Distinguish CPU-, GPU-, memory-, disk-, and server-bound costs.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 07 — Startup and initialization pipeline

## Scope and detailed requirements

**Startup and initialization pipeline.** Inspect entrypoints, static initializers, registry setup, mixin startup, config loading, and resource registration. Defer nonessential work safely, avoid repeated scans, and keep startup deterministic. Never move unsafe Minecraft API calls off-thread. Measure startup stages before changing them.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 08 — Main menu and client idle

## Scope and detailed requirements

**Main menu and client idle.** Inspect title-screen and no-world idle work, polling, scheduled tasks, resource refreshes, and callbacks. Remove unnecessary repeated calculations and background wakeups. Ensure no player/world references or busy loops remain while the client is idle.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 09 — Resource and asset loading

## Scope and detailed requirements

**Resource and asset loading.** Audit texture/model/sound/font/language loading, resource reload listeners, JSON parsing, decoding, and duplicate uploads. Cache immutable data only with correct invalidation. Respect resource-pack priority and test repeated reloads for stale references, leaks, and duplicate listeners.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 10 — World entry and dimension transitions

## Scope and detailed requirements

**World entry and dimension transitions.** Profile world join, respawn, dimension change, disconnect, and rejoin. Identify synchronous scans, cache rebuilds, listener registration, and lifecycle duplication. Clear old-world references and avoid rebuilding global caches when incremental invalidation is safe.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 11 — Chunk loading architecture

## Scope and detailed requirements

**Chunk loading architecture.** Inspect chunk request queues, prioritization, loading states, worker scheduling, and render-thread handoff. Bound queues, avoid duplicate requests, and do not starve nearby visible chunks. Do not blindly increase worker threads on a two-core mobile CPU.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 12 — Chunk generation and world generation

## Scope and detailed requirements

**Chunk generation and world generation.** Profile noise sampling, biome queries, feature placement, structure checks, and deterministic worldgen. Optimize repeated calculations only when output remains identical. Do not change seeds, terrain, ores, structures, or biome distribution. Verify same-seed results.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 13 — Chunk data storage and access

## Scope and detailed requirements

**Chunk data storage and access.** Inspect section palettes, block-state reads, biome access, heightmaps, and chunk data conversions. Reduce repeated lookups and temporary collections while respecting chunk lifecycle and thread ownership. Verify save/reload and unload/reload correctness.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 14 — Terrain mesh building

## Scope and detailed requirements

**Terrain mesh building.** Profile block model lookup, neighbor checks, face generation, vertex packing, tinting, and temporary allocations. Reuse immutable model data safely. Preserve all faces that may become visible, custom models, rotations, resource packs, ambient occlusion, transparency, and modded blocks.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 15 — Terrain render scheduling

## Scope and detailed requirements

**Terrain render scheduling.** Inspect when chunk meshes are invalidated, rebuilt, uploaded, and discarded. Coalesce duplicate rebuild requests and avoid rebuilding unchanged sections. Keep block changes responsive and measure queue depth, upload time, rebuild count, and frame-time spikes.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 16 — Occlusion and visibility correctness

## Scope and detailed requirements

**Occlusion and visibility correctness.** Review frustum and occlusion logic for safe reuse of visibility results. Never introduce incorrect culling or hide content that should be visible. Test caves, doorways, glass, leaves, water, tall structures, and rapid camera turns. When uncertain, render rather than hide.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 17 — Block rendering and model lookup

## Scope and detailed requirements

**Block rendering and model lookup.** Optimize repeated block model/state queries and render-layer selection. Cache only with complete keys and correct resource-reload invalidation. Preserve custom block models, tinting, rotations, connected textures, and modded registries.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 18 — Block entities

## Scope and detailed requirements

**Block entities.** Profile block-entity ticking, renderer dispatch, distance checks, model updates, and synchronization. Remove redundant work only when state is unchanged. Never stop required ticking or hide chests, signs, furnaces, beacons, banners, or modded block entities.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 19 — Entity rendering

## Scope and detailed requirements

**Entity rendering.** Inspect entity render dispatch, model setup, animation, textures, name tags, shadows, equipment layers, and interpolation. Reduce redundant setup and allocations without removing entities, item drops, armor, skins, capes, or modded renderers.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 20 — Entity ticking and updates

## Scope and detailed requirements

**Entity ticking and updates.** Profile entity ticking, interpolation, collision, status effects, and client synchronization. Reuse calculations only when valid. Never alter player movement, hitboxes, combat timing, AI, or entity tick frequency to fake performance.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 21 — Mob AI and pathfinding

## Scope and detailed requirements

**Mob AI and pathfinding.** Identify expensive goal evaluation, pathfinding, navigation, target selection, and environment queries. Attribute costs to client or integrated/remote server. Never disable AI or change pathfinding results. A client-only mod cannot optimize a remote server's CPU.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 22 — Lighting engine

## Scope and detailed requirements

**Lighting engine.** Profile block/sky light propagation, relighting, chunk lighting, lightmap updates, and render sampling. Remove duplicate invalidation only if light values remain equivalent. Do not darken caves, remove shadows, or change block light. Test torches, sunlight, water, and transparency.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 23 — GPU and OpenGL workload

## Scope and detailed requirements

**GPU and OpenGL workload.** Measure draw calls, state changes, buffer uploads, texture binds, shader switches, and overdraw. Respect OpenGL 3.3-class hardware and the target Minecraft render architecture. Avoid unsupported extensions, extra framebuffers, blur, post-processing, and expensive shader effects.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 24 — Transparency and render layers

## Scope and detailed requirements

**Transparency and render layers.** Inspect translucent block sorting, water, glass, cutout layers, particles, and depth/blend state. Reduce redundant layer switching only if output remains correct. Preserve water/glass appearance and restore all render state after custom rendering.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 25 — Textures and GPU memory

## Scope and detailed requirements

**Textures and GPU memory.** Audit texture dimensions, duplicate uploads, atlas rebuilds, mipmaps, and reload allocations. Reuse managed resources and release stale resources. Do not downscale user packs, remove animation frames, or alter textures by default.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 26 — Particles

## Scope and detailed requirements

**Particles.** Profile particle creation, ticking, collision, sorting, and rendering. Optimize allocation and batching only if all vanilla particle types remain visible and correct. Do not silently reduce combat, weather, block, potion, or environmental particles.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 27 — Physics and collision

## Scope and detailed requirements

**Physics and collision.** Inspect collision-shape lookup, movement queries, raycasts, fluid contact, and bounding boxes. Cache immutable shapes safely. Do not change movement, fall damage, collision, entity pushing, projectile paths, or block interaction. Test stairs, slabs, fences, water, and modded shapes.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 28 — Fluids and water rendering

## Scope and detailed requirements

**Fluids and water rendering.** Profile fluid state queries, flow updates, rendering, and neighbor checks. Preserve flow, levels, collision, water transparency, and lava behavior. Test still/flowing fluids, waterlogged blocks, bubble columns, and modded fluids.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 29 — Redstone and block updates

## Scope and detailed requirements

**Redstone and block updates.** Determine which redstone costs run client-side versus server-side. Preserve update order, scheduled ticks, neighbor notifications, and signal strength. Do not suppress or delay circuits. Test repeaters, comparators, observers, pistons, and dense builds.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 30 — World simulation and ticking

## Scope and detailed requirements

**World simulation and ticking.** Profile client ticks, integrated-server ticks, scheduled block ticks, entity ticks, random ticks, and simulation distance. Optimize redundant queries, not simulation correctness. Do not change tick rates or distance automatically. Explain remote-server limits.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 31 — Player and camera update

## Scope and detailed requirements

**Player and camera update.** Inspect camera setup, interpolation, view bobbing, hand rendering, and player state queries. Reuse values only when valid. Preserve FOV, sensitivity, camera position, movement, hand animations, and first/third-person behavior.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 32 — Java allocation and garbage collection

## Scope and detailed requirements

**Java allocation and garbage collection.** Profile temporary objects, collections, boxing, lambdas, strings, and allocation hotspots. Reduce avoidable allocation in hot paths. Measure garbage collection and allocation rate; do not apply random JVM flags or huge heaps without evidence.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 33 — Threading and worker scheduling

## Scope and detailed requirements

**Threading and worker scheduling.** Inspect executor pools, queues, priorities, locks, and ownership. Avoid oversubscribing the i5-6200U. Never access world/player objects from unsafe threads or block render/tick threads. Add workers only when profiling proves benefit.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 34 — Audio and sound engine

## Scope and detailed requirements

**Audio and sound engine.** Profile audio only if evidence points to it. Avoid redundant decoding and resource recreation. Preserve positional audio, subtitles, modded sounds, and volume settings; do not mute or reduce quality by default.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 35 — GUI, maps, items, and projectiles

## Scope and detailed requirements

**GUI, maps, items, and projectiles.** Inspect inventory, maps, tooltips, item models, GUI overlays, projectiles, and dropped items. Optimize repeated model lookup and text measurement without removing detail, enchantment glint, tooltips, or visual effects.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 36 — Networking and multiplayer boundaries

## Scope and detailed requirements

**Networking and multiplayer boundaries.** A client mod can optimize client packet handling and presentation only. It cannot reduce remote server tick time or network latency. Never spoof packets, bypass checks, alter combat outcomes, or change protocol behavior. Distinguish server-bound bottlenecks clearly.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 37 — Saving, loading, and shutdown

## Scope and detailed requirements

**Saving, loading, and shutdown.** Profile world serialization, compression, disk I/O, config writes, and cleanup. Avoid redundant synchronous writes but never risk save integrity. Do not alter world formats. Test autosave, save/reopen, unload, and shutdown with tasks pending.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 38 — Configuration and user experience

## Scope and detailed requirements

**Configuration and user experience.** Keep settings minimal. The user explicitly dislikes Sodium-like settings panels, overlays, and optimization buttons. Do not rewrite options.txt or automatically change graphics. Any visual/simulation trade-off must be explicit, reversible, and off by default.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 39 — Fabric events and mixin strategy

## Scope and detailed requirements

**Fabric events and mixin strategy.** Prefer public Fabric APIs and events. Use mixins only when no suitable API exists. Document target method, descriptor, injection point, call count, risk, and fallback. Avoid broad overwrites and fragile ordinals.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 40 — Compatibility with other mods

## Scope and detailed requirements

**Compatibility with other mods.** Check compatibility with renderer mods, shaders, resource packs, entity mods, and worldgen mods. Do not claim universal compatibility. Test clean Fabric first and add optional integrations only when isolated and justified. Never forcibly disable other mods.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 41 — Profiling tools and evidence

## Scope and detailed requirements

**Profiling tools and evidence.** Use spark, JFR, async-profiler where supported, built-in profiler sections, frame-time capture, and GPU tools. If a profiler is unsupported on Windows/JVM, choose an available alternative and state the limitation. Every major claim needs evidence.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 42 — Automated tests and correctness checks

## Scope and detailed requirements

**Automated tests and correctness checks.** Add deterministic tests for pure algorithms, cache invalidation, scheduling, config parsing, and data structures. Add game tests or manual procedures for runtime behavior. Avoid tests that merely assert class existence. Report exact counts and skipped checks.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 43 — Visual regression testing

## Scope and detailed requirements

**Visual regression testing.** Compare identical screenshots/scenes before and after. Check terrain, entities, block entities, particles, lighting, transparency, GUI, and item rendering. Never fabricate screenshots. Document manual visual checks if automation is unavailable.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 44 — Benchmark scenes and repeatability

## Scope and detailed requirements

**Benchmark scenes and repeatability.** Create repeatable scenes: empty plains, dense foliage, caves, villages, entity crowds, block-entity groups, water/glass, particles, redstone, and movement into new chunks. Record every setting and run repeated trials.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 45 — Low-end GPU validation

## Scope and detailed requirements

**Low-end GPU validation.** Validate Intel HD Graphics 520/OpenGL 3.3-class hardware where possible. Avoid compute shaders, unsupported GL features, expensive framebuffers, and excessive draw calls. A modern CI build does not prove old-GPU runtime compatibility.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 46 — Low-core CPU validation

## Scope and detailed requirements

**Low-core CPU validation.** Design scheduling for a two-core/four-thread-class mobile CPU. Avoid busy polling, oversized pools, lock contention, and priority inversion. Test chunk generation and entity-heavy scenes; report thermal/clock limits where observable.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 47 — Memory and disk constraints

## Scope and detailed requirements

**Memory and disk constraints.** Keep memory and disk usage suitable for 16 GB RAM and a modest SSD. Avoid duplicate world data, unbounded caches, huge logs, and unnecessary assets. Never delete worlds, launcher files, mods, packs, or unrelated user data.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 48 — Performance acceptance criteria

## Scope and detailed requirements

**Performance acceptance criteria.** Accept an optimization only when it measurably or logically reduces work, preserves behavior, and introduces no repeatable regression. Separate metrics by subsystem. If a result is within noise, call it inconclusive.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 49 — Build system and dependency hygiene

## Scope and detailed requirements

**Build system and dependency hygiene.** Use the committed Gradle wrapper and compatible pinned dependencies. Verify JDK, Loom, mappings, Fabric API, and loader. Build from a clean checkout. Do not upgrade the toolchain casually or package development-only files.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 50 — Continuous integration

## Scope and detailed requirements

**Continuous integration.** Inspect GitHub Actions and ensure CI builds with the verified JDK, runs tests, and fails on real errors. Do not hide failures or require secrets for normal builds. Publish artifacts only when requested or already supported.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 51 — Documentation and optimization report

## Scope and detailed requirements

**Documentation and optimization report.** Document supported versions, dependencies, installation, configuration, implemented optimizations, known limits, benchmark method, and compatibility. Include before/after data only when actually measured, with hardware and scene details.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 52 — Implementation phases and change control

## Scope and detailed requirements

**Implementation phases and change control.** Implement in phases: audit, baseline, lifecycle, resources, chunks, terrain, block entities/entities, lighting/GPU, simulation/physics, memory/threading, saving, tests, benchmarks, docs, release. Build after each coherent phase. Do not stop at a plan.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 53 — Final artifact and delivery

## Scope and detailed requirements

**Final artifact and delivery.** Create a complete, clean ZIP containing the entire buildable Fabric mod source project. The user—not Claude—will extract the ZIP and run Gradle to produce the JAR. The ZIP must include all required source files, resources, Fabric metadata, Gradle build files, Gradle wrapper scripts, wrapper configuration/JAR, tests, and README/build instructions. Exclude `.gradle/`, build caches, IDE caches, temporary files, secrets, local machine paths, Minecraft worlds, and unrelated repository content. Do not deliver only loose Java files, a patch, or an incomplete archive. Claude may build locally to validate the project, but the required handoff is the ZIP, not a JAR.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 54 — Safety, reversibility, and rollback

## Scope and detailed requirements

**Safety, reversibility, and rollback.** All changes must be reversible through normal mod removal or documented configuration. Do not alter Windows registry, BIOS, drivers, power plans, launcher paths, Java installation, or user worlds. Keep changes scoped to the repository.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 55 — Definition of done

## Scope and detailed requirements

**Definition of done.** Done means exact versions verified, implementation coherent, clean build succeeds, tests pass, JAR inspected, and performance/correctness evidence reported. Compilation alone is not proof of optimization. Mark unverified runtime checks honestly.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 56 — Claude execution contract

## Scope and detailed requirements

**Claude execution contract.** Act as lead Minecraft Fabric performance engineer. Inspect repository identity first. PvP-kit may be unrelated; preserve its features and do not silently convert it. Work directly in the repo only within safe scope, implement, build, test, profile where possible, inspect artifact, and report evidence.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 57 — Release verification and handoff

## Scope and detailed requirements

**Release verification and handoff.** Review the full diff, remove accidental temporary files, verify metadata and README, ensure no secrets or unrelated files were added, and confirm the ZIP contains the complete source for the current commit. Verify the archive can be extracted and that its Gradle wrapper/build instructions are present. If the environment permits, run the wrapper build as a validation step, but the user will build the JAR on their own PC after extracting the ZIP. Report exact commands, results, limitations, and installation instructions.

## Engineering constraints

First identify the exact game classes, Fabric APIs, callbacks, threads, and source files involved. Explain what repeated work is removed or reduced and why the optimization is behavior-preserving. Do not invent APIs or copy old-version code without checking the target mappings and dependencies. Prefer small, isolated changes with explicit cache invalidation and lifecycle ownership. Do not add a large abstraction or dependency without evidence.

## Required tests and proof

Add automated tests for pure logic and a reproducible manual/in-game test for runtime behavior. Record baseline and after measurements when applicable, using the same world, camera, render distance, simulation distance, resource pack, Java runtime, and mod list. State CPU/GPU/memory limits and measurement noise. If the environment cannot launch Minecraft or the target hardware is unavailable, mark that check as pending rather than pretending it passed.

## Completion report for this chapter

List changed files, exact implementation, API/version verification, correctness evidence, performance evidence, regressions checked, and anything still unverified. A class existing or a successful compile does not prove this chapter is complete.
\newpage

# PAGE 58 — Final acceptance checklist and delivery report

## Acceptance checklist

- [ ] Repository identity audited; unrelated PvP-kit files preserved.
- [ ] Exact Minecraft, Fabric Loader, Fabric API, Java, Loom, and Gradle compatibility verified.
- [ ] Baseline build and measurements recorded.
- [ ] Startup, menu idle, resources, world join, dimension changes, disconnect, and shutdown tested.
- [ ] Chunk loading/generation, terrain meshing, visibility, and upload scheduling profiled.
- [ ] Blocks, block entities, entities, AI, lighting, transparency, textures, and particles preserved.
- [ ] Physics, fluids, redstone, world simulation, player/camera, GUI, audio, and networking behavior preserved.
- [ ] Memory, garbage collection, allocation, threading, saving, and disk use inspected.
- [ ] No Sodium/OptiFine dependency or unwanted optimization UI.
- [ ] No automatic graphics-quality reduction or hidden gameplay change.
- [ ] Automated tests pass; manual/visual checks completed or marked pending.
- [ ] Complete source project ZIP is created and its contents are inspected; Gradle build is validated where possible. The user will build the JAR locally.
- [ ] README, supported versions, installation, benchmark method, and known limitations are accurate.

## Required final report

1. Repository audit and whether it was actually an optimization project.
2. Existing work preserved and any repository-structure decisions.
3. Optimizations implemented, grouped by subsystem.
4. For each change: bottleneck, implementation, correctness proof, and measured result.
5. Exact Minecraft, Fabric Loader, Fabric API, Java, Gradle, and Loom versions.
6. Exact build/test commands and results.
7. Before/after benchmark table with hardware, world, settings, and methodology.
8. ZIP filename, size, and download/repository path; list its important contents. Explain how the user extracts it and builds the JAR locally.
9. In-game tests performed and tests not possible.
10. Known issues and remaining bottlenecks.
11. Installation instructions.

The required handoff is a complete source-project ZIP. Do not tell the user to rename `.zip` to `.jar`: a ZIP is not a mod JAR. After extracting the project, the user builds the JAR with the included Gradle wrapper (normally `.gradlew.bat build` in Windows PowerShell or CMD); the resulting mod JAR is normally in `build\libs\`. Explain the exact command and output path for this project's actual Gradle configuration. A successful compile does not prove performance improvement. A high average FPS does not prove smooth frame pacing. If the game was not launched, say so. If the target laptop was not available, say so. If a measured change is within noise, call it inconclusive. Never fabricate FPS, profiler output, screenshots, or test results. Preserve the user's worlds and settings.

# END OF MASTER PROMPT
