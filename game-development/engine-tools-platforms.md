### engine editor concepts
**Meaning:** The internal level editor and toolset that designers use to place geometry, set up lighting, and script gameplay without writing code directly.
**Usage:** "The engine editor's terrain tools let us sculpt the heightmap in real time; the artist approved the new brush size."
**Related:** level design, prefabs, runtime overrides, gizmos
**Plain:** The built-in editing tools of a game engine, where designers place level pieces, set up lighting and arrange gameplay without writing code directly.
**Simple:** A designer drags hills and trees into place, adjusts the sunlight and presses play to walk around their new level.

### blueprints / visual scripting
**Meaning:** A node-based scripting system that represents logic as connected graphs; artists and designers can prototype gameplay without C++.
**Usage:** "Blueprints handle the door unlock sequence; the designer wired the keycard check and the animation notifier."
**Related:** visual scripting, nodes, graphs, C++ interop
**Plain:** A way to build game logic by connecting boxes (nodes) with lines in a diagram, letting artists and designers try out gameplay without writing typed-out code.
**Simple:** A designer links a 'keycard used' box to a 'door opens' box with a line, and the door now works.

### middleware
**Meaning:** Third-party software integrated into the engine for audio, physics, networking, or compression; reduces implementation time.
**Usage:** "We integrated FMOD for audio middleware; the sound designer can trigger events without code changes."
**Related:** third-party, integration, SDK, runtime
**Plain:** Ready-made software from another company, plugged into a game engine to handle things like sound, physics, networking or compression, so the team builds less itself.
**Simple:** A small studio plugs in a ready-made sound toolkit from another company, so its sound designer plays effects without anyone writing sound code.

### certification / TRC / XR requirements
**Meaning:** Platform holder quality and compliance processes ( Sony TRC, Microsoft XDK, XR SDK certifications) that games must pass before release.
**Usage:** "The TRC certification pass requires 30f minimum on console; we adjust the render scale to meet the bar."
**Related:** compliance, performance requirements, holder policies, QA sign-off
**Plain:** Quality and rule checks set by console makers that a game must pass before it can be released on their platform.
**Simple:** Before a game appears in the console store, the console maker checks it against a long list of rules and sends it back if anything fails.

### platform holders
**Meaning:** The console/PC platform owners (Sony, Microsoft, Nintendo, Valve) that approve and distribute games on their systems.
**Usage:** "Each platform holder has a different certification checklist; we run the build through all three before submission."
**Related:** certification, licensing, SDK, submission timeline
**Plain:** The companies that own console or PC gaming platforms, such as Sony, Microsoft, Nintendo or Valve, and approve and distribute games on them.
**Simple:** A studio finishes its game, but it can only appear in the console's store after the console maker says yes.

### save systems
**Meaning:** The architecture that persists player progress, inventory, and world state; often uses checksums and incremental updates.
**Usage:** "The save system snapshots the world state; incremental diffs reduce file size for cloud saves."
**Related:** serialization, checksums, cloud sync, autosave
**Plain:** The parts of a game that store player progress, inventory and the state of the world, often with checks for corruption and saving only what changed.
**Simple:** You quit after opening a chest; next time, the chest is still open and the sword is still in your bag.

### input remapping / accessibility
**Meaning:** Systems that allow players to reassign controls and accommodate different input devices; supports gamepads, KB+M, and accessibility modes.
**Usage:** "Input remapping lets the player swap WASD for arrow keys; the UI reads the action map at runtime."
**Related:** action map, controller layout, accessibility, configurable controls
**Plain:** Features that let players reassign controls and use different input devices, such as gamepads, keyboard and mouse, or special accessibility setups.
**Simple:** A player who prefers arrow keys moves 'walk forward' from W to the up arrow in the settings menu.

### localization
**Meaning:** The process of adapting text, audio, and UI for different languages and regions; often uses CSV/ spreadsheet pipelines.
**Usage:** "Localization extracts all UI strings; translators fill the CSV and the build swaps the localization at runtime."
**Related:** localization pipeline, CSV, Internationalization (i18n), text lookup
**Plain:** Adapting a game's text, audio and menus for different languages and regions, often by collecting all text into spreadsheets for translators.
**Simple:** A player in Japan opens the game and sees the menus, subtitles and voices in Japanese instead of English.

---
### game engine (engine framework vs custom engine)
**Meaning:** Core runtime and tooling (rendering, physics, audio, platform layer) a studio either licenses or builds in-house.
**Usage:** "Custom engine gave control but every platform port became ours to maintain."
**Related:** engine licensing, middleware, platform abstraction, tools pipeline
**Plain:** The core software and tools behind a game, such as drawing graphics, physics, sound and support for each platform. A studio either licenses one or builds its own.
**Simple:** One studio rents a ready-made game engine like renting a fitted kitchen; another builds every cupboard and oven itself.

### engine licensing (per-seat / royalty models)
**Meaning:** Commercial terms for using a proprietary engine, charged per seat, by revenue royalty, or subscription.
**Usage:** "Engine licensing changed to royalty-only; renegotiate before the sequel locks in."
**Related:** proprietary engine, open-source engine, cost modeling, source access
**Plain:** The business terms for using a company's game engine, charged per developer seat, as a share of sales (royalty), or as a subscription.
**Simple:** One engine charges per team member like a gym membership; another takes a small cut of every copy the game sells.

### source-available engine builds (engine source access)
**Meaning:** License tiers granting engine source code, letting studios patch deep bugs and fork features.
**Usage:** "Source access paid off when the physics bug needed a core fix the vendor scheduled for autumn."
**Related:** engine licensing, vendor support, fork maintenance, patching
**Plain:** Engine license levels that include the engine's source code, so a studio can fix deep bugs and change features itself.
**Simple:** The engine has a physics bug, and instead of waiting months for the maker, the studio opens the code and fixes it.

### editor (level editor / world editor)
**Meaning:** The authoring tool for assembling levels, placing actors, painting terrain, and tuning gameplay.
**Usage:** "The editor's play-in-place mode is how designers iterate without builds."
**Related:** PIE, undo system, gizmos, asset browser
**Plain:** The main tool for building game levels: placing characters and objects, painting the ground and adjusting gameplay settings.
**Simple:** A designer paints grass onto a field, drops in three enemies and a treasure chest, then saves the new level.

### play in editor (PIE, simulate in editor)
**Meaning:** Running the game inside the editor process for fast iteration, distinct from a standalone build.
**Usage:** "Play in editor caught the spawn bug; it only existed where editor-only actors lived."
**Related:** standalone player, debug build, simulate, editor iteration
**Plain:** Running the game inside the editor itself for quick testing, instead of making and launching a separate finished copy of the game.
**Simple:** A designer moves a ladder, presses Play, and climbs it seconds later right inside the editing window.

### gizmo (transform widget)
**Meaning:** On-screen handles for moving, rotating, and scaling selected objects in the editor viewport.
**Usage:** "Gizmo snapping to grid made the factory rebuild painless."
**Related:** editor viewport, transform tools, snapping, selection
**Plain:** On-screen handles in the editor for moving, turning and resizing the selected object.
**Simple:** You click a crate and colored arrows appear on it; drag the red arrow and the crate slides sideways.

### prefab / actor blueprint (reusable assembled object)
**Meaning:** A reusable assembled object (mesh, colliders, scripts) instantiated across levels; variants override parts.
**Usage:** "The prefab turret carries its health and targeting; levels only place instances."
**Related:** actor templates, nested prefabs, variants, composition
**Plain:** A reusable ready-built object, such as a model with its collision shape and scripts, placed many times across levels. Variants can change some parts.
**Simple:** A designer builds one turret with its gun and health, then stamps copies of it into ten levels like a rubber stamp.

### component-based design (composition over inheritance)
**Meaning:** Building behavior from attachable components (movement, health, AI) instead of deep class hierarchies.
**Usage:** "Component-based design let the same health component serve players, tanks, and turrets."
**Related:** entity-component systems, actors, modularity, data-driven tuning
**Plain:** Building game objects from small attachable parts, such as movement, health or behavior, instead of long chains of object types that inherit from each other.
**Simple:** The same 'health' piece snaps onto the player, a tank and a turret, like one Lego brick fitting many models.

### ECS (entity-component-system)
**Meaning:** An architecture storing component data in dense arrays processed by systems, optimizing cache use for many entities.
**Usage:** "ECS earns its keep at 10,000 simulated entities; for twelve actors it's ceremony."
**Related:** data-oriented design, SoA layout, systems, simulation cost
**Plain:** A way of organizing game code where objects are just ID numbers, their data is stored in tightly packed lists, and separate routines (systems) process that data in bulk, which suits huge numbers of objects.
**Simple:** Instead of asking ten thousand birds one by one to fly, the game moves a whole list of bird positions in one sweep.

### visual scripting (node-based scripting)
**Meaning:** Programming by connecting typed nodes in a graph instead of writing text code, aimed at designers and quick logic.
**Usage:** "Visual scripting handled the door logic; the physics stayed in C++ where it belongs."
**Related:** blueprints, node graphs, designer tools, code vs graph trade-offs
**Plain:** Programming by connecting boxes (nodes) in a diagram instead of typing code. Each connection only accepts matching kinds of data, and it suits designers and simple logic.
**Simple:** A designer drags a line from a 'player steps on button' box to an 'open gate' box, and the gate now opens.

### data-driven design (table / asset-driven tuning)
**Meaning:** Moving tuneable values (weapon stats, enemy tables) into data assets editable without recompiling code.
**Usage:** "Data-driven tables let balance patch numbers hourly without a code build."
**Related:** scriptable objects, config assets, live tuning, hot reload
**Plain:** Keeping adjustable numbers, such as weapon damage or enemy stats, in data files that can be edited without rebuilding the game's code.
**Simple:** A designer changes a sword's damage from 10 to 12 in a spreadsheet, and the game uses the new number right away.

### hot reload (live code reloading)
**Meaning:** Recompiling and swapping code modules in a running editor or game without restarting.
**Usage:** "Hot reload crashed on a vtable change; the editor needed its full restart."
**Related:** live coding, iteration time, module reload, editor stability
**Plain:** Rebuilding changed code and swapping it into an editor or game that is still running, so it doesn't need a restart.
**Simple:** A programmer edits how high a character jumps, saves, and the running game's character instantly jumps higher.

### scripting language integration (managed layers, C# / Lua style scripting)
**Meaning:** A higher-level scripting layer (managed or embeddable) on top of the native engine core for gameplay code.
**Usage:** "Scripting layer lets gameplay iterate without recompiling the engine."
**Related:** GC pressure, binding layer, hot reload, native core
**Plain:** Adding an easier programming language on top of the engine's fast core code, so gameplay can be written and changed in that simpler language.
**Simple:** The engine's heavy parts stay untouched, while a designer writes a short script saying 'when the bell rings, open the gate'.

### version control branch strategy for assets (Perforce-style branching)
**Meaning:** How large binary assets and levels are branched, merged, and locked, usually with a VCS built for big binaries.
**Usage:** "Branch strategy for levels: one integration branch, feature branches only for code."
**Related:** binary assets, locking, merge conflicts, changelists
**Plain:** The plan for how a team copies, combines and locks large non-text files like art and levels, usually using a storage tool built for big files.
**Simple:** Two artists can't both edit the same level file, so one locks it, like taking the only key to a room.

### asset pipeline (import pipeline)
**Meaning:** The chain from source files (Blender, Photoshop, WAV) through import settings to cooked runtime assets.
**Usage:** "Asset pipeline presets set default compression per platform; artists just drop files in."
**Related:** cooking, import settings, source control, build pipeline
**Plain:** Artists prepare game files in tools like Blender or Photoshop. These files go through a process that changes them into versions the game can use.
**Simple:** An artist makes a 3D model in Blender. The game uses a special tool to turn it into a format it can display.

### cooking (asset cooking / building game data)
**Meaning:** Converting assets and content into platform-ready packaged form optimized for runtime loading.
**Usage:** "Cooking the full game takes 50 minutes; incremental cooks cover daily work."
**Related:** asset pipeline, packaging, build time, iteration cost
**Plain:** Converting game files into a packed, ready-to-use form for a specific platform, so the game loads them quickly.
**Simple:** Before a release, the computer spends a long time turning raw art and levels into compact files the console can open fast.

### build configurations (Development / Shipping / Test builds)
**Meaning:** Build flavors trading debug instrumentation against optimization and stripped content for release.
**Usage:** "Shipping build without debug draw killed the frame-time mystery; dev cheats masked it."
**Related:** debug checks, optimization levels, profiling builds, certification builds
**Plain:** Different versions of a game build, trading debugging tools for speed. Development builds keep testing helpers, while shipping builds remove them for release.
**Simple:** Testers play a copy with cheat menus and on-screen stats; players get a copy with all that removed and running faster.

### debug checks and asserts (runtime verification)
**Meaning:** Development-only runtime assertions that halt or log on violated invariants, stripped from shipping.
**Usage:** "Debug checks caught the double-free; shipping would have silently corrupted memory."
**Related:** assert macros, verify patterns, shipping strips, crash reporting
**Plain:** Checks inside the game during development that stop or log when something that should always be true is broken. They are removed from release versions.
**Simple:** A test copy halts with a warning when a character's health drops below zero, catching the mistake before players ever see it.

### crash reporting (crash dumps, telemetry for crashes)
**Meaning:** Capturing minidumps, stacks, and context from crashes and uploading them for triage.
**Usage:** "Crash reporting clustered the GPU timeouts on one driver version within a day."
**Related:** diagnostics, symbol servers, triage workflow, telemetry
**Plain:** Capturing details from a crash, such as a snapshot of memory and the list of active functions, and sending them to developers to sort and fix.
**Simple:** A game crashes, a small window asks to send a report, and the developers see many crashes share the same graphics card.

### symbol files (PDB / debug symbols)
**Meaning:** Debug information mapping addresses to functions and lines, required to symbolicate crash dumps.
**Usage:** "No symbol files with that build; the stack trace is addresses and guesswork."
**Related:** crash dumps, stack traces, build archiving, symbol servers
**Plain:** Files that link raw memory addresses in a program to the function names and code lines they came from. Developers need them to read crash reports.
**Simple:** Without the matching file, a crash report shows only long numbers; with it, the numbers turn into 'crashed in the jump code'.

### platform abstraction layer (platform API wrapper)
**Meaning:** A thin internal API hiding OS and console differences (files, threads, input, windowing) behind one interface.
**Usage:** "Platform abstraction layer meant the port only touched a dozen files."
**Related:** platform holders, HAL, OS services, porting
**Plain:** A thin internal layer of code that hides differences between operating systems and consoles, such as files, threads, input and windows, behind one shared interface.
**Simple:** The game asks one helper to 'open the save file', and that helper does it differently on each console behind the scenes.

### platform services (achievements, rich presence, account)
**Meaning:** OS/vendor services exposed to games: sign-in, friends, achievements, presence, cloud saves.
**Usage:** "Platform services integration is where schedules quietly die; start it first."
**Related:** platform holders, certification, online services, account system
**Plain:** Services that a platform or console company offers games, such as sign-in, friends lists, achievements, status sharing and cloud saves.
**Simple:** Your game shows your console friends list and unlocks a badge on your profile, using features the console company provides.

### achievements / trophies (platform achievement systems)
**Meaning:** Vendor-managed accomplishment lists unlocked by game events, with progress and rarity tracked by the platform.
**Usage:** "Achievements needed platform-side definitions months before content lock."
**Related:** platform services, certification, unlock events, completionists
**Plain:** Lists of accomplishments managed by the platform company, unlocked by events in the game, with progress and how rare each one is tracked by the platform.
**Simple:** You beat the final boss and a 'Dragon Slayer' badge pops up on your console profile, shared by few other players.

### rich presence (status broadcasting)
**Meaning:** A short player status string ("In Lobby", "Chapter 3") broadcast to friends via platform services.
**Usage:** "Rich presence updates on menu transitions; stale presence confuses invites."
**Related:** platform services, friends list, invites, session state
**Plain:** A short status line about what a player is doing, like 'In Lobby' or 'Chapter 3', shared with their friends through the platform.
**Simple:** Your friend list shows 'Maya — Racing in Desert Cup', so you know she's busy right now.

### cloud saves (platform save synchronization)
**Meaning:** Vendor-hosted save synchronization across devices, with conflict handling between local and cloud versions.
**Usage:** "Cloud saves conflicted after a crash mid-write; version stamps resolved it."
**Related:** save systems, platform services, conflict resolution, offline fallback
**Plain:** Save files stored by the platform company online and kept in step across devices, with handling for when the local and online copies differ.
**Simple:** You save on your console, pick up your handheld on the train, and continue from the same checkpoint.

### user accounts and sign-in (platform identity)
**Meaning:** Platform account authentication tying saves, purchases, friends, and bans to a persistent identity.
**Usage:** "Sign-in failure at boot blocks everything; offline guest play needs a fallback path."
**Related:** platform services, entitlements, ban identity, offline mode
**Plain:** Logging in through a platform account, which ties a player's saves, purchases, friends and bans to one lasting identity.
**Simple:** You sign in on a new console and your bought games, friends and saved progress all appear.

---
### cross-platform input (gamepad / keyboard / touch abstraction)
**Meaning:** A unified input layer mapping devices and controls to game actions, handling rebinding and glyphs per device.
**Usage:** "Cross-platform input abstraction meant prompts swapped glyphs automatically on the pad."
**Related:** input remapping, gamepad glyphs, action mapping, device hot-swap
**Plain:** One shared layer that turns gamepads, keyboards and touch controls into the same game actions, while handling rebinding and showing the right button pictures for each device.
**Simple:** Pressing A on a controller, Space on a keyboard or tapping the screen all make the character jump.

### input glyphs (button prompt icons)
**Meaning:** Platform- and device-specific button icons shown in prompts, switched when the active device changes.
**Usage:** "Input glyphs were Xbox icons on a PlayStation build; the abstraction finally swaps them."
**Related:** action mapping, hot-swap detection, prompts, localization of controls
**Plain:** Button pictures in on-screen prompts that match the player's platform and device, and switch when the player changes devices.
**Simple:** The hint says 'Press E to open'; you pick up a controller and it instantly changes to show the X button.

### save versioning and migration (save format evolution)
**Meaning:** Stamping saves with versions and migrating old saves forward when gameplay data structures change.
**Usage:** "Save migration added the new skill field with defaults; old saves load clean."
**Related:** save systems, serialization, backward compatibility, corrupt-save handling
**Plain:** Marking save files with a version number and converting older saves to the new layout when the game's data structure changes in an update.
**Simple:** After an update adds a new pocket to your backpack, your old save still loads and your items get moved into the new layout.

### cloud / local save conflict resolution (save sync conflicts)
**Meaning:** Choosing between divergent local and cloud saves by timestamp, completeness, or player prompt, never silently losing progress.
**Usage:** "Save conflict resolution asks the player; auto-picking lost a week of progress once."
**Related:** cloud saves, versioning, timestamps, data loss prevention
**Plain:** Deciding which save to keep when the local copy and the cloud copy differ, by date, how far along each is, or by asking the player, without silently losing progress.
**Simple:** The game shows two saves, 'Console: level 12' and 'Online: level 9', and asks which one you want to keep.

### accessibility options (subtitle, colorblind, remapping features)
**Meaning:** Player-facing options (subtitles, scalable UI, colorblind modes, remapping, assists) meeting platform accessibility expectations.
**Usage:** "Accessibility options are certification-adjacent now; plan the UI scaling early."
**Related:** input remapping, localization, platform requirements, inclusive design
**Plain:** Settings that help players with different needs, such as subtitles, bigger menus, colorblind modes, control remapping and gameplay assists, meeting platform expectations.
**Simple:** A player opens settings, makes the text bigger, turns on subtitles and adds an aim-assist option before starting.

### subtitle and caption systems (dialogue text accessibility)
**Meaning:** Timed text for dialogue and important sounds, including speaker labels and sound captions for deaf players.
**Usage:** "Caption system must cover off-screen threats, not just spoken lines."
**Related:** localization, accessibility, dialogue UI, audio cues
**Plain:** Timed on-screen text for dialogue and important sounds, including who is speaking and descriptions of sounds, for deaf and hard-of-hearing players.
**Simple:** At the bottom of the screen: 'GUARD: Who's there?' followed by '[footsteps approaching]'.

### colorblind modes (color vision accessibility)
**Meaning:** Palette adjustments remapping critical color distinctions (team colors, puzzles) for color-vision deficiencies.
**Usage:** "Colorblind modes rework team outlines, not just a filter over everything."
**Related:** accessibility options, UI indicators, shape coding, palette design
**Plain:** Color settings that change important color differences, such as team colors or puzzle pieces, so players with color vision differences can still tell them apart.
**Simple:** Red and green teams look the same to a player, so the setting turns them blue and orange instead.

### UI scaling and resolution independence (safe areas)
**Meaning:** Layouts using relative anchors and safe-area margins so UI survives any aspect ratio and overscan.
**Usage:** "Safe areas moved prompts inside the TV overscan; ultrawide layout needed its own anchors."
**Related:** HUD layout, aspect ratios, overscan, responsive UI
**Plain:** Laying out menus with positions relative to screen edges plus safe margins, so the interface fits any screen shape and isn't cut off at the edges of TVs.
**Simple:** The health bar sits neatly in the corner on a wide monitor, a square tablet and an old TV that crops the edges.

### localization pipeline (string extraction and translation)
**Meaning:** Extracting translatable strings to tables, sending to translators, and reimporting with length and context handling.
**Usage:** "Localization pipeline froze strings six weeks out; late strings ship in English."
**Related:** i18n, string tables, pseudo-localization, text expansion
**Plain:** The process of pulling all translatable text into tables, sending it to translators and bringing it back into the game, while handling text length and context.
**Simple:** Every menu line goes into one big spreadsheet, translators fill in a French column, and the game reads it back in.

### pseudo-localization (fake translation testing)
**Meaning:** Mechanically transforming strings (padding, accents) to surface layout overflow and hardcoded text before real translation.
**Usage:** "Pseudo-localization caught every truncated button before translators touched it."
**Related:** localization testing, text expansion, overflow bugs, i18n
**Plain:** Automatically changing the game's text, such as making it longer and adding accented letters, to reveal menus that overflow or text that can't be translated, before real translation starts.
**Simple:** 'Start Game' shows up as '[Ŝţàŕţ Ĝàɱé !!!]'; a button where the text spills over gets fixed early.

### text expansion (German-length problem)
**Meaning:** Translated text commonly running 30-40% longer than English, requiring layout headroom in UI.
**Usage:** "Text expansion blew the quest log; buttons need dynamic sizing, not fixed boxes."
**Related:** pseudo-localization, UI layout, font scaling, overflow
**Plain:** Translated text is often much longer than the English original, so menus and buttons need extra room to fit it.
**Simple:** A button reading 'Save' fits nicely, but the German word for it overflows and gets cut off.

### font support and glyph coverage (missing character issues)
**Meaning:** Ensuring fonts cover every language's glyphs (CJK, combining marks, emoji) or falling back gracefully.
**Usage:** "Missing glyphs rendered tofu boxes in the Chinese build; fallback font chain fixed it."
**Related:** localization, font fallback, shaping, IME input
**Plain:** Making sure the game's fonts include every character needed for each language, such as Chinese characters, accent marks or emoji, or swap smoothly to another font when one is missing.
**Simple:** A player types a Japanese name and sees empty boxes instead of letters, because the font lacks those characters.

### IME and text input (composition input for CJK)
**Meaning:** Input method editor handling for composing Chinese, Japanese, and Korean text in any text field.
**Usage:** "IME handling broke the chat box on Japanese Windows; composition events need care."
**Related:** text input fields, localization, keyboard focus, glyph shaping
**Plain:** Support for typing tools (input method editors) that let players build Chinese, Japanese or Korean characters step by step in any text box.
**Simple:** A player types the sounds of a Japanese word, picks the right character from a small pop-up list, and it lands in the chat box.

### day-one patch (launch patch)
**Meaning:** A patch released at or before launch fixing install-time and first-session issues discovered late.
**Usage:** "Day-one patch is a launch feature now; QA keeps the gold master patchable."
**Related:** patching, certification slots, hotfix pipeline, launch readiness
**Plain:** An update released on or before launch day to fix installation and early-play problems found late in development.
**Simple:** You buy the game on release day and it downloads an update before you can start playing.

### patching and updates (content update delivery)
**Meaning:** Delivering fixes and content post-launch via platform update systems, with versioning and rollback safety.
**Usage:** "Patching on console needs certification lead time; PC-style instant fixes don't exist there."
**Related:** day-one patch, hotfixes, version management, rollback
**Plain:** Delivering fixes and new content after release through the platform's update system, with version tracking and a safe way to undo a bad update.
**Simple:** Months after release, your console downloads an update that adds a new island and fixes a door bug.

### hotfix (emergency small patch)
**Meaning:** A minimal urgent fix shipped outside the normal release cadence, often server-side or small client patches.
**Usage:** "Hotfix disabled the broken map rotation server-side; no client patch needed."
**Related:** patching, live ops, server config, emergency release
**Plain:** A small, urgent fix released outside the normal update schedule, often changed on the game's servers or shipped as a tiny patch.
**Simple:** A shop item sells for zero coins by mistake; within hours, a quick fix sets the right price.

### live configuration / remote config (server-driven tuning)
**Meaning:** Values (prices, spawn rates, feature flags) controlled from a server without shipping a new build.
**Usage:** "Remote config halved the boss's damage for the weekend event without a patch."
**Related:** feature flags, live ops tuning, A/B testing, kill switches
**Plain:** Settings such as prices, spawn rates or on/off switches that the game reads from a server, so they can be changed without releasing a new version.
**Simple:** The developers double the event coins from their office, and every player's game shows the change without any download.

### feature flags (feature toggles)
**Meaning:** Runtime switches enabling or disabling features per build, audience, or percentage for safe rollout.
**Usage:** "Feature flags let the new movement system reach 5 percent of players first."
**Related:** remote config, staged rollout, A/B testing, kill switches
**Plain:** Switches checked while the game runs that turn features on or off for a build, a group of players or a share of players, for safer releases.
**Simple:** A new map is already in everyone's game but hidden; developers flip a switch and only testers can see it.

### staged rollout (phased release / canary release)
**Meaning:** Releasing an update to a small percentage of players first, monitoring health, then expanding.
**Usage:** "Staged rollout caught the save-corrupting bug at 1 percent instead of launch day."
**Related:** feature flags, telemetry monitoring, rollback, canary
**Plain:** Releasing an update to a small share of players first, watching for problems, then gradually giving it to everyone.
**Simple:** Only a few players get the new update first; when nothing breaks, it goes out to more players until everyone has it.

### rollback criteria (release abort thresholds)
**Meaning:** Predefined error-rate and crash thresholds triggering automatic or manual rollback of a release.
**Usage:** "Rollback criteria were written before rollout; nobody debated at 3 a.m. then."
**Related:** staged rollout, crash-rate monitoring, incident response
**Plain:** Limits on errors and crashes agreed in advance. If a release crosses them, it is pulled back to the previous version, automatically or by hand.
**Simple:** An update goes out, crash reports quickly pass the agreed limit, and the old version is put back.

### telemetry pipeline (event collection to warehouse)
**Meaning:** Collecting gameplay and performance events from clients into a data warehouse for analysis.
**Usage:** "Telemetry pipeline lag meant balance decisions ran on yesterday's data."
**Related:** analytics events, dashboards, privacy consent, data retention
**Plain:** Gathering events about gameplay and performance from players' devices and sending them to a central data store for analysis.
**Simple:** Each time a player finishes a level, a small note is sent to the studio's records, where analysts read them all together.

### analytics events (game telemetry taxonomy)
**Meaning:** Named, structured events (match_start, purchase, crash) with properties, forming the queryable behavior record.
**Usage:** "Analytics events need a taxonomy owner; free-form names rot fast."
**Related:** telemetry pipeline, KPI dashboards, funnels, segmentation
**Plain:** A set of named, structured event records, like a match start or a purchase, each with extra details, together forming a searchable history of player behavior.
**Simple:** Each time a match begins, the game writes a note like 'match started, Desert map, 8 players', and the team later counts desert matches.

### A/B testing (split testing experiments)
**Meaning:** Randomly assigning players to variants to measure causal impact on metrics before full rollout.
**Usage:** "A/B testing the tutorial variant needs thousands of installs for significance."
**Related:** experiments, conversion metrics, statistical significance, remote config
**Plain:** Randomly placing players into groups that see different versions of something, to measure which version actually changes results before giving it to everyone.
**Simple:** Half the players see a blue Play button, half see a green one, and the team checks which group plays more.

### funnel analysis (conversion funnel metrics)
**Meaning:** Step-by-step drop-off measurement through a flow (install, tutorial, purchase) to find where players leak.
**Usage:** "Funnel analysis showed 40 percent dying at the account wall; that's the leak to fix."
**Related:** retention metrics, telemetry, onboarding, conversion
**Plain:** Measuring how many people drop out at each step of a sequence, like install, tutorial and first purchase, to find where players leave.
**Simple:** A thousand players install, six hundred finish the tutorial, and only fifty reach the shop: the team sees the tutorial loses many.

### cohort analysis (player cohort retention)
**Meaning:** Grouping players by install date or acquisition source and comparing their retention and revenue over time.
**Usage:** "Cohort analysis separated the ad-quality drop from the game-quality drop."
**Related:** retention curves, D1/D7/D30 retention, Chan acquisition quality
**Plain:** Grouping players by when they installed or where they came from, then comparing how many keep playing and how much they spend over time.
**Simple:** Players who joined in March are compared with April's players to see which group is still playing a month later.

### crash-free rate (stability KPI)
**Meaning:** Percentage of sessions without a crash, a headline stability metric tracked per build and device tier.
**Usage:** "Crash-free rate dipped on one GPU family; device-segmented dashboards caught it."
**Related:** telemetry, stability budgets, device tiers, release gates
**Plain:** The share of play sessions that ended without a crash, a key stability number tracked for each game version and device group.
**Simple:** Out of every hundred play sessions on a new version, the team counts how many finished without the game crashing.

### device tiers / hardware tiers (minimum spec tiers)
**Meaning:** Grouped device capability bands (min, recommended, high) driving quality presets and test matrices.
**Usage:** "Device tiers define the test matrix; the bottom tier is where budgets die."
**Related:** quality presets, auto quality, minimum spec, certification devices
**Plain:** Grouping devices into capability levels, such as minimum, recommended and high, which decide quality settings and which devices to test on.
**Simple:** An older phone gets the simpler graphics setting, while a new phone gets shadows and detailed water.

### build farm / CI for games (automated build machines)
**Meaning:** Servers building, cooking, and testing game builds continuously across platforms.
**Usage:** "Build farm queue is the real deadline; a two-hour cook slot needs booking."
**Related:** cooking, automation, nightly builds, test devices
**Plain:** Machines that automatically build, prepare and test game versions for each platform, again and again as changes come in.
**Simple:** Every evening, a row of computers makes fresh copies of the game for each console and tests them while the team sleeps.

### automated smoke tests (build health checks)
**Meaning:** Scripted boot, menu, and gameplay checks run on every build to catch fatal regressions early.
**Usage:** "Automated smoke tests caught the black-screen boot before it reached QA."
**Related:** CI pipelines, soak tests, regression checks, device labs
**Plain:** Scripted quick checks, like starting the game, opening menus and playing briefly, run on every new build to catch serious breakage early.
**Simple:** A robot player starts each new version, clicks 'Play', walks a few steps, and raises an alarm if the game freezes.

### soak test (long-running stability test)
**Meaning:** Hours-long automated play sessions hunting leaks, crashes, and degradation invisible in short runs.
**Usage:** "Soak test found the memory leak at hour six; ten-minute runs never would."
**Related:** memory leaks, stability testing, automated play, telemetry
**Plain:** A computer plays the game automatically for many hours to find problems that only show up over time, such as memory slowly filling up, crashes, or the game gradually getting slower.
**Simple:** A robot plays a racing game all night. Around dawn the game starts stuttering, something a quick ten-minute test never revealed.

### certification pass (platform TRC/Lotcheck submission)
**Meaning:** Vendor technical requirements testing (online, saves, controllers, legal) a build must pass to release on a platform.
**Usage:** "Certification pass failed on the suspend-resume save test; fix before resubmission slots."
**Related:** platform holders, TRC/XR requirements, submission slots, compliance
**Plain:** Before a game can be sold on a console, the console maker tests it against its own rules for saving, online play, controllers and legal text. The game must pass to be released.
**Simple:** A console maker checks your game: does saving work if the player puts the console to sleep? It doesn't, so the game is sent back.

### age ratings (PEGI / ESRB / regional ratings)
**Meaning:** Regional content-rating classification (violence, gambling-like mechanics, language) required for store listing and marketing.
**Usage:** "Age ratings and loot-box disclosures interplay; the rating board questionnaire needs legal review."
**Related:** store compliance, loot box regulation, regional rules, marketing restrictions
**Plain:** Each region has an official board that rates a game's content, such as violence, gambling-like features or bad language. Stores require this rating before listing or advertising the game.
**Simple:** A game with cartoon sword fights gets a sticker saying 'ages 12 and up' before the shop agrees to sell it.

### storefront requirements (store metadata and policies)
**Meaning:** Platform store rules for listings, screenshots, trailers, pricing display, and refund-related disclosures.
**Usage:** "Storefront requirements rejected the trailer for uncaptured gameplay footage."
**Related:** platform holders, certification, marketing materials, regional listings
**Plain:** A game store has rules for how a game's page must look: its screenshots, trailers, price display and information about refunds. Pages that break the rules get rejected.
**Simple:** You upload a trailer full of fancy movie scenes not from the actual game. The store refuses it until you show real play.

### cutscene (cinematic, in-engine cinematic)
**Meaning:** A scripted, usually non-interactive sequence that advances the story, authored on a sequencer timeline with camera cuts, animation, audio and events. In-engine cutscenes render in real time; pre-rendered ones play as video.
**Usage:** "Make the cutscene in-engine so the player's equipped armour shows up."
**Related:** sequencer timeline, cine camera (filmback, focal length, sensor size), dialogue system, game state
**Plain:** A short movie-like scene in a game where the player watches the story instead of playing.
**Simple:** Like a short film shown between rounds of a game show, where the contestants stop playing and just watch.

### game object (GameObject, actor, node)
**Meaning:** The basic placeable thing in a scene, with a transform, to which components or scripts attach behaviour and data. Engines name it differently: GameObject in Unity, Actor in Unreal, Node in Godot.
**Usage:** "Make the pickup a game object with a trigger collider and a rotate script."
**Related:** transform, scene, component, prefab
**Plain:** Any single thing in a game world, like a player, a tree or a door, that can be given looks and behaviours.
**Simple:** Like a blank action figure you can give clothes, a voice and moves by snapping on parts.

### scene (level, map)
**Meaning:** A container of game objects, lighting and settings that is loaded as a unit, such as a level, menu or test map. Games load, unload and stream scenes, sometimes several at once additively.
**Usage:** "Load the boss arena as an additive scene so the hub stays in memory."
**Related:** game object, level streaming, game state, prefab
**Plain:** One chunk of a game world loaded at a time, like a single level or the main menu, with everything placed in it.
**Simple:** Like one stage set in a theatre, swapped out between acts.

### transform (position, rotation, scale)
**Meaning:** The component storing an object's position, rotation and scale, usually relative to a parent so objects form a hierarchy. The engine combines them into a matrix that maps local coordinates to world space.
**Usage:** "Parent the weapon to the hand bone so its transform follows the animation."
**Related:** game object, model-view-projection (MVP), quaternion, scene graph
**Plain:** The information about where an object is in a game world, which way it is turned, and how big it is.
**Simple:** Like a sticky note on a toy saying where on the table it sits, which way it faces and how much it's shrunk.

### Update, FixedUpdate and LateUpdate (per-frame callbacks)
**Meaning:** Engine lifecycle callbacks, named this way in Unity: Update runs once per rendered frame for general logic, FixedUpdate runs at a fixed timestep for physics, and LateUpdate runs after all Updates, for example for cameras following animated objects.
**Usage:** "Apply forces in FixedUpdate and move the camera in LateUpdate so it doesn't jitter."
**Related:** game loop, fixed timestep, delta time, engine tick
**Plain:** Hooks where game code runs: one every screen refresh, one at a steady physics rhythm, and one after everything else has moved.
**Simple:** Like a school day: lessons every period, a fixed bell for breaks, and tidying up after everyone's left.

### cinematic sequencer (timeline editor)
**Meaning:** An engine editor for authoring time-based sequences on tracks, keyframing cameras, character animation, audio, visibility and gameplay events, then playing them in-game; Unreal's Sequencer and Unity's Timeline are common examples.
**Usage:** "Put the door opening and the music sting on the same sequencer track so they stay in sync."
**Related:** cutscene (cinematic, in-engine cinematic), keyframe, cine camera (filmback, focal length, sensor size), animation curve
**Plain:** A tool where designers lay out what happens and when in a scene, like camera moves, music and characters, on a timeline.
**Simple:** Like a video-editing app, but the clips are game characters, cameras and sounds inside the game world.

### tags and layers (object tags, physics layers)
**Meaning:** Lightweight labels attached to game objects: tags identify kinds of objects for lookups and logic ("Enemy", "Pickup"), while layers group objects so physics, raycasts, rendering and cameras can include or ignore them through bitmasks.
**Usage:** "Put the trigger volumes on their own layer so the bullet raycasts ignore them."
**Related:** game object (GameObject, actor, node), collision layer / mask, raycasting, bitmask
**Plain:** Labels you stick on things in a game so code can find them or decide which things should bump into, see or ignore each other.
**Simple:** Like colored stickers on boxes in a warehouse: red means fragile, blue means skip the scanner.

### GameMaker (GML, GameMaker Language)
**Meaning:** A game engine focused on 2D games, with a built-in room editor, sprite tools and its own scripting language, GML, plus a drag-and-drop visual mode; known for fast iteration and many successful indie titles.
**Usage:** "For a small 2D platformer, GameMaker gets us to a playable build in a weekend."
**Related:** game engine (engine framework vs custom engine), sprite, visual scripting (node-based scripting), indie
**Plain:** A program for making mostly 2D games, with its own simple coding language and drag-and-drop tools aimed at quick, small projects.
**Simple:** Like a craft kit for 2D games: the drawing table, the glue and the instructions all come in one box.

### Roblox Studio (Luau)
**Meaning:** The free editor used to build and publish experiences on the Roblox platform, scripted in Luau, a fast, gradually typed language derived from Lua, with hosting, multiplayer and monetization provided by the platform.
**Usage:** "Turn on strict mode in Luau; the type checker catches half the bugs in our Roblox scripts."
**Related:** Lua (game scripting language), user-generated content (UGC), UEFN (Unreal Editor for Fortnite), game engine (engine framework vs custom engine)
**Plain:** The tool for making games that run inside Roblox. Creators write instructions in Luau, a simple programming language, and Roblox runs and hosts the games.
**Simple:** Like building your own ride inside a theme park that already supplies the land, power and visitors.

### UEFN (Unreal Editor for Fortnite)
**Meaning:** A version of the Unreal Editor for creating and publishing custom islands that run inside Fortnite, using Unreal tools, Fortnite assets and devices, and the Verse language, with payouts based on player engagement.
**Usage:** "We prototyped the mode in Creative, then moved to UEFN for custom meshes and Verse logic."
**Related:** Verse (programming language), user-generated content (UGC), Roblox Studio (Luau), Unreal Engine
**Plain:** An editing tool that lets people build their own game maps and modes that players can play inside Fortnite.
**Simple:** Like being handed the keys to a popular playground and allowed to build new games inside it.

### Lua (embedded scripting language)
**Meaning:** A small, fast, embeddable scripting language with a simple C API, widely used to script gameplay, UI and mods on top of native engines; LuaJIT adds a just-in-time compiler for extra speed.
**Usage:** "Expose the inventory API to Lua so designers can write quest logic without rebuilding the engine."
**Related:** scripting language integration (managed layers, C# / Lua style scripting), modding, LuaJIT, hot reload (live code reloading)
**Plain:** A lightweight programming language that games often build in so designers and modders can change behavior without touching the main engine code.
**Simple:** Like a remote control that lets you change the TV channel without opening up the TV.

### asset store (engine marketplace, Fab)
**Meaning:** An online storefront tied to an engine where creators buy, sell or download free assets such as models, textures, sound, plugins and templates; examples are the Unity Asset Store and Epic's Fab.
**Usage:** "Grab a placeholder pack from the asset store for the prototype, and check the licence before it ships."
**Related:** middleware, asset pipeline (import pipeline), licensing, placeholder art
**Plain:** An online shop inside the world of a game engine where developers buy or download ready-made art, sounds and tools for their games.
**Simple:** Like a furniture store for game builders: you buy a ready-made chair instead of carving one yourself.

### debug camera (free camera, detached camera)
**Meaning:** A runtime camera that detaches from the player so developers can fly freely through the running game, often while gameplay, culling and streaming keep using the player's viewpoint, to inspect geometry, AI or visibility problems.
**Usage:** "Toggle the debug camera and fly behind the wall; you'll see the occlusion culling pop."
**Related:** camera manipulation (fly camera), debug draw, occlusion culling, frame stepping (frame advance)
**Plain:** A special camera developers use while the game runs to float around freely and look at things the player normally can't see.
**Simple:** Like a drone you launch from your car to see the traffic jam from above while still sitting in it.

### frame stepping (frame advance)
**Meaning:** A debugging feature that pauses the game loop and advances it exactly one frame per key press, letting developers inspect animation, physics, collisions and timing issues that happen too fast to see at full speed.
**Usage:** "Pause and frame-step through the hit; the hitbox comes out one frame after the damage event."
**Related:** game loop, time scale (slow motion, bullet time), debug camera (free camera, detached camera), frame data (startup, active, recovery frames)
**Plain:** A way to freeze a game and move it forward one picture at a time, so developers can see exactly what happened in a quick moment.
**Simple:** Like flipping a flipbook one page at a time to see exactly when the ball touches the ground.

### in-game bug reporter (bug capture tool)
**Meaning:** A tool built into development or test builds that files a bug with one key press, automatically attaching a screenshot or video, player position, build number, logs and game state so testers' reports are reproducible.
**Usage:** "Use the in-game bug reporter, it grabs the coordinates and build ID so we can teleport straight there."
**Related:** bug report (defect report, issue), repro steps and repro rate, crash reporting (crash dumps, telemetry for crashes), QA (quality assurance)
**Plain:** A button inside a test version of a game that sends a problem report with a picture, the player's location and other details collected automatically.
**Simple:** Like a store receipt printer that also snaps a photo of the shelf when something is missing.

### Perforce (Helix Core, P4)
**Meaning:** A centralized version control system widely used in game studios because it handles huge repositories and large binary assets well, supports exclusive file locking, and lets users sync only the parts of a depot they need.
**Usage:** "Art lives in Perforce; sync the content stream before you open the level."
**Related:** version control (VCS, source control), changelist (CL), exclusive checkout (file locking), Git LFS (Large File Storage)
**Plain:** A system that keeps every version of a game's files on a central server, built to cope with very large art and level files.
**Simple:** Like a library that holds the master copy of every book and tracks who borrowed which page.

### changelist (CL, submitted change)
**Meaning:** In Perforce, a numbered set of file changes that is submitted atomically; studios refer to builds and fixes by CL number, and pending changelists can be shelved so others can review or test them before submission.
**Usage:** "The crash started in CL 48213; back that changelist out and rebuild."
**Related:** Perforce (Helix Core, P4), Git commit (changeset), shelving, version control (VCS, source control)
**Plain:** A bundle of file edits saved to the shared project together, with a number so the team can point to exactly which change did what.
**Simple:** Like a numbered delivery slip listing every item that arrived in one shipment.

### exclusive checkout (file locking, binary asset locking)
**Meaning:** A version-control mode where only one person at a time can edit a file, used for binary assets such as levels, textures and animations that cannot be merged, so conflicting edits are prevented rather than resolved later.
**Usage:** "The main level is exclusive checkout; ask in chat before you grab the lock."
**Related:** Perforce (Helix Core, P4), Git LFS (Large File Storage), merge conflict, version control branch strategy for assets (Perforce-style branching)
**Plain:** A rule that only one person can change a certain file at a time, because some files like art and maps can't be combined if two people edit them.
**Simple:** Like a single key to the paint room: whoever has it paints, everyone else waits their turn.

### Git LFS (Large File Storage)
**Meaning:** A Git extension that replaces large binary files in the repository with small pointer files and stores the real content on a separate server, downloading it on checkout; it also offers file locking for unmergeable assets.
**Usage:** "Track .psd and .fbx with Git LFS or the repo will balloon past a hundred gigabytes."
**Related:** Git, exclusive checkout (file locking, binary asset locking), Perforce (Helix Core, P4), Git repository (code repository)
**Plain:** An add-on to the Git versioning tool that keeps big files like images and 3D models in separate storage, so the main project stays small and fast.
**Simple:** Like leaving a note saying 'sofa is in the garage' instead of keeping the sofa in your hallway.

### broken build (red build, build break)
**Meaning:** A state where a submitted change stops the game or tools from compiling, cooking or starting, blocking the whole team; studios usually require the person who broke it to fix or revert immediately.
**Usage:** "Nobody submit, the build is red; someone checked in a header without the matching source file."
**Related:** build farm / CI for games (automated build machines), automated smoke tests (build health checks), changelist (CL, submitted change), revert
**Plain:** When someone's change stops the shared version of the game from being built or run, so nobody else can work with the latest version until it's fixed.
**Simple:** Like one cook adding salt to the shared sugar jar: everyone's dessert is ruined until it's replaced.

### automated gameplay testing (functional tests, test bots)
**Meaning:** Tests that drive the running game with scripts or bots, walking levels, triggering abilities or playing matches, and assert that gameplay still works, catching regressions such as blocked paths, broken quests or crashes without manual play.
**Usage:** "The nightly bots run every level start to finish; three got stuck on the new bridge."
**Related:** automated smoke tests (build health checks), soak test (long-running stability test), playtesting, regression testing
**Plain:** Computer-controlled players that play the game on their own each night to check nothing broke, instead of people testing everything by hand.
**Simple:** Like a robot that walks every aisle of a store each night to make sure no doors are jammed.

### Verse (programming language)
**Meaning:** A statically typed programming language from Epic Games with functional-logic features such as failure contexts and built-in concurrency, used to script gameplay in UEFN and planned for wider use in Unreal Engine.
**Usage:** "Write the scoring logic in Verse and expose the round timer as an editable device property."
**Related:** UEFN (Unreal Editor for Fortnite), scripting language integration (managed layers, C# / Lua style scripting), concurrency, Lua (embedded scripting language)
**Plain:** A programming language made for building game logic in Fortnite's creator tools, designed to handle actions that happen over time.
**Simple:** Like the rulebook language you use to tell a custom Fortnite game how to keep score and when rounds end.

### CryEngine
**Meaning:** A high-end 3D game engine known for advanced real-time lighting, dense vegetation and large outdoor worlds; it is source-available under a royalty-based licence and was the origin of Lumberyard, which later became O3DE.
**Usage:** "The studio's in-house tech started as a CryEngine fork, so the terrain system still looks familiar."
**Related:** game engine (engine framework vs custom engine), engine licensing (per-seat / royalty models), O3DE (Open 3D Engine), source-available engine builds (engine source access)
**Plain:** A powerful engine for making realistic 3D games, famous for its detailed forests and lighting.
**Simple:** Like a professional film studio for games, built for lush, photo-like outdoor scenes.

### Source engine (Source 2)
**Meaning:** Valve's game engine family: Source powered games such as Half-Life 2 and Team Fortress 2 and is known for its physics and modding scene, while Source 2 runs Dota 2, Half-Life: Alyx and Counter-Strike 2.
**Usage:** "Map it in Hammer; Source 2 bakes the lighting when you compile the map."
**Related:** game engine (engine framework vs custom engine), modding, level editor, id Tech
**Plain:** The engine Valve uses to build its own games, also popular with players who make their own maps and mods.
**Simple:** Like a car maker's own chassis that it keeps reusing and upgrading for each new model.

### Frostbite
**Meaning:** Electronic Arts' proprietary in-house game engine, originally built at DICE for Battlefield, known for destruction and large-scale multiplayer, and used across many EA franchises rather than licensed to outside developers.
**Usage:** "Frostbite's destruction tech was built for shooters, so the racing team had to add their own vehicle tooling."
**Related:** game engine (engine framework vs custom engine), proprietary engine, destruction (destructible environments), AAA games
**Plain:** A game engine owned by one big publisher and used only for its own games, best known for buildings that can be blown apart.
**Simple:** Like a restaurant chain's secret kitchen setup that only its own chefs are allowed to use.

### id Tech
**Meaning:** id Software's engine line, from the Doom and Quake engines to the Vulkan-based id Tech 7 and id Tech 8, known for very high frame rates; older versions were released as open source and spawned many derived engines.
**Usage:** "Most of the old Quake ports trace back to the open-sourced id Tech code."
**Related:** game engine (engine framework vs custom engine), Source engine (Source 2), Vulkan, open source
**Plain:** The engines behind the Doom and Quake games, famous for running fast. Older versions were given away freely and reused in many other games.
**Simple:** Like a famous race-car engine design whose old blueprints were published and copied by hobby builders everywhere.

### Bevy
**Meaning:** A free, open-source game engine written in Rust and built around a data-oriented entity-component-system, where game logic is plain Rust systems scheduled in parallel; it is code-first, with an editor still in development.
**Usage:** "In Bevy the player is just an entity with a Velocity component and a movement system queries it."
**Related:** ECS (entity-component-system), Rust, data-oriented design, game engine (engine framework vs custom engine)
**Plain:** A free game-making toolkit for the Rust programming language, where you build games by writing code rather than in a visual editor.
**Simple:** Like a box of well-labelled engine parts for skilled builders, rather than a car ready to drive.

### Defold
**Meaning:** A free, source-available, lightweight game engine scripted in Lua, focused on 2D and mobile, web and console targets, known for small builds, a built-in editor and fast startup times.
**Usage:** "Defold's HTML5 build came in under five megabytes, perfect for the web portal."
**Related:** Lua (embedded scripting language), game engine (engine framework vs custom engine), HTML5 games, mobile games
**Plain:** A free and small game engine, aimed mostly at 2D games for phones and web browsers, where games stay tiny to download.
**Simple:** Like a compact travel toolkit: fewer tools than a full workshop, but it fits in your pocket.

### MonoGame (XNA)
**Meaning:** An open-source C# game framework that reimplements Microsoft's discontinued XNA API, providing graphics, audio, input and content pipeline primitives for building games in code across desktop, mobile and consoles.
**Usage:** "Our XNA-era game ported to MonoGame with barely any changes, since the API is the same."
**Related:** C#, game framework, raylib, game engine (engine framework vs custom engine)
**Plain:** A free code toolkit for making games in the C# language, continuing an older Microsoft toolkit called XNA, with no visual editor.
**Simple:** Like an old favourite recipe book reprinted and updated so new kitchens can still use it.

### LÖVE (Love2D)
**Meaning:** A free, open-source framework for 2D games scripted in Lua, offering simple callbacks for loading, updating and drawing plus graphics, audio and physics modules; popular for game jams and learning.
**Usage:** "For the jam we used LÖVE: love.update, love.draw and a few tables were all we needed."
**Related:** Lua (embedded scripting language), game jam, Pygame, raylib
**Plain:** A free, simple toolkit for making 2D games with the Lua language, popular for short game-making contests and beginners.
**Simple:** Like a sketchbook and pencil for games: quick to start, nothing fancy in the way.

### Phaser
**Meaning:** An open-source JavaScript and TypeScript framework for 2D browser games, rendering with WebGL or Canvas and providing scenes, sprites, tweens, input, audio and lightweight physics.
**Usage:** "It's a Phaser game, so it runs in any mobile browser without an app store install."
**Related:** HTML5 games, WebGL, tweening (tween), JavaScript
**Plain:** A free code toolkit for making 2D games that run right inside a web browser.
**Simple:** Like making a game that opens from a link, the way a web page does, with nothing to install.

### raylib
**Meaning:** A small, open-source C library for making games and graphics programs with a simple, readable API for windows, drawing, input, audio and basic 3D, with no editor; it has bindings for dozens of languages and is common in teaching.
**Usage:** "Students start in raylib; DrawRectangle and a game loop teach more than a full engine."
**Related:** game loop, MonoGame (XNA), SDL (Simple DirectMedia Layer), LÖVE (Love2D)
**Plain:** A simple free code library for making games, designed so beginners can draw shapes and handle the keyboard with very little code.
**Simple:** Like a basic set of building blocks instead of a finished toy, great for learning how things work.

### Pygame
**Meaning:** A long-standing open-source Python library for 2D games built on SDL, providing windows, drawing, sprites, sound and input; common in teaching and prototyping, with the community fork pygame-ce widely used.
**Usage:** "Our first prototype was Pygame; once the loop felt right we rebuilt it in the engine."
**Related:** SDL (Simple DirectMedia Layer), Python, LÖVE (Love2D), prototype (gameplay prototype, paper prototype)
**Plain:** A free toolkit for making simple 2D games in the Python programming language, often used in classes and first projects.
**Simple:** Like a beginner's model kit: you learn how the pieces fit before building something big.

### O3DE (Open 3D Engine)
**Meaning:** An open-source, Apache-licensed 3D game and simulation engine governed by the Open 3D Foundation under the Linux Foundation, descended from Amazon Lumberyard, with a modular Gem system and a physically based renderer.
**Usage:** "O3DE has no royalties, so the simulation team can ship it inside the product."
**Related:** CryEngine, game engine (engine framework vs custom engine), open source, engine licensing (per-seat / royalty models)
**Plain:** A free, open 3D engine for games and simulations, run by a non-profit group, with no fees for using it.
**Simple:** Like a community-owned workshop where anyone can use the big machines without paying rent.

### RPG Maker
**Meaning:** A series of engines for making classic 2D, tile-based role-playing games with ready-made battle systems, maps and event commands, needing little or no programming; recent versions accept JavaScript plugins.
**Usage:** "The demo is RPG Maker; the default battle system got us playable in a week."
**Related:** RPG (role-playing game), JRPG and CRPG, tilemap, event system
**Plain:** A program for making old-style role-playing games with maps and turn-based battles, mostly by clicking instead of coding.
**Simple:** Like a board game kit with a ready board and pieces, where you just write your own story.

### game DRM (copy protection for games, Denuvo)
**Meaning:** Copy-protection and anti-tamper layers wrapped around a game's executable, such as store DRM wrappers or Denuvo, that tie the game to a licence and obfuscate code to delay cracking, sometimes criticized for performance and preservation costs.
**Usage:** "Launch with Denuvo, and plan to remove it once the crack window has passed."
**Related:** DRM (digital rights management), anti-cheat, code obfuscation, storefront requirements (store metadata and policies)
**Plain:** Protection built into a game to stop people copying it without paying, mostly to delay pirated versions in the first weeks after release.
**Simple:** Like a tamper-proof seal and lock on a box, meant to keep it shut for the first weeks in the shop.

### export and build settings (target platform)
**Meaning:** The engine options that decide what kind of build you produce: target platform, included scenes, icon, product name, version, architecture and compression. Wrong settings often cause builds that won't start or miss content.
**Usage:** "Check the build settings, the new level isn't in the scene list."
**Related:** build, build profile, target platform, packaging
**Plain:** The choices you make before turning a game project into something people can install and run, including which devices it's for.
**Simple:** Ordering a printed photo album: you pick the size, the cover and which pictures go in before it's made.

### SDK setup for Android builds (JDK, NDK, keystore)
**Meaning:** Installing what an engine needs to build for Android: the Android SDK, a Java Development Kit, often the NDK for native code, and a keystore with the key that signs the app. Version mismatches are a common cause of failed builds.
**Usage:** "The export fails because the engine can't find the JDK, set the path in the editor settings."
**Related:** Android SDK, keystore, APK, Android App Bundle
**Plain:** Before a game can be made into a phone app, a few extra tools have to be installed, plus a digital signature that proves who made it.
**Simple:** Before baking for a market you need the oven, the tins and your own name sticker for the packaging.

### iOS build from an engine (Xcode project, signing)
**Meaning:** Engines typically export an Xcode project for iOS, which is then built on a Mac with Xcode. Installing or publishing it requires code signing with a certificate and provisioning profile from an Apple developer account.
**Usage:** "The engine export worked, but Xcode fails on signing because the profile expired."
**Related:** Xcode, code signing, provisioning profile, TestFlight
**Plain:** Putting a game on an iPhone takes an extra step in Apple's own software and a digital stamp showing you're allowed to.
**Simple:** You assemble the parcel at home, but the courier only accepts it once it has their official label with your account on it.

### Windows SmartScreen warning (unsigned game)
**Meaning:** A Windows prompt that warns players before running a downloaded program it doesn't recognize, common with unsigned or newly released indie games. Code signing and accumulated reputation, or distribution through a store, reduce it.
**Usage:** "Testers think the build is a virus because SmartScreen blocks it."
**Related:** code signing, installer, code signing certificate, distribution
**Plain:** A safety message from Windows saying it doesn't know this program yet, which can scare players off even when the game is harmless.
**Simple:** A guard stops a visitor nobody has seen before. With a known badge, or after many visits, they walk straight in.

### Linux and Steam Deck builds (Proton)
**Meaning:** A game can ship a native Linux build or rely on Proton, Valve's compatibility layer that runs Windows builds on Linux and Steam Deck. Either way, test controls, text size, video playback and anti-cheat on the device.
**Usage:** "It runs fine through Proton, so maybe skip the native Linux build for now."
**Related:** Proton, Steam Deck, Wine, anti-cheat
**Plain:** To play on Linux computers and the Steam Deck handheld, a game is either made for them or run through a translator.
**Simple:** A film can be dubbed into your language or shown with an interpreter. Both can work, but someone should watch it first.

### works in editor but not in build
**Meaning:** A common situation where the game runs in the engine editor but fails once exported. Typical causes are editor-only code or paths, scenes or files left out of the build, code stripping, letter case in paths and different startup order.
**Usage:** "Save files work in the editor but not in the build, I bet we're writing into the install folder."
**Related:** build, code stripping, log file, export and build settings
**Plain:** The game behaves on the developer's machine inside the tools, but breaks in the finished version players get.
**Simple:** A play runs well in the rehearsal room, then on tour a prop is missing because nobody packed it.

### case-sensitive file paths (Linux, Android, web)
**Meaning:** On Linux, Android and most web servers, Hero.png and hero.png are different files, while Windows and default macOS setups usually ignore case. A mismatched reference loads on the developer's PC and fails on the target.
**Usage:** "The texture is missing on Android because the code says Enemy and the folder says enemy."
**Related:** file path, asset loading, build, naming convention
**Plain:** Some devices treat capital and small letters in file names as different, so a tiny typo can make a picture or sound vanish.
**Simple:** One front desk accepts "smith" for "Smith". A stricter one says nobody by that name lives here.

### game log file (Player.log)
**Meaning:** A text file where a shipped game writes messages, warnings and errors with stack traces. Unity calls it Player.log, and developers ask players to attach such files to bug reports.
**Usage:** "Can you send your Player.log from right after the crash?"
**Related:** stack trace, crash report, logging, debugging
**Plain:** A diary the game keeps while running. When something goes wrong, developers read it to find out what happened.
**Simple:** A ship's logbook: after trouble, you flip to the last entries to see what happened just before.

### asset (game asset)
**Meaning:** Any content file a game uses, such as a model, texture, sound, animation, font or level. Engines import assets, give them settings and track references between them, and artists and programmers share them through version control.
**Usage:** "Don't rename that asset in the file explorer, you'll break every reference to it."
**Related:** asset pipeline, asset import settings, asset store, Git LFS
**Plain:** Any ingredient of a game that isn't program code, like a picture, a sound or a character model.
**Simple:** Props, costumes and music for a school play: none of them is the script, but the show needs them all.

### asset import settings (importer)
**Meaning:** Per-asset options that control how an engine converts a source file into its runtime format, such as texture compression and maximum size, model scale or audio streaming. They strongly affect quality, memory use and load time.
**Usage:** "The build is huge because every UI icon is imported uncompressed."
**Related:** asset, texture compression, asset pipeline, mipmaps
**Plain:** Choices about how the game engine should prepare each file, trading sharpness or sound quality against size.
**Simple:** Saving a holiday photo to email it: you choose full size or smaller before it goes out.

### project template (starter project)
**Meaning:** A prepared project with settings, basic scripts and sometimes sample content for a type of game, such as first person or 2D platformer. It saves setup time, but you inherit its choices and should know what's in it.
**Usage:** "Start from the third person template and rip out what we don't need."
**Related:** engine, sample project, boilerplate, prototyping
**Plain:** A ready-made starting point so you don't build a new game from a blank page.
**Simple:** A coloring book gives you the outlines. You fill them your way, but the shapes were chosen for you.

### console development kit (devkit)
**Meaning:** Special console hardware from the platform holder for running and debugging unreleased builds, with tools a retail console lacks. Access requires being an approved developer and accepting confidentiality terms.
**Usage:** "We only have two devkits, so book one before you test the memory crash."
**Related:** platform holder, certification, test kit, SDK
**Plain:** A special version of a game console that developers use to try out their unfinished games.
**Simple:** A test kitchen with extra thermometers and hatches, which you only get into if the restaurant chain has approved you.

### headless server build (dedicated server export)
**Meaning:** A build of the game that runs the simulation and networking without rendering, audio or a window, made to host matches on servers. Stripping graphics assets cuts memory use and cost.
**Usage:** "Export a headless build and put it in a container for the match servers."
**Related:** dedicated server, netcode, server authority, containerization
**Plain:** A version of the game with no picture or sound that only runs the rules, so a computer in a data center can host players.
**Simple:** A referee who keeps score and enforces the rules by radio, without needing to watch from a seat with a view.

### command-line arguments for games (launch options)
**Meaning:** Text parameters passed when a game starts, used to set resolution or window mode, enable debugging or start a server. Developers read them in code, and players add them through launcher settings.
**Usage:** "Add a launch argument that skips the intro so testing goes faster."
**Related:** launch options, dedicated server, debug build, configuration file
**Plain:** Extra instructions you give a game before it starts, such as open in a window.
**Simple:** Telling the taxi driver "take the back roads" as you get in, before the ride begins.

### scene file format (text vs binary scenes)
**Meaning:** How an engine stores scenes and levels on disk. Text formats, such as YAML-based or Godot's .tscn files, can be diffed and sometimes merged in version control, while binary files are smaller or faster to load but opaque.
**Usage:** "Force text serialization so we can see what actually changed in that scene."
**Related:** serialization, version control, merge conflict, scene
**Plain:** Levels can be saved as readable text or as compact machine data. Readable files make teamwork and fixing mistakes easier.
**Simple:** A handwritten recipe shows what was crossed out and changed. A sealed ready meal doesn't tell you what's different this time.
