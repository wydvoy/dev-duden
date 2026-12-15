### engine editor concepts
**Meaning:** The internal level editor and toolset that designers use to place geometry, set up lighting, and script gameplay without writing code directly.
**Usage:** "The engine editor's terrain tools let us sculpt the heightmap in real time; the artist approved the new brush size."
**Related:** level design, prefabs, runtime overrides, gizmos

### blueprints / visual scripting
**Meaning:** A node-based scripting system that represents logic as connected graphs; artists and designers can prototype gameplay without C++.
**Usage:** "Blueprints handle the door unlock sequence; the designer wired the keycard check and the animation notifier."
**Related:** visual scripting, nodes, graphs, C++ interop, gameplay prototyping

### middleware
**Meaning:** Third-party software integrated into the engine for audio, physics, networking, or compression; reduces implementation time.
**Usage:** "We integrated FMOD for audio middleware; the sound designer can trigger events without code changes."
**Related:** third-party, integration, licensing, SDK, runtime

### certification / TRC / XR requirements
**Meaning:** Platform holder quality and compliance processes ( Sony TRC, Microsoft XDK, XR SDK certifications) that games must pass before release.
**Usage:** "The TRC certification pass requires 30f minimum on console; we adjust the render scale to meet the bar."
**Related:** compliance, performance requirements, holder policies, QA sign-off

### platform holders
**Meaning:** The console/PC platform owners (Sony, Microsoft, Nintendo, Valve) that approve and distribute games on their systems.
**Usage:** "Each platform holder has a different certification checklist; we run the build through all three before submission."
**Related:** certification, licensing, SDK, submission timeline, TRC

### save systems
**Meaning:** The architecture that persists player progress, inventory, and world state; often uses checksums and incremental updates.
**Usage:** "The save system snapshots the world state; incremental diffs reduce file size for cloud saves."
**Related:** serialization, checksums, cloud sync, autosave, slot management

### input remapping / accessibility
**Meaning:** Systems that allow players to reassign controls and accommodate different input devices; supports gamepads, KB+M, and accessibility modes.
**Usage:** "Input remapping lets the player swap WASD for arrow keys; the UI reads the action map at runtime."
**Related:** action map, controller layout, accessibility, configurable controls

### localization
**Meaning:** The process of adapting text, audio, and UI for different languages and regions; often uses CSV/ spreadsheet pipelines.
**Usage:** "Localization extracts all UI strings; translators fill the CSV and the build swaps the localization at runtime."
**Related:** localization pipeline, CSV, Internationalization (i18n), text lookup, culture

---
### game engine (engine framework vs custom engine)
**Meaning:** Core runtime and tooling (rendering, physics, audio, platform layer) a studio either licenses or builds in-house.
**Usage:** "Custom engine gave control but every platform port became ours to maintain."
**Related:** engine licensing, middleware, platform abstraction, tools pipeline

### engine licensing (per-seat / royalty models)
**Meaning:** Commercial terms for using a proprietary engine, charged per seat, by revenue royalty, or subscription.
**Usage:** "Engine licensing changed to royalty-only; renegotiate before the sequel locks in."
**Related:** proprietary engine, open-source engine, cost modeling, source access

### source-available engine builds (engine source access)
**Meaning:** License tiers granting engine source code, letting studios patch deep bugs and fork features.
**Usage:** "Source access paid off when the physics bug needed a core fix the vendor scheduled for autumn."
**Related:** engine licensing, vendor support, fork maintenance, patching

### editor (level editor / world editor)
**Meaning:** The authoring tool for assembling levels, placing actors, painting terrain, and tuning gameplay.
**Usage:** "The editor's play-in-place mode is how designers iterate without builds."
**Related:** PIE, undo system, gizmos, asset browser

### play in editor (PIE, simulate in editor)
**Meaning:** Running the game inside the editor process for fast iteration, distinct from a standalone build.
**Usage:** "Play in editor caught the spawn bug; it only existed where editor-only actors lived."
**Related:** standalone player, debug build, simulate, editor iteration

### gizmo (transform widget)
**Meaning:** On-screen handles for moving, rotating, and scaling selected objects in the editor viewport.
**Usage:** "Gizmo snapping to grid made the factory rebuild painless."
**Related:** editor viewport, transform tools, snapping, selection

### prefab / actor blueprint (reusable assembled object)
**Meaning:** A reusable assembled object (mesh, colliders, scripts) instantiated across levels; variants override parts.
**Usage:** "The prefab turret carries its health and targeting; levels only place instances."
**Related:** actor templates, nested prefabs, variants, composition

### component-based design (composition over inheritance)
**Meaning:** Building behavior from attachable components (movement, health, AI) instead of deep class hierarchies.
**Usage:** "Component-based design let the same health component serve players, tanks, and turrets."
**Related:** entity-component systems, actors, modularity, data-driven tuning

### ECS (entity-component-system)
**Meaning:** An architecture storing component data in dense arrays processed by systems, optimizing cache use for many entities.
**Usage:** "ECS earns its keep at 10,000 simulated entities; for twelve actors it's ceremony."
**Related:** data-oriented design, SoA layout, systems, simulation cost

### visual scripting (node-based scripting)
**Meaning:** Programming by connecting typed nodes in a graph instead of writing text code, aimed at designers and quick logic.
**Usage:** "Visual scripting handled the door logic; the physics stayed in C++ where it belongs."
**Related:** blueprints, node graphs, designer tools, code vs graph trade-offs

### data-driven design (table / asset-driven tuning)
**Meaning:** Moving tuneable values (weapon stats, enemy tables) into data assets editable without recompiling code.
**Usage:** "Data-driven tables let balance patch numbers hourly without a code build."
**Related:** scriptable objects, config assets, live tuning, hot reload

### hot reload (live code reloading)
**Meaning:** Recompiling and swapping code modules in a running editor or game without restarting.
**Usage:** "Hot reload crashed on a vtable change; the editor needed its full restart."
**Related:** live coding, iteration time, module reload, editor stability

### scripting language integration (managed layers, C# / Lua style scripting)
**Meaning:** A higher-level scripting layer (managed or embeddable) on top of the native engine core for gameplay code.
**Usage:** "Scripting layer lets gameplay iterate without recompiling the engine."
**Related:** GC pressure, binding layer, hot reload, native core

### version control branch strategy for assets (Perforce-style branching)
**Meaning:** How large binary assets and levels are branched, merged, and locked, usually with a VCS built for big binaries.
**Usage:** "Branch strategy for levels: one integration branch, feature branches only for code."
**Related:** binary assets, locking, merge conflicts, changelists

### asset pipeline (import pipeline)
**Meaning:** The chain from source files (Blender, Photoshop, WAV) through import settings to cooked runtime assets.
**Usage:** "Asset pipeline presets set default compression per platform; artists just drop files in."
**Related:** cooking, import settings, source control, build pipeline

### cooking (asset cooking / building game data)
**Meaning:** Converting assets and content into platform-ready packaged form optimized for runtime loading.
**Usage:** "Cooking the full game takes 50 minutes; incremental cooks cover daily work."
**Related:** asset pipeline, packaging, build time, iteration cost

### build configurations (Development / Shipping / Test builds)
**Meaning:** Build flavors trading debug instrumentation against optimization and stripped content for release.
**Usage:** "Shipping build without debug draw killed the frame-time mystery; dev cheats masked it."
**Related:** debug checks, optimization levels, profiling builds, certification builds

### debug checks and asserts (runtime verification)
**Meaning:** Development-only runtime assertions that halt or log on violated invariants, stripped from shipping.
**Usage:** "Debug checks caught the double-free; shipping would have silently corrupted memory."
**Related:** assert macros, verify patterns, shipping strips, crash reporting

### crash reporting (crash dumps, telemetry for crashes)
**Meaning:** Capturing minidumps, stacks, and context from crashes and uploading them for triage.
**Usage:** "Crash reporting clustered the GPU timeouts on one driver version within a day."
**Related:** diagnostics, symbol servers, triage workflow, telemetry

### symbol files (PDB / debug symbols)
**Meaning:** Debug information mapping addresses to functions and lines, required to symbolicate crash dumps.
**Usage:** "No symbol files with that build; the stack trace is addresses and guesswork."
**Related:** crash dumps, stack traces, build archiving, symbol servers

### platform abstraction layer (platform API wrapper)
**Meaning:** A thin internal API hiding OS and console differences (files, threads, input, windowing) behind one interface.
**Usage:** "Platform abstraction layer meant the port only touched a dozen files."
**Related:** platform holders, HAL, OS services, porting

### platform services (achievements, rich presence, account)
**Meaning:** OS/vendor services exposed to games: sign-in, friends, achievements, presence, cloud saves.
**Usage:** "Platform services integration is where schedules quietly die; start it first."
**Related:** platform holders, certification, online services, account system

### achievements / trophies (platform achievement systems)
**Meaning:** Vendor-managed accomplishment lists unlocked by game events, with progress and rarity tracked by the platform.
**Usage:** "Achievements needed platform-side definitions months before content lock."
**Related:** platform services, certification, unlock events, completionists

### rich presence (status broadcasting)
**Meaning:** A short player status string ("In Lobby", "Chapter 3") broadcast to friends via platform services.
**Usage:** "Rich presence updates on menu transitions; stale presence confuses invites."
**Related:** platform services, friends list, invites, session state

### cloud saves (platform save synchronization)
**Meaning:** Vendor-hosted save synchronization across devices, with conflict handling between local and cloud versions.
**Usage:** "Cloud saves conflicted after a crash mid-write; version stamps resolved it."
**Related:** save systems, platform services, conflict resolution, offline fallback

### user accounts and sign-in (platform identity)
**Meaning:** Platform account authentication tying saves, purchases, friends, and bans to a persistent identity.
**Usage:** "Sign-in failure at boot blocks everything; offline guest play needs a fallback path."
**Related:** platform services, entitlements, ban identity, offline mode

---
### cross-platform input (gamepad / keyboard / touch abstraction)
**Meaning:** A unified input layer mapping devices and controls to game actions, handling rebinding and glyphs per device.
**Usage:** "Cross-platform input abstraction meant prompts swapped glyphs automatically on the pad."
**Related:** input remapping, gamepad glyphs, action mapping, device hot-swap

### input glyphs (button prompt icons)
**Meaning:** Platform- and device-specific button icons shown in prompts, switched when the active device changes.
**Usage:** "Input glyphs were Xbox icons on a PlayStation build; the abstraction finally swaps them."
**Related:** action mapping, hot-swap detection, prompts, localization of controls

### save versioning and migration (save format evolution)
**Meaning:** Stamping saves with versions and migrating old saves forward when gameplay data structures change.
**Usage:** "Save migration added the new skill field with defaults; old saves load clean."
**Related:** save systems, serialization, backward compatibility, corrupt-save handling

### cloud / local save conflict resolution (save sync conflicts)
**Meaning:** Choosing between divergent local and cloud saves by timestamp, completeness, or player prompt, never silently losing progress.
**Usage:** "Save conflict resolution asks the player; auto-picking lost a week of progress once."
**Related:** cloud saves, versioning, timestamps, data loss prevention

### accessibility options (subtitle, colorblind, remapping features)
**Meaning:** Player-facing options (subtitles, scalable UI, colorblind modes, remapping, assists) meeting platform accessibility expectations.
**Usage:** "Accessibility options are certification-adjacent now; plan the UI scaling early."
**Related:** input remapping, localization, platform requirements, inclusive design

### subtitle and caption systems (dialogue text accessibility)
**Meaning:** Timed text for dialogue and important sounds, including speaker labels and sound captions for deaf players.
**Usage:** "Caption system must cover off-screen threats, not just spoken lines."
**Related:** localization, accessibility, dialogue UI, audio cues

### colorblind modes (color vision accessibility)
**Meaning:** Palette adjustments remapping critical color distinctions (team colors, puzzles) for color-vision deficiencies.
**Usage:** "Colorblind modes rework team outlines, not just a filter over everything."
**Related:** accessibility options, UI indicators, shape coding, palette design

### UI scaling and resolution independence (safe areas)
**Meaning:** Layouts using relative anchors and safe-area margins so UI survives any aspect ratio and overscan.
**Usage:** "Safe areas moved prompts inside the TV overscan; ultrawide layout needed its own anchors."
**Related:** HUD layout, aspect ratios, overscan, responsive UI

### localization pipeline (string extraction and translation)
**Meaning:** Extracting translatable strings to tables, sending to translators, and reimporting with length and context handling.
**Usage:** "Localization pipeline froze strings six weeks out; late strings ship in English."
**Related:** i18n, string tables, pseudo-localization, text expansion

### pseudo-localization (fake translation testing)
**Meaning:** Mechanically transforming strings (padding, accents) to surface layout overflow and hardcoded text before real translation.
**Usage:** "Pseudo-localization caught every truncated button before translators touched it."
**Related:** localization testing, text expansion, overflow bugs, i18n

### text expansion (German-length problem)
**Meaning:** Translated text commonly running 30-40% longer than English, requiring layout headroom in UI.
**Usage:** "Text expansion blew the quest log; buttons need dynamic sizing, not fixed boxes."
**Related:** pseudo-localization, UI layout, font scaling, overflow

### font support and glyph coverage (missing character issues)
**Meaning:** Ensuring fonts cover every language's glyphs (CJK, combining marks, emoji) or falling back gracefully.
**Usage:** "Missing glyphs rendered tofu boxes in the Chinese build; fallback font chain fixed it."
**Related:** localization, font fallback, shaping, IME input

### IME and text input (composition input for CJK)
**Meaning:** Input method editor handling for composing Chinese, Japanese, and Korean text in any text field.
**Usage:** "IME handling broke the chat box on Japanese Windows; composition events need care."
**Related:** text input fields, localization, keyboard focus, glyph shaping

### day-one patch (launch patch)
**Meaning:** A patch released at or before launch fixing install-time and first-session issues discovered late.
**Usage:** "Day-one patch is a launch feature now; QA keeps the gold master patchable."
**Related:** patching, certification slots, hotfix pipeline, launch readiness

### patching and updates (content update delivery)
**Meaning:** Delivering fixes and content post-launch via platform update systems, with versioning and rollback safety.
**Usage:** "Patching on console needs certification lead time; PC-style instant fixes don't exist there."
**Related:** day-one patch, hotfixes, version management, rollback

### hotfix (emergency small patch)
**Meaning:** A minimal urgent fix shipped outside the normal release cadence, often server-side or small client patches.
**Usage:** "Hotfix disabled the broken map rotation server-side; no client patch needed."
**Related:** patching, live ops, server config, emergency release

### live configuration / remote config (server-driven tuning)
**Meaning:** Values (prices, spawn rates, feature flags) controlled from a server without shipping a new build.
**Usage:** "Remote config halved the boss's damage for the weekend event without a patch."
**Related:** feature flags, live ops tuning, A/B testing, kill switches

### feature flags (feature toggles)
**Meaning:** Runtime switches enabling or disabling features per build, audience, or percentage for safe rollout.
**Usage:** "Feature flags let the new movement system reach 5 percent of players first."
**Related:** remote config, staged rollout, A/B testing, kill switches

### staged rollout (phased release / canary release)
**Meaning:** Releasing an update to a small percentage of players first, monitoring health, then expanding.
**Usage:** "Staged rollout caught the save-corrupting bug at 1 percent instead of launch day."
**Related:** feature flags, telemetry monitoring, rollback, canary

### rollback criteria (release abort thresholds)
**Meaning:** Predefined error-rate and crash thresholds triggering automatic or manual rollback of a release.
**Usage:** "Rollback criteria were written before rollout; nobody debated at 3 a.m. then."
**Related:** staged rollout, crash-rate monitoring, incident response

### telemetry pipeline (event collection to warehouse)
**Meaning:** Collecting gameplay and performance events from clients into a data warehouse for analysis.
**Usage:** "Telemetry pipeline lag meant balance decisions ran on yesterday's data."
**Related:** analytics events, dashboards, privacy consent, data retention

### analytics events (game telemetry taxonomy)
**Meaning:** Named, structured events (match_start, purchase, crash) with properties, forming the queryable behavior record.
**Usage:** "Analytics events need a taxonomy owner; free-form names rot fast."
**Related:** telemetry pipeline, KPI dashboards, funnels, segmentation

### A/B testing (split testing experiments)
**Meaning:** Randomly assigning players to variants to measure causal impact on metrics before full rollout.
**Usage:** "A/B testing the tutorial variant needs thousands of installs for significance."
**Related:** experiments, conversion metrics, statistical significance, remote config

### funnel analysis (conversion funnel metrics)
**Meaning:** Step-by-step drop-off measurement through a flow (install, tutorial, purchase) to find where players leak.
**Usage:** "Funnel analysis showed 40 percent dying at the account wall; that's the leak to fix."
**Related:** retention metrics, telemetry, onboarding, conversion

### cohort analysis (player cohort retention)
**Meaning:** Grouping players by install date or acquisition source and comparing their retention and revenue over time.
**Usage:** "Cohort analysis separated the ad-quality drop from the game-quality drop."
**Related:** retention curves, D1/D7/D30 retention, Chan acquisition quality

### crash-free rate (stability KPI)
**Meaning:** Percentage of sessions without a crash, a headline stability metric tracked per build and device tier.
**Usage:** "Crash-free rate dipped on one GPU family; device-segmented dashboards caught it."
**Related:** telemetry, stability budgets, device tiers, release gates

### device tiers / hardware tiers (minimum spec tiers)
**Meaning:** Grouped device capability bands (min, recommended, high) driving quality presets and test matrices.
**Usage:** "Device tiers define the test matrix; the bottom tier is where budgets die."
**Related:** quality presets, auto quality, minimum spec, certification devices

### build farm / CI for games (automated build machines)
**Meaning:** Servers building, cooking, and testing game builds continuously across platforms.
**Usage:** "Build farm queue is the real deadline; a two-hour cook slot needs booking."
**Related:** cooking, automation, nightly builds, test devices

### automated smoke tests (build health checks)
**Meaning:** Scripted boot, menu, and gameplay checks run on every build to catch fatal regressions early.
**Usage:** "Automated smoke tests caught the black-screen boot before it reached QA."
**Related:** CI pipelines, soak tests, regression checks, device labs

### soak test (long-running stability test)
**Meaning:** Hours-long automated play sessions hunting leaks, crashes, and degradation invisible in short runs.
**Usage:** "Soak test found the memory leak at hour six; ten-minute runs never would."
**Related:** memory leaks, stability testing, automated play, telemetry

### certification pass (platform TRC/Lotcheck submission)
**Meaning:** Vendor technical requirements testing (online, saves, controllers, legal) a build must pass to release on a platform.
**Usage:** "Certification pass failed on the suspend-resume save test; fix before resubmission slots."
**Related:** platform holders, TRC/XR requirements, submission slots, compliance

### age ratings (PEGI / ESRB / regional ratings)
**Meaning:** Regional content-rating classification (violence, gambling-like mechanics, language) required for store listing and marketing.
**Usage:** "Age ratings and loot-box disclosures interplay; the rating board questionnaire needs legal review."
**Related:** store compliance, loot box regulation, regional rules, marketing restrictions

### storefront requirements (store metadata and policies)
**Meaning:** Platform store rules for listings, screenshots, trailers, pricing display, and refund-related disclosures.
**Usage:** "Storefront requirements rejected the trailer for uncaptured gameplay footage."
**Related:** platform holders, certification, marketing materials, regional listings
