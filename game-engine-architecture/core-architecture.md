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

### frame
**Meaning:** One full turn of the engine's loop: read input, update the simulation, prepare rendering and present a picture. Engine code measures and schedules work per frame, and several frames can be in flight between CPU and GPU.
**Usage:** "The event fires this frame, but you won't see the result until the next one."
**Related:** frame loop (main loop), frame time (ms per frame), update order (frame phases), frame queue depth
**Plain:** One single picture of the game, together with all the work needed to make it.
**Simple:** One page of a flipbook. Flip many quickly and the drawing moves.

### frames per second (FPS, frame rate)
**Meaning:** How many frames the game completes or displays each second. Higher rates feel smoother and respond faster, but each frame gets less time, so 60 FPS leaves about 16.7 ms and 30 FPS about 33.3 ms.
**Usage:** "We hold 60 FPS outdoors but drop to 45 in the market."
**Related:** frame time (ms per frame), frame pacing, present interval (vsync), percentile frame time (1 percent low)
**Plain:** The number of pictures the game shows each second. More pictures look smoother.
**Simple:** A flipbook flipped at 10 pages a second looks jerky, and at 60 it flows.

### frame time (ms per frame)
**Meaning:** The duration of one frame in milliseconds, often split into game thread, render thread and GPU time. Engineers budget with it because costs can be added and subtracted directly, unlike frames per second.
**Usage:** "The new shadows cost 2 ms of frame time on the GPU."
**Related:** frames per second (FPS, frame rate), frame timing budget, frame hitch (stutter, spike), stat overlay (stats HUD, FPS counter)
**Plain:** How long the game needs to make one picture, measured in thousandths of a second.
**Simple:** Timing how many minutes each pizza takes, instead of counting pizzas per hour.

### frame hitch (stutter, spike)
**Meaning:** A single frame or short burst that takes far longer than usual, seen as a jerk. Common causes include blocking loads, shader or pipeline compilation, garbage collection and many objects spawned at once.
**Usage:** "There's a hitch the first time the grenade explodes, looks like shader compilation."
**Related:** synchronous load (blocking load), percentile frame time (1 percent low), preloading (asset warmup), frame pacing
**Plain:** The game freezes for a split second and then carries on.
**Simple:** A record that skips once: the rest plays fine, but you definitely heard it.

### tick rate (simulation rate)
**Meaning:** How many times per second the engine advances the simulation, which can differ from the display's frame rate. A higher rate reacts more finely but costs more CPU, and rendering often interpolates between ticks.
**Usage:** "Physics ticks at 60 Hz even when we render at 144."
**Related:** fixed timestep, engine tick, frame interpolation (interpolation), frames per second (FPS, frame rate)
**Plain:** How often per second the game updates what is happening in its world, separate from how often it draws it.
**Simple:** A metronome keeps its own steady beat, however often you glance at it.

### engine architecture
**Meaning:** How an engine is divided into layers, modules and systems, who owns which data, and how information flows through a frame. These choices decide what is easy to change, run in parallel or port.
**Usage:** "That's not a bug fix, it's an architecture decision about who owns the transforms."
**Related:** engine layering (layered architecture), module boundary, data ownership (write authority), update order (frame phases)
**Plain:** The overall plan of how the parts of a game engine, the software a game is built on, fit and work together.
**Simple:** A floor plan of a house: moving a picture is easy, but moving the bathroom means changing pipes.

### runtime (engine runtime)
**Meaning:** The portion of the engine that runs inside the shipped game: loop, rendering, audio, physics, asset loading and so on. Editor and build tools are kept out, so runtime code must not depend on them.
**Usage:** "This helper lives in the editor module, the runtime can't call it."
**Related:** editor-only code (editor guards), editor architecture (editor layer), engine layer violation (upward dependency)
**Plain:** The part of the engine that travels with the game to the player. The tools used to make the game stay behind.
**Simple:** A film in the cinema has no cameras or editing desk attached, only what is needed to play it.

### game object (actor, GameObject)
**Meaning:** The basic thing placed in a game world, such as a player, door or light, with a transform, identity and lifetime. It gets behavior through its class or attached components, depending on the engine.
**Usage:** "Spawn a new actor for each pickup and destroy it when collected."
**Related:** component (comp), entity (ent), prefab, scene (level, map)
**Plain:** Any single thing in the game world, such as a tree, an enemy or a lamp.
**Simple:** Each piece in a board game: it has a place on the board and rules for what it can do.

### object-oriented game architecture (actor hierarchy)
**Meaning:** Organizing gameplay as objects in a class hierarchy that bundle data with behavior, such as Actor, then Pawn, then Character. It is intuitive, but deep trees get rigid and scattered objects can be slow to update, which ECS designs address.
**Usage:** "Our actor hierarchy can't express a flying vehicle without copying code."
**Related:** inheritance, composition over inheritance, data-oriented design (DOD), ECS world (world)
**Plain:** Building game things as types that grow from one another, each carrying its own information and abilities.
**Simple:** A family tree of vehicles: cars and boats share basics, until someone needs a car that swims.

### inheritance
**Meaning:** A class reusing and extending a parent class. Engines use it for base object and component types, but deep gameplay hierarchies couple features together, so shared abilities are often moved into components instead.
**Usage:** "Don't add another subclass for a burning door, make burning a component."
**Related:** polymorphism (virtual dispatch), composition over inheritance, interface (abstract base class), object-oriented game architecture (actor hierarchy)
**Plain:** A new kind of thing in the code automatically gets the abilities of an existing kind and adds its own.
**Simple:** A boss enemy is defined as a normal enemy plus a few extras, so its walking comes for free.

### polymorphism (virtual dispatch)
**Meaning:** Calling one function name on different types and getting each type's own version, chosen at run time. Engines use it for update hooks and swappable backends.
**Usage:** "The renderer just calls draw and virtual dispatch picks the backend."
**Related:** inheritance, interface (abstract base class), virtual function call cost (vtable lookup), update method pattern (per-object Update)
**Plain:** The same command makes different things respond in their own way.
**Simple:** Tell every animal in a game to make a sound: the dog barks and the cat meows.

### virtual function call cost (vtable lookup)
**Meaning:** The overhead of calling through a table of function pointers: an indirect jump that usually can't be inlined and may miss caches. It is minor per call but adds up across many objects of mixed types in a hot loop.
**Usage:** "Group the projectiles by type and update them in batches instead of one virtual call each."
**Related:** polymorphism (virtual dispatch), hot path (hot loop), data-oriented design (DOD), data locality
**Plain:** A small extra delay when the program has to look up which version of an action to run.
**Simple:** Checking the manual before each screw is quick once, but slow for ten thousand screws.

### encapsulation
**Meaning:** Keeping a subsystem's data and internals private and exposing a small set of functions. Other code can't break its rules, and the team can change the implementation, such as making it multithreaded, without editing callers.
**Usage:** "Don't poke the audio voice array directly, go through the audio interface."
**Related:** public API surface, internal API, module boundary, global state
**Plain:** One part of the program keeps its inner workings to itself and offers only a few controlled ways to use it.
**Simple:** A vending machine gives you buttons, not access to the shelves.

### interface (abstract base class)
**Meaning:** A set of functions that implementations promise to provide. Engines define interfaces for renderers, file systems or audio backends so higher layers use them without knowing which platform or library sits behind.
**Usage:** "Put the save storage behind an interface so each platform plugs in its own."
**Related:** platform abstraction layer (PAL), polymorphism (virtual dispatch), dependency injection (DI), subsystem interface (ISystem contract)
**Plain:** An agreed list of abilities, so different versions of a part can be swapped without changing the rest.
**Simple:** Any lamp with the right plug works in the socket, whatever it looks like.

### singleton (singleton pattern)
**Meaning:** A class with exactly one instance reachable from anywhere. Engines often use it for managers, but it hides dependencies, fixes initialization order in awkward ways and makes tests and multiple worlds harder.
**Usage:** "The audio manager being a singleton means we can't run two game instances in one editor."
**Related:** global state, service locator (SL), dependency injection (DI), manager class (GameManager, singleton manager)
**Plain:** A design where there is only one of something and every part of the program can reach it.
**Simple:** One shared TV remote for the house: easy to name, until two people need different things.

### god object
**Meaning:** A class that has collected too many responsibilities, such as a game manager handling score, spawning, audio and saving. Everything depends on it, so changes conflict and it can't be tested or threaded in parts.
**Usage:** "GameManager is 4,000 lines, it's become a god object."
**Related:** manager class (GameManager, singleton manager), singleton (singleton pattern), encapsulation, module boundary
**Plain:** One piece of code that tries to do and know everything, which makes it hard to change safely.
**Simple:** One employee who alone handles sales, accounts and repairs. When they're stuck, the whole company is.

### observer pattern (listeners)
**Meaning:** A subject keeps a list of listeners and notifies them when something changes, so health code needn't know about the UI. Engine code must unsubscribe destroyed objects, or callbacks hit dead memory or keep objects alive.
**Usage:** "The HUD subscribes to health changes instead of reading it every frame."
**Related:** delegates (multicast delegates, event delegates), event (game event), publish-subscribe (pub/sub), callback registration
**Plain:** Parts of the game sign up to be told when something changes, instead of checking constantly.
**Simple:** Subscribing to a parcel notification instead of opening the front door every five minutes.

### state machine (FSM, finite state machine)
**Meaning:** A model where an object is in exactly one of a set of states, with defined transitions between them. Gameplay and engine code use it for characters, menus and loading, avoiding tangles of boolean flags.
**Usage:** "Replace those five bools with a state machine so you can't be jumping and swimming at once."
**Related:** hierarchical state machine (HSM), animation state machine, strategy pattern, game state stack (application state stack, screen stack)
**Plain:** A thing is always in one mode, such as standing or jumping, and rules say how it moves to another. FSM means finite state machine.
**Simple:** A traffic light is red, yellow or green, and changes only in an allowed order.

### hierarchical state machine (HSM)
**Meaning:** A state machine whose states can contain substates. A transition defined on a parent, such as "grounded" to "stunned", applies to all its children, which avoids repeating the same rules in idle, walk and run.
**Usage:** "Put idle and run under a grounded state so the jump transition is written once."
**Related:** state machine (FSM, finite state machine), behavior tree runtime, animation state machine
**Plain:** Modes grouped inside bigger modes, so a rule for the group counts for everything in it.
**Simple:** Whether you're reading or cooking "at home", the fire alarm sends you outside.

### strategy pattern
**Meaning:** Placing interchangeable algorithms behind one interface and choosing one at run time. A character can switch between walking, swimming and flying movement, or an engine between culling methods, without branches throughout the code.
**Usage:** "Make each movement mode a strategy and swap it when the player enters water."
**Related:** interface (abstract base class), state machine (FSM, finite state machine), type object pattern (data-defined types), composition over inheritance
**Plain:** Different ways of doing the same job are kept as separate, swappable pieces.
**Simple:** Getting to work by bike or by bus: same goal, and you pick the method based on the weather.

### factory pattern
**Meaning:** A central function or registry that creates objects from a type name, ID or data. Engines use it to turn level files and spawn requests into the right classes, and modules can register new types without changing the loader.
**Usage:** "Register the turret with the factory so the level loader can spawn it by name."
**Related:** component factory, deserialization (loading objects), reflection code generation (header tool), prototype pattern (cloning spawner)
**Plain:** One place in the code that makes the right kind of object when you ask for it by name.
**Simple:** You order "number seven" at a counter and get the right dish without knowing how it's made.

### template method pattern
**Meaning:** A base class defines the fixed sequence of an operation and lets subclasses override certain steps. Engine frameworks use it for lifecycle hooks, calling game code at set points such as begin, update and destroy.
**Usage:** "The base weapon handles reload timing, subclasses only override the fire step."
**Related:** inheritance, subclass sandbox pattern, update method pattern (per-object Update)
**Plain:** The order of steps is fixed by the engine, and the game fills in what happens at some of them.
**Simple:** A form letter with blanks: the structure stays, you write the personal parts.

### dependency injection (DI)
**Meaning:** Handing a system the services it needs, such as a file system or clock, usually through its constructor or setup call. Dependencies become visible and a fake can replace the real thing in tests or tools.
**Usage:** "Inject the clock and the test can jump ten minutes ahead instantly."
**Related:** composition root, service locator (SL), singleton (singleton pattern), interface (abstract base class)
**Plain:** A part of the program is given its helpers from outside instead of finding them on its own.
**Simple:** A visiting chef is handed the knives to use, so you can give them practice knives when rehearsing.

### game state snapshot (world state)
**Meaning:** A consistent copy of the data that describes the game at one moment. Engines use snapshots for rollback, replays, saves, network updates or handing a stable view to the render thread while simulation continues.
**Usage:** "Take a snapshot each tick so rollback can restore it and resimulate."
**Related:** serialization, simulation and presentation separation (sim-view split), replay-based debugging (deterministic replay), double buffering (state double buffering)
**Plain:** A record of everything in the game at one instant, such as positions and health.
**Simple:** Photographing a chessboard mid-game so you can set it up exactly the same way again.

### global state
**Meaning:** Data any code can read or change directly. In engines it creates hidden coupling and update-order bugs, blocks safe multithreading and survives restarts of a level or play session unless it is reset by hand.
**Usage:** "The score carries over on restart because it's a static nobody resets."
**Related:** singleton (singleton pattern), engine context (context object), thread safety contract, dependency injection (DI)
**Plain:** Information that every part of the program can touch, which makes it hard to know who changed it.
**Simple:** A shared whiteboard anyone can erase: when a note vanishes, there's no telling who did it.

### engine layer violation (upward dependency)
**Meaning:** Lower-level code depending on higher-level code, such as the math or rendering layer including a gameplay header. It creates cycles, slows builds and makes the lower layer impossible to reuse on its own.
**Usage:** "The physics module includes the player class, that's an upward dependency."
**Related:** engine layering (layered architecture), dependency cycles, module boundary, event-driven architecture
**Plain:** A basic building block that relies on something built on top of it, which tangles the structure.
**Simple:** A foundation that needs the roof to hold it up.

### input system (input manager)
**Meaning:** The engine part that reads keyboards, mice, gamepads and touch, handles devices connecting and disconnecting, and turns raw signals into actions and axis values that gameplay and UI consume each frame.
**Usage:** "The input system should send menu actions to the UI first, then to the game."
**Related:** input action mapping (action map, bindings), input polling vs events, raw input, dead zone
**Plain:** The part of the game that listens to your keyboard, mouse or controller and passes on what you want to do.
**Simple:** A receptionist who takes calls from different phones and forwards the request to the right desk.

### input action mapping (action map, bindings)
**Meaning:** Data that connects physical controls to named actions such as jump or move. Game code asks about the action, so players can rebind keys and different devices or contexts need no code changes.
**Usage:** "Add a vehicle action map so the same stick steers while driving."
**Related:** input system (input manager), settings persistence (user config), dead zone
**Plain:** A table saying which button does what, so the controls can be changed.
**Simple:** A label board for light switches: rewire which switch works the porch and the label "porch light" still applies.

### input polling vs events
**Meaning:** Polling reads the current device state at a set point each frame, while events report each change as it happens. Polling suits held keys and sticks, and events keep quick taps that polling between frames could miss.
**Usage:** "Use events for button presses, the poll misses fast taps when the frame rate dips."
**Related:** input system (input manager), input buffering (buffered input), event-based update (polling vs push), raw input
**Plain:** The game can either keep asking whether a button is down or be told the moment it is pressed.
**Simple:** Checking the window now and then for visitors, versus having a doorbell.

### input buffering (buffered input)
**Meaning:** Keeping a recent button press for a short window and applying it as soon as the action becomes possible. A jump pressed just before landing still happens, which makes controls feel forgiving.
**Usage:** "Buffer the attack for a few frames so combos don't drop."
**Related:** input system (input manager), state machine (FSM, finite state machine), input latency (input lag)
**Plain:** The game remembers a button press that came slightly too early and carries it out at the right moment.
**Simple:** Calling your order a second before the waiter is ready, and they still remember it.

### input latency (input lag)
**Meaning:** The delay from a physical input until its effect appears on screen. It adds up device and OS handling, waiting for the next update, simulation, render queue, vsync and the display itself.
**Usage:** "Dropping one queued frame cut noticeable input lag."
**Related:** frame queue depth, present interval (vsync), pipelined rendering (frame pipelining, one frame behind rendering), frame time (ms per frame)
**Plain:** The time between pressing a button and seeing something happen.
**Simple:** A video call with delay: you speak, and the reaction comes a moment later.

### raw input
**Meaning:** Reading mouse or device data with little operating system processing, such as movement without pointer acceleration. Games use it for camera control so the same hand motion gives a consistent turn.
**Usage:** "Aim feels different on every PC, switch the camera to raw input."
**Related:** input system (input manager), input polling vs events, dead zone, window and event loop
**Plain:** The game takes the mouse movement directly, without the computer's usual speed-up tweaks.
**Simple:** A step counter that records exactly how far you walked, with no rounding up to flatter you.

### dead zone
**Meaning:** A range of stick or trigger values near rest that the engine treats as zero, often rescaling the rest to keep full travel. It hides noise and drift, but too large a zone makes fine aiming feel dull.
**Usage:** "The character creeps forward on a worn pad, increase the dead zone."
**Related:** input system (input manager), input action mapping (action map, bindings), raw input
**Plain:** Tiny movements of a controller stick are ignored, so a slightly loose stick doesn't move your character.
**Simple:** A doorbell that ignores a light brush and rings only when you actually press.

### event (game event)
**Meaning:** A message that something happened in the game, such as a hit, pickup or level load, with the related data. Interested systems react without the sender calling them directly, either immediately or from a queue later in the frame.
**Usage:** "Fire an enemy-died event and let score, audio and quests handle it."
**Related:** event bus (message bus), observer pattern (listeners), deferred event queue (queued events, event queue pattern), message passing (SendMessage)
**Plain:** A notice inside the game saying that something just happened, so other parts can respond.
**Simple:** The school bell rings, and each class knows what to do without being told one by one.

### signal (Godot signal)
**Meaning:** In Godot, a notification a node or object declares and emits, to which other objects connect functions. Children can report upward without knowing their parents, keeping scenes reusable.
**Usage:** "Emit a signal from the button scene and connect it in the menu."
**Related:** observer pattern (listeners), event (game event), delegates (multicast delegates, event delegates), game object (actor, GameObject)
**Plain:** In the Godot game engine, a way for one thing to announce that something happened so others can react.
**Simple:** A kitchen timer dings. It doesn't know who will come, but whoever was waiting for it acts.

### message passing (SendMessage)
**Meaning:** Systems communicating by sending data messages to a receiver or queue instead of calling into each other's internals. It loosens coupling and helps across threads, but flow is harder to trace. Unity's SendMessage calls methods by name.
**Usage:** "Post a message to the audio thread instead of touching its data."
**Related:** deferred commands (command queue), event bus (message bus), inter-module communication, lock-free queue
**Plain:** Parts of the program send each other notes instead of reaching into each other's things.
**Simple:** Leaving a note on a colleague's desk rather than rearranging their papers yourself.

### blackboard (shared data board)
**Meaning:** A shared key-value store where systems write facts, such as a last seen position, and others read them. Behavior trees commonly use one per character or squad to keep decision nodes decoupled from data sources.
**Usage:** "Perception writes the target to the blackboard and the tree reads it."
**Related:** behavior tree runtime, AI perception system (sight and hearing queries), global state
**Plain:** A common notice board where parts of the game post information for others to use.
**Simple:** A fridge door with notes: one person writes "milk is empty", and whoever shops reads it.

### engine error handling (error policy)
**Meaning:** The rules for what the engine does when something fails: assert, log and continue, use a fallback or stop. Programmer mistakes are usually caught loudly in development, while expected failures such as a missing file are handled.
**Usage:** "A missing sound shouldn't crash the game, log it and play nothing."
**Related:** assert (engine assertion, check macro), logging (engine log), missing asset fallback (pink material, error model), crash handler
**Plain:** The agreed way the game reacts when something goes wrong.
**Simple:** A burnt-out bulb means carry on and replace it later. A gas smell means stop everything now.

### assert (engine assertion, check macro)
**Meaning:** A check of a condition that must be true if the code is correct. In development it halts or reports with the location, and many engines compile it out of shipping builds, so it must not contain needed side effects.
**Usage:** "The assert says the handle is stale, so someone kept it after destroy."
**Related:** engine error handling (error policy), debug build, shipping build (retail build, release build), logging (engine log)
**Plain:** A built-in sanity check that stops the program when something that should be impossible happens.
**Simple:** A checklist line "parachute attached": if the answer is no, nobody jumps.

### logging (engine log)
**Meaning:** Writing timestamped messages from engine and game code to a file, console or network, tagged by category and severity. It is often the only trace of a problem on a tester's or player's machine, and heavy logging can cause hitches.
**Usage:** "Send me the log from that run, the warning should be just before the crash."
**Related:** log category (log channel), log verbosity (log level), logging sinks (log capture), crash report (minidump, callstack)
**Plain:** The game keeps a written diary of what it does, which helps find problems later.
**Simple:** A ship's logbook: after trouble, you read back what happened and when.

### log category (log channel)
**Meaning:** A named tag on log messages, such as render, audio or net. Developers can filter, raise or silence each category on its own without changing the rest of the output.
**Usage:** "Enable verbose logging for the net category only."
**Related:** logging (engine log), log verbosity (log level), console variable (cvar), logging sinks (log capture)
**Plain:** A label on each diary line saying which part of the game wrote it, so you can show only what you care about.
**Simple:** Colored folders for bills, school and health, so you open only the one you need.

### log verbosity (log level)
**Meaning:** The severity or detail of a message, such as error, warning, info or verbose, combined with a threshold that decides what gets written. The threshold can differ per category and build configuration.
**Usage:** "Bump that to warning, nobody sees it at verbose."
**Related:** log category (log channel), logging (engine log), engine profiles (build variants)
**Plain:** A setting for how chatty the game's diary is, from serious problems only to every small step.
**Simple:** A phone set to ring for family only, or to buzz for every single app.

### save system (save game)
**Meaning:** The engine code that stores player progress and restores it later. It chooses which state to keep, refers to objects by stable IDs, versions the format so updates don't break old saves, and respects platform storage rules.
**Usage:** "Store the quest IDs in the save, not pointers or array positions."
**Related:** serialization, save corruption protection (atomic save, temp file swap), autosave and checkpoint saving, object identity (instance ID)
**Plain:** The part of the game that remembers your progress so you can continue later.
**Simple:** A bookmark with notes: which page you're on and what you've collected, not a copy of the whole book.

### autosave and checkpoint saving
**Meaning:** Saving progress automatically at intervals or defined points. To avoid a hitch the engine copies a consistent snapshot quickly, then encodes and writes it on a background thread, often rotating several slots.
**Usage:** "Autosave stutters because we serialize the whole world on the main thread."
**Related:** save system (save game), game state snapshot (world state), save corruption protection (atomic save, temp file swap), frame hitch (stutter, spike)
**Plain:** The game saves your progress by itself at certain moments, ideally without you noticing.
**Simple:** A climber clips in at fixed points, so a fall only costs the stretch since the last one.

### save corruption protection (atomic save, temp file swap)
**Meaning:** Writing a new save to a temporary file, flushing it and then replacing the old one in a single rename step. Checksums and a backup copy help if power fails or the game crashes during writing.
**Usage:** "Never overwrite the save in place, write a temp file and swap."
**Related:** save system (save game), CRC and checksum for assets (content hash), autosave and checkpoint saving
**Plain:** The game keeps your old save safe until the new one is completely written.
**Simple:** Keep the old house key until you've checked that the new one opens the door.

### settings persistence (user config)
**Meaning:** Storing player choices such as resolution, volume and key bindings and loading them early at startup. Defaults fill missing values, invalid ones are rejected, and the files stay separate from game saves and shipped configuration.
**Usage:** "If the saved resolution isn't supported, fall back to the default instead of showing a black screen."
**Related:** layered configuration (config hierarchy, INI hierarchy), input action mapping (action map, bindings), scalability settings (quality presets, low to ultra), save system (save game)
**Plain:** The game remembers your options so you don't set them again each time.
**Simple:** A car seat memory that puts the seat back where you like it.

### localization system (string tables)
**Meaning:** Looking up player-facing text, voice and other content by a key and the chosen language. The engine must also handle fonts, longer translations, plural rules, right-to-left scripts and switching tables at run time.
**Usage:** "Don't hardcode that label, add a key to the string table."
**Related:** facial animation system (lip sync), downloadable content packaging (DLC pak), asset overrides (mod overrides)
**Plain:** A way to keep all game text in lists per language, so the game can show it in yours.
**Simple:** Museum signs with numbers: pick the booklet in your language and look up the number.

### cross-platform engine (multiplatform)
**Meaning:** An engine that builds one game for several targets, hiding differences in graphics, files, input and services behind common layers, with per-platform content and code where needed. Each target still needs testing and tuning.
**Usage:** "The engine is cross-platform, but the handheld still needs its own quality profile."
**Related:** platform abstraction layer (PAL), RHI (render hardware interface), build variants (platform variants), on-device testing (target hardware test)
**Plain:** One game project that can be turned into versions for computers, consoles and phones.
**Simple:** One song arranged for piano, choir and brass band: same tune, but each version still needs its own rehearsal.

### middleware
**Meaning:** A third-party library or toolset built into an engine for one job, such as physics, audio, animation or video playback. It saves development time but adds license terms, integration code and upgrade work.
**Usage:** "We use middleware for physics and wrap it so we could swap it later."
**Related:** audio middleware (Wwise, FMOD), engine SDK (software development kit), interface (abstract base class)
**Plain:** A ready-made part from another maker that game builders plug in instead of creating it themselves.
**Simple:** A carmaker buys the radio from a specialist and fits it into the dashboard.

### in-house engine (proprietary engine, custom engine)
**Meaning:** An engine a studio builds and maintains for its own games. The team controls design and features and can tailor it closely, but also carries all tools, platform ports, documentation and onboarding.
**Usage:** "With an in-house engine, if the editor lacks something, that's our ticket."
**Related:** commercial off-the-shelf engine (licensed engine), open-source engine, editor architecture (editor layer)
**Plain:** A company's own game-making software, built by and for its teams.
**Simple:** Sewing your own clothes: they fit exactly, but every repair is also your job.

### commercial off-the-shelf engine (licensed engine)
**Meaning:** A ready-made engine, such as Unity or Unreal, used under its license. It brings editor, renderer and platform support from day one, while the team accepts its design, license terms and upgrade schedule.
**Usage:** "We went with a licensed engine so we could prototype in the first week."
**Related:** in-house engine (proprietary engine, custom engine), open-source engine, engine upgrade (engine version migration), middleware
**Plain:** Game-making software built by another company that you use under its conditions instead of writing your own.
**Simple:** Renting a fully equipped workshop: you start at once, but follow the owner's rules.

### open-source engine
**Meaning:** An engine whose source code is published under a license that permits studying, changing and redistributing it, such as Godot. Teams can fix bugs themselves and are responsible for maintaining any changes of their own.
**Usage:** "It's an open-source engine, so we patched the importer and sent the fix upstream."
**Related:** source build (engine from source), engine fork (modified engine source, engine divergence), commercial off-the-shelf engine (licensed engine)
**Plain:** Game-making software whose inner code anyone may read and change under its license.
**Simple:** A recipe shared openly: you can cook it, tweak it and tell others about your improvement.

### engine upgrade (engine version migration)
**Meaning:** Moving a project to a newer engine version. APIs, asset formats and behavior may change, so teams upgrade on a branch, convert content, merge any engine modifications and retest before switching everyone.
**Usage:** "Don't upgrade the engine right before the milestone, the physics behavior changed."
**Related:** engine versioning, serialization version upgrade (custom version, asset upgrade path), engine fork (modified engine source, engine divergence)
**Plain:** Switching a game to a newer version of the software it's built on, which can break things that need fixing.
**Simple:** Moving to a new phone: most things carry over, but a few apps need setting up again.

### source build (engine from source)
**Meaning:** Compiling the engine yourself from its source code instead of installing prebuilt binaries. It allows engine fixes, debugging and custom targets, but needs long compiles, disk space and a way to share the results with the team.
**Usage:** "To debug inside the renderer you'll need a source build."
**Related:** binary build of the engine (launcher build, installed build), engine fork (modified engine source, engine divergence), distributed compilation (IncrediBuild, FASTBuild, distcc)
**Plain:** Building the game software yourself from its code, so you can look inside and change it.
**Simple:** Buying a furniture kit with all plans, so you can alter the shelves before assembling.

### binary build of the engine (launcher build, installed build)
**Meaning:** A precompiled engine distribution that teams install and build their games on. Setup is quick and everyone has the same binaries, but engine code can't be changed in place.
**Usage:** "The artists use the installed build, only programmers compile from source."
**Related:** source build (engine from source), engine SDK (software development kit), plugin ABI stability
**Plain:** A ready-built copy of the game software that you install and use right away.
**Simple:** Buying assembled furniture: ready today, but you don't redesign it.

### framework vs engine
**Meaning:** A framework is code you call or extend for things such as drawing, input and audio, and you shape the program around it. An engine typically also owns the main loop, scene model, asset pipeline and editor.
**Usage:** "For a small puzzle game a framework is enough, we don't need an editor."
**Related:** game framework (code-first framework), game engine (engine), frame loop (main loop)
**Plain:** One gives you useful building blocks to assemble yourself, the other a fuller workshop where much is already set up.
**Simple:** A box of ingredients versus a meal kit with a set menu, tools and instructions.

### game framework (code-first framework)
**Meaning:** A library for making games mainly in code, offering windowing, drawing, audio and input without a full editor. Developers build their own scene structure and tools on top.
**Usage:** "We prototype in a code-first framework and write our level loader ourselves."
**Related:** framework vs engine, miniaudio (audio library), SDL GPU API (SDL3 GPU, SDL_GPU)
**Plain:** A set of code tools for making games by writing programs, without a visual design program around it.
**Simple:** A good set of hand tools without a furnished workshop.

### engine SDK (software development kit)
**Meaning:** The package of headers, libraries, tools, samples and documentation needed to build games or plugins against an engine. Its public surface and version decide what outside code can rely on.
**Usage:** "The plugin was built with an older SDK, rebuild it against ours."
**Related:** public API surface, plugin ABI stability, binary build of the engine (launcher build, installed build)
**Plain:** The toolbox a developer installs to build things that work with a particular engine. SDK means software development kit.
**Simple:** A model train starter set: track pieces, connectors and instructions that all fit together.

### gameplay code (game logic layer)
**Meaning:** The code for the rules of one particular game, such as abilities, quests and scoring. It sits above engine systems and uses them, and changes far more often, so fast iteration matters there.
**Usage:** "That's gameplay code, it shouldn't live in the engine module."
**Related:** engine and game code separation (game module), gameplay framework (game mode, game state, player controller), script hot reload (live scripting), engine layer violation (upward dependency)
**Plain:** The part of the program that defines how this particular game is played.
**Simple:** A stadium provides pitch and lights, while the rules of football are a separate thing.

### game world (UWorld)
**Meaning:** The runtime container for everything currently simulated: loaded levels, objects, physics and systems. In Unreal it is UWorld. An engine can hold several worlds, such as editor, play session and preview.
**Usage:** "You grabbed the editor's world, not the one that's playing."
**Related:** scene (level, map), ECS world (world), persistent level and sublevels (streaming levels), game object (actor, GameObject)
**Plain:** The container that holds everything that exists in the running game at the moment.
**Simple:** A snow globe holds one whole little scene, and another globe on the shelf is completely separate.

### scene (level, map)
**Meaning:** A saved collection of objects, their settings and references that the engine loads together, such as a level or a menu. Depending on the engine, scenes can be nested, layered or streamed in pieces.
**Usage:** "Put the lighting in its own scene and load it on top."
**Related:** scene manager (level manager), scene transition, prefab, scene serialization format
**Plain:** One place or screen of a game, with everything that belongs in it.
**Simple:** A stage set for one act of a play, with its furniture and lamps already arranged.

### scene manager (level manager)
**Meaning:** The system that loads, activates and unloads scenes. It tracks what persists between them, orders setup and teardown, and reports progress to loading screens.
**Usage:** "Ask the scene manager to load the next map additively, don't do it from the door script."
**Related:** scene (level, map), scene transition, loading screen, level streaming
**Plain:** The part of the game that decides which level is loaded and handles switching between them.
**Simple:** A stage crew that removes one set, brings in the next and keeps the actors' props at hand.

### scene transition
**Meaning:** The change from one scene to another: stopping old systems, keeping persistent objects, unloading unused assets and initializing the new content. Leftover references or callbacks here cause leaks and crashes.
**Usage:** "Memory grows after every transition, something still holds the old level."
**Related:** scene manager (level manager), seamless travel (seamless level transition), loading screen, asset reference counting (asset handle)
**Plain:** The handover from one level to the next, clearing away the old and setting up the new.
**Simple:** Moving out of a hotel room: pack what you keep, leave the rest, then settle into the new one.

### time manager (engine clock)
**Meaning:** The service that supplies time to all systems: real time, game time, delta time and frame count. It applies pause and time scale in one place so systems don't each read the hardware timer differently.
**Usage:** "The menu animation should use unscaled time from the time manager."
**Related:** delta time (deltaTime, dt), timescale (time scaling), high-resolution timer (QPC), pause system
**Plain:** The game's official clock, which can run normally, slow down or stop.
**Simple:** A sports referee's watch that stops for injuries while the wall clock keeps going.

### pause system
**Meaning:** Stopping the simulation while parts such as menus, input, audio and networking keep running. Each system needs to declare whether it follows game time or real time, or timers and animations misbehave.
**Usage:** "The pause menu is frozen because its tween uses scaled time."
**Related:** time manager (engine clock), timescale (time scaling), game state stack (application state stack, screen stack), tween (tweening)
**Plain:** Freezing the action in the game while the menu still works.
**Simple:** Pausing a board game: the pieces stay put, but you can still talk and read the rules.

### hitstop (freeze frames)
**Meaning:** Briefly freezing or slowing chosen animations or game time on impact to give hits weight. It works through the clock or a per-object time scale, and input, camera shake and UI must stay responsive.
**Usage:** "Add a few frames of hitstop on heavy attacks, but only on the two fighters."
**Related:** timescale (time scaling), time manager (engine clock), input buffering (buffered input), animation event (anim notify)
**Plain:** A tiny pause at the moment of a hit, so it feels powerful.
**Simple:** A film holding for an instant as the hammer strikes, so you feel the blow.

### update loop cost (empty update calls)
**Meaning:** The overhead of calling an update function on thousands of objects every frame, even when most do nothing. Dispatch and scattered memory access add up, so engines let objects opt out or update in batches.
**Usage:** "Delete the empty Update methods, we have 5,000 of them being called."
**Related:** update method pattern (per-object Update), event-based update (polling vs push), virtual function call cost (vtable lookup), update frequency scaling (tick interval)
**Plain:** Asking thousands of things every moment whether they have something to do takes time, even when the answer is no.
**Simple:** A teacher calling all 500 names each minute just to hear "nothing".

### event-based update (polling vs push)
**Meaning:** Running logic only when something changes, by having the source notify interested code, instead of checking every frame. It saves work for rare changes, while polling stays simpler for values that change constantly.
**Usage:** "Push the ammo count to the UI when it changes instead of reading it every tick."
**Related:** observer pattern (listeners), event (game event), update loop cost (empty update calls), dirty flag
**Plain:** Acting when you are told something changed, not looking again and again.
**Simple:** Waiting for the washing machine's beep instead of walking over to check every minute.

### update frequency scaling (tick interval)
**Meaning:** Updating objects or systems less often when they are far away, hidden or unimportant, and spreading them across frames. They must use the real elapsed time so behavior stays correct.
**Usage:** "Give distant AI a tick interval of half a second and stagger them."
**Related:** tick groups (tick phases, pre-physics and post-physics tick), animation LOD (update rate optimization), delta time (deltaTime, dt), frame timing budget
**Plain:** Things that matter less right now get checked less often, which saves work.
**Simple:** You water the balcony plants daily but the cactus once in a while.

### object identity (instance ID)
**Meaning:** A value that names one live object during a run, distinct from its name or memory address. Systems can store it and check whether the object still exists. It usually isn't stable across sessions, unlike an asset GUID.
**Usage:** "Keep the instance ID, not the raw pointer, the enemy might be gone by then."
**Related:** generational index (handle versioning), entity handle (typed handle), GUID (globally unique identifier), slot map (handle map)
**Plain:** A number that says exactly which one of many similar things you mean while the game is running.
**Simple:** A queue ticket: two people may share a name, but not a number today.

### two-phase initialization (construct then init)
**Meaning:** Creating an object with a minimal constructor and calling a separate init step later, once its dependencies exist. It lets the engine control order and report failures, at the risk of using half-ready objects.
**Usage:** "Don't look up other systems in the constructor, do it in init."
**Related:** initialization order (init order), lazy initialization, dependency injection (DI), module lifecycle
**Plain:** First the object is made, and only afterward is it connected to everything it needs.
**Simple:** Place all the furniture in the office first, then plug in the cables between the machines.

### lazy initialization
**Meaning:** Creating a subsystem or resource only on first use. Startup gets faster and unused features cost nothing, but the first use can hitch mid-game and threads need safe coordination.
**Usage:** "The first chat message stutters because the font atlas is built lazily."
**Related:** preloading (asset warmup), two-phase initialization (construct then init), frame hitch (stutter, spike), bootstrap
**Plain:** Something is only set up at the moment it's first needed.
**Simple:** Inflating the guest mattress only when a guest arrives, and making them wait while you do.

### static initialization order fiasco
**Meaning:** C++ doesn't guarantee the order in which global objects in different source files are initialized at startup, so one may use another that isn't ready. Engines avoid it with explicit startup sequences or function-local statics.
**Usage:** "It crashes before main because the logger global isn't built yet."
**Related:** initialization order (init order), global state, singleton (singleton pattern), two-phase initialization (construct then init)
**Plain:** Shared things get set up in an unpredictable order at program start, and one may rely on another that doesn't exist yet.
**Simple:** Two roommates move in on unknown days, and one counts on the other's fridge already being there.

### exit code (engine exit code)
**Meaning:** The number the engine process returns when it ends, with zero conventionally meaning success. Build farms, test runners and launchers read it to decide whether a cook, test or game session failed.
**Usage:** "The cook logged errors but returned zero, so CI stayed green."
**Related:** headless build, command-line build tooling (batch mode), smoke test (boot test), graceful shutdown
**Plain:** A number a program hands back when it closes, saying whether things went well.
**Simple:** A thumbs up or down from a courier after a delivery, which the office records.

### single-instance check
**Meaning:** A startup test, often with a named system lock, that detects another running copy of the game. It avoids two processes writing the same saves or logs, and usually brings the existing window forward or exits.
**Usage:** "Skip the single-instance check in dev builds, we test two clients on one PC."
**Related:** bootstrap, save system (save game), launch options (command-line arguments)
**Plain:** The game checks whether it's already open and refuses to start a second copy.
**Simple:** A fitting room with an "occupied" sign: one person at a time.

### launch options (command-line arguments)
**Meaning:** Switches passed when the game starts, such as windowed mode, a map to load, a renderer or a log setting. The engine parses them early and lets them override configuration, which helps testing and troubleshooting.
**Usage:** "Start it with the windowed option if fullscreen gives you a black screen."
**Related:** layered configuration (config hierarchy, INI hierarchy), console variable (cvar), settings persistence (user config), headless build
**Plain:** Extra instructions you give a game when starting it, to change how it runs.
**Simple:** Ordering a coffee "to go" or "without sugar" before it's made.

### build number (build version stamp)
**Meaning:** An identifier embedded in each build that ties it to an exact code revision and content version. Logs, crash reports and bug tickets carry it, and network or save code may check it for compatibility.
**Usage:** "Put the build number on the title screen so testers can quote it."
**Related:** build (game build), crash report (minidump, callstack), symbols and stripping (debug symbols, PDB), content versioning
**Plain:** A number shown by the game that tells developers exactly which version you have.
**Simple:** The batch number on a food package lets the maker trace when and how it was made.

### telemetry (game analytics events)
**Meaning:** Events and measurements the game sends to the studio, such as frame times, crashes, level progress and hardware. Engines batch them in the background, and privacy law and platform rules govern what is collected and when consent is needed.
**Usage:** "Telemetry shows most stutters happen on one map, start there."
**Related:** logging (engine log), crash report (minidump, callstack), percentile frame time (1 percent low), event (game event)
**Plain:** The game reports back information about how it runs and is played, so the makers can improve it.
**Simple:** A shop counts which aisles people visit and where the cart wheels get stuck.

### minimum and recommended specs
**Meaning:** The hardware targets a game commits to. Minimum is the weakest supported setup at reduced quality, recommended gives the intended experience. Engine teams test on both and set budgets and presets accordingly.
**Usage:** "The new lighting doesn't fit minimum spec, it needs a fallback."
**Related:** scalability settings (quality presets, low to ultra), on-device testing (target hardware test), memory budget, frame timing budget
**Plain:** The weakest computer that can run the game, and the one it's really meant for.
**Simple:** A hiking trail sign: sneakers will get you through, but boots are the better choice.

### scalability settings (quality presets, low to ultra)
**Meaning:** Grouped options for resolution, shadows, view distance, effects and so on that fit the game to different hardware. The engine exposes them as presets backed by individual variables, and may pick defaults by detecting the device.
**Usage:** "On the low preset, cut shadow resolution before touching textures."
**Related:** minimum and recommended specs, dynamic resolution scaling, console variable (cvar), benchmark mode (built-in benchmark)
**Plain:** Settings from low to high that trade picture quality for smoother play.
**Simple:** A dishwasher's eco or intensive program changes many things at once with a single choice.

### vertical slice (engine side)
**Meaning:** A small but finished piece of a game, built early to prove that the engine, tools and asset pipeline can produce final quality on the target hardware. For engine teams it exposes missing features, slow workflows and frame budget problems before full production starts.
**Usage:** "The slice showed our streaming can't keep up with the driving speed, so that's the next engine milestone."
**Related:** iteration time (turnaround time), frame timing budget, greyboxing tools (blockout tools)
**Plain:** One short part of the game is made as good as the final product. If the technology underneath struggles there, the team learns it while there is still time to fix it.
**Simple:** Before building fifty identical houses, a builder finishes one completely, with plumbing and paint, to find out what doesn't work.

### technical debt in engines
**Meaning:** Shortcuts in core engine code that save time now but make later changes slower and riskier, such as a hard-coded render path or tangled module dependencies. Because engines are often reused across several games, the cost keeps returning in every project built on that code.
**Usage:** "That global object manager is engine debt, every new platform port trips over it again."
**Related:** engine fork (modified engine source, engine divergence), module boundary, serialization version upgrade (custom version, asset upgrade path)
**Plain:** Quick fixes in the foundation of a game engine that make future work harder. The longer they stay, the more every new game has to work around them.
**Simple:** A house extension wired through an extension cord. It works today, but every later renovation has to deal with that cord first.

### queue (work queue, FIFO)
**Meaning:** A list where engine systems add jobs, events or commands at one end and another system takes them from the other, oldest first. It separates who produces work from who processes it, for example gameplay queuing sound requests that the audio system handles later.
**Usage:** "Don't load the file inside the collision callback, push a request onto the queue and let the loader pick it up."
**Related:** deferred event queue (queued events, event queue pattern), ring buffer (circular buffer memory), lock-free queue, job scheduler
**Plain:** A waiting line for tasks inside the game. One part adds to the back, another takes from the front. FIFO means first in, first out.
**Simple:** Order slips on a rail in a snack bar. The counter clips them on, and the cook always takes the oldest one next.

### cache (computed result cache)
**Meaning:** Stored results of work the engine would otherwise repeat, such as a character's path or an object's world transform. The stored value is reused until something it depends on changes, and then it must be marked invalid and computed again.
**Usage:** "The enemy recalculates its path every frame, cache it and only redo it when the target moves far enough."
**Related:** dirty flag, lookup table (LUT), time slicing (amortized update), cache miss
**Plain:** The game remembers an answer so it doesn't have to work it out again. When the situation changes, the old answer has to be thrown away.
**Simple:** You note your commute time once instead of measuring it daily. If a road closes, the note is wrong until you measure again.

### profile (user profile, platform user)
**Meaning:** The account of the signed-in player, as reported by the console or store, that the engine uses to pick save files, settings and achievements. Engine code has to handle the user signing out, switching or changing controllers while the game runs.
**Usage:** "If the player switches profile on the dashboard, drop back to the title screen and reload their saves."
**Related:** platform services, achievement and trophy interface, application suspend and resume
**Plain:** The game's record of who is playing. It decides whose saved progress and settings get loaded.
**Simple:** A shared family TV app that asks who's watching, so each person continues their own show instead of someone else's.

### window modes (fullscreen, borderless, windowed)
**Meaning:** The ways a PC game can occupy the screen: exclusive fullscreen takes control of the display, borderless draws a window covering the whole desktop, and windowed runs in a normal frame. The choice can affect resolution handling, input latency and how quickly players can switch programs.
**Usage:** "Default to borderless, it makes alt-tab painless for most players."
**Related:** swapchain management (swapchain), PC display/output handling (display output), focus loss (alt-tab handling)
**Plain:** These are the screen settings in a game's menu. The game can take over the whole screen, cover it like a borderless window, or sit in a movable window.
**Simple:** A poster can be glued over the whole wall, hung frameless to cover it, or put in a frame among other pictures.

### focus loss (alt-tab handling)
**Meaning:** The moment the game window stops being the active one, for example when the player alt-tabs or a notification takes over. The engine should release held keys and the captured mouse, and often pauses, mutes or lowers its frame rate.
**Usage:** "The character keeps running after alt-tab because we never clear the key state on focus loss."
**Related:** window and event loop, background throttling (unfocused frame limit), window modes (fullscreen, borderless, windowed)
**Plain:** What the game does when you click over to another program. It should stop thinking your keys are still pressed and give your mouse back.
**Simple:** A piano player who is called away lifts their hands off the keys, so no note keeps sounding while they're gone.

### application suspend and resume
**Meaning:** Handling the platform's request to freeze the game, for instance when a phone takes a call or a console goes to rest mode, and to continue later. The engine saves important state quickly, then on resume repairs what went stale: network connections, audio, timers and sometimes graphics resources.
**Usage:** "After resume the delta time was two hours and every timer fired at once, so clamp it."
**Related:** delta time clamping (max delta time), engine events (lifecycle events), graceful shutdown
**Plain:** The device can put a game to sleep and wake it up later. The game has to notice that time has passed and reconnect what broke in between.
**Simple:** Waking from a long nap, you check the clock and redial the dropped call instead of carrying on mid-sentence.

### controller hot plug (device connect and disconnect)
**Meaning:** Handling gamepads and other input devices that are connected, removed or run out of battery while the game is running. The engine reports the change, assigns a new device to a player and usually pauses and shows a prompt when an active controller disappears.
**Usage:** "Unplugging player two crashes the game, we're still reading from the old device pointer."
**Related:** platform abstraction layer (PAL), engine events (lifecycle events), haptics system (rumble, vibration)
**Plain:** Players can plug in or lose a controller at any time. The game has to notice, cope and tell you what happened.
**Simple:** A board game where someone may leave or sit down mid-round. The others wait, and the newcomer gets the empty seat.

### haptics system (rumble, vibration)
**Meaning:** The engine part that plays vibration effects on controllers and phones in response to game events. It mixes overlapping effects into motor or actuator signals, scales them with user settings and stops them on pause or disconnect.
**Usage:** "The rumble keeps buzzing in the pause menu, the haptics system needs to stop all effects there."
**Related:** audio engine (audio subsystem), platform abstraction layer (PAL), controller hot plug (device connect and disconnect)
**Plain:** The code that makes your controller shake when something happens in the game, such as a crash or a hit.
**Simple:** Like a phone using different buzz patterns for a call and a message, the game uses different shakes for different events.

### achievement and trophy interface
**Meaning:** A single engine API for unlocking achievements or trophies and reporting progress, with a separate implementation for each platform or store behind it. Gameplay code names the award once, and the layer handles platform IDs, offline retries and errors.
**Usage:** "Call unlock on our interface, don't put store-specific calls in the quest code."
**Related:** platform services, platform abstraction layer (PAL), Steamworks SDK (Steam networking), Epic Online Services (EOS)
**Plain:** One common button inside the game's code for "the player earned an award". Behind it, the right message goes to whichever store or console is in use.
**Simple:** A travel plug adapter: your device stays the same, and the adapter fits whatever socket the country has.
