# PvP-kit — Claude Master Development Prompt
## Complete 52-page engineering specification
**Repository:** ahmadrohanmustafa-web/PvP-kit  
**Target:** Minecraft Java 26.3 · Fabric · client-side PvP HUD and quality-of-life system  
**Document purpose:** Give Claude one complete, repository-aware instruction set to inspect, implement, test, document, and build the actual mod.

> **Important page note:** This Markdown document uses explicit page-break markers so it can be printed/exported as a paginated document. Each numbered page is a substantive engineering chapter, not a blank spacer. Do not remove page breaks when exporting. The prompt itself is the instruction to Claude; it is not a claim that the features are already implemented.

---

## How Claude must use this document

Read this entire document before changing code. Treat it as the project's specification and execution contract. Work directly in the checked-out repository. Do not ask the user to manually create files or paste code. Inspect first, preserve existing work, implement the complete coherent feature set, run the build and tests, inspect the JAR, and report exactly what was verified.

The repository currently appears to contain only a minimal README. Confirm this from the live checkout rather than relying on this note. Do not assume the repository has no hidden branches or uncommitted changes. Do not invent source code, game APIs, version compatibility, screenshots, performance numbers, or test results.

### Product vision

Build a polished Fabric client mod that improves competitive PvP awareness while preserving Minecraft's normal appearance and combat rules. The primary visual feature is a precise, compact, entity-aware crosshair. Secondary features include a small combat information strip near the hotbar for held sword/item, shield, and totem awareness; restrained hit feedback where reliable; optional animations and reduced-animation mode; and a user-controlled brightness feature. Preserve the vanilla HUD, including the hunger bar. Keep the mod lightweight and compatible with ordinary single-player and multiplayer play.

### Hard boundaries

- Do not implement cheats: no reach changes, aim assistance, autoclicking, packet spoofing, inventory automation, wall visibility, x-ray, anti-cheat bypass, or hidden server-data extraction.
- Do not change attack damage, cooldowns, knockback, hit registration, movement, or server-authoritative mechanics.
- Do not hide or replace vanilla HUD elements by default.
- Do not add a large dashboard, oversized HUD, permanent overlay, or unnecessary settings interface.
- Do not make network requests, collect telemetry, or store personal/server data.
- Do not claim compatibility or performance gains without evidence.
- Preserve existing repository identity, working code, and user changes.
- Prefer public Fabric APIs; justify every mixin.
- Build a real distributable JAR and provide exact verification results.

### Expected working style

Make engineering decisions independently when the specification is clear. Work in small internal milestones, but do not stop after a plan or ask the user to approve every file. Build after meaningful changes. If a real blocker appears, explain it with evidence and continue with independent work where safe. The final response must distinguish verified behavior from expected behavior.

---

## Contents

1. Project mission and non-negotiable outcome
2. Repository audit and baseline
3. Supported platform and version matrix
4. Architecture and feature boundaries
5. Competitive design principles
6. HUD layout system
7. HUD rendering lifecycle
8. Crosshair foundation
9. Entity-aware crosshair state
10. Hit confirmation and feedback
11. Target information model
12. Held sword awareness
13. Shield awareness
14. Totem awareness
15. Combined combat item strip
16. Food, hunger, and recovery information
17. Brightness control
18. Animation system
19. Reduced-animation mode
20. Keybind design
21. Configuration model
22. Settings UX and Mod Menu compatibility
23. Resource and texture strategy
24. Color, contrast, and accessibility
25. Performance budget and design
26. Tick and update scheduling
27. Memory and object lifecycle
28. Threading and thread safety
29. Mixin policy and compatibility
30. Multiplayer behavior and server authority
31. Single-player and integrated server
32. Compatibility with other HUD mods
33. Vanilla HUD preservation
34. Screen and gameplay state handling
35. Localization and text quality
36. Item and entity extensibility
37. Robustness against unusual game states
38. Logging and diagnostics
39. Automated tests
40. Manual gameplay test matrix
41. Benchmark methodology
42. Target hardware validation
43. Graphics API and render-state correctness
44. Security, privacy, and fair-play boundaries
45. Build system and dependency hygiene
46. Continuous integration
47. Artifact naming and release packaging
48. Documentation and user guide
49. Code quality and maintainability
50. Failure handling and graceful degradation
51. Regression prevention
52. Implementation order and risk control
53. Definition of done
54. Claude execution contract
55. Final review and handoff

---

\newpage

# PAGE 01 — Project mission and non-negotiable outcome

## Objective and requirements

Deliver a polished Minecraft Java client-side PvP utility mod, not a mock-up, concept document, or settings-only shell. The finished product must make competitive information easier to read without covering the world, changing combat rules, or making the game look unlike vanilla. Treat the repository as the source of truth: inspect every file and commit history before editing, identify what already works, preserve useful work, and document every change. The mod must launch on the exact target game and loader versions after verification.

## Engineering direction

Define measurable success: correct targeting feedback, readable compact HUD, reliable item awareness, responsive controls, stable rendering, low overhead, and clean behavior in both integrated single-player and multiplayer. Never claim a feature works because a class exists; prove it in-game or through a meaningful automated test. If a requested feature cannot be implemented safely with available APIs, explain the limitation and provide the closest honest alternative.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 02 — Repository audit and baseline

## Objective and requirements

Inventory the complete repository: Gradle wrapper, build scripts, settings, properties, Java sources, resources, mixin configuration, Fabric metadata, access wideners, assets, tests, CI workflows, license, and README. Read files before replacing them. Identify package names, mod ID, current entrypoints, client initializer, key mappings, HUD callbacks, mixins, dependencies, and existing feature implementations. Record the current Git branch and working-tree state when available.

## Engineering direction

Run the existing build and tests before making changes. Capture the exact command, exit status, warnings, and generated artifacts. If the baseline fails, classify each failure as pre-existing, environment-related, or introduced by the work. Do not erase a useful baseline failure by silently changing unrelated project configuration. Create a concise audit report inside the repository.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 03 — Supported platform and version matrix

## Objective and requirements

Target Minecraft Java 26.3 and Fabric. Verify the exact Fabric Loader, Fabric API, mappings, Loom, Gradle, and Java versions from current project files and authoritative compatibility metadata. Do not assume a version is compatible merely because its number looks recent. Keep the implementation client-side unless a feature demonstrably requires server code; never require server installation for ordinary HUD information.

## Engineering direction

Support integrated single-player and multiplayer servers without assuming server-specific plugins. Detect unavailable client/server information gracefully. Maintain clear dependency declarations and avoid adding large libraries for tiny features. State the tested matrix in documentation, including exact versions and any known limitations. If the requested game version cannot be built in the available environment, stop and report the precise blocker rather than silently targeting a different version.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 04 — Architecture and feature boundaries

## Objective and requirements

Organize the mod into small, understandable modules with explicit responsibilities: lifecycle, configuration, input, HUD layout, crosshair state, target inspection, item awareness, visual effects, brightness behavior, compatibility, and diagnostics. Keep rendering separate from game-state collection. Avoid one giant client initializer and avoid global mutable state shared by unrelated features.

## Engineering direction

Define interfaces or small data models for information passed between modules. Make ownership and lifecycle clear: initialize once, register callbacks once, release resources when needed, and avoid duplicate registration after reloads. Prefer stable Fabric events over mixins. Use mixins only where no suitable public API exists, and document the exact reason, target method, injection point, expected invocation count, and failure behavior.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 05 — Competitive design principles

## Objective and requirements

Design for fast reading during combat. The crosshair remains the primary focus and stays centered, compact, and visually precise. Secondary information belongs in a restrained area near the hotbar or another deliberate low-obstruction location. The world view must remain the main visual surface; do not build a giant dashboard, oversized panels, or a second inventory screen.

## Engineering direction

Use a clear hierarchy: immediate target feedback first, held-item and defensive-item awareness second, optional detail last. Use consistent spacing, restrained colors, legible text, and predictable alignment. Every visual element must answer a real PvP question. Remove decoration that does not improve recognition. Provide sensible defaults that look intentional immediately after installation without requiring configuration.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 06 — HUD layout system

## Objective and requirements

Create a reusable layout model that defines anchors, offsets, scale, alignment, safe margins, and visibility conditions. Keep the HUD compact and close to the hotbar without overlapping vanilla health, armor, hunger, experience, status effects, subtitles, chat, or other common overlays. Respect screen resizing, GUI scale, ultrawide aspect ratios, and small window sizes.

## Engineering direction

Use measured text and icon dimensions rather than guessed pixel positions. Clamp or reflow elements when available space is limited. Avoid drawing outside the screen or relying on a single resolution. Keep the default layout conservative. Add debug visualization only behind a developer-only diagnostic option, never as a permanent overlay. Validate the layout at multiple GUI scales and window sizes.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 07 — HUD rendering lifecycle

## Objective and requirements

Use the correct Fabric HUD rendering callback for the target version and follow its documented drawing context and render-state rules. Separate preparation of display data from drawing. Do not perform expensive entity scans, inventory searches, texture loading, or configuration disk access in the render callback.

## Engineering direction

Render only when the player and world are available and the relevant screen state permits it. Avoid drawing over title screens, loading screens, chat-heavy contexts, or menus unless explicitly intended. Handle pause screens and death screens cleanly. Ensure render state is restored after drawing so vanilla HUD and other mods are unaffected. Test for duplicate rendering, flicker, stale data, and crashes during world transitions.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 08 — Crosshair foundation

## Objective and requirements

Preserve a precise center point and avoid changing the crosshair position based on target distance or screen dimensions. Implement a compact style that remains visible against bright, dark, and visually busy scenes. Maintain clear separation between the central aim marker and any optional target feedback around it.

## Engineering direction

Do not replace the crosshair with a large reticle or an animated object that distracts from aiming. Use consistent line thickness and a small number of visual states. Provide a vanilla-like default and a way to disable custom crosshair rendering. Verify exact center alignment at odd and even framebuffer dimensions and across GUI scales.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 09 — Entity-aware crosshair state

## Objective and requirements

Detect the entity the player is actually targeting using the game's legitimate client targeting result, not a separate broad scan that may disagree with the crosshair. Distinguish no target, valid living target, non-living entity, friendly or team information when legitimately available, and unavailable/unknown state. Never infer team membership when the server has not exposed it.

## Engineering direction

Update target state at an appropriate tick or targeting event, then let rendering read a cached immutable snapshot. Avoid recalculating raycasts repeatedly during every render pass. Use clear, subtle state changes such as a restrained color or small indicator. Ensure the indicator does not imply that an attack will hit, that a target is vulnerable, or that damage is guaranteed.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 10 — Hit confirmation and feedback

## Objective and requirements

If implementing hit confirmation, use trustworthy client events or observable game-state transitions. Clearly distinguish a confirmed hit signal from merely looking at an entity, swinging, clicking, or receiving an uncertain prediction. Avoid false positives from particles, knockback, damage animations, or unrelated entities.

## Engineering direction

Keep confirmation short and visually subtle. Do not create a screen flash, camera shake, loud sound, or large notification by default. Make feedback optional and configurable. Test with player targets in single-player and multiplayer, including delayed server responses, invulnerability frames, missed attacks, blocked attacks, and cases where the client cannot know the authoritative result.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 11 — Target information model

## Objective and requirements

Create a small target snapshot containing only information the client can legitimately access and display: entity identity/type, distance if available, health only when exposed through normal client data, and safe targeting state. Avoid collecting or displaying hidden server information, private player data, or information obtained through exploits.

## Engineering direction

Handle entity despawn, dimension changes, world unload, target switching, spectator mode, and stale references. Never retain an entity object longer than necessary when a stable identifier or short-lived snapshot is sufficient. If a value is unknown, display nothing or a neutral unknown state rather than inventing a value. Keep privacy and server rules in mind.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 12 — Held sword awareness

## Objective and requirements

Show the currently held item accurately and compactly. If the item is a sword, identify its item type and relevant visible properties using normal client inventory/item APIs. Avoid duplicating the full vanilla hotbar or creating a second inventory. Keep the icon recognizable at small size and preserve item durability indicators where appropriate.

## Engineering direction

Update only when the selected slot or stack changes. Do not scan the entire inventory every frame. Support renamed items, enchantment glint, custom resource-pack models, modded swords, empty hands, and unusual item stacks. If an item cannot be represented safely, fall back to its normal item icon and name rather than crashing.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 13 — Shield awareness

## Objective and requirements

Display shield availability and state only from reliable client-visible information: whether a shield is present in the relevant hand or inventory slot, whether it is actively being used, and whether the item is on cooldown if that state is exposed. Do not claim the shield is blocking when the player is not actually using it.

## Engineering direction

Keep the indicator small and unambiguous. Differentiate absent, available, active-use, and unavailable states without relying on color alone. Respect offhand use and custom shield items where possible. Verify behavior while switching hands, changing slots, using another item, taking damage, and opening menus.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 14 — Totem awareness

## Objective and requirements

Show whether a totem is equipped in the offhand or otherwise available only if the UI clearly communicates the difference. Never imply that a totem in an arbitrary inventory slot will automatically save the player. Use the actual item stack and slot location as the source of truth.

## Engineering direction

Provide an unmistakable compact icon and optional count only when the count is meaningful and easy to understand. Handle empty offhand, multiple totems in inventory, stack changes, item replacement, and death/world transitions. Do not move items or automate inventory actions as part of an awareness indicator.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 15 — Combined combat item strip

## Objective and requirements

Combine sword, shield, and totem information into one compact, consistently aligned strip. The display should communicate held weapon and defensive availability at a glance without becoming a large status panel. Establish clear spacing and priority so the most immediately relevant state is easiest to recognize.

## Engineering direction

Do not show empty decorative slots unless the user has enabled them. Avoid duplicate icons for the same stack. Support left-handed/offhand configurations and changing selected hotbar slots. When the screen is narrow, hide lower-priority labels before allowing the strip to overlap vanilla HUD elements. Test with resource packs and high GUI scale.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 16 — Food, hunger, and recovery information

## Objective and requirements

If the repository's existing advanced food HUD work is present, preserve and audit it rather than replacing it. Any optional food information must complement the vanilla hunger bar, not obscure or replace it. Explain the meaning of hunger, saturation, food value, and recovery preview accurately, and distinguish known values from estimates.

## Engineering direction

Warnings must be factual, restrained, and based on actual game state. Do not promise exact recovery timing when server latency, damage, effects, or game rules can change the result. Avoid constant flashing or unnecessary alerts. Provide a way to disable optional food details while leaving the vanilla HUD untouched.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 17 — Brightness control

## Objective and requirements

Implement a reliable user-controlled brightness feature only through supported client settings or a carefully documented compatibility approach. Preserve the user's original brightness value and restore it when the feature is disabled or the client exits. Avoid permanently rewriting options on every tick.

## Engineering direction

Use a clear keybind with conflict detection and configurable behavior. If the target game version exposes a safe brightness setting, use it rather than shader manipulation. Do not force gamma values beyond supported limits or claim that brightness reveals information that is normally hidden by server rules. Test toggling, world switching, crashes/restarts, and manual changes to the vanilla brightness setting.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 18 — Animation system

## Objective and requirements

Use short, restrained transitions for state changes such as target acquisition, item availability, and hit confirmation. Animation should clarify a change, not delay information or pull attention away from aiming. Prefer simple interpolation with bounded durations and predictable results.

## Engineering direction

Do not allocate animation objects every frame. Store minimal animation state and update it at a controlled cadence. Clamp elapsed time after pauses or lag spikes. Provide reduced-animation mode and respect accessibility preferences. Verify no visual jitter at low FPS, high FPS, pause/resume, and screen resize.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 19 — Reduced-animation mode

## Objective and requirements

Provide a simple reduced-animation option that minimizes or disables nonessential transitions while preserving essential state changes. The option should not change combat logic, item detection, or targeting accuracy. Make it accessible through a clear keybind or configuration entry without creating a large settings interface.

## Engineering direction

Ensure reduced mode actually removes unnecessary animation work rather than merely hiding the visual result while continuing expensive calculations. Test toggling during combat and persist the user's choice. Avoid rapid flicker or color-only communication in either mode.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 20 — Keybind design

## Objective and requirements

Register keybinds through the Fabric-supported keybinding API. Use intuitive defaults only when they do not conflict with common Minecraft controls. At minimum, document brightness toggle and reduced-animation toggle if those features exist. Provide a clear list of default keys and how users can change them in Controls.

## Engineering direction

Do not poll raw keyboard state from the render loop. Do not intercept chat typing or menu navigation. Handle key repeat, focus changes, screens, and key conflicts. A keybind must trigger one predictable action and must not silently perform inventory movement, attacks, or other gameplay actions.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 21 — Configuration model

## Objective and requirements

Use a small typed configuration model with safe defaults, validation, and versioning. Include only settings that meaningfully affect the mod: HUD visibility/scale/position if needed, crosshair style or target feedback, optional item indicators, brightness behavior, hit feedback, and reduced animations. Do not add dozens of cosmetic toggles without a clear use case.

## Engineering direction

Load configuration outside hot render paths and cache it. Handle missing, malformed, outdated, or partially edited config files by applying defaults safely and preserving a recoverable copy when appropriate. Write changes atomically where possible. Do not store credentials, server secrets, player identifiers, or unnecessary personal information.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 22 — Settings UX and Mod Menu compatibility

## Objective and requirements

If Mod Menu is present or useful, integrate a small settings screen using the compatible API. If not present, do not add a hard dependency solely for a settings page. The UI must be compact, understandable, and consistent with Minecraft's visual language.

## Engineering direction

Settings controls must reflect real implemented behavior. Do not show disabled or fake controls. Provide concise descriptions, reset-to-default behavior, and clear labels. Avoid oversized panels, permanent overlays, extra optimization buttons, or a settings screen that is required just to make the mod usable.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 23 — Resource and texture strategy

## Objective and requirements

Prefer vanilla item sprites and existing game textures wherever possible. If custom textures are necessary, keep them small, crisp, and included in the correct resource namespace. Support resource-pack replacement and avoid hard-coded assumptions about texture atlas locations that may change between versions.

## Engineering direction

Do not load textures from remote URLs. Avoid huge atlases or duplicated copies of vanilla assets. Validate resource paths, JSON metadata, namespaces, and missing-texture fallback. Test with default resources and at least one resource pack that changes item appearance.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 24 — Color, contrast, and accessibility

## Objective and requirements

Use a restrained palette with sufficient contrast across common backgrounds. Do not communicate critical state through color alone; pair color with shape, icon, or position changes. Avoid rapidly flashing elements, intense full-screen effects, and tiny text that becomes unreadable at normal GUI scales.

## Engineering direction

Consider color-vision differences, brightness variation, and reduced motion. Keep the central crosshair visually distinct. Test in daylight, caves, Nether-like scenes, water, and visually busy resource packs. Provide a neutral fallback when custom colors cannot be displayed reliably.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 25 — Performance budget and design

## Objective and requirements

The mod must have a small, predictable performance footprint. Avoid per-frame world scans, repeated raycasts, stream pipelines in hot loops, unnecessary object creation, synchronized disk I/O, and large temporary collections. Cache values that change infrequently and invalidate them on the correct events.

## Engineering direction

Measure rather than guess. Establish baseline and mod-enabled measurements using the same world, camera position, render distance, GUI scale, and scene. Track CPU time, allocation rate, frame pacing, and any tick impact. Do not promise a fixed FPS gain: a HUD mod should primarily avoid measurable regression.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 26 — Tick and update scheduling

## Objective and requirements

Separate update frequencies by need. Input state and target snapshots should update at appropriate client tick/event boundaries; inventory indicators should react to inventory or slot changes; animations may use a lightweight elapsed-time update; drawing should only render cached state.

## Engineering direction

Avoid registering multiple redundant tick callbacks. Handle paused integrated single-player correctly and do not assume wall-clock time equals game tick time. Avoid stale information after world transitions. Add small unit tests for update logic that can run without a full Minecraft client.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 27 — Memory and object lifecycle

## Objective and requirements

Avoid memory leaks from retaining worlds, players, entities, screens, render contexts, or resource managers after they are no longer valid. Clear references on disconnect, world unload, resource reload, and client shutdown. Do not create unbounded history lists for hit feedback or target changes.

## Engineering direction

Reuse small immutable data objects where appropriate, but do not introduce complicated object pools without evidence. Monitor allocations during sustained gameplay and repeated world joins. Test resource reloads and reconnect cycles. Keep caches bounded and define clear invalidation rules.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 28 — Threading and thread safety

## Objective and requirements

Respect Minecraft's client thread rules. Read or modify world/player/inventory state only from supported contexts. Do not move game object access to background threads unless the API explicitly allows it. Background work, if any, should be limited to independent tasks such as parsing configuration or preparing non-game data.

## Engineering direction

Avoid blocking the render thread on futures, locks, file I/O, or network operations. If asynchronous work is introduced, define cancellation, error handling, and safe handoff to the client thread. Keep this project simple: do not add threads unless a measured need exists.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 29 — Mixin policy and compatibility

## Objective and requirements

Prefer public Fabric APIs and events. Use mixins only for a specific missing hook, and keep each mixin narrow. Document target class, method descriptor, injection point, expected behavior, compatibility risk, and fallback. Use required/optional settings appropriately and avoid brittle ordinal-based injections unless justified.

## Engineering direction

Do not overwrite entire vanilla methods when a small injection can achieve the goal. Do not change attack reach, cooldowns, knockback, damage, hit registration, or server-authoritative combat. Test with mixin application diagnostics and fail clearly if a required injection cannot apply.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 30 — Multiplayer behavior and server authority

## Objective and requirements

Treat the server as authoritative for combat outcomes, health, cooldowns, inventory synchronization, and team information. The client mod may display information already replicated to the client, but must not spoof packets, bypass checks, automate attacks, or provide hidden server data.

## Engineering direction

Do not require server installation for ordinary visual features. Handle latency, packet delay, server corrections, and unavailable metadata gracefully. Never show a speculative result as confirmed. Verify the mod behaves on a normal multiplayer server and does not send custom packets unless a documented feature absolutely requires them.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 31 — Single-player and integrated server

## Objective and requirements

Support local worlds and integrated-server lifecycle. Avoid assuming a remote connection exists. Ensure HUD data works when the player is in a local world and remains correct when pausing, opening menus, changing dimensions, or reloading resources.

## Engineering direction

Do not accidentally register server-side components for a client-only feature. Keep client-only classes out of common entrypoints that may load on a dedicated server. Test creating a world, entering it, leaving it, and creating another world in the same client session.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 32 — Compatibility with other HUD mods

## Objective and requirements

Avoid claiming universal compatibility. Identify common collision risks: HUD callbacks, crosshair replacement, item overlays, shader packs, resource packs, accessibility mods, and other client rendering modifications. Use APIs and layout margins that minimize conflicts.

## Engineering direction

Do not forcibly disable another mod's HUD. Provide clear troubleshooting notes and optional visibility controls. Test with a clean Fabric profile first, then a modest compatibility profile if dependencies are available. Record exact tested combinations and avoid unsupported blanket claims.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 33 — Vanilla HUD preservation

## Objective and requirements

The vanilla health, armor, hunger, experience, hotbar, status effects, crosshair behavior where applicable, and item rendering must remain intact unless a specific optional feature explicitly replaces a narrowly defined element. The default experience should be additive, not destructive.

## Engineering direction

Never hide the vanilla hunger bar to make room for custom food details. Never cover health or armor with decorative panels. Check overlay ordering and safe zones. Test with potion effects, mount health, boss bars, subtitles, chat, scoreboard, and action bar messages.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 34 — Screen and gameplay state handling

## Objective and requirements

Define expected behavior for title screen, world loading, normal gameplay, inventory, chat, pause menu, death screen, spectator mode, sleeping, riding, and disconnect. Each state should have an intentional visibility and input policy.

## Engineering direction

Do not draw stale player data when no player exists. Do not trigger keybind actions while typing in chat or editing text. Avoid unexpected toggles in menus. Write a state-transition test plan and manually verify the important transitions in a real client.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 35 — Localization and text quality

## Objective and requirements

Use translation keys for user-facing text and provide a complete English language file. Keep labels concise and avoid ambiguous abbreviations. If only English is implemented, structure resources so other translations can be added without changing Java logic.

## Engineering direction

Do not concatenate translated fragments in a way that breaks grammar. Avoid hard-coded text in render code. Check spelling, capitalization, punctuation, and consistency across settings, tooltips, keybind names, and documentation.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 36 — Item and entity extensibility

## Objective and requirements

Use item/entity tags or public registries where appropriate rather than assuming only vanilla item classes exist. A modded sword should still be recognized as a sword when its registry or tags indicate that category; unknown items must still render safely.

## Engineering direction

Avoid hard-coded exhaustive lists of every modded item. Keep optional integrations isolated and avoid requiring other mods. Test empty hands, tools, modded-looking stacks, custom names, enchanted items, and entity types outside the vanilla set.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 37 — Robustness against unusual game states

## Objective and requirements

Handle null or unavailable player/world state, dimension changes, respawns, disconnects, death, spectator mode, inventory updates, resource reloads, and rapid screen transitions. Use defensive checks where game lifecycle requires them, not as a substitute for understanding the lifecycle.

## Engineering direction

Never catch and silently ignore every exception. Catch only expected failures, log useful context once, and preserve vanilla gameplay. Avoid log spam every tick. Add regression tests for the most failure-prone transitions and include a reproducible bug-report template.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 38 — Logging and diagnostics

## Objective and requirements

Use the project's logging conventions and keep normal startup logs concise. Log configuration recovery, important compatibility warnings, and genuine errors with enough context to diagnose them. Do not log every frame, every target change, or every inventory scan.

## Engineering direction

Provide a developer-only diagnostic mode if necessary, disabled by default. It may expose state transitions and timing measurements without changing gameplay. Avoid logging personal chat, server addresses, account details, or unnecessary player information. Confirm logs remain readable during a normal launch.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 39 — Automated tests

## Objective and requirements

Add unit tests for pure logic such as configuration validation, layout calculations, state transitions, item classification, animation interpolation, and formatting. Use the test framework already configured where possible. Do not create tests that merely assert a method exists or that a constant equals itself.

## Engineering direction

For behavior requiring Minecraft runtime, document a manual test procedure with exact steps and expected results. Ensure test commands run in CI. Keep tests deterministic and independent of network access. Report test count and failures honestly.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 40 — Manual gameplay test matrix

## Objective and requirements

Test a fresh client launch, world creation, world join, normal movement, target acquisition, target loss, item switching, shield use, totem slot changes, brightness toggling, animation mode, GUI scale changes, resource reload, disconnect, and client exit. Repeat critical checks in multiplayer.

## Engineering direction

Include edge cases: no player, no world, empty hand, empty offhand, target behind a block, non-living target, target despawn, high latency, low FPS, small window, high GUI scale, and resource-pack changes. Record actual results, not assumptions. Any failure that affects vanilla HUD or crashes the client is release-blocking.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 41 — Benchmark methodology

## Objective and requirements

Create repeatable benchmark scenes and record a baseline before enabling the mod. Use the same hardware, Java runtime, game version, render distance, simulation distance, GUI scale, FPS cap, camera position, and entity count for comparison. Distinguish cold start, world load, steady gameplay, and scene changes.

## Engineering direction

Track average FPS and frame-time percentiles where reliable, but prioritize frame pacing and regressions. Measure CPU/GPU load and allocations when tooling is available. Do not compare unrelated worlds or different settings. Include measurement limitations and do not claim optimization gains without data.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 42 — Target hardware validation

## Objective and requirements

Keep the target user's modest laptop hardware in mind: HP ProBook 450 G3, Intel Core i5-6200U, Intel HD Graphics 520, 16 GB RAM, Windows 10 64-bit. The mod must not assume a discrete GPU, modern OpenGL extensions, or abundant CPU headroom.

## Engineering direction

Test with the supported runtime and graphics path available in the environment. Avoid expensive shader effects, blur, framebuffer copies, high-resolution textures, or complex geometry for simple HUD elements. A feature that looks attractive but creates noticeable stutter on this hardware must be simplified or made optional.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 43 — Graphics API and render-state correctness

## Objective and requirements

Follow the rendering API and state model used by the exact Minecraft version. Use supported matrix, vertex, text, and render-layer abstractions. Do not copy old rendering code from a different version without checking API changes.

## Engineering direction

Restore blend, depth, shader, texture, scissor, and other render state as required by the API. Avoid direct OpenGL calls unless the version's supported architecture requires them and the implementation is justified. Test with shader/resource reloads and other mods that render HUD elements.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 44 — Security, privacy, and fair-play boundaries

## Objective and requirements

This is a client-side quality-of-life PvP HUD, not a cheat client. Do not add reach extension, aim assistance, autoclicking, packet manipulation, inventory automation, hidden entity tracking, wall visibility, x-ray, anti-cheat bypass, or server-data extraction.

## Engineering direction

Only display information available through normal client gameplay state. Keep the feature set transparent and explain exactly what each indicator means. Do not upload telemetry or collect player data. Ensure the mod does not send unexpected network traffic. If a requested feature would cross these boundaries, omit it and explain why.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 45 — Build system and dependency hygiene

## Objective and requirements

Keep Gradle configuration minimal and reproducible. Use the wrapper committed in the repository. Pin compatible dependency versions and avoid dynamic versions such as latest or wildcard ranges. Do not casually upgrade Loom, Gradle, mappings, or Java to fix an unrelated source issue.

## Engineering direction

Ensure the mod metadata, entrypoints, environment declarations, dependency constraints, mixin config, and resource paths agree. Remove unused dependencies only after verifying no feature relies on them. Build from a clean checkout and document required JDK and commands.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 46 — Continuous integration

## Objective and requirements

Inspect existing GitHub Actions before changing them. Ensure CI checks out the repository, configures the intended JDK, uses the Gradle wrapper, runs tests, and builds the mod. Cache Gradle safely without masking dependency failures. Do not add secrets or require private credentials for a normal build.

## Engineering direction

Publish or expose the built artifact only if the repository workflow already supports it or the user explicitly requests release automation. CI must fail on compilation/test failures. Keep logs useful and avoid workflows that silently skip important tasks.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 47 — Artifact naming and release packaging

## Objective and requirements

Generate the real distributable Fabric mod JAR from the successful Gradle build. Confirm its filename, size, metadata, and contents. Check that it includes required resources and metadata and does not accidentally bundle development-only files or duplicate classes.

## Engineering direction

Do not rename the mod ID or display name without checking the existing project identity. Keep the artifact separate from sources and reports. If a release is created, include supported Minecraft version, loader requirements, dependency list, feature summary, known limitations, and installation steps.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 48 — Documentation and user guide

## Objective and requirements

Write a README that explains the mod's purpose, supported Minecraft/Fabric versions, required dependencies, features, keybinds, configuration location, installation, compatibility, and known limitations. Keep instructions beginner-friendly and specific to the actual implementation.

## Engineering direction

Document each HUD indicator and its meaning, especially the difference between an item being in inventory and being actively equipped or used. Include screenshots only if they are real captures from the completed build. Do not use mock screenshots or claim a feature exists before it is tested.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 49 — Code quality and maintainability

## Objective and requirements

Use clear names, small methods, consistent formatting, and comments that explain non-obvious decisions. Avoid unnecessary abstractions, giant switch statements, duplicated rendering code, magic numbers, dead code, and unused imports. Keep the code understandable to a beginner Java developer.

## Engineering direction

Follow the repository's existing package and naming conventions unless there is a clear reason to improve them. Do not rewrite working code merely to impose a preferred architecture. Review every changed file for correctness, null handling, lifecycle, performance, and compatibility before finishing.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 50 — Failure handling and graceful degradation

## Objective and requirements

If a HUD feature cannot obtain a value, hide that value or display a neutral unavailable state. If a custom texture is missing, fall back safely. If an optional integration is absent, the core mod must still load. If a mixin is optional, failure must not break unrelated features.

## Engineering direction

Do not crash the whole client because an optional display feature fails. Do not silently suppress serious errors. Log actionable diagnostics and keep vanilla rendering functional. Define which failures are fatal and which can be isolated.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 51 — Regression prevention

## Objective and requirements

Before each major change, identify the existing behavior that must remain unchanged. After implementation, compare against the baseline. Pay special attention to vanilla HUD visibility, item rendering, crosshair center, keybind behavior, multiplayer stability, resource reloads, and client startup.

## Engineering direction

Keep a regression checklist in the repository and update it when a bug is discovered. Fix root causes rather than hiding symptoms. Do not mark a regression resolved until the exact reproduction steps pass. Avoid introducing unrelated features while fixing a focused defect.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 52 — Implementation order and risk control

## Objective and requirements

Work in a deliberate order: audit and baseline; project compatibility; core lifecycle; HUD foundation; crosshair and target state; item indicators; controls/configuration; optional effects; performance; tests; documentation; release artifact. Keep changes reviewable and build after meaningful milestones.

## Engineering direction

Do not stop after writing a plan or a collection of empty classes. Implement the complete coherent feature set in the repository. If a dependency or API blocker prevents progress, isolate it, report evidence, and continue with independent tasks where safe. Do not split the work into user-dependent batches unless a real external decision is required.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 53 — Definition of done

## Objective and requirements

The project is done only when the mod compiles from a clean checkout, tests pass, metadata is correct, the JAR exists, the core features are implemented, and the manual test matrix has been completed to the extent the environment allows. A successful compile alone is not proof of correct in-game behavior.

## Engineering direction

Provide a final report listing files changed, features implemented, keybinds, exact build command, test results, artifact path/name/size, supported versions, manual tests performed, tests not possible, known issues, and next priorities. Clearly distinguish verified behavior from code-level expectation. Never fabricate screenshots, benchmark numbers, or test results.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 54 — Claude execution contract

## Objective and requirements

Act as the lead Fabric mod engineer and work directly in the checked-out PvP-kit repository. First inspect the project, then implement the agreed complete feature set. Do not ask the user to manually create source files, copy code snippets, or perform routine repository edits. Use the repository's existing identity and preserve working features.

## Engineering direction

Make reasonable engineering decisions independently and explain them in the final report. Ask the user only when a genuinely blocking product decision cannot be inferred. Do not claim to have run Minecraft if the environment cannot launch it. Do not invent API methods; inspect dependencies, mappings, source signatures, or official documentation. Build, test, inspect the artifact, and report evidence.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 55 — Final review and handoff

## Objective and requirements

Before finishing, inspect the complete diff and remove accidental files, debug leftovers, temporary downloads, generated caches, secrets, and unrelated edits. Confirm the repository still contains all required project files and that no user work was overwritten. Verify README and metadata match the actual implementation.

## Engineering direction

Deliver a short top-level summary plus a detailed engineering report. State whether the JAR was built and where it is located. If the build fails, include the first meaningful error and the exact next action; do not present a broken artifact as complete. Leave the repository in a clean, understandable state.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 56 — Feature acceptance: crosshair and targeting

## Objective and requirements

Acceptance requires a centered, compact crosshair; correct target-state transitions; no target indicator when the targeting result is absent; and no false claim of confirmed damage. The crosshair must remain readable in bright and dark scenes and must not shift with GUI scale or window size.

## Engineering direction

Verify looking at a living entity, looking at a block, looking into empty space, targeting a non-living entity, losing line of sight, switching targets, and despawning the target. Compare the mod's target state to Minecraft's own targeting result. Any disagreement must be fixed before release.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 57 — Feature acceptance: item awareness

## Objective and requirements

Acceptance requires accurate sword/held-item information, shield state, and totem slot awareness. Every icon must represent the correct item and state, and unknown or unavailable states must not be guessed. The display must update promptly after slot changes and inventory synchronization.

## Engineering direction

Verify main-hand and offhand combinations, empty slots, swapping items, shield use, totem replacement, stack count changes, enchanted items, renamed items, and modded items where possible. Ensure the strip remains compact and does not duplicate the vanilla hotbar.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 58 — Feature acceptance: controls and preferences

## Objective and requirements

Acceptance requires keybinds to appear in Minecraft Controls, avoid interfering with chat, and trigger the documented behavior exactly once. Preferences must persist across restart and recover safely from invalid configuration.

## Engineering direction

Test default keys, remapping, conflicting keys, key presses while chat is open, toggling while in a world, toggling from menus, config edits, and restart. Verify reduced-animation mode changes animation behavior and brightness control restores or respects the user's chosen setting.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 59 — Feature acceptance: visual quality

## Objective and requirements

Acceptance requires a clean, vanilla-compatible visual style, correct alignment, no HUD overlap, no clipping, no flicker, and consistent rendering at multiple resolutions and GUI scales. The HUD must remain secondary to the game world.

## Engineering direction

Test a small window, fullscreen, common 16:9 resolutions, ultrawide if available, GUI scale Auto and fixed scales, bright/dark scenes, resource packs, and other HUD overlays. If a layout fails in a constrained viewport, hide or reflow lower-priority information rather than covering vanilla UI.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 60 — Feature acceptance: stability and performance

## Objective and requirements

Acceptance requires no crash during startup, world join/leave, dimension change, resource reload, reconnect, or shutdown. No expensive repeated scans, blocking file operations, unbounded caches, or per-frame allocations should be introduced without strong evidence.

## Engineering direction

Compare baseline and mod-enabled performance in identical scenes. Investigate any repeatable frame-time regression, CPU overhead, or allocation spike. Verify the mod remains lightweight on Intel HD Graphics 520-class hardware. Report actual measurements and their limitations.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 61 — Release checklist

## Objective and requirements

Confirm exact target version and loader compatibility; dependency metadata; client-only environment declarations; valid mixin configuration; correct language/resource files; no accidental debug features; passing automated tests; successful clean build; and a valid distributable JAR.

## Engineering direction

Confirm documentation and artifact match the tested build. Include installation steps for a Fabric client and explain that server installation is not required for client-only HUD features unless the final implementation proves otherwise. Do not promise compatibility with untested launchers or mod combinations.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 62 — Known limitations and honest reporting

## Objective and requirements

Maintain a known-limitations section for values unavailable to the client, server-specific behavior, untested integrations, and features that require in-game validation. Do not hide limitations behind vague phrases such as fully optimized, perfectly compatible, or zero impact.

## Engineering direction

When a feature is only partially implemented, label it partial and explain what remains. If a benchmark could not be run, say so. If multiplayer verification was unavailable, distinguish code inspection from live server testing. Honesty is part of the release quality.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 63 — Long-term maintainability

## Objective and requirements

Keep the project easy to update when Minecraft changes rendering APIs, mappings, Fabric events, or item/entity behavior. Isolate version-sensitive code and document the reason for any compatibility workaround. Avoid speculative support for future versions in the metadata.

## Engineering direction

Keep dependencies and source structure modest. Prefer clear tests and explicit behavior over clever abstractions. Add a concise changelog entry for the completed work and note any migration required for configuration changes. Do not make future compatibility claims without testing.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 64 — Complete delivery instructions to Claude

## Objective and requirements

Now execute the work in this repository. Do not return only a plan. Inspect, implement, build, test, and package the complete mod. Preserve the project's existing name and mod ID unless the repository clearly has no identity and a change is necessary; if so, choose a neutral name and explain it before changing metadata.

## Engineering direction

At the end, provide: (1) what was found in the repository, (2) what was implemented, (3) every important changed file, (4) exact build/test commands and results, (5) the actual JAR filename and size, (6) how to install it, (7) verified and unverified behavior, and (8) remaining issues. Never invent successful tests or claim the JAR exists unless you can inspect it.

## Required evidence before marking complete

Claude must identify the exact source files, API entrypoints, callbacks, classes, configuration keys, and tests involved in this chapter. Implement only behavior supported by the target Minecraft/Fabric version. Add or update automated tests for pure logic and document manual in-game verification for runtime behavior. If this chapter depends on another chapter, integrate it through the documented module boundary rather than duplicating logic.

The completion note for this chapter must state: what changed; why the chosen API is correct for Minecraft 26.3; how the feature behaves in single-player and multiplayer; what happens when the relevant player/world/item/target is unavailable; what performance cost was measured or inspected; and which test proves the behavior. Mark any unverified item clearly as unverified. Never mark a chapter complete solely because code compiles.

\newpage

# PAGE 56 — Final implementation checklist and delivery report

Before handing the project back, verify all of the following:

- [ ] Repository audited and existing work preserved.
- [ ] Exact Minecraft 26.3 and Fabric compatibility checked.
- [ ] Client-only behavior is isolated from dedicated-server loading.
- [ ] Crosshair remains centered, compact, and readable.
- [ ] Target indicator follows Minecraft's real targeting result.
- [ ] Hit feedback is only shown when supported by reliable evidence.
- [ ] Held item, shield, and totem indicators reflect actual client-visible state.
- [ ] Combined HUD is compact and does not cover vanilla HUD.
- [ ] Vanilla hunger bar and all other vanilla HUD elements remain visible.
- [ ] Brightness control safely respects/restores user settings.
- [ ] Reduced-animation mode genuinely reduces nonessential animation work.
- [ ] Keybinds are registered and documented.
- [ ] Configuration is validated, versioned, and safely persisted.
- [ ] No cheat behavior, packet spoofing, hidden data, or automation exists.
- [ ] No per-frame world scans, blocking disk I/O, or unbounded caches.
- [ ] Lifecycle transitions and resource reloads are handled.
- [ ] Automated tests pass.
- [ ] Manual test matrix is completed or remaining checks are explicitly listed.
- [ ] Clean Gradle build succeeds.
- [ ] Distributable JAR exists and its metadata/content were inspected.
- [ ] README, keybind guide, supported versions, and known limitations are accurate.
- [ ] Final diff contains no accidental or unrelated files.

## Required final report format

1. **Repository audit:** what was present before work began.
2. **Implemented features:** exact behavior delivered, not marketing claims.
3. **Changed files:** path and purpose for each important file.
4. **Compatibility:** exact Minecraft, Fabric Loader, Fabric API, Java, Gradle, and Loom versions actually verified.
5. **Build:** exact command and exit status.
6. **Tests:** exact commands, pass/fail counts, and any skipped tests.
7. **Artifact:** exact JAR filename, size, and repository/build output path.
8. **In-game validation:** what was personally run in a client and what was not possible to test.
9. **Known issues:** remaining defects, compatibility risks, or unavailable information.
10. **Installation:** concise Fabric client installation instructions.

A successful build is necessary but not sufficient. If the client was not launched, say so. If multiplayer was not tested, say so. If a benchmark was not run, do not invent a number. Deliver the best complete, honest implementation the environment permits.

---

# END OF MASTER PROMPT
