### platform (plat)
**Meaning:** The lowest software layer that abstracts hardware; provides OS access, memory management, thread scheduling, and API entry points (DirectX, Vulkan, SDL, Win32).
**Usage:** "We need to swap the platform layer to support DirectX 12 instead of OpenGL."
**Related:** core, renderer, window, input
**Plain:** This is the lowest layer of game engine code, sitting right on top of the hardware. It handles access to the operating system, memory and threads, and connects to graphics and window tools.
**Simple:** A travel adapter lets the same hair dryer plug into wall sockets in any country. The dryer never needs to know which socket it's using.

### core (eng core)
**Meaning:** The engine's fundamental systems subsystems (rendering, audio, physics, input) that sit above the platform layer and below game-specific logic.
**Usage:** "The core module handles resource loading and subsystem initialization."
**Related:** platform, systems, gameplay, plugin
**Plain:** These are the engine's basic building blocks, like drawing, sound, physics and controls. They sit above the hardware layer and below the code written for one specific game.
**Simple:** A car's engine, wheels and brakes are the same in every model. Each version just adds its own paint, seats and stereo.

### systems (sys)
**Meaning:** Modular, interchangeable services that provide cross-cutting concerns (rendering, audio, physics, networking) registered via a service locator or plugin framework.
**Usage:** "Each system implements ISystem and registers at engine startup."
**Related:** core, module, service locator, plugin
**Plain:** These are swappable services, like drawing, sound, physics or networking, that many parts of the engine use. Each registers in a shared directory or plugin setup where others can find it.
**Simple:** A mall directory lists the pharmacy, bakery and bank. Any store can be replaced, and shoppers still find it through the directory.

### module (mod)
**Meaning:** A self-contained unit of code with a well-defined boundary; owns its data, initialization, shutdown, and message handling.
**Usage:** "The ECS module is a plugin that replaces the default entity system."
**Related:** core, systems, dependency graph, service locator
**Plain:** A module is a self-contained piece of code with clear edges. It owns its own data and handles its own startup, shutdown and incoming messages.
**Simple:** A food truck brings its own stove, ingredients and staff. It sets up, serves orders and packs away without needing the festival's kitchen.

### frame loop (main loop)
**Meaning:** The ordered sequence of input -> update -> render -> present that runs every frame; coordinates subsystem work via the job system or main thread.
**Usage:** "The frame loop calls system->update(delta) before submitting render commands."
**Related:** update, render, present, input
**Plain:** Every frame, the engine runs the same steps in order: read controls, update the game, draw the picture, then show it on screen. It coordinates the work of all parts.
**Simple:** Press jump, and in the next loop the game reads the button, lifts the character, draws the new pose, then shows it on screen.

### initialization order (init order)
**Meaning:** The deterministic sequence in which subsystems are constructed and started; typically reverse of shutdown order to satisfy dependencies.
**Usage:** "Render must initialize after window; audio after DSP driver; physics after foundation."
**Related:** shutdown order, dependency graph, service locator
**Plain:** Engine parts start up in a fixed, predictable sequence, so each part's needs are ready first. Shutdown usually runs in the reverse sequence.
**Simple:** You plug in the speakers before turning on the music player, so the player has somewhere to send sound when it starts.

### shutdown order (shutdown order)
**Meaning:** The reverse of initialization; systems are destroyed in the opposite order to cleanly release resources.
**Usage:** "We shut down physics before render to avoid dangling GPU resources."
**Related:** initialization order, dependency graph, resource ownership
**Plain:** When the engine closes, parts are torn down in the opposite order they started. Each one cleanly releases what it holds before the things it relies on disappear.
**Simple:** After a party, you blow out the candles before taking away the table they stand on.

### dependency graph (dep graph)
**Meaning:** A directed acyclic graph describing which subsystems depend on others; used to enforce initialization/shutdown ordering and parallel safety.
**Usage:** "The deps graph guarantees the audio system is ready before the mixer submits buffers."
**Related:** init order, shutdown order, module, service locator
**Plain:** A map shows which engine parts rely on which others, with no loops. The engine uses it to decide startup and shutdown order and which parts can safely run at the same time.
**Simple:** A chart shows that walls need a foundation and roofs need walls. Builders follow it, and two separate walls can go up at once.

### service locator (SL)
**Meaning:** A global registry that maps names to subsystem instances; provides O(1) access to systems from anywhere in the engine.
**Usage:** "SL.get<RenderBackend>() gives the current render API without including headers."
**Related:** module, subsystem registration, dependency injection, singleton
**Plain:** A service locator is a central list that connects names to specific parts of a game engine. It lets any part of the engine quickly find and use these parts without needing extra setup.
**Simple:** A game needs to draw a character. Instead of searching through all files, it checks a special list that tells where to find the drawing tool.

### subsystem registration (reg)
**Meaning:** The act of adding a new subsystem to the service locator or module manager, typically with a unique name and version tag.
**Usage:** "Register the physics world solver so the step loop can find it via the SL."
**Related:** service locator, module, plugin, dependency graph
**Plain:** A new engine part is added to a shared directory of services, usually with a unique name and version. Other parts can then look it up and use it.
**Simple:** A new food stall signs up at the market desk as "Taco Stand, version 2." Shoppers can now find it on the map.

### game engine (engine)
**Meaning:** A reusable framework that provides the core subsystems and abstractions (rendering, audio, physics, input, assets) a game needs, so game code focuses on content and rules rather than infrastructure.
**Usage:** "We build on our in-house engine so the team ships PC, console and mobile from one codebase."
**Related:** core, systems, gameplay, module
**Plain:** A game engine is a reusable toolkit that handles common game needs like graphics, sound, physics, controls and loading files. Game makers then spend their effort on the game's content and rules.
**Simple:** Two studios use the same engine. One makes a racing game, the other a farming game, and neither writes its own physics from scratch.

### engine layering (layered architecture)
**Meaning:** The practice of splitting the engine into horizontal layers (platform, core, systems, gameplay) where each layer may only depend on the ones below it.
**Usage:** "Keep gameplay out of core; engine layering means the core never includes game headers."
**Related:** platform, core, systems, dependency graph
**Plain:** The engine is split into stacked layers, such as hardware access, core, systems and gameplay. Each layer may only use the layers beneath it, never the ones above.
**Simple:** In a building, the second floor rests on the first, and the first on the foundation. The foundation never leans on the roof.

### platform abstraction layer (PAL)
**Meaning:** A thin layer that hides OS-specific calls (threads, files, time, windows) behind one API so the engine core compiles on every target OS.
**Usage:** "The PAL gives us one file-IO interface whether we run on Windows, Linux or console."
**Related:** platform, core, window, thread abstraction
**Plain:** A thin layer hides each operating system's different ways of handling threads, files, time and windows behind one shared set of commands. The engine core then works on every supported system.
**Simple:** A universal remote has one "volume up" button that works on any TV brand. You never learn each brand's own controls.

### window and event loop
**Meaning:** The OS-driven loop that pumps native window and input messages (WM_, XCB, GDK events) and translates them into engine events.
**Usage:** "The window event loop forwards keyboard messages into the input system's queue."
**Related:** platform, event loop, window, input
**Plain:** A loop run by the operating system collects messages for the game window, like key presses, mouse moves and resizing. The engine turns them into its own events.
**Simple:** You press the spacebar. The computer drops a note in the game window's mailbox, and the game reads it as "jump."

### event loop
**Meaning:** A general pattern where an engine waits for, dispatches and handles discrete events rather than polling continuously; the PC main thread naturally runs this way.
**Usage:** "Our headless server still runs an event loop for timer and network callbacks."
**Related:** window, event bus, callback, main loop
**Plain:** A program waits for things to happen, like a timer finishing or a message arriving, then handles each one in turn, rather than checking constantly for changes.
**Simple:** A shop clerk waits behind the counter and helps each customer as they walk in, instead of running outside every minute to look.

### event-driven architecture
**Meaning:** Designing subsystems to react to discrete events instead of being called every frame, decoupling producers from consumers.
**Usage:** "Achievement unlock is event-driven: the audio system just listens for the event."
**Related:** event bus, pub/sub, callback, main loop
**Plain:** Parts of the engine react when something specific happens, rather than being asked to do work every frame. The part that announces an event doesn't need to know who reacts.
**Simple:** A player unlocks an achievement. A chime plays and a badge pops up, because those parts were listening, not checking every moment.

### event bus (message bus)
**Meaning:** A central dispatcher that lets any module publish named events and lets any other module subscribe, without direct references between them.
**Usage:** "Publish a scene-change event on the bus so audio and UI can react independently."
**Related:** pub/sub, event-driven architecture, callback, module
**Plain:** A central message hub lets any part of the program post a named event and any other part sign up to hear it. The parts never need direct links to each other.
**Simple:** A school loudspeaker announces "lunch time." The kitchen, teachers and students each react, though the announcer never calls any of them.

### publish-subscribe (pub/sub)
**Meaning:** A communication pattern where publishers broadcast events to registered subscribers, keeping producers and consumers fully decoupled.
**Usage:** "The physics system publishes collision events; the FX system subscribes through pub/sub."
**Related:** event bus, callback, event-driven architecture, module boundary
**Plain:** Senders broadcast messages, and everyone who signed up for that kind of message receives a copy. Senders and receivers stay completely unaware of each other.
**Simple:** You follow a cooking channel. When it posts a new video, you and every other follower get notified, and the channel never knows who you are.

### callback registration
**Meaning:** Handing a function pointer or delegate to another subsystem to be invoked later, the simplest coupling mechanism between engine modules.
**Usage:** "Register a completion callback so the asset system signals when a level finishes streaming."
**Related:** event bus, delegate, module lifecycle, deferred commands
**Plain:** You give another part of your program a piece of code to run later when a particular event happens.
**Simple:** You give the game’s input system a jump action for the space bar. Later, pressing space runs that action.

### delta time (deltaTime, dt)
**Meaning:** The wall-clock seconds elapsed since the previous frame, used to make motion and timers frame-rate independent.
**Usage:** "Multiply speed by delta time so the character moves the same distance at 60 and 144 fps."
**Related:** frame loop, fixed timestep, frame-rate independence, timescale
**Plain:** Delta time is the real time that passed since the last frame. Games multiply movement and timers by it, so things move at the same real speed whatever the frame rate.
**Simple:** A fast computer and a slow one both run a race game. Each car crosses the track in ten seconds, though one screen updates more often.

### fixed timestep
**Meaning:** Running simulation at a constant dt regardless of render rate, so physics and gameplay behave identically everywhere and stay deterministic.
**Usage:** "Run the fixed-timestep physics at 60 Hz and interpolate render transforms between steps."
**Related:** accumulator, delta time, determinism, simulation clock
**Plain:** The game world is updated in equal-sized time steps, no matter how often the screen redraws. Physics and gameplay then behave the same on every computer and repeat exactly.
**Simple:** Whether your screen is slow or fast, a thrown ball takes the same path, because the game always moves it in identical small ticks.

### variable timestep
**Meaning:** Advancing simulation by the actual frame delta, simpler and smoother visually but making behavior vary with frame rate.
**Usage:** "Use variable timestep for cosmetics; keep gameplay logic on a fixed step."
**Related:** delta time, fixed timestep, frame pacing
**Plain:** The game world advances by however much real time the last frame took. This is simpler and looks smooth, but results can differ depending on frame rate.
**Simple:** On a slow laptop, one big jump step lets a player slip through a thin wall that blocks them on a fast computer.

### accumulator (time accumulator)
**Meaning:** A leftover-time buffer that carries fractional seconds between frames so fixed-timestep steps fire at the correct average rate.
**Usage:** "The accumulator adds delta time each frame and drains whole fixed steps from it."
**Related:** fixed timestep, delta time, frame loop
**Plain:** Leftover time from each frame is saved up in a running total. Whenever it holds enough for a full fixed step, a step runs, so steps keep the right average rate.
**Simple:** Coins drop into a jar each frame. Whenever the jar holds a full dollar, you spend exactly one dollar and keep the leftover change.

### frame-rate independence
**Meaning:** The property that game behavior (speed, timers, probabilities) is the same at any frame rate, achieved via delta time or fixed steps.
**Usage:** "Frame-rate independence means the jump arc is identical whether we render at 30 or 240 fps."
**Related:** delta time, fixed timestep, timescale
**Plain:** The game behaves the same, with the same speeds, timers and chances, whether the screen updates slowly or quickly. This comes from scaling by elapsed time or using fixed steps.
**Simple:** A jump looks the same height and lasts as long on an old laptop as on a gaming computer with a super-fast screen.

### frame pacing
**Meaning:** The consistency of per-frame presentation intervals; good pacing keeps frame times even even when average framerate holds up.
**Usage:** "We chase frame pacing, not just average fps: hitches feel worse than a steady 45."
**Related:** frame loop, present, frame timing budget, vsync
**Plain:** Frame pacing is how evenly new images arrive on screen. Good pacing keeps the gaps between frames steady, which matters even when the average number of frames per second looks fine.
**Simple:** Two games show the same number of pictures per second. One spaces them evenly and feels smooth; the other bunches them and stutters.

### frame timing budget
**Meaning:** The millisecond allowance per subsystem per frame (e.g., 8 ms render, 4 ms simulation) used to profile and enforce performance targets.
**Usage:** "The frame timing budget splits 16.6 ms across simulation, render, audio and streaming."
**Related:** profiling, frame pacing, main loop, job system
**Plain:** Each part of the engine gets a set share of the time available for one frame. Teams measure against these shares and fix parts that take too long.
**Simple:** A cook has one hour for dinner: twenty minutes for soup, thirty for the main dish. If the soup runs long, dessert is late.

### simulation clock
**Meaning:** The logical time the gameplay/physics simulation advances by, which may differ from real time under timescale, fixed steps or pause.
**Usage:** "Gameplay queries the simulation clock, never GetTickCount, so slow-motion stays consistent."
**Related:** render clock, timescale, fixed timestep, determinism
**Plain:** The simulation clock controls how much time passes in the game's world. It can move faster or slower than real time, affecting how actions happen.
**Simple:** In a racing game, slowing the simulation clock makes cars move slower, even though the real time on your screen stays the same.

### render clock
**Meaning:** The time base used by rendering and animation smoothing, typically real frame deltas, allowing interpolation between simulation steps.
**Usage:** "The render clock interpolates skeletal poses between fixed simulation ticks."
**Related:** simulation clock, delta time, interpolation
**Plain:** Drawing and smoothing animations use their own sense of time, usually the real time between frames. This lets the picture blend smoothly between the game world's fixed update steps.
**Simple:** A flipbook has only a few drawn poses, but a helper sketches in-between poses so the runner on screen moves smoothly.

### timescale (time scaling)
**Meaning:** A multiplier applied to delta time that speeds up, slows down or freezes simulation without changing real time.
**Usage:** "A timescale of 0.2 gives us bullet-time while the UI keeps real-time input."
**Related:** simulation clock, delta time, slow motion
**Plain:** A number multiplies the elapsed time the game uses, making the game world run faster, slower or freeze, while real time keeps going normally.
**Simple:** In slow motion, bullets crawl across the screen while the pause menu still responds instantly to your clicks.

### frame skip policy
**Meaning:** The rule for what the engine does when a frame overruns its budget: drop rendering, halve simulation work, or accept the hitch.
**Usage:** "Our frame skip policy drops post-process first when the budget blows past 16 ms."
**Related:** frame pacing, frame timing budget, main loop
**Plain:** This rule decides what the engine does when a frame takes longer than allowed: skip drawing, do less game updating, or just accept the brief stutter.
**Simple:** When the kitchen falls behind, the chef skips the fancy garnish so plates still go out, rather than making everyone wait.

### high-resolution timer (QPC)
**Meaning:** A PC OS timer with sub-microsecond resolution (e.g., QueryPerformanceCounter) used for profiling, pacing and frame timestamps.
**Usage:** "Stamp each job with the high-resolution timer to build a per-frame timing histogram."
**Related:** profiling, frame pacing, platform
**Plain:** An operating system clock measures extremely small slices of time very precisely. Engines use it to measure performance, keep frames evenly spaced and timestamp each frame.
**Simple:** A regular watch can't time a sprinter's finish closely. A race timer can, telling who won by a tiny fraction of a second.

### bootstrap
**Meaning:** The minimal startup sequence that constructs the engine object, parses configuration and starts subsystem initialization in dependency order.
**Usage:** "Bootstrap creates the platform layer first, then the core service registry."
**Related:** initialization order, engine configuration, composition root
**Plain:** This is the first, smallest set of startup steps. It creates the main engine object, reads settings and begins starting the other parts in the order their needs require.
**Simple:** Turning a car key first wakes the battery and dashboard, which then start the engine, radio and lights in the right order.

### startup handshake
**Meaning:** The phase where subsystems announce capabilities and requirements to each other after construction, before any frame runs.
**Usage:** "The startup handshake lets render tell audio which device heap it exposes."
**Related:** initialization order, module lifecycle, service locator
**Plain:** After the engine parts are created but before the first frame, they tell each other what they offer and what they need. Each part can then set up to work with the others.
**Simple:** Before a band plays, the singer tells the drummer the tempo and the guitarist asks which key. Then the first song starts.

### graceful shutdown
**Meaning:** Ending the engine cleanly (flushing saves, joining threads, releasing GPU and OS resources) so no leaks or corrupted files remain.
**Usage:** "Graceful shutdown drains the job system before destroying the device."
**Related:** shutdown order, crash handler, job system
**Plain:** The engine closes in an orderly way: it finishes saving, waits for helper tasks to end, and gives back memory and graphics resources, leaving no broken files or leftover use.
**Simple:** You quit a game. It finishes writing your save, then closes, so next time your progress is all there and the file isn't broken.

### crash handler
**Meaning:** A registered exception/severity hook that captures a stack trace, writes a minidump and shows the user a recoverable error on PC.
**Usage:** "The crash handler writes a minidump and symbolized stack on any unhandled exception."
**Related:** graceful shutdown, debug build, logging
**Plain:** A piece of code is registered to run when the program hits a fatal error. It records what the program was doing, saves a snapshot for debugging and shows the player an error message.
**Simple:** A game freezes and closes. A box says "Something went wrong; a report was saved," and the developers later read that report to fix it.

### determinism
**Meaning:** The guarantee that the same inputs and starting state produce identical results, required for replays, lockstep networking and reproducible bugs.
**Usage:** "Determinism means our replay file reproduces the whole match frame for frame."
**Related:** fixed timestep, job system, fixed-point math, simulation clock
**Plain:** Given the same inputs and starting state, the program produces exactly the same results every time. Replays, certain online play and reproducing bugs depend on this.
**Simple:** Two friends feed the same button presses into the same game. Both screens show identical goals at identical moments.

### engine configuration (config)
**Meaning:** The structured settings (render quality, audio mix, resolution, debug flags) loaded at startup and sometimes changed live.
**Usage:** "Engine configuration drives the default quality preset on first launch."
**Related:** cvar, bootstrap, build variants, engine profiles
**Plain:** These are the organized engine settings, like graphics quality, sound mix, screen size and debug options. They load at startup and some can be changed while running.
**Simple:** On first launch, a game reads its settings file and opens in medium graphics at your screen's size.

### console variable (cvar)
**Meaning:** A named, live-tweakable engine setting accessible from the developer console, used for tuning without recompiling.
**Usage:** "Expose r_shadowDistance as a cvar so designers can tweak it live in the editor."
**Related:** engine configuration, editor tools, hot reload
**Plain:** A named engine setting can be changed while the game runs by typing into a developer's command box. Teams use it to fine-tune values without rebuilding the game.
**Simple:** A designer types "shadow distance 50" into a hidden command box, and shadows instantly reach farther, with no restart.

### deferred commands (command queue)
**Meaning:** Thread-safe queued requests (spawn, destroy, state changes) applied at a safe point in the frame, avoiding cross-thread mutation races.
**Usage:** "Scripts push deferred commands; the main thread applies them at the start of the next update."
**Related:** main-thread ownership, event bus, ECS world, thread safety
**Plain:** Requests like creating or removing objects are placed in a safe waiting line instead of done right away. They are carried out at a safe moment in the frame, avoiding clashes between threads.
**Simple:** Diners write orders on slips that pile up; the cook handles them between dishes instead of being grabbed mid-flip.

### thread safety contract
**Meaning:** The documented rule of which subsystems may be called from which threads and what locking they perform internally.
**Usage:** "The thread safety contract says asset queries are thread-safe but the renderer is render-thread only."
**Related:** main-thread ownership, job system, lock-free queue
**Plain:** A written rule says which engine parts may be used from which threads (parallel lines of work), and what locking each part does on its own.
**Simple:** A kitchen sign says: anyone may read the menu, but only the head chef may touch the stove.

### main-thread ownership
**Meaning:** The model where one designated thread owns and mutates key state (scene, script VM) and other threads communicate via queues.
**Usage:** "Main-thread ownership of the scene graph keeps scripting single-threaded and simple."
**Related:** deferred commands, render thread, thread safety contract
**Plain:** One chosen thread (a line of work running in parallel with others) alone owns and changes important shared data. Other threads send it requests through queues instead of changing that data themselves.
**Simple:** Only the librarian writes in the catalog. Other staff leave notes in a tray, and the librarian enters them one by one.

### composition root
**Meaning:** The single place where concrete subsystem implementations are instantiated and wired together, keeping modules free of hard-coded dependencies.
**Usage:** "The composition root picks the DX12 or Vulkan backend at startup."
**Related:** service locator, bootstrap, module boundary, dependency injection
**Plain:** There is one single place where the actual engine parts are created and connected together. The parts themselves don't decide which concrete versions of others they use.
**Simple:** A stage manager decides which actor plays each role before the show. The actors just perform and never pick each other.

### public API surface
**Meaning:** The intentionally exposed, documented interface a module offers other modules and games; changes here must stay backward compatible.
**Usage:** "Keep the public API surface small: internals can churn freely behind it."
**Related:** module boundary, internal API, dependency graph
**Plain:** These are the deliberately offered, documented commands a module shares with other modules and games. Changes here must keep working with existing code that uses them.
**Simple:** A vending machine's buttons stay the same for customers, while the owner freely rearranges the snacks inside.

### internal API
**Meaning:** Module-internal interfaces and headers not guaranteed stable across versions, free to refactor without breaking consumers.
**Usage:** "Move that header to the internal API if only two systems use it."
**Related:** public API surface, module boundary, encapsulation
**Plain:** These are commands and files used only inside a module and not promised to stay the same between versions. They can be reorganized freely without breaking outside users.
**Simple:** A restaurant's kitchen shelves get rearranged every week. Diners never notice, because they only order from the menu.

### module boundary
**Meaning:** The enforced seam between engine modules (separate headers, namespaces or binaries) that prevents accidental coupling and enables parallel work.
**Usage:** "A strict module boundary lets the audio team compile without touching render headers."
**Related:** public API surface, dependency graph, module, encapsulation
**Plain:** A firm, enforced dividing line separates engine modules, such as separate files, name groups or programs. It prevents parts from tangling together and lets teams work in parallel.
**Simple:** The sound team rebuilds their part without ever opening the graphics team's files, because a firm wall separates them.

### inter-module communication
**Meaning:** The mechanisms (direct calls, events, deferred commands, shared data) by which engine modules exchange work and state.
**Usage:** "Pick inter-module communication by direction: systems call down, gameplay listens to events."
**Related:** event bus, deferred commands, module boundary, service locator
**Plain:** Engine modules exchange work and information in several ways: calling each other directly, sending events, queuing requests for later, or sharing data.
**Simple:** Departments in an office talk by phone, by posting on a noticeboard, by leaving tasks in a tray, or by sharing one folder.

### module lifecycle
**Meaning:** The standard life a module passes through (construct, initialize, update/render each frame, shutdown) often behind one interface.
**Usage:** "Every module follows the same lifecycle so the manager can drive them generically."
**Related:** initialization order, shutdown order, subsystem registration, graceful shutdown
**Plain:** Each module goes through the same standard stages: it's created, set up, updated and drawn every frame, then shut down. Often one shared interface covers all these stages.
**Simple:** Every shop in a mall opens, serves customers all day, then locks up, so the mall manager runs them all the same way.

### engine profiles (build variants)
**Meaning:** Named configurations (debug, development, shipping) that change logging, checks, optimization and feature flags from one codebase.
**Usage:** "The shipping profile strips debug draw and enables the full frame-pacing path."
**Related:** engine configuration, asset pipeline, crash handler, build automation
**Plain:** The same code can be built in named versions, like debug, development or final release. Each changes how much is logged, which checks run, speed tuning and which features are on.
**Simple:** A test version of a game shows hidden collision lines and error messages. The store version hides them and runs faster.

### engine tick
**Meaning:** One complete pass through all subsystem updates for a single frame, from input through simulation to presentation.
**Usage:** "One engine tick runs input, physics, gameplay and render in that order."
**Related:** frame loop, update order, main thread, subsystem interface
**Plain:** One tick is a single full pass through every engine part's update for one frame, from reading controls, through updating the game world, to showing the picture.
**Simple:** Each tick, the game reads your button, moves your character, draws the scene and puts it on screen, then starts again.

### update order (frame phases)
**Meaning:** The fixed sequence of phases inside a frame (input, simulation, render preparation, presentation) that subsystems hook into.
**Usage:** "Hook your system into the simulation phase so it runs before render prep."
**Related:** engine tick, main loop, frame state, subsystem interface
**Plain:** Each frame is split into fixed phases in order, such as reading controls, updating the world, preparing the picture and showing it. Engine parts attach their work to a phase.
**Simple:** An assembly line has stations: frame, wheels, paint, inspection. Each worker joins a station, and the car always passes them in order.

### platform services
**Meaning:** OS-facing services (time, files, threads, memory, input) offered by the platform layer to engine core through one API.
**Usage:** "Platform services hide the difference between Win32 files and POSIX paths."
**Related:** platform, platform abstraction layer, platform capability query, engine context
**Plain:** The engine's lowest layer offers basic operating system services, like time, files, threads, memory and controls, to the engine core through one shared set of commands.
**Simple:** On a laptop or a game console, the game asks the same way to open a save file, and the low layer handles the details.

### engine context (context object)
**Meaning:** A shared object passed to subsystems carrying common state (device handles, configuration, service access) avoiding global lookups.
**Usage:** "Pass the engine context into subsystem constructors instead of using globals."
**Related:** service locator, composition root, engine configuration, subsystem interface
**Plain:** A shared object is handed to each engine part, carrying common things like graphics device access, settings and links to services. Parts get what they need from it instead of global lookups.
**Simple:** New hires receive a welcome folder with keys, phone numbers and the office map, instead of wandering around asking.

### subsystem interface (ISystem contract)
**Meaning:** The common interface every subsystem implements (initialize, update, render, shutdown) so the engine can drive them generically.
**Usage:** "Implement the subsystem interface and the manager drives your system each frame."
**Related:** subsystem registration, module lifecycle, engine tick, service locator
**Plain:** Every engine part provides the same basic set of actions: set up, update, draw and shut down. The engine can then run them all the same way without knowing their details.
**Simple:** Every appliance has the same plug. The wall socket powers a toaster or a lamp without caring which it is.

### feature flags
**Meaning:** Named toggles that enable or disable engine or game features at runtime or build time without code branching everywhere.
**Usage:** "Gate the ray-traced GI behind a feature flag checked at startup."
**Related:** engine configuration, build variants, cvar, platform capability query
**Plain:** Named on-off switches turn engine or game features on or off while running or when building, without scattering special-case code everywhere.
**Simple:** The team flips one switch, and fancy reflections appear in the game. Flip it back, and they disappear.

### frame state
**Meaning:** Per-frame transient data (frame index, delta time, counters, timing) shared read-only with all subsystems during a tick.
**Usage:** "Read the frame state for delta time instead of querying the clock everywhere."
**Related:** frame loop, delta time, engine tick, scratch memory
**Plain:** A bundle of short-lived information for the current frame, like the frame number, elapsed time and counters, is shared with every engine part to read but not change.
**Simple:** At the start of each round, a scoreboard shows the round number and time. Everyone reads it, nobody writes on it.

### engine events (lifecycle events)
**Meaning:** Events broadcast at engine lifecycle points (startup complete, shutdown begin, frame begin/end) that modules can subscribe to.
**Usage:** "Subscribe to the shutdown engine event to flush your saves in order."
**Related:** event bus, shutdown order, bootstrap, module lifecycle
**Plain:** The engine announces key moments, like startup finished, shutdown starting, or a frame beginning or ending. Modules can sign up to react at those moments.
**Simple:** An airport announces "boarding is closing." Each crew that was listening finishes its own task in time.

### platform capability query
**Meaning:** Runtime detection of hardware and OS features (GPU tiers, core counts, OS version) used to configure engine options adaptively.
**Usage:** "A platform capability query picks the shader model based on the detected GPU."
**Related:** platform, adapter, engine configuration, feature flags
**Plain:** While running, the engine checks what the hardware and operating system offer, like graphics card power, number of processor cores or system version. It adjusts its options to match.
**Simple:** A game launches on an older laptop, sees a weaker graphics card and automatically picks lower settings.

### engine versioning
**Meaning:** Semantic versioning of engine releases with compatibility guarantees for APIs, data formats and plugin interfaces.
**Usage:** "Engine versioning promises patch releases never break the plugin API."
**Related:** plugin ABI stability, engine configuration, build variants, public API surface
**Plain:** Engine releases are numbered in a meaningful way that signals what stays compatible, such as commands, file formats and plugin connections. Smaller updates promise not to break what already works.
**Simple:** A plugin built for version 4.2 keeps working after the 4.3 update, because that number change promises nothing broke.

### engine thread model
**Meaning:** The documented set of threads the engine runs (main, render, audio, workers) and what each is responsible for.
**Usage:** "Our engine thread model puts scripting on the main thread and streaming on workers."
**Related:** main thread, render thread, worker thread, thread safety contract
**Plain:** This is the documented list of threads the engine runs, such as main, drawing, sound and worker threads, and what each one is responsible for. Threads are lines of work running side by side.
**Simple:** In a restaurant, one person greets guests, one cooks, one washes dishes, and helpers jump in wherever work piles up.

### engine object model (base object class)
**Meaning:** The engine's root object type and conventions that give objects identity, lifetime management, reflection, serialization and editor integration. Gameplay classes usually derive from it to get these features automatically.
**Usage:** "Derive the pickup from the engine base object so it shows up in the editor and saves with the level."
**Related:** engine reflection system (property metadata), asset serialization format, garbage collection
**Plain:** The basic building block that all things in a game engine are made from, giving each one a name, a way to be saved, and a place in the editor.
**Simple:** Like every card in a library catalog having the same fields, so any book can be filed, found and lent the same way.

### engine reflection system (property metadata)
**Meaning:** Engine-level runtime type information describing classes, properties and functions, usually generated from annotations in code. It drives serialization, editor property panels, scripting bindings, networking and undo without hand-written code per type.
**Usage:** "Mark the field in the reflection system and it'll appear in the editor and replicate automatically."
**Related:** reflection (reflection), RTTI (run-time type information), reflection-based serialization
**Plain:** A way for the game engine to know, while running, what fields each kind of object has, so it can save them and show them in tools automatically.
**Simple:** Like a product label listing every ingredient, so any shop scanner knows what is inside without opening it.

### animation graph (anim graph evaluation)
**Meaning:** A node graph, evaluated by the engine every frame, that runs animation state machines, blend nodes and IK, samples the clips and combines their poses into the final skeleton pose applied to the mesh.
**Usage:** "Profile the anim graph; the IK nodes are evaluating even when the character is off screen."
**Related:** blend tree, pose blending (animation blending, crossfade), animation LOD and pose culling
**Plain:** The part of the engine that works out, every frame, which animations to mix together and how a character's body should be posed.
**Simple:** A DJ blending two songs live, sliding from one into the other as the mood changes.

### audio engine (audio subsystem)
**Meaning:** The engine subsystem that loads, streams and decodes sounds, mixes many voices through buses, applies effects and 3D spatialization, and sends the final mix to the output device, either natively or through audio middleware.
**Usage:** "The audio engine runs out of voices in big fights, so footsteps start dropping."
**Related:** audio middleware (Wwise / FMOD-style systems), voice budget (voice channels), spatial audio
**Plain:** The part of a game that plays all its sounds, mixes them together and makes them seem to come from the right direction.
**Simple:** A sound engineer at a concert mixing every microphone into what the audience hears.

### camera system (camera manager)
**Meaning:** The engine system that decides which camera is active each frame, blends between cameras, and applies modifiers such as shake, field-of-view changes and collision avoidance before producing the final view.
**Usage:** "Let the camera manager blend into the cutscene camera over half a second instead of cutting."
**Related:** camera damping (camera smoothing), camera shake, first-person camera (viewmodel, weapon FOV)
**Plain:** The part of a game that controls which viewpoint you see through, and smoothly switches or shakes it.
**Simple:** A TV director choosing which camera goes live and fading smoothly between them.

### console commands (exec commands, cheat console)
**Meaning:** Named commands typed into an in-game developer console at runtime to run functions, toggle debug views, load maps or apply cheats, usually stripped or locked down in shipping builds.
**Usage:** "Use the console command to teleport to the boss instead of replaying the level."
**Related:** console variable (cvar), cheat code policy (retail cheat restrictions), debug draw
**Plain:** Text commands that developers type into a hidden box in the game to make things happen instantly, like skipping a level.
**Simple:** Like a secret keypad in a building that lets staff unlock any door instantly.

### delegates (multicast delegates, event delegates)
**Meaning:** Type-safe callable references to functions or methods that code can bind and later invoke without knowing the target; a multicast delegate holds several bindings and calls them all, commonly used for gameplay events.
**Usage:** "Broadcast the OnDeath delegate and let the UI and quest system bind to it."
**Related:** callback (callback), observer pattern (observer pattern), event bus (message bus)
**Plain:** A stored link to one or more functions that will be run later when something happens, without the sender knowing who is listening.
**Simple:** A doorbell wired to several rooms: press it once and every connected chime rings.

### engine and game code separation (game module)
**Meaning:** Keeping reusable engine systems in separate modules from title-specific gameplay code, with dependencies pointing only from game to engine, so the engine can be upgraded or shared across projects.
**Usage:** "That weapon logic belongs in the game module; the engine shouldn't know what a shotgun is."
**Related:** module (mod), core (eng core), plugin architecture
**Plain:** Keeping the general-purpose engine code separate from the code for one specific game, so the engine can be reused.
**Simple:** A car factory's assembly line stays the same while each model gets its own body design.

### gameplay framework (game mode, game state, player controller)
**Meaning:** Engine-provided base classes that structure a match: a game mode holding the rules, a game state holding shared match data, player controllers handling input per player, and the characters they control.
**Usage:** "Put the scoring rules in the game mode and replicate the score through the game state."
**Related:** possession (controller and pawn), game state (game flow, game state machine), character controller
**Plain:** Ready-made building blocks from a game engine that organise the rules, the current score or match status, and each player's controls.
**Simple:** A board game box comes with a rulebook, a scoreboard and a token for each player.

### engine math library (vectors, matrices, quaternions)
**Meaning:** An engine's own set of math types and functions for vectors, matrices, quaternions, transforms and bounds, tuned for speed, memory layout and SIMD, and shared by rendering, physics and gameplay code.
**Usage:** "Use the engine math library's quaternion slerp instead of rolling your own."
**Related:** Quaternion, linear interpolation (lerp, inverse lerp, remap), SIMD math (vectorized operations)
**Plain:** The engine's built-in toolkit for calculating positions, directions and rotations in 3D space.
**Simple:** A carpenter's set of rulers, squares and protractors used for every job in the workshop.

### physics world sync (physics scene synchronisation)
**Meaning:** Keeping engine object transforms and the physics engine's internal world consistent each step: pushing moved kinematic objects into the simulation before it runs, then pulling simulated body positions back into the game objects afterwards.
**Usage:** "The door teleports because we set its transform after the physics sync; move it before the step."
**Related:** physics engine (simulation engine), fixed timestep, tick groups
**Plain:** Making sure the game's idea of where objects are and the physics simulation's idea always match after each update.
**Simple:** Two people keeping the same diary: they compare notes every evening so the entries agree.

### replay system (demo recording)
**Meaning:** An engine feature that records a play session, either as inputs for deterministic re-simulation or as periodic state snapshots and network traffic, so it can be played back later for killcams, spectating, highlights or debugging.
**Usage:** "The replay system records network traffic, so we can scrub the match without a deterministic sim."
**Related:** killcam (death replay reconstruction), deterministic replay (replay-based testing), snapshot
**Plain:** A feature that records a game session so it can be watched again later, like a sports replay.
**Simple:** Like a football broadcast's replay button, letting you rewatch the goal from any angle.

### string interning (name table, hashed string IDs)
**Meaning:** Storing each distinct string once in a global table and referring to it by a small index or hash, so comparing names, such as bone, asset or tag names, becomes a cheap integer comparison instead of a character-by-character check.
**Usage:** "Bone lookups compare interned names, so it's an int compare, not strcmp."
**Related:** hash table, string comparison, component type registry (type id)
**Plain:** Saving each name only once and giving it a number, so the program can compare names by checking numbers instead of letters.
**Simple:** A cloakroom gives you ticket 42 for your coat; checking tickets is faster than describing coats.

### tick groups (tick phases, pre-physics and post-physics tick)
**Meaning:** Ordered buckets that decide when an object's per-frame update runs relative to engine stages, such as before physics, during physics or after physics, so dependent logic like cameras or attachments reads up-to-date data.
**Usage:** "Move the camera to the post-physics tick group so it follows the ragdoll without lag."
**Related:** engine tick, physics world sync, frame loop (main loop)
**Plain:** Groups that decide at which point in each frame a game object gets its update, such as before or after the physics step.
**Simple:** School bells: maths always happens before lunch, and PE after, every day.

### timer manager (timers and delayed calls)
**Meaning:** A central engine system that schedules callbacks to run after a delay or repeatedly at an interval, tracked by handles that can pause or cancel them, avoiding hand-rolled countdowns in every object's update.
**Usage:** "Use the timer manager for the respawn delay and clear the handle if the round ends."
**Related:** delegates, engine tick, cooldown
**Plain:** A shared alarm-clock service in the game that runs a task after a set time or repeats it regularly.
**Simple:** Setting a kitchen timer so you don't have to keep checking the oven yourself.

### update method pattern (per-object Update)
**Meaning:** A game programming pattern where each object gets an update call every frame to advance its own behaviour by the elapsed time; simple and default in many engines, but costly at scale because of per-object calls and poor cache use.
**Usage:** "Ten thousand objects each with their own Update is the problem; batch them in one system."
**Related:** engine tick, ECS (entity-component-system), delta time
**Plain:** Giving every object in a game a chance to do its own thing once per screen refresh.
**Simple:** A teacher asking every student one by one, every minute, 'What are you doing now?'

### manager class (GameManager, singleton manager)
**Meaning:** A global object that owns and coordinates one game system, such as audio, saves or game state, often implemented as a singleton; convenient for small projects but prone to hidden dependencies and bloated responsibilities.
**Usage:** "Every script reaches into GameManager.Instance; we can't test anything in isolation."
**Related:** singleton pattern (singleton pattern), service locator (SL), god object
**Plain:** A single central object in charge of one part of the game that everything else can reach directly.
**Simple:** One office manager who handles every request: easy to find, but everything stalls when they're overloaded.

### reflection code generation (header tool)
**Meaning:** A build step that parses specially annotated C++ headers and generates code describing classes, properties and functions, giving a language without built-in reflection the type metadata needed for editors, serialisation and scripting.
**Usage:** "The build failed in the header tool because the macro is missing on that property."
**Related:** engine reflection system (property metadata), serialization, code generation
**Plain:** A build step that reads tagged code and writes extra code describing it, so the engine can list and edit those properties automatically.
**Simple:** Like a librarian reading every book's cover and writing a catalogue card for it.

### flyweight pattern (shared instance data)
**Meaning:** A design pattern that splits heavy, unchanging data shared by many objects, such as a tree's mesh and textures, from small per-instance data like position, so thousands of instances reference one shared copy.
**Usage:** "Each tree stores only its transform; the mesh and material are flyweights shared by the forest."
**Related:** GPU instancing, type object pattern, prototype pattern
**Plain:** Letting many similar objects share one copy of their big common data, each keeping only its own small details.
**Simple:** Everyone in class reads the same projected slide instead of printing their own copy.

### possession (controller and pawn)
**Meaning:** Separating the controlling entity, a player controller or AI controller, from the body or pawn it drives, so control can switch between bodies, such as entering a vehicle or spectating, without merging input and character logic.
**Usage:** "When the player enters the tank, the controller possesses the tank pawn and the character goes idle."
**Related:** gameplay framework, character controller, AI controller
**Plain:** Keeping the player or computer brain separate from the character it moves, so it can jump between characters or vehicles.
**Simple:** A driver can step out of one car and into another; the driver stays the same, only the car changes.

### gameplay RNG streams (seeded per-system random)
**Meaning:** Giving each game system, such as loot, AI or level generation, its own seeded pseudo-random generator, so results are reproducible and one system drawing extra numbers does not change outcomes in another.
**Usage:** "Loot rolls use their own RNG stream, so the new particle code can't change drop results."
**Related:** pseudo-random number generator (PRNG), world seed (seeded procedural generation), deterministic lockstep
**Plain:** Giving each part of a game its own random-number source started from a known value, so results can be repeated exactly.
**Simple:** Each card game at the table uses its own deck, so shuffling one never changes another.

### type object pattern (data-defined types)
**Meaning:** A design pattern where kinds of objects, such as monster species or item types, are represented as data instances that each object references, rather than as separate subclasses, so designers can add new types without code changes.
**Usage:** "Goblin and orc shouldn't be subclasses; make them type objects loaded from the data table."
**Related:** data-driven design (table / asset-driven tuning), flyweight pattern, component-based design (composition over inheritance)
**Plain:** Describing different kinds of things, like monster species, as data in a list instead of writing new code for each.
**Simple:** A recipe card box: a new dish is just a new card, not a new kitchen.

### subclass sandbox pattern
**Meaning:** A design pattern where a base class provides a set of protected helper operations and one abstract method, and subclasses such as individual abilities implement their behaviour only through those helpers, keeping them decoupled from engine systems.
**Usage:** "New abilities only override Activate and call the base helpers like PlaySound and SpawnProjectile."
**Related:** template method pattern, ability system, inheritance
**Plain:** Giving each special behaviour a fixed toolbox from its parent and having it build only with those tools.
**Simple:** Kids in a sandbox build any castle they like, but only with the provided buckets and spades.

### prototype pattern (cloning spawner)
**Meaning:** A creational design pattern that makes new objects by copying a configured existing instance rather than constructing from a class, the idea behind prefabs and spawners that clone a template.
**Usage:** "The spawner clones the prototype enemy, so tuning the template changes every spawned copy."
**Related:** prefab, flyweight pattern, entity spawning (spawn)
**Plain:** Making new things by copying an existing example that is already set up, rather than building each from scratch.
**Simple:** Photocopying a filled-in form instead of writing out each copy by hand.

### spiral of death (fixed timestep spiral)
**Meaning:** A failure of fixed-timestep loops where simulating one step takes longer than the step itself, so each frame has to catch up more steps than the last. Limiting the catch-up steps or the frame time breaks it.
**Usage:** "One slow frame triggered the spiral of death; clamp the accumulator to five physics steps."
**Related:** fixed timestep, accumulator, delta time clamping, frame timing budget
**Plain:** The game falls behind and tries to catch up, but catching up takes so long that it falls even further behind.
**Simple:** Answering each day's unread mail takes two days, so the pile grows faster the harder you work.

### delta time clamping (max delta time)
**Meaning:** Limiting the elapsed time passed to a frame update, for example after a breakpoint or loading stall. The game briefly runs slower than real time instead of making one huge step that sends objects through walls.
**Usage:** "Without delta time clamping the player falls through the floor when you drag the window."
**Related:** delta time, spiral of death, variable timestep, frame-rate independence
**Plain:** After a long pause, the game pretends that only a short time has passed. This avoids one giant jump that would break things.
**Simple:** After a power cut, an electric clock carries on from where it stopped instead of racing its hands to catch up.

### semi-fixed timestep (capped substeps)
**Meaning:** A loop that splits a frame's elapsed time into steps no longer than a chosen maximum, with a shorter one for the remainder. It keeps physics stable, but because step sizes vary it isn't deterministic.
**Usage:** "A semi-fixed timestep is fine for single player, but rollback needs a truly fixed one."
**Related:** fixed timestep, variable timestep, delta time clamping, determinism
**Plain:** Time is cut into pieces that never exceed a set length, and the last piece may be shorter. It is more stable, but not exactly repeatable.
**Simple:** Cutting a plank into one metre pieces, with a shorter leftover at the end.

### simulation and presentation separation (sim-view split)
**Meaning:** Keeping the game's rules and state free of any rendering, audio or UI code, so the visible layer only reads state and reacts to events. It enables headless servers, replays and tests without graphics.
**Usage:** "Because of the simulation and presentation separation we can run ten thousand matches overnight without a GPU."
**Related:** headless build, determinism, render extraction, replay system
**Plain:** The part that decides what happens is kept apart from the part that shows it. The game can then run even without a screen.
**Simple:** A chess match follows the same rules whether it's played on a board, by post or just announced aloud.

### game state stack (application state stack, screen stack)
**Meaning:** A stack of high-level states such as menu, gameplay and pause, where the top one gets input and lower ones can stay frozen or visible. Popping a state returns to the previous one unchanged.
**Usage:** "Push the inventory on the game state stack instead of adding another isPaused flag."
**Related:** update order, engine events, loading screen, gameplay framework
**Plain:** Screens such as menu, game and pause are piled on top of each other. Closing the top one brings you back to the one below.
**Simple:** Opening a cookbook on top of your newspaper: close it and you're back at the same article.

### deferred event queue (queued events, event queue pattern)
**Meaning:** Storing events and handling them at a defined point in the frame instead of calling listeners immediately. It avoids reentrancy and ordering bugs, but listeners react later and the sender may already be gone.
**Usage:** "Put damage events on the deferred event queue so a death handler can't modify the list we're iterating."
**Related:** event bus, reentrancy guard, deferred commands, tick groups
**Plain:** Messages are collected first and dealt with together at a fixed moment. Nothing gets interrupted halfway through.
**Simple:** Questions go on a list and are answered at the end of the talk, not shouted in between.

### layered configuration (config hierarchy, INI hierarchy)
**Meaning:** Resolving engine settings from several sources in a fixed order, such as engine defaults, project, platform, user file and command line, where later layers override earlier ones. It helps to log which layer won.
**Usage:** "The value is right in the project file, but the platform layer in the layered configuration overrides it."
**Related:** engine configuration, console variable, engine profiles, configuration scripting
**Plain:** Settings come from several places with a clear order of importance. The most specific one wins.
**Simple:** A dress code: the company sets the basics, the department adds rules, and today's event has the last word.

### background throttling (unfocused frame limit)
**Meaning:** Lowering an application's frame rate or update rate while its window is unfocused or minimized to save power and heat. It has to be disabled for servers, network hosts and unattended test runs.
**Usage:** "The second client only lags because background throttling caps it at 5 frames per second."
**Related:** frame pacing, window and event loop, frame skip policy, engine profiles
**Plain:** A game slows itself down while you use another window. That saves energy, but can confuse tests that run several copies.
**Simple:** A shop that dims its lights and escalators while no customers are inside.

### engine fork (modified engine source, engine divergence)
**Meaning:** A studio's own changed copy of an engine's source code. It allows deep fixes and custom features, but every change makes merging the next official release harder, so teams keep edits small and clearly marked.
**Usage:** "Our engine fork is two versions behind because the renderer changes conflict on every merge."
**Related:** engine versioning, engine and game code separation, plugin architecture, engine build tool
**Plain:** A team keeps its own altered version of a game engine. It can change anything, but adopting official updates becomes more work.
**Simple:** A tailored suit fits perfectly, but you can't swap in next season's sleeves from the shop.
