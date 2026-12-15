### embedded scripting VM (script VM)
**Meaning:** A scripting interpreter or JIT embedded in the engine (Lua, Python, JS, custom bytecode) letting gameplay logic run without recompiling native code.
**Usage:** "We run gameplay abilities on an embedded Lua VM for fast iteration."
**Related:** script bindings, sandboxed scripts, script hot reload, bytecode compilation

### script bindings (binding layer)
**Meaning:** The generated or hand-written layer exposing engine types and functions to the script VM, marshalling values across the boundary.
**Usage:** "The binding layer exposes the ECS world so scripts can spawn entities."
**Related:** embedded scripting VM, binding generation, native-managed interop, opaque handles

### binding generation
**Meaning:** Auto-producing binding glue from reflected type metadata or interface descriptions, keeping bindings in sync with engine APIs.
**Usage:** "Binding generation rebuilds the Lua wrappers whenever a header changes."
**Related:** script bindings, reflection-based bindings, reflection-based serialization, editor extensibility

### reflection-based bindings
**Meaning:** Deriving script bindings from runtime type information instead of manual wrappers, so new properties are exposed automatically.
**Usage:** "Reflection-based bindings picked up the new component fields with no extra code."
**Related:** binding generation, property grid, type-tagged serialization, script bindings

### native-managed interop (interop marshalling)
**Meaning:** Crossing the boundary between native engine code and managed/script objects, converting representations and managing lifetimes.
**Usage:** "Interop marshalling copies the vector across the boundary once per call."
**Related:** script bindings, script object lifetime, garbage collection bridging, value marshalling

### script object lifetime (GC bridging)
**Meaning:** Keeping native objects alive while scripts reference them and collecting them when scripts drop references, via handles or reference counting.
**Usage:** "Script object lifetime pins the entity until the script releases its handle."
**Related:** garbage collection bridging, opaque handles, generational index, object lifetime

### garbage collection bridging (handle pinning)
**Meaning:** Coordinating the script VM's collector with native memory so neither side frees an object the other still uses.
**Usage:** "Garbage collection bridging pins native buffers the VM may still touch."
**Related:** script object lifetime, opaque handles, free list, leak detection

### opaque handles in scripts
**Meaning:** Representing native objects in scripts as integer handles rather than wrapped objects, avoiding marshalling cost and lifetime ambiguity.
**Usage:** "Pass the entity as an opaque handle; scripts never see the raw pointer."
**Related:** script object lifetime, generational index, entity handle, script bindings

### value marshalling
**Meaning:** Converting values between native and script representations (strings, arrays, structs) at the binding boundary.
**Usage:** "Value marshalling converts the C++ vector into a script table per call."
**Related:** native-managed interop, script bindings, binding generation, script memory management

### sandboxed scripts
**Meaning:** Running scripts with restricted capabilities (no raw file or network access unless granted) so untrusted content can't damage the host.
**Usage:** "Sandboxed scripts get a limited API surface with explicit file grants."
**Related:** capability model, mod loading, embedded scripting VM, plugin architecture

### capability model (permissions)
**Meaning:** Declaring what a script or plugin may do (files, network, UI) enforced at load time and shown to users.
**Usage:** "The capability model asks permission before a mod opens a network socket."
**Related:** sandboxed scripts, mod manifest, plugin architecture, mod loading

### plugin architecture
**Meaning:** Structuring the engine so features load as separate modules at runtime or link time, extending behavior without touching core code.
**Usage:** "The plugin architecture lets audio vendors ship their mixer as a module."
**Related:** dynamic loading, plugin API surface, plugin lifecycle, mod loading

### dynamic loading (shared library)
**Meaning:** Loading code at runtime from DLLs/shared objects, resolved by symbol or registered factory, enabling plugins without relinking.
**Usage:** "Dynamic loading scans the plugins folder and loads every DLL at startup."
**Related:** plugin architecture, plugin ABI stability, plugin discovery, static linking

### plugin ABI stability
**Meaning:** Keeping the binary interface between engine and plugins stable across versions so plugins don't need recompiling for every engine update.
**Usage:** "Plugin ABI stability means third-party modules survive engine patch releases."
**Related:** dynamic loading, plugin API surface, semantic versioning for plugins, C ABI

### plugin API surface
**Meaning:** The documented interfaces and callbacks a plugin implements or uses; the contract between engine and extension.
**Usage:** "Keep the plugin API surface small: everything else is internal."
**Related:** plugin architecture, public API surface, plugin lifecycle, C ABI

### plugin lifecycle (load, init, unload)
**Meaning:** The states a plugin passes through (discovered, loaded, initialized, active, unloaded) with defined callbacks at each transition.
**Usage:** "The plugin lifecycle guarantees init runs after all dependencies load."
**Related:** dynamic loading, plugin discovery, unload safety, module lifecycle

### plugin discovery
**Meaning:** Scanning folders or manifests at startup to find available plugins and read their metadata before loading.
**Usage:** "Plugin discovery reads each DLL's metadata to check version compatibility."
**Related:** plugin lifecycle, dynamic loading, mod manifest, semantic versioning for plugins

### mod loading
**Meaning:** Loading user or third-party content modifications (assets, scripts, plugins) on top of the base game with conflict resolution.
**Usage:** "Mod loading applies load-order rules so later mods override earlier ones."
**Related:** mod manifest, mod dependency resolution, plugin architecture, sandboxed scripts

### mod manifest
**Meaning:** A metadata file describing a mod (name, version, dependencies, load order) used by the loader to validate and arrange content.
**Usage:** "The mod manifest declares the mod's dependency on the base expansion."
**Related:** mod loading, mod dependency resolution, capability model, GUID

### mod dependency resolution
**Meaning:** Ordering and validating mods so dependencies load before dependents and conflicts are detected or resolved by priority.
**Usage:** "Mod dependency resolution topologically sorts the load order at launch."
**Related:** mod manifest, mod loading, dependency graph, semantic versioning for plugins

### content mods vs code mods
**Meaning:** Distinguishing mods that swap assets/data from those adding executable code, since they have different safety and loading models.
**Usage:** "Content mods ship through the asset pipeline; code mods load as plugins."
**Related:** mod loading, asset pipeline, plugin architecture, data-driven design

### script hot reload (live scripting)
**Meaning:** Replacing script code in a running engine, re-binding changed functions while preserving state where possible.
**Usage:** "Script hot reload swapped the ability logic without restarting the level."
**Related:** hot reload, embedded scripting VM, editor extensibility, cvar

### editor extensibility
**Meaning:** Letting tools and workflows be extended by scripts or plugins (custom properties, panels, importers) without editing editor core.
**Usage:** "Editor extensibility lets designers add custom property editors as scripts."
**Related:** script bindings, plugin architecture, property grid, command palette extensions

### async scripts (coroutine scripting)
**Meaning:** Writing scripted logic as coroutines that yield while waiting, expressing async flows (wait, fade, spawn) linearly.
**Usage:** "Async scripts let the dialogue sequence await voice lines naturally."
**Related:** coroutine, fiber job, embedded scripting VM, event-driven architecture

### script threading model
**Meaning:** Deciding whether the VM runs on the main thread, a worker, or per-world threads, and how callbacks reenter engine state.
**Usage:** "Our script threading model keeps the VM on the main thread for simplicity."
**Related:** main-thread ownership, deferred commands, embedded scripting VM, job system

### reentrancy guard
**Meaning:** Preventing script callbacks from re-entering engine state at unsafe moments, e.g., queuing calls during iteration.
**Usage:** "The reentrancy guard defers script spawns issued mid-update."
**Related:** deferred commands, main-thread ownership, event bus, script callbacks

### script error handling (exceptions across boundary)
**Meaning:** Catching script-level errors and translating them into engine diagnostics without crashing the host.
**Usage:** "Script error handling logs the Lua traceback and keeps the game running."
**Related:** crash handler, embedded scripting VM, error list, logging

### bytecode compilation
**Meaning:** Compiling script source to bytecode ahead of or at load time for faster startup and smaller parse work.
**Usage:** "Bytecode compilation cuts script load time on cold start."
**Related:** embedded scripting VM, tiered compilation, script hot reload, asset packaging

### tiered compilation (JIT tiers)
**Meaning:** Starting scripts in a fast interpreter and upgrading hot paths to JIT-compiled code as they prove valuable.
**Usage:** "Tiered compilation JITs the combat loop after it runs hot."
**Related:** bytecode compilation, embedded scripting VM, profiling, throughput

### data-driven design (tables as data)
**Meaning:** Expressing content (items, abilities, dialogue) as data read by generic systems instead of hard-coded logic.
**Usage:** "Data-driven design lets designers tune the whole economy from tables."
**Related:** embedded scripting VM, asset pipeline, prefab, configuration scripting

### configuration scripting
**Meaning:** Using small scripts or expressive data files for engine/game configuration that would be tedious as static config.
**Usage:** "Configuration scripting generates variant loadouts from rules."
**Related:** engine configuration, cvar, data-driven design, asset pipeline

### WASM modules (WebAssembly plugins)
**Meaning:** Running sandboxed, portable plugins as WebAssembly modules with a defined host API, safe across platforms.
**Usage:** "WASM modules let us ship gameplay mods that run identically everywhere."
**Related:** sandboxed scripts, plugin architecture, capability model, dynamic loading

### C ABI (cross-language interop)
**Meaning:** A stable C-callable interface used as the lingua franca between engine, plugins and other languages.
**Usage:** "Expose the plugin boundary over a C ABI so any language can link it."
**Related:** plugin ABI stability, native-managed interop, dynamic loading, plugin API surface

### unload safety (unload dependencies)
**Meaning:** Ensuring plugins and scripts can unload without dangling references: draining jobs, cancelling timers, releasing handles.
**Usage:** "Unload safety waits for in-flight script jobs before unmapping the DLL."
**Related:** plugin lifecycle, job cancellation, graceful shutdown, dynamic loading

### plugin state persistence
**Meaning:** Saving and restoring a plugin's or mod's user data across sessions in its own storage namespace.
**Usage:** "Plugin state persistence keeps the mod's settings between launches."
**Related:** engine configuration, mod manifest, graceful shutdown, cvar

### script callbacks (native to script)
**Meaning:** The engine invoking script functions in response to events (collisions, timers, input) through the binding layer.
**Usage:** "Register a script callback so the ability fires when the projectile hits."
**Related:** script bindings, event bus, embedded scripting VM, reentrancy guard

### script memory management
**Meaning:** Budgeting and limiting the VM's heap so scripts cannot exhaust engine memory, with quotas per realm or mod.
**Usage:** "Script memory management caps each mod's VM heap at 256 MB."
**Related:** memory budget, embedded scripting VM, garbage collection bridging, sandboxed scripts

### script profiling
**Meaning:** Measuring script execution time and allocations per function or realm to find slow gameplay logic.
**Usage:** "Script profiling shows the pathfinding callback dominates VM time."
**Related:** profiling, job profiling, embedded scripting VM, script memory management

### script debugging (breakpoints, REPL)
**Meaning:** Tooling for stepping through, breakpointing and interactively evaluating script code inside the running engine.
**Usage:** "Script debugging lets us pause the ability script and inspect its state."
**Related:** embedded scripting VM, error list, script error handling, editor tools

### bytecode vs tree-walking
**Meaning:** The VM design choice between compiling source to bytecode for speed or interpreting a parse tree for simplicity and dynamic behavior.
**Usage:** "Bytecode vs tree-walking decided our load time versus flexibility tradeoff."
**Related:** bytecode compilation, embedded scripting VM, tiered compilation, script hot reload

### serialized script state
**Meaning:** Persisting script-side data (variables, mod settings, runtime state) alongside saves with stable keys.
**Usage:** "Serialized script state stores the mod's inventory in the save file."
**Related:** plugin state persistence, type-tagged serialization, engine configuration, graceful shutdown

### asset overrides (mod overrides)
**Meaning:** Letting mods replace base assets by path or GUID, with fallback to the original when the override is absent.
**Usage:** "Asset overrides let the mod swap the helmet texture without touching base files."
**Related:** mod loading, GUID, redirectors, asset database