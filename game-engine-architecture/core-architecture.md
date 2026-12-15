### platform (plat)
**Meaning:** The lowest software layer that abstracts hardware; provides OS access, memory management, thread scheduling, and API entry points (DirectX, Vulkan, SDL, Win32).
**Usage:** "We need to swap the platform layer to support DirectX 12 instead of OpenGL."
**Related:** core, renderer, window, input

### core (eng core)
**Meaning:** The engine's fundamental systems subsystems (rendering, audio, physics, input) that sit above the platform layer and below game-specific logic.
**Usage:** "The core module handles resource loading and subsystem initialization."
**Related:** platform, systems, gameplay, plugin

### systems (sys)
**Meaning:** Modular, interchangeable services that provide cross-cutting concerns (rendering, audio, physics, networking) registered via a service locator or plugin framework.
**Usage:** "Each system implements ISystem and registers at engine startup."
**Related:** core, module, service locator, plugin

### module (mod)
**Meaning:** A self-contained unit of code with a well-defined boundary; owns its data, initialization, shutdown, and message handling.
**Usage:** "The ECS module is a plugin that replaces the default entity system."
**Related:** core, systems, dependency graph, service locator

### frame loop (main loop)
**Meaning:** The ordered sequence of input -> update -> render -> present that runs every frame; coordinates subsystem work via the job system or main thread.
**Usage:** "The frame loop calls system->update(delta) before submitting render commands."
**Related:** update, render, present, input

### initialization order (init order)
**Meaning:** The deterministic sequence in which subsystems are constructed and started; typically reverse of shutdown order to satisfy dependencies.
**Usage:** "Render must initialize after window; audio after DSP driver; physics after foundation."
**Related:** shutdown order, dependency graph, service locator

### shutdown order (shutdown order)
**Meaning:** The reverse of initialization; systems are destroyed in the opposite order to cleanly release resources.
**Usage:** "We shut down physics before render to avoid dangling GPU resources."
**Related:** initialization order, dependency graph, resource ownership

### dependency graph (dep graph)
**Meaning:** A directed acyclic graph describing which subsystems depend on others; used to enforce initialization/shutdown ordering and parallel safety.
**Usage:** "The deps graph guarantees the audio system is ready before the mixer submits buffers."
**Related:** init order, shutdown order, module, service locator

### service locator (SL)
**Meaning:** A global registry that maps names to subsystem instances; provides O(1) access to systems from anywhere in the engine.
**Usage:** "SL.get<RenderBackend>() gives the current render API without including headers."
**Related:** module, subsystem registration, dependency injection, singleton

### subsystem registration (reg)
**Meaning:** The act of adding a new subsystem to the service locator or module manager, typically with a unique name and version tag.
**Usage:** "Register the physics world solver so the step loop can find it via the SL."
**Related:** service locator, module, plugin, dependency graph

### game engine (engine)
**Meaning:** A reusable framework that provides the core subsystems and abstractions (rendering, audio, physics, input, assets) a game needs, so game code focuses on content and rules rather than infrastructure.
**Usage:** "We build on our in-house engine so the team ships PC, console and mobile from one codebase."
**Related:** core, systems, gameplay, module

### engine layering (layered architecture)
**Meaning:** The practice of splitting the engine into horizontal layers (platform, core, systems, gameplay) where each layer may only depend on the ones below it.
**Usage:** "Keep gameplay out of core; engine layering means the core never includes game headers."
**Related:** platform, core, systems, gameplay, dependency graph

### platform abstraction layer (PAL)
**Meaning:** A thin layer that hides OS-specific calls (threads, files, time, windows) behind one API so the engine core compiles on every target OS.
**Usage:** "The PAL gives us one file-IO interface whether we run on Windows, Linux or console."
**Related:** platform, core, window, thread abstraction

### window and event loop
**Meaning:** The OS-driven loop that pumps native window and input messages (WM_, XCB, GDK events) and translates them into engine events.
**Usage:** "The window event loop forwards keyboard messages into the input system's queue."
**Related:** platform, event loop, window, input

### event loop
**Meaning:** A general pattern where an engine waits for, dispatches and handles discrete events rather than polling continuously; the PC main thread naturally runs this way.
**Usage:** "Our headless server still runs an event loop for timer and network callbacks."
**Related:** window, event bus, callback, main loop

### event-driven architecture
**Meaning:** Designing subsystems to react to discrete events instead of being called every frame, decoupling producers from consumers.
**Usage:** "Achievement unlock is event-driven: the audio system just listens for the event."
**Related:** event bus, pub/sub, callback, main loop

### event bus (message bus)
**Meaning:** A central dispatcher that lets any module publish named events and lets any other module subscribe, without direct references between them.
**Usage:** "Publish a scene-change event on the bus so audio and UI can react independently."
**Related:** pub/sub, event-driven architecture, callback, module

### publish-subscribe (pub/sub)
**Meaning:** A communication pattern where publishers broadcast events to registered subscribers, keeping producers and consumers fully decoupled.
**Usage:** "The physics system publishes collision events; the FX system subscribes through pub/sub."
**Related:** event bus, callback, event-driven architecture, module boundary

### callback registration
**Meaning:** Handing a function pointer or delegate to another subsystem to be invoked later, the simplest coupling mechanism between engine modules.
**Usage:** "Register a completion callback so the asset system signals when a level finishes streaming."
**Related:** event bus, delegate, module lifecycle, deferred commands

### delta time (deltaTime, dt)
**Meaning:** The wall-clock seconds elapsed since the previous frame, used to make motion and timers frame-rate independent.
**Usage:** "Multiply speed by delta time so the character moves the same distance at 60 and 144 fps."
**Related:** frame loop, fixed timestep, frame-rate independence, timescale

### fixed timestep
**Meaning:** Running simulation at a constant dt regardless of render rate, so physics and gameplay behave identically everywhere and stay deterministic.
**Usage:** "Run the fixed-timestep physics at 60 Hz and interpolate render transforms between steps."
**Related:** accumulator, delta time, determinism, simulation clock

### variable timestep
**Meaning:** Advancing simulation by the actual frame delta, simpler and smoother visually but making behavior vary with frame rate.
**Usage:** "Use variable timestep for cosmetics; keep gameplay logic on a fixed step."
**Related:** delta time, fixed timestep, frame pacing

### accumulator (time accumulator)
**Meaning:** A leftover-time buffer that carries fractional seconds between frames so fixed-timestep steps fire at the correct average rate.
**Usage:** "The accumulator adds delta time each frame and drains whole fixed steps from it."
**Related:** fixed timestep, delta time, frame loop

### frame-rate independence
**Meaning:** The property that game behavior (speed, timers, probabilities) is the same at any frame rate, achieved via delta time or fixed steps.
**Usage:** "Frame-rate independence means the jump arc is identical whether we render at 30 or 240 fps."
**Related:** delta time, fixed timestep, timescale

### frame pacing
**Meaning:** The consistency of per-frame presentation intervals; good pacing keeps frame times even even when average framerate holds up.
**Usage:** "We chase frame pacing, not just average fps: hitches feel worse than a steady 45."
**Related:** frame loop, present, frame timing budget, vsync

### frame timing budget
**Meaning:** The millisecond allowance per subsystem per frame (e.g., 8 ms render, 4 ms simulation) used to profile and enforce performance targets.
**Usage:** "The frame timing budget splits 16.6 ms across simulation, render, audio and streaming."
**Related:** profiling, frame pacing, main loop, job system

### simulation clock
**Meaning:** The logical time the gameplay/physics simulation advances by, which may differ from real time under timescale, fixed steps or pause.
**Usage:** "Gameplay queries the simulation clock, never GetTickCount, so slow-motion stays consistent."
**Related:** render clock, timescale, fixed timestep, determinism

### render clock
**Meaning:** The time base used by rendering and animation smoothing, typically real frame deltas, allowing interpolation between simulation steps.
**Usage:** "The render clock interpolates skeletal poses between fixed simulation ticks."
**Related:** simulation clock, delta time, interpolation

### timescale (time scaling)
**Meaning:** A multiplier applied to delta time that speeds up, slows down or freezes simulation without changing real time.
**Usage:** "A timescale of 0.2 gives us bullet-time while the UI keeps real-time input."
**Related:** simulation clock, delta time, slow motion

### frame skip policy
**Meaning:** The rule for what the engine does when a frame overruns its budget: drop rendering, halve simulation work, or accept the hitch.
**Usage:** "Our frame skip policy drops post-process first when the budget blows past 16 ms."
**Related:** frame pacing, frame timing budget, main loop

### high-resolution timer (QPC)
**Meaning:** A PC OS timer with sub-microsecond resolution (e.g., QueryPerformanceCounter) used for profiling, pacing and frame timestamps.
**Usage:** "Stamp each job with the high-resolution timer to build a per-frame timing histogram."
**Related:** profiling, frame pacing, platform

### bootstrap
**Meaning:** The minimal startup sequence that constructs the engine object, parses configuration and starts subsystem initialization in dependency order.
**Usage:** "Bootstrap creates the platform layer first, then the core service registry."
**Related:** initialization order, engine configuration, composition root

### startup handshake
**Meaning:** The phase where subsystems announce capabilities and requirements to each other after construction, before any frame runs.
**Usage:** "The startup handshake lets render tell audio which device heap it exposes."
**Related:** initialization order, module lifecycle, service locator

### graceful shutdown
**Meaning:** Ending the engine cleanly (flushing saves, joining threads, releasing GPU and OS resources) so no leaks or corrupted files remain.
**Usage:** "Graceful shutdown drains the job system before destroying the device."
**Related:** shutdown order, crash handler, job system

### crash handler
**Meaning:** A registered exception/severity hook that captures a stack trace, writes a minidump and shows the user a recoverable error on PC.
**Usage:** "The crash handler writes a minidump and symbolized stack on any unhandled exception."
**Related:** graceful shutdown, debug build, logging

### determinism
**Meaning:** The guarantee that the same inputs and starting state produce identical results, required for replays, lockstep networking and reproducible bugs.
**Usage:** "Determinism means our replay file reproduces the whole match frame for frame."
**Related:** fixed timestep, job system, fixed-point math, simulation clock

### engine configuration (config)
**Meaning:** The structured settings (render quality, audio mix, resolution, debug flags) loaded at startup and sometimes changed live.
**Usage:** "Engine configuration drives the default quality preset on first launch."
**Related:** cvar, bootstrap, build variants, engine profiles

### console variable (cvar)
**Meaning:** A named, live-tweakable engine setting accessible from the developer console, used for tuning without recompiling.
**Usage:** "Expose r_shadowDistance as a cvar so designers can tweak it live in the editor."
**Related:** engine configuration, editor tools, hot reload

### deferred commands (command queue)
**Meaning:** Thread-safe queued requests (spawn, destroy, state changes) applied at a safe point in the frame, avoiding cross-thread mutation races.
**Usage:** "Scripts push deferred commands; the main thread applies them at the start of the next update."
**Related:** main-thread ownership, event bus, ECS world, thread safety

### thread safety contract
**Meaning:** The documented rule of which subsystems may be called from which threads and what locking they perform internally.
**Usage:** "The thread safety contract says asset queries are thread-safe but the renderer is render-thread only."
**Related:** main-thread ownership, job system, lock-free queue

### main-thread ownership
**Meaning:** The model where one designated thread owns and mutates key state (scene, script VM) and other threads communicate via queues.
**Usage:** "Main-thread ownership of the scene graph keeps scripting single-threaded and simple."
**Related:** deferred commands, render thread, thread safety contract

### composition root
**Meaning:** The single place where concrete subsystem implementations are instantiated and wired together, keeping modules free of hard-coded dependencies.
**Usage:** "The composition root picks the DX12 or Vulkan backend at startup."
**Related:** service locator, bootstrap, module boundary, dependency injection

### public API surface
**Meaning:** The intentionally exposed, documented interface a module offers other modules and games; changes here must stay backward compatible.
**Usage:** "Keep the public API surface small: internals can churn freely behind it."
**Related:** module boundary, internal API, dependency graph

### internal API
**Meaning:** Module-internal interfaces and headers not guaranteed stable across versions, free to refactor without breaking consumers.
**Usage:** "Move that header to the internal API if only two systems use it."
**Related:** public API surface, module boundary, encapsulation

### module boundary
**Meaning:** The enforced seam between engine modules (separate headers, namespaces or binaries) that prevents accidental coupling and enables parallel work.
**Usage:** "A strict module boundary lets the audio team compile without touching render headers."
**Related:** public API surface, dependency graph, module, encapsulation

### inter-module communication
**Meaning:** The mechanisms (direct calls, events, deferred commands, shared data) by which engine modules exchange work and state.
**Usage:** "Pick inter-module communication by direction: systems call down, gameplay listens to events."
**Related:** event bus, deferred commands, module boundary, service locator

### module lifecycle
**Meaning:** The standard life a module passes through (construct, initialize, update/render each frame, shutdown) often behind one interface.
**Usage:** "Every module follows the same lifecycle so the manager can drive them generically."
**Related:** initialization order, shutdown order, subsystem registration, graceful shutdown

### engine profiles (build variants)
**Meaning:** Named configurations (debug, development, shipping) that change logging, checks, optimization and feature flags from one codebase.
**Usage:** "The shipping profile strips debug draw and enables the full frame-pacing path."
**Related:** engine configuration, asset pipeline, crash handler, build automation

### engine tick
**Meaning:** One complete pass through all subsystem updates for a single frame, from input through simulation to presentation.
**Usage:** "One engine tick runs input, physics, gameplay and render in that order."
**Related:** frame loop, update order, main thread, subsystem interface

### update order (frame phases)
**Meaning:** The fixed sequence of phases inside a frame (input, simulation, render preparation, presentation) that subsystems hook into.
**Usage:** "Hook your system into the simulation phase so it runs before render prep."
**Related:** engine tick, main loop, frame state, subsystem interface

### render thread
**Meaning:** The thread that owns render command generation and GPU submission, sometimes separate from the main/game thread for parallelism.
**Usage:** "The render thread builds the frame graph while the game thread simulates the next frame."
**Related:** main thread, multithreaded command recording, frame loop, job system

### platform services
**Meaning:** OS-facing services (time, files, threads, memory, input) offered by the platform layer to engine core through one API.
**Usage:** "Platform services hide the difference between Win32 files and POSIX paths."
**Related:** platform, platform abstraction layer, platform capability query, engine context

### engine context (context object)
**Meaning:** A shared object passed to subsystems carrying common state (device handles, configuration, service access) avoiding global lookups.
**Usage:** "Pass the engine context into subsystem constructors instead of using globals."
**Related:** service locator, composition root, engine configuration, subsystem interface

### subsystem interface (ISystem contract)
**Meaning:** The common interface every subsystem implements (initialize, update, render, shutdown) so the engine can drive them generically.
**Usage:** "Implement the subsystem interface and the manager drives your system each frame."
**Related:** subsystem registration, module lifecycle, engine tick, service locator

### feature flags
**Meaning:** Named toggles that enable or disable engine or game features at runtime or build time without code branching everywhere.
**Usage:** "Gate the ray-traced GI behind a feature flag checked at startup."
**Related:** engine configuration, build variants, cvar, platform capability query

### frame state
**Meaning:** Per-frame transient data (frame index, delta time, counters, timing) shared read-only with all subsystems during a tick.
**Usage:** "Read the frame state for delta time instead of querying the clock everywhere."
**Related:** frame loop, delta time, engine tick, scratch memory

### engine events (lifecycle events)
**Meaning:** Events broadcast at engine lifecycle points (startup complete, shutdown begin, frame begin/end) that modules can subscribe to.
**Usage:** "Subscribe to the shutdown engine event to flush your saves in order."
**Related:** event bus, shutdown order, bootstrap, module lifecycle

### platform capability query
**Meaning:** Runtime detection of hardware and OS features (GPU tiers, core counts, OS version) used to configure engine options adaptively.
**Usage:** "A platform capability query picks the shader model based on the detected GPU."
**Related:** platform, adapter, engine configuration, feature flags

### engine versioning
**Meaning:** Semantic versioning of engine releases with compatibility guarantees for APIs, data formats and plugin interfaces.
**Usage:** "Engine versioning promises patch releases never break the plugin API."
**Related:** plugin ABI stability, engine configuration, build variants, public API surface

### engine thread model
**Meaning:** The documented set of threads the engine runs (main, render, audio, workers) and what each is responsible for.
**Usage:** "Our engine thread model puts scripting on the main thread and streaming on workers."
**Related:** main thread, render thread, worker thread, thread safety contract