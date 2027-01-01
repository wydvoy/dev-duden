### embedded scripting VM (script VM)
**Meaning:** A scripting interpreter or JIT embedded in the engine (Lua, Python, JS, custom bytecode) letting gameplay logic run without recompiling native code.
**Usage:** "We run gameplay abilities on an embedded Lua VM for fast iteration."
**Related:** script bindings, sandboxed scripts, script hot reload, bytecode compilation
**Plain:** A built-in program inside the game engine that runs scripts in an easier language, so gameplay rules can change without rebuilding the engine's core code.
**Simple:** A designer edits a text file to make a sword hit harder, restarts the level, and it works without rebuilding the whole game.

### script bindings (binding layer)
**Meaning:** The generated or hand-written layer exposing engine types and functions to the script VM, marshalling values across the boundary.
**Usage:** "The binding layer exposes the ECS world so scripts can spawn entities."
**Related:** embedded scripting VM, binding generation, native-managed interop, opaque handles
**Plain:** A connecting layer that lets scripts use the engine's objects and functions, converting values as they pass between the two sides.
**Simple:** A translator at a meeting lets the designer ask the engine to "spawn a dragon," and passes the answer back.

### binding generation
**Meaning:** Auto-producing binding glue from reflected type metadata or interface descriptions, keeping bindings in sync with engine APIs.
**Usage:** "Binding generation rebuilds the Lua wrappers whenever a header changes."
**Related:** script bindings, reflection-based bindings, reflection-based serialization, editor extensibility
**Plain:** Automatically producing the connecting code between engine and scripts from descriptions of the engine's types, so the connection stays up to date when the engine changes.
**Simple:** The engine adds a new "jump height" setting, and the script connection updates itself, so nobody types it by hand.

### reflection-based bindings
**Meaning:** Deriving script bindings from runtime type information instead of manual wrappers, so new properties are exposed automatically.
**Usage:** "Reflection-based bindings picked up the new component fields with no extra code."
**Related:** binding generation, property grid, type-tagged serialization, script bindings
**Plain:** Script connections built by reading the engine's own description of its types while running, instead of hand-written wrappers, so newly added properties appear in scripts automatically.
**Simple:** Add a "color" setting to a lamp, and scripts can change the lamp's color right away, with no extra work.

### native-managed interop (interop marshalling)
**Meaning:** Crossing the boundary between native engine code and managed/script objects, converting representations and managing lifetimes.
**Usage:** "Interop marshalling copies the vector across the boundary once per call."
**Related:** script bindings, script object lifetime, garbage collection bridging, value marshalling
**Plain:** Passing data and objects between the engine's fast core code and code running in a managed or script language, converting the format each side uses and tracking how long objects stay alive.
**Simple:** A list of numbers handed from the engine to a script gets rewritten in the script's format, like converting dollars to euros at a border.

### script object lifetime (GC bridging)
**Meaning:** Keeping native objects alive while scripts reference them and collecting them when scripts drop references, via handles or reference counting.
**Usage:** "Script object lifetime pins the entity until the script releases its handle."
**Related:** garbage collection bridging, opaque handles, generational index, object lifetime
**Plain:** Engine objects are kept alive while scripts still refer to them and cleaned up once scripts let go, tracked with stand-in tokens (handles) or by counting references.
**Simple:** A library book can't be recycled while someone still has it checked out; once returned and unwanted, it's cleared away.

### garbage collection bridging (handle pinning)
**Meaning:** Coordinating the script VM's collector with native memory so neither side frees an object the other still uses.
**Usage:** "Garbage collection bridging pins native buffers the VM may still touch."
**Related:** script object lifetime, opaque handles, free list, leak detection
**Plain:** Coordinating the script side's automatic memory cleanup with the engine's own memory, so neither side frees something the other side is still using.
**Simple:** Two roommates share a fridge: neither throws out the milk until both confirm they're done with it.

### opaque handles in scripts
**Meaning:** Representing native objects in scripts as integer handles rather than wrapped objects, avoiding marshalling cost and lifetime ambiguity.
**Usage:** "Pass the entity as an opaque handle; scripts never see the raw pointer."
**Related:** script object lifetime, generational index, entity handle, script bindings
**Plain:** Scripts refer to engine objects by plain numbers instead of wrapped copies of them. This avoids conversion costs and confusion over who owns the object.
**Simple:** A coat check ticket: you hold number 17, not the coat, and hand the ticket over when you need it.

### value marshalling
**Meaning:** Converting values between native and script representations (strings, arrays, structs) at the binding boundary.
**Usage:** "Value marshalling converts the C++ vector into a script table per call."
**Related:** native-managed interop, script bindings, binding generation, script memory management
**Plain:** Converting values such as text, lists or grouped data between the engine's format and the script's format whenever they cross from one side to the other.
**Simple:** Each time a shopping list goes from the engine to the script, it gets rewritten in the script's handwriting.

### sandboxed scripts
**Meaning:** Running scripts with restricted capabilities (no raw file or network access unless granted) so untrusted content can't damage the host.
**Usage:** "Sandboxed scripts get a limited API surface with explicit file grants."
**Related:** capability model, mod loading, embedded scripting VM, plugin architecture
**Plain:** Scripts run with limited powers, with no direct access to files or the network unless allowed, so untrusted content cannot harm the main program or computer.
**Simple:** A downloaded game level can move doors and spawn enemies, but cannot open your photos folder.

### capability model (permissions)
**Meaning:** Declaring what a script or plugin may do (files, network, UI) enforced at load time and shown to users.
**Usage:** "The capability model asks permission before a mod opens a network socket."
**Related:** sandboxed scripts, mod manifest, plugin architecture, mod loading
**Plain:** A script or plugin states up front what it may do, such as using files, the network or the screen. The engine enforces this when loading it and shows the list to users.
**Simple:** Installing a mod pops up: "This mod wants internet access. Allow?" Saying no keeps it offline.

### plugin architecture
**Meaning:** Structuring the engine so features load as separate modules at runtime or link time, extending behavior without touching core code.
**Usage:** "The plugin architecture lets audio vendors ship their mixer as a module."
**Related:** dynamic loading, plugin API surface, plugin lifecycle, mod loading
**Plain:** Designing an engine so features come as separate add-on pieces loaded while running or when built, adding behavior without changing the core code.
**Simple:** Like adding a new lens to a camera body: the camera gains a feature without being taken apart.

### dynamic loading (shared library)
**Meaning:** Loading code at runtime from DLLs/shared objects, resolved by symbol or registered factory, enabling plugins without relinking.
**Usage:** "Dynamic loading scans the plugins folder and loads every DLL at startup."
**Related:** plugin architecture, plugin ABI stability, plugin discovery, static linking
**Plain:** Loading code from separate library files while the program runs, finding its functions by name or registration, so plugins work without rebuilding the main program.
**Simple:** At startup, the game checks a folder, finds a new add-on file, and switches it on, no reinstall needed.

### plugin ABI stability
**Meaning:** Keeping the binary interface between engine and plugins stable across versions so plugins don't need recompiling for every engine update.
**Usage:** "Plugin ABI stability means third-party modules survive engine patch releases."
**Related:** dynamic loading, plugin API surface, semantic versioning for plugins, C ABI
**Plain:** Keeping the low-level, compiled connection between engine and plugins unchanged across versions, so existing plugins keep working without being rebuilt after each engine update.
**Simple:** A phone charger keeps the same plug shape across new phone models, so old chargers still fit.

### plugin API surface
**Meaning:** The documented interfaces and callbacks a plugin implements or uses; the contract between engine and extension.
**Usage:** "Keep the plugin API surface small: everything else is internal."
**Related:** plugin architecture, public API surface, plugin lifecycle, C ABI
**Plain:** The documented set of functions and event hooks a plugin can use or must provide, acting as the agreement between the engine and its extensions.
**Simple:** A wall socket's shape is the deal: any appliance with the right plug works, whatever is inside the wall.

### plugin lifecycle (load, init, unload)
**Meaning:** The states a plugin passes through (discovered, loaded, initialized, active, unloaded) with defined callbacks at each transition.
**Usage:** "The plugin lifecycle guarantees init runs after all dependencies load."
**Related:** dynamic loading, plugin discovery, unload safety, module lifecycle
**Plain:** The stages a plugin goes through, from found, to loaded, set up, running, and finally removed, with a defined function called at each change of stage.
**Simple:** Like a hotel guest: checks in, unpacks, stays, then checks out, with front desk steps at each point.

### plugin discovery
**Meaning:** Scanning folders or manifests at startup to find available plugins and read their metadata before loading.
**Usage:** "Plugin discovery reads each DLL's metadata to check version compatibility."
**Related:** plugin lifecycle, dynamic loading, mod manifest, semantic versioning for plugins
**Plain:** At startup, the engine searches folders or description files to find available plugins and read their details before loading any of them.
**Simple:** Before a party, you read every RSVP card to see who's coming and what they'll bring, before opening the door.

### mod loading
**Meaning:** Loading user or third-party content modifications (assets, scripts, plugins) on top of the base game with conflict resolution.
**Usage:** "Mod loading applies load-order rules so later mods override earlier ones."
**Related:** mod manifest, mod dependency resolution, plugin architecture, sandboxed scripts
**Plain:** Loading changes made by players or other creators, such as new art, scripts or add-ons, on top of the base game, and settling which wins when two clash.
**Simple:** Two mods both change the knight's armor; the game follows the load order and uses the one loaded last.

### mod manifest
**Meaning:** A metadata file describing a mod (name, version, dependencies, load order) used by the loader to validate and arrange content.
**Usage:** "The mod manifest declares the mod's dependency on the base expansion."
**Related:** mod loading, mod dependency resolution, capability model, GUID
**Plain:** A small description file listing a mod's name, version, what it depends on and its load order, which the loader uses to check and arrange content.
**Simple:** A label on a care package: who it's from, version two, and "open after package A."

### mod dependency resolution
**Meaning:** Ordering and validating mods so dependencies load before dependents and conflicts are detected or resolved by priority.
**Usage:** "Mod dependency resolution topologically sorts the load order at launch."
**Related:** mod manifest, mod loading, dependency graph, semantic versioning for plugins
**Plain:** Arranging and checking mods so each one loads after the mods it needs, and spotting clashes or settling them by priority.
**Simple:** Putting on clothes: socks must go on before shoes. The game sorts mods the same way before starting.

### content mods vs code mods
**Meaning:** Distinguishing mods that swap assets/data from those adding executable code, since they have different safety and loading models.
**Usage:** "Content mods ship through the asset pipeline; code mods load as plugins."
**Related:** mod loading, asset pipeline, plugin architecture, data-driven design
**Plain:** Telling apart mods that only swap art or data from mods that add runnable code, because they need different safety checks and loading methods.
**Simple:** A new hat picture is just swapped in; a mod that adds new enemy behavior gets stricter checks before it runs.

### script hot reload (live scripting)
**Meaning:** Replacing script code in a running engine, re-binding changed functions while preserving state where possible.
**Usage:** "Script hot reload swapped the ability logic without restarting the level."
**Related:** hot reload, embedded scripting VM, editor extensibility, cvar
**Plain:** Swapping in changed script code while the engine keeps running, reconnecting the updated functions and keeping current game data where possible.
**Simple:** A designer fixes a jumping bug, saves, and the character jumps correctly at once, without restarting the level.

### editor extensibility
**Meaning:** Letting tools and workflows be extended by scripts or plugins (custom properties, panels, importers) without editing editor core.
**Usage:** "Editor extensibility lets designers add custom property editors as scripts."
**Related:** script bindings, plugin architecture, property grid, command palette extensions
**Plain:** Letting scripts or plugins add to the game editor, such as custom settings, panels or file importers, without changing the editor's own core.
**Simple:** A designer adds a "weather" panel to the level editor, so teammates can set rain with a slider.

### async scripts (coroutine scripting)
**Meaning:** Writing scripted logic as coroutines that yield while waiting, expressing async flows (wait, fade, spawn) linearly.
**Usage:** "Async scripts let the dialogue sequence await voice lines naturally."
**Related:** coroutine, fiber job, embedded scripting VM, event-driven architecture
**Plain:** Script logic is written so it can pause while waiting, like for a fade or a sound, and continue later. Step-by-step timed sequences read top to bottom.
**Simple:** A cutscene script: fade out, wait until the line is spoken, then show the hero, all written in simple order.

### script threading model
**Meaning:** Deciding whether the VM runs on the main thread, a worker, or per-world threads, and how callbacks reenter engine state.
**Usage:** "Our script threading model keeps the VM on the main thread for simplicity."
**Related:** main-thread ownership, deferred commands, embedded scripting VM, job system
**Plain:** The decision about where the script runner works, on the main game thread, a helper thread, or one per game world, and how its callbacks safely touch engine data.
**Simple:** All script work happens on the main lane of a road, so two cars never try to grab the same parking spot.

### reentrancy guard
**Meaning:** Preventing script callbacks from re-entering engine state at unsafe moments, e.g., queuing calls during iteration.
**Usage:** "The reentrancy guard defers script spawns issued mid-update."
**Related:** deferred commands, main-thread ownership, event bus, script callbacks
**Plain:** A safety check that stops scripts from changing engine data at a risky moment, for example by queueing their requests while the engine is going through a list.
**Simple:** While counting players in a room, new arrivals wait at the door until the count is finished.

### script error handling (exceptions across boundary)
**Meaning:** Catching script-level errors and translating them into engine diagnostics without crashing the host.
**Usage:** "Script error handling logs the Lua traceback and keeps the game running."
**Related:** crash handler, embedded scripting VM, error list, logging
**Plain:** Catching errors in scripts and turning them into engine error reports instead of letting them crash the whole program.
**Simple:** A broken mod quest throws an error; the game logs it and keeps running instead of closing.

### bytecode compilation
**Meaning:** Compiling script source to bytecode ahead of or at load time for faster startup and smaller parse work.
**Usage:** "Bytecode compilation cuts script load time on cold start."
**Related:** embedded scripting VM, tiered compilation, script hot reload, asset packaging
**Plain:** Converting script text into a compact, pre-digested form before or during loading, so scripts start faster and need less reading work.
**Simple:** Pre-chopped vegetables let dinner start right away, instead of chopping everything when guests arrive.

### tiered compilation (JIT tiers)
**Meaning:** Starting scripts in a fast interpreter and upgrading hot paths to JIT-compiled code as they prove valuable.
**Usage:** "Tiered compilation JITs the combat loop after it runs hot."
**Related:** bytecode compilation, embedded scripting VM, profiling, throughput
**Plain:** Scripts first run in a quick-start, slower mode. Parts that run very often are later converted into faster machine code while the game runs.
**Simple:** A new worker follows the manual slowly at first; for tasks done all day, they learn shortcuts and speed up.

### data-driven design (tables as data)
**Meaning:** Expressing content (items, abilities, dialogue) as data read by generic systems instead of hard-coded logic.
**Usage:** "Data-driven design lets designers tune the whole economy from tables."
**Related:** embedded scripting VM, asset pipeline, prefab, configuration scripting
**Plain:** Game content such as items, abilities and dialogue is written as data that general-purpose code reads, instead of being built into the code itself.
**Simple:** A designer changes a sword's price from 50 to 60 in a spreadsheet, and the shop updates with no code change.

### configuration scripting
**Meaning:** Using small scripts or expressive data files for engine/game configuration that would be tedious as static config.
**Usage:** "Configuration scripting generates variant loadouts from rules."
**Related:** engine configuration, cvar, data-driven design, asset pipeline
**Plain:** Using small scripts or flexible data files for engine or game settings that would be tedious to write out as fixed setting lists.
**Simple:** Instead of listing a hundred outfit combos by hand, a short rule says "mix every hat with every coat."

### WASM modules (WebAssembly plugins)
**Meaning:** Running sandboxed, portable plugins as WebAssembly modules with a defined host API, safe across platforms.
**Usage:** "WASM modules let us ship gameplay mods that run identically everywhere."
**Related:** sandboxed scripts, plugin architecture, capability model, dynamic loading
**Plain:** Plugins packaged as WebAssembly, a portable code format that runs in a sealed-off space and can only use functions the engine offers, working the same across platforms.
**Simple:** One mod file works on Windows, Mac and Linux alike, and can only touch what the game hands it.

### C ABI (cross-language interop)
**Meaning:** A stable C-callable interface used as the lingua franca between engine, plugins and other languages.
**Usage:** "Expose the plugin boundary over a C ABI so any language can link it."
**Related:** plugin ABI stability, native-managed interop, dynamic loading, plugin API surface
**Plain:** A stable way of calling functions that follows the C language's simple rules, used as the common meeting point so the engine, plugins and code in other languages can call each other.
**Simple:** Travelers from many countries all speak simple English at the airport, so everyone can be understood.

### unload safety (unload dependencies)
**Meaning:** Ensuring plugins and scripts can unload without dangling references: draining jobs, cancelling timers, releasing handles.
**Usage:** "Unload safety waits for in-flight script jobs before unmapping the DLL."
**Related:** plugin lifecycle, job cancellation, graceful shutdown, dynamic loading
**Plain:** Making sure plugins and scripts can be removed without leaving anything pointing at them: finishing their running work, cancelling their timers and releasing what they hold.
**Simple:** Before a food truck leaves the fair, it serves waiting customers, cancels future orders and returns its rented tables.

### plugin state persistence
**Meaning:** Saving and restoring a plugin's or mod's user data across sessions in its own storage namespace.
**Usage:** "Plugin state persistence keeps the mod's settings between launches."
**Related:** engine configuration, mod manifest, graceful shutdown, cvar
**Plain:** Saving a plugin's or mod's user data between sessions and loading it back later, kept in its own separate storage area.
**Simple:** You set a mod's map to dark mode, close the game, and next time it's still dark.

### script callbacks (native to script)
**Meaning:** The engine invoking script functions in response to events (collisions, timers, input) through the binding layer.
**Usage:** "Register a script callback so the ability fires when the projectile hits."
**Related:** script bindings, event bus, embedded scripting VM, reentrancy guard
**Plain:** The engine calls functions in scripts when events happen, such as collisions, timers or button presses, through the connecting layer between them.
**Simple:** An arrow hits a barrel and the game rings the script's doorbell: "something hit you," so the barrel explodes.

### script memory management
**Meaning:** Budgeting and limiting the VM's heap so scripts cannot exhaust engine memory, with quotas per realm or mod.
**Usage:** "Script memory management caps each mod's VM heap at 256 MB."
**Related:** memory budget, embedded scripting VM, garbage collection bridging, sandboxed scripts
**Plain:** Setting and enforcing a memory budget for scripts so they cannot use up all the engine's memory, with limits per mod or area.
**Simple:** Each mod gets its own fixed-size shelf; one messy mod can't fill the whole storeroom.

### script profiling
**Meaning:** Measuring script execution time and allocations per function or realm to find slow gameplay logic.
**Usage:** "Script profiling shows the pathfinding callback dominates VM time."
**Related:** profiling, job profiling, embedded scripting VM, script memory management
**Plain:** Measuring how much time and memory each script function or area uses, to find gameplay logic that slows the game down.
**Simple:** A stopwatch on every worker shows one person sorting mail takes most of the day.

### script debugging (breakpoints, REPL)
**Meaning:** Tooling for stepping through, breakpointing and interactively evaluating script code inside the running engine.
**Usage:** "Script debugging lets us pause the ability script and inspect its state."
**Related:** embedded scripting VM, error list, script error handling, editor tools
**Plain:** Tools for pausing script code inside the running engine, moving through it step by step, and typing commands to check or try things live.
**Simple:** The game freezes right when the boss attacks, and you look at the boss's health and plans before resuming.

### bytecode vs tree-walking
**Meaning:** The VM design choice between compiling source to bytecode for speed or interpreting a parse tree for simplicity and dynamic behavior.
**Usage:** "Bytecode vs tree-walking decided our load time versus flexibility tradeoff."
**Related:** bytecode compilation, embedded scripting VM, tiered compilation, script hot reload
**Plain:** A design choice for a script runner: convert code into compact instructions for speed, or step through its sentence structure directly for simplicity and flexibility.
**Simple:** Translate a cookbook once for fast cooking, or read the original and work out each sentence as you go.

### serialized script state
**Meaning:** Persisting script-side data (variables, mod settings, runtime state) alongside saves with stable keys.
**Usage:** "Serialized script state stores the mod's inventory in the save file."
**Related:** plugin state persistence, type-tagged serialization, engine configuration, graceful shutdown
**Plain:** Saving script data, such as variables, mod settings and current progress, with the game's save files, using names that stay the same so it loads back correctly.
**Simple:** A mod's extra backpack holds three potions; after saving and reloading, the potions are still there.

### asset overrides (mod overrides)
**Meaning:** Letting mods replace base assets by path or GUID, with fallback to the original when the override is absent.
**Usage:** "Asset overrides let the mod swap the helmet texture without touching base files."
**Related:** mod loading, GUID, redirectors, asset database
**Plain:** Mods replace the game's original files, like images or sounds, by matching their name or ID. When no replacement exists, the original is used.
**Simple:** A mod swaps the helmet picture for a pirate hat. Remove the mod and the normal helmet returns.

### engine build tool (module build rules)
**Meaning:** Engine-specific build tooling that reads per-module rule files declaring dependencies, includes and platform settings, then generates IDE project files and drives the compiler and linker for the engine and game modules.
**Usage:** "Add the module to the dependency list in its build rules, otherwise the linker can't find the symbols."
**Related:** unity build (jumbo build), module (mod), build graph (dependency graph)
**Plain:** The engine's own tool that reads a description of each code part and its needs, then builds the whole program.
**Simple:** A head chef reads each dish's recipe card and tells every cook what to prepare and in which order.

### monolithic vs modular builds
**Meaning:** Two ways to link an engine: a monolithic build links all modules into one executable for shipping speed and optimisation, while a modular build keeps modules as separate dynamic libraries for faster iteration and hot reload in development.
**Usage:** "Editor builds are modular for hot reload; the shipping game is monolithic."
**Related:** shared library (dynamic library), hot reload (live code reloading), module (mod)
**Plain:** Either packing the whole program into one file, or keeping it as many separate pieces that can be swapped easily.
**Simple:** A glued model ship versus a LEGO ship you can take apart and rebuild.

### Luau (Roblox scripting language)
**Meaning:** An open-source language derived from Lua 5.1 and developed by Roblox, with gradual typing, a faster interpreter, optional native code generation and strong sandboxing. Other games also embed it as a scripting or mod language.
**Usage:** "We picked Luau over plain Lua for the type checker and the sandbox."
**Related:** embedded scripting VM, sandboxed scripts, script debugging, capability model
**Plain:** A programming language for games, based on the older language Lua. It finds more mistakes early and keeps foreign code locked in.
**Simple:** A familiar bicycle, now with better gears, lights and a helmet included.

### AngelScript (embedded scripting language)
**Meaning:** A statically typed scripting library with C++-like syntax that binds easily to native functions and classes. Its popular Unreal Engine integration by Hazelight adds fast reloading of gameplay code.
**Usage:** "With AngelScript the designers change ability code and see it in the running game."
**Related:** embedded scripting VM, script bindings, script hot reload, Luau
**Plain:** A small programming language that is built into games. It lets teams change game rules quickly without rebuilding everything.
**Simple:** Changing the text on a chalkboard menu instead of reprinting the whole menu.

### P/Invoke (Platform Invocation Services, DllImport)
**Meaning:** The .NET mechanism for calling functions in native libraries from C# by declaring their signature. Engines and plugins use it to reach C or C++ code; wrong types or calling conventions cause crashes that managed code can't catch.
**Usage:** "The P/Invoke signature uses int where the library expects a 64-bit size, hence the crash."
**Related:** native-managed interop, C ABI, value marshalling, garbage collection bridging
**Plain:** A way for C# programs to use functions written in another language. Both sides must describe the data in exactly the same way.
**Simple:** Ordering abroad with a phrasebook: one wrong word and you get something very different.

### interop overhead (native call overhead, marshalling overhead)
**Meaning:** The time lost each time a script calls engine code or the reverse, through argument conversion, checks and lost optimization. Passing whole arrays in one call is much cheaper than thousands of tiny calls.
**Usage:** "The script isn't slow, the interop overhead is: it asks for the position 20,000 times a frame."
**Related:** value marshalling, script bindings, script profiling, native-managed interop
**Plain:** Every switch between two programming worlds costs a little time. Doing it thousands of times adds up.
**Simple:** Going through airport security for each sock, instead of once with the whole suitcase.

### NaN boxing (NaN tagging)
**Meaning:** A trick used by script engines to store any value in 64 bits: real numbers are kept as doubles, while pointers, integers and booleans hide in the unused bit patterns of NaN. It keeps values compact but limits pointer size.
**Usage:** "With NaN boxing a script value fits in one register, so arrays of numbers need no allocation."
**Related:** tagged pointer, embedded scripting VM, value marshalling, bytecode compilation
**Plain:** The computer has many number codes that mean "not a number". Script engines use the spare ones to store other kinds of values.
**Simple:** Using the unused room numbers of a hotel as codes for the laundry and the kitchen.

### script execution budget (instruction limit, fuel metering)
**Meaning:** A limit on how many instructions or how much time a script may use before the engine pauses or stops it. It keeps an endless loop in a mod or user script from freezing the game.
**Usage:** "Give each mod callback a script execution budget and report the mod that exceeds it."
**Related:** sandboxed scripts, script profiling, async scripts, WASM modules
**Plain:** A script only gets a fixed amount of work. If it uses too much, it is stopped so the game keeps running.
**Simple:** A parking meter: when the coins run out, you have to move on.

### scripting backend (script execution backend)
**Meaning:** The way an engine turns managed or script code into something runnable, for example JIT compilation, an interpreter or ahead-of-time compiled native code. Platforms that forbid JIT, such as iOS and consoles, narrow the choice.
**Usage:** "It only fails with the ahead-of-time scripting backend, where that generic type was never generated."
**Related:** tiered compilation, bytecode compilation, bytecode vs tree-walking, build variants
**Plain:** The method used to make script code run on a device. Some devices allow only certain methods.
**Simple:** A play can be performed live, read aloud or shown as a recording, and some venues allow only recordings.

### game code DLL (hot-reloadable game library)
**Meaning:** Building gameplay code as a shared library that a small host program loads, unloads and reloads while state stays in host-owned memory. Changing data layouts between reloads corrupts that state.
**Usage:** "Keep all state in the host's memory block, then the game code DLL can be swapped while running."
**Related:** dynamic loading, script hot reload, unload safety, engine and game code separation
**Plain:** The game rules sit in a separate file that can be replaced while the game is running. The current game continues with the new rules.
**Simple:** Swapping the driver at a pit stop while the car, fuel and position stay the same.

### mod load order (load order conflict)
**Meaning:** The sequence in which mods are applied, which decides whose change wins when several edit the same asset or value. Managers sort it by declared dependencies and user rules.
**Usage:** "The two armor mods conflict, move the patch to the end of the mod load order."
**Related:** mod loading, asset overrides, mod dependency resolution, mod manifest
**Plain:** When several add-ons change the same thing, the order decides which change you see. Usually the last one wins.
**Simple:** Painting a wall twice: people see the color that went on last.

### scripting language (script layer)
**Meaning:** A higher-level language the engine exposes for game logic on top of its native core. It trades some speed for fast iteration and safety, and calls across the boundary have a cost worth watching.
**Usage:** "Keep the quest logic in script and move only the pathfinding to C++."
**Related:** script, C++ in engines (native code), Lua, native code and managed code
**Plain:** An easier programming language used to tell the game what should happen, while the heavy machinery underneath is written in a faster one.
**Simple:** A director tells actors what to do in plain words, while the crew handles the rigging and power.

### script
**Meaning:** A code file that gives behavior to an object, level or system in the game. The engine loads it, creates instances and calls its functions at the right moments, often reloading it without rebuilding the engine.
**Usage:** "Attach the patrol script to the guard and set the waypoints in the editor."
**Related:** scripting language (script layer), MonoBehaviour (Unity component script), lifecycle callback (ready, update, destroy hooks)
**Plain:** A short set of instructions attached to something in a game, for example telling a door to open when you come near.
**Simple:** A card of stage directions handed to one actor: walk here, wait, then wave.

### C++ in engines (native code)
**Meaning:** C++ is the usual language for engine cores and performance-critical game code because it compiles to machine code and gives direct control over memory layout and threads, on every major platform. The price is longer builds and memory bugs.
**Usage:** "The animation update is hot enough that we wrote it in C++ instead of script."
**Related:** native code and managed code, scripting language (script layer), Rust in game engines, heap corruption
**Plain:** C++ is a programming language that runs very fast and gives fine control, so the heavy parts of many games are written in it.
**Simple:** A manual gearbox: more control and speed in skilled hands, but easier to get wrong.

### C# scripting
**Meaning:** Writing game logic in C#, a managed language with garbage collection, as in Unity and Godot's .NET version. Allocating every frame causes collection pauses, so hot code reuses objects.
**Usage:** "That string concatenation in Update allocates each frame and the GC spikes show it."
**Related:** native code and managed code, MonoBehaviour (Unity component script), IL2CPP (Intermediate Language To C++), scripting language (script layer)
**Plain:** C# is a programming language used in several game engines. It tidies up unused memory on its own, which can cause tiny pauses.
**Simple:** A cleaner who tidies your desk for you is handy, but you have to lift your hands for a moment when they come by.

### Lua
**Meaning:** A small, fast, embeddable scripting language that runs in a virtual machine inside a C or C++ program. Engines and games use it for gameplay, UI and mods, exposing only the functions they choose.
**Usage:** "Expose the spawn function to Lua so modders can add waves."
**Related:** scripting language (script layer), mod support (modding API), LÖVE (Love2D), script sandbox escape
**Plain:** A tiny programming language that is easy to plug into a game, so parts of it can be changed without rebuilding everything.
**Simple:** A small slot in an appliance where you can insert your own program card.

### Python in the pipeline
**Meaning:** Using Python for the tools around the game rather than the running game itself: importing and checking assets, automating editors and digital content tools, and build scripts.
**Usage:** "Write a Python script that flags textures that aren't a power of two before they get checked in."
**Related:** scripting language (script layer), rules in spreadsheets (data tables, CSV import), plugin (extension, add-on)
**Plain:** Python is an easy programming language that game teams use to automate chores, such as preparing and checking art files.
**Simple:** The helper robot in the workshop that sorts and labels parts before the real building starts.

### Rust in game engines
**Meaning:** Using Rust, a systems language whose compiler checks prevent many memory and data race errors, for engines and game code. Bevy is a prominent example; the console and middleware ecosystem is thinner than for C++.
**Usage:** "The borrow checker caught that we were mutating the entity list while iterating it."
**Related:** Bevy, Rapier (Rust physics engine), C++ in engines (native code), heap corruption
**Plain:** Rust is a fast programming language that catches many memory mistakes before the game even runs. Some newer engines use it.
**Simple:** A power tool with a guard that stops it from switching on while your fingers are in the way.

### visual scripting (node scripting)
**Meaning:** Building logic by connecting nodes in a graph instead of writing text. It lets designers create behavior with immediate structure, but large graphs get hard to read, diff and merge.
**Usage:** "Use the node graph for the cutscene triggers and keep the damage math in code."
**Related:** Blueprint (Blueprint visual scripting), scripting language (script layer), script
**Plain:** Programming by dragging boxes and drawing lines between them, with no typing of code needed.
**Simple:** Planning a morning on sticky notes with arrows: alarm, then coffee, and if it rains, take an umbrella.

### native code and managed code
**Meaning:** Native code is compiled to machine instructions and handles its own memory, as in C++. Managed code runs under a runtime that provides garbage collection and safety checks, as in C#. Engines often mix both across a binding layer.
**Usage:** "Calling into native code for every particle is slower than passing the whole array once."
**Related:** C++ in engines (native code), C# scripting, ahead-of-time compilation (AOT), native plugin (GDNative, DLL plugin)
**Plain:** Some code talks to the computer directly and must clean up after itself. Other code runs with a supervisor that does the cleaning.
**Simple:** Renting a bare flat where you do all the upkeep, or a serviced room where someone cleans for you.

### plugin (extension, add-on)
**Meaning:** A separately packaged module that adds features to the engine, editor or game, such as a platform SDK, an importer or a tool window. It is enabled per project and depends on the engine version's interfaces.
**Usage:** "The Steam features come from a plugin, so disable it in the console build."
**Related:** native plugin (GDNative, DLL plugin), plugin version mismatch (incompatible engine version), GDExtension
**Plain:** An add-on that gives a game tool a new ability without changing the tool itself.
**Simple:** A new attachment for a kitchen mixer: the mixer stays the same, and now it can also make pasta.

### native plugin (GDNative, DLL plugin)
**Meaning:** A compiled library, such as a DLL or shared object, that engine scripts load and call for speed or platform features. It needs a build per platform, and a crash inside it takes the whole game down. GDNative was Godot 3's version.
**Usage:** "The native plugin has no ARM build, so the game crashes on the phone at load."
**Related:** GDExtension, native code and managed code, undefined symbol on plugin load (missing export), plugin (extension, add-on)
**Plain:** A ready-built piece of fast code that a game loads as an add-on. Each kind of device needs its own version.
**Simple:** A spare part made for one car model: it works great there and doesn't fit another.

### callback
**Meaning:** A function your code hands to the engine so it can be called when something happens, such as a collision, a finished load or a button press. The object behind it must still exist when the call arrives.
**Usage:** "Unregister the callback when the enemy dies, or the loader calls into a freed object."
**Related:** lifecycle callback (ready, update, destroy hooks), collision events (enter, stay, exit), null pointer crash (null reference), script
**Plain:** You give the game a piece of code and say: run this when that happens.
**Simple:** Leaving your number at the repair shop so they ring you when your bike is ready.

### lifecycle callback (ready, update, destroy hooks)
**Meaning:** Functions the engine calls at set stages of an object's life: when it is created or enters the scene, on each update and when it is removed. Setup and cleanup code goes in the matching one.
**Usage:** "Subscribe in the ready hook and unsubscribe when the node exits, or you get ghost listeners."
**Related:** Unity event functions (Awake, Start, Update), Godot process callbacks (_process, _physics_process), callback, script
**Plain:** Moments the game announces for each object, such as born, still running and about to be removed, where code can act.
**Simple:** A hotel routine: things happen at check-in, every morning of the stay and at check-out.

### ahead-of-time compilation (AOT)
**Meaning:** Compiling script or managed code to machine code at build time instead of while the game runs. Platforms that forbid JIT require it, and code generated at runtime or found only by reflection may be missing.
**Usage:** "The serializer works on PC but throws on console, AOT never generated that generic type."
**Related:** JIT compilation ban (no-JIT platforms), IL2CPP (Intermediate Language To C++), native code and managed code
**Plain:** All the code is translated into the machine's language before the game ships, not during play. Some devices only allow this.
**Simple:** Translating a whole speech before the event, rather than sentence by sentence while someone talks.

### JIT compilation ban (no-JIT platforms)
**Meaning:** A platform rule, common on consoles and iOS, that apps may not generate executable code at run time. Engines must then precompile scripts or run them in an interpreter, which changes performance and rules out some libraries.
**Usage:** "That Lua library relies on its JIT, on iOS it'll fall back to the interpreter."
**Related:** ahead-of-time compilation (AOT), IL2CPP (Intermediate Language To C++), scripting language (script layer)
**Plain:** Some devices don't allow programs to create new code while running, for security. Games must bring everything ready-made.
**Simple:** An exam where you may bring finished notes but may not write new ones during the test.

### game mod (modification)
**Meaning:** A player-made change or addition that a game loads, from new textures and maps to new rules through scripts. Engines make mods practical by loading data from separate files that can override the originals.
**Usage:** "A mod replaced the item table, so check the bug with all mods disabled first."
**Related:** mod support (modding API), mod conflict, script sandbox escape
**Plain:** A change to a game made by players, such as new outfits, maps or rules.
**Simple:** Adding your own homemade cards to a board game so it plays a little differently.

### mod support (modding API)
**Meaning:** The official means for players to change a game: documented data formats, a scripting interface, tools, load order rules and sometimes a workshop for sharing. A stable API lets mods survive game updates.
**Usage:** "If we rename that function, every mod using the modding API breaks."
**Related:** game mod (modification), mod conflict, Lua, deprecated engine API (obsolete call)
**Plain:** The game's makers provide tools and rules so players can add their own content safely.
**Simple:** A model kit maker that publishes the sizes of all connectors, so hobbyists can build extra parts that fit.

### mod conflict
**Meaning:** Two or more mods change the same asset, value or function, or assume incompatible things, so one overwrites the other or the game misbehaves. Load order, merging and conflict detection reduce it.
**Usage:** "Both mods override the inventory screen, whichever loads last wins."
**Related:** game mod (modification), mod support (modding API), plugin version mismatch (incompatible engine version)
**Plain:** Two player-made changes get in each other's way, so something breaks or one of them has no effect.
**Simple:** Two people rearrange the same drawer their own way, and only the last arrangement survives.

### script sandbox escape
**Meaning:** A flaw that lets untrusted script or mod code reach files, the network or the process outside its limits. It is prevented by exposing only safe functions, blocking native loading and bytecode, validating inputs and updating the runtime.
**Usage:** "Don't hand mods the whole OS library, that's an easy sandbox escape."
**Related:** mod support (modding API), Lua, game mod (modification)
**Plain:** A mod is supposed to stay inside a fenced area of the game. An escape means it got out and can touch your computer.
**Simple:** A visitor with a pass for one room finds an unlocked door into the rest of the building.

### expression evaluator (formula field)
**Meaning:** A small interpreter that computes formulas designers type as data, such as damage from attack and armor. It offers a limited set of variables and functions, and errors should be caught when the data is loaded.
**Usage:** "The formula field has a typo in the variable name, so every fireball does zero damage."
**Related:** rules in spreadsheets (data tables, CSV import), scripting language (script layer), Gameplay Ability System (GAS)
**Plain:** A box where a designer can type a calculation, and the game works it out while running.
**Simple:** A spreadsheet cell with a formula: change the inputs and the result follows.

### rules in spreadsheets (data tables, CSV import)
**Meaning:** Keeping game values such as prices, stats and drop rates in tables that designers edit, then importing them as CSV or similar into engine data. Validation at import catches missing IDs and bad numbers early.
**Usage:** "Change the sword price in the sheet and reimport, don't edit it in code."
**Related:** expression evaluator (formula field), ScriptableObject, Python in the pipeline
**Plain:** The game's numbers live in a table like a spreadsheet, so they can be adjusted without programming. CSV means a simple text table separated by commas.
**Simple:** A café's menu board: changing a price means wiping one entry, not rebuilding the café.

### undefined symbol on plugin load (missing export)
**Meaning:** A load error where a plugin expects a function or variable that is not provided, because of a missing export, a library not linked or a build against a different engine version.
**Usage:** "The plugin fails with an undefined symbol, did you forget to export the entry point?"
**Related:** native plugin (GDNative, DLL plugin), plugin version mismatch (incompatible engine version), GDExtension
**Plain:** An add-on asks for a piece that isn't there, so it refuses to load.
**Simple:** Flat-pack instructions call for a screw that isn't in any bag, and assembly stops right there.

### plugin version mismatch (incompatible engine version)
**Meaning:** A plugin built for one engine version is loaded by another whose interfaces or binary layout differ. It may be rejected, fail to compile or crash, so it must be rebuilt or updated.
**Usage:** "We upgraded the engine and the audio plugin needs a new build before anything starts."
**Related:** undefined symbol on plugin load (missing export), deprecated engine API (obsolete call), plugin (extension, add-on)
**Plain:** An add-on made for an older or newer version of the game tool doesn't fit the one you have.
**Simple:** A phone case for last year's model: almost the right shape, but the buttons don't line up.

### deprecated engine API (obsolete call)
**Meaning:** An engine function or class that still works but is marked for removal, usually with a suggested replacement. Compiler warnings flag it, and ignoring them makes later engine upgrades harder.
**Usage:** "Fix those obsolete call warnings now, the next engine version removes them."
**Related:** plugin version mismatch (incompatible engine version), mod support (modding API), undefined symbol on plugin load (missing export)
**Plain:** An old way of doing something that still works for now but will disappear. It is wise to switch to the new way.
**Simple:** A road that is still open but has a sign saying it closes next year and points to the new route.
