# Porting Strategy

Terms for choosing and executing a port: wrapper, source port or rewrite, and the PC-native decisions it entails.

### emulation wrapper (wrapper port)
**Meaning:** A port that runs the original binary under an emulator on modern hardware. It preserves the binary exactly and pays runtime translation cost.
**Usage:** "The emulation wrapper shipped first to validate the pipeline, then a native port followed."
**Related:** source port, full rewrite, static recompilation, dynamic binary translation

### source port (source-level port)
**Meaning:** A port that moves original source code to the new platform, changing build, libraries and platform seams. Source ports preserve structure but require the original code.
**Usage:** "The source port reused ninety percent of the game logic untouched."
**Related:** emulation wrapper, full rewrite, decompilation project, middleware replacement

### full rewrite (ground-up rewrite)
**Meaning:** Reimplementing the game's logic on new architecture while treating behaviour as a specification. Rewrites trade fidelity risk for maintainability.
**Usage:** "The full rewrite dropped the old engine and rebuilt gameplay on a data-driven core."
**Related:** source port, emulator reimplementation, behavioural specification

### emulator reimplementation (clean-room reimplementation)
**Meaning:** Writing a fresh emulator or port from behavioural research rather than any original code. Clean-room work avoids licensing entanglements.
**Usage:** "Emulator reimplementation documents every hardware quirk it verifies."
**Related:** clean-room, behavioural equivalence testing, full rewrite

### port strategy (porting approach)
**Meaning:** The chosen combination of wrapper, source port and rewrite per subsystem, with migration order. Strategies are mixed in practice, not pure.
**Usage:** "Port strategy wraps the engine but rewrites the save system."
**Related:** source port, emulation wrapper, full rewrite, subsystem replacement

### reimplementation versus recompilation (reimpl-versus-recomp tradeoff)
**Meaning:** The decision between reproducing a binary's behaviour with new code and translating its actual code. Recompilation preserves quirks; reimplementation cleans them.
**Usage:** "Reimplementation versus recompilation: we recomp the audio because its quirks are the rhythm."
**Related:** static recompilation, full rewrite, legacy bug preservation

### native PC port (PC-native build)
**Meaning:** A build designed around PC assumptions: larger memory, variable hardware, keyboard and mouse, standard windowing. Native builds are not console builds with a flag.
**Usage:** "The native PC port dropped the frame lock and embraced variable refresh."
**Related:** console port flags, PC-native architecture decisions, hardware scaling

### PC-native architecture decisions (native design choices)
**Meaning:** Deliberate design calls for PC: windowed display, config files, mod support, scalable graphics. Each decision trades fidelity for platform fit.
**Usage:** "PC-native architecture decisions include resolution independence and controller-optional UI."
**Related:** emulation wrapper, windowing layer, input mapping, save system portability

### windowing layer (window and display abstraction)
**Meaning:** The seam where display mode, resolution, refresh rate and fullscreen behaviour are chosen per platform. PC windowing has many modes consoles never had.
**Usage:** "The windowing layer negotiates fullscreen and borderless modes at launch."
**Related:** platform abstraction layer, display mode enumeration, frame pacing, input focus

### input mapping (control remapping layer)
**Meaning:** Mapping game actions to arbitrary PC devices (keyboard, mouse, gamepad) with remapping. Legacy button identities and mouse acceleration are porting pitfalls.
**Usage:** "Input mapping treats every device as an action source, never a raw button list."
**Related:** input abstraction layer, action mapping, device enumeration, remappable bindings

### input abstraction layer (input seam)
**Meaning:** The interface between game logic and raw device events, hiding keyboard, gamepad and pointer differences. It enables remapping and device hotplug.
**Usage:** "The input abstraction layer swallows hotplug events before gameplay ever sees them."
**Related:** input mapping, device enumeration, platform abstraction layer

### action mapping (intent-based input)
**Meaning:** Binding gameplay actions rather than physical inputs so any device can trigger them. Action mapping is the PC-native replacement for fixed button tables.
**Usage:** "Action mapping lets us support controllers the original never shipped with."
**Related:** input mapping, remappable bindings, input abstraction layer

### device enumeration (device discovery)
**Meaning:** Detecting available input devices, capabilities and hotplug events on the host. Consoles had fixed pads; PCs have arbitrary topologies.
**Usage:** "Device enumeration and hotplug broke the original fixed-pad assumptions."
**Related:** input mapping, input abstraction layer, remappable bindings

### remappable bindings (key rebinding)
**Meaning:** User-customizable input configuration with conflict detection and persistence. Consoles rarely shipped rebinding; PC players expect it.
**Usage:** "Remappable bindings need conflict warnings when two actions share a key."
**Related:** input mapping, configuration persistence, UI localisation

### raw input polling (direct input sampling)
**Meaning:** Reading device state every frame without buffering, matching low-level console input. Buffered input introduces latency the original did not have.
**Usage:** "Raw input polling replaced the queued events to match console latency."
**Related:** input latency, device polling, input mapping

### input latency (input lag budget)
**Meaning:** The end-to-end delay from physical action to visible effect, including buffering and frame pacing. Ports change latency when they change any stage of the chain.
**Usage:** "Input latency regressed when the port added an event queue."
**Related:** raw input polling, frame pacing, buffered input

### buffered input (queued input events)
**Meaning:** Input delivered through a queue with timing, as some console APIs do. Converting to polled input changes feel, not just code.
**Usage:** "Buffered input made combo windows work; the polled rewrite lost them."
**Related:** input latency, raw input polling, input mapping

### filesystem abstraction (file path abstraction)
**Meaning:** The seam isolating save paths, mounts, case rules and separators from game code. Console filesystems are fixed; PCs have user directories and case quirks.
**Usage:** "Filesystem abstraction isolates the save-directory policy from everything else."
**Related:** save system portability, path sanitisation, case sensitivity, platform abstraction layer

### path sanitisation
**Meaning:** Normalising and validating file paths across platform rules: separators, upper and lower case, lengths, forbidden characters. Wrong path handling is a common reason why a ported game silently fails to save.
**Usage:** "Path sanitisation rejects traversal attempts on the PC build."
**Related:** filesystem abstraction, save system portability, security hardening

### case sensitivity handling (case-insensitive path handling)
**Meaning:** Reproducing console case-insensitive file lookups on case-sensitive host filesystems. Mismatched case loads blank textures and audio.
**Usage:** "Case sensitivity handling maps the original asset paths onto a manifest."
**Related:** filesystem abstraction, asset manifest, asset format conversion

### asset manifest (asset index file)
**Meaning:** A generated table of asset names and locations used to resolve lookups portably. Manifests replace console filesystem conventions. In a conversion pipeline the manifest also records each conversion and its target format, so the run can be checked and repeated.
**Usage:** "The asset manifest resolved the renamed asset paths at load time."
**Related:** filesystem abstraction, asset format conversion, asset repacking

### save system portability (save migration layer)
**Meaning:** Making saves portable and migratable across platform layouts and versions. Portable saves require versioning and translation, not paths.
**Usage:** "Save system portability added version tags so old saves still load."
**Related:** save file format conversion, filesystem abstraction, versioned serialisation

### save file format conversion (save migration)
**Meaning:** Translating existing save files to the new platform's format and paths. Conversion preserves player progress across the port.
**Usage:** "Save file format conversion runs once, on first launch of the port."
**Related:** save system portability, versioned serialisation, endian-aware parsers

### versioned serialisation (format versioning)
**Meaning:** Tagging serialised data with its format version so readers can migrate old data. Versioning is required wherever formats change during a port.
**Usage:** "Versioned serialisation lets the port read both the original and converted saves."
**Related:** save file format conversion, endian-aware parsers, migration script

### threading model (thread architecture)
**Meaning:** The choice of how work is spread across host threads: worker pools, job systems, coroutines. Ports often replace console fixed thread counts.
**Usage:** "The threading model moved physics onto a job system after porting."
**Related:** thread pool, job graph, main-thread bottleneck

### main-thread bottleneck (single-threaded hot path)
**Meaning:** Game logic that must run on one thread and dominates frame cost. Ports inherit it and cannot parallelise it away.
**Usage:** "The main-thread bottleneck caps the port at the original's simulation cost."
**Related:** threading model, job graph, frame budget

### job graph (work dependency graph)
**Meaning:** A dataflow graph of tasks with dependencies, executed across worker threads. Replacing console thread assignments with a job graph is a common porting step.
**Usage:** "The job graph parallelised the loading steps the console ran serially."
**Related:** threading model, thread pool, dependency scheduling

### thread pool (worker pool)
**Meaning:** A fixed set of host threads executing queued work items. Pool sizes and priorities differ per platform policy.
**Usage:** "Thread pool sizing reads the CPU topology at startup."
**Related:** threading model, job graph, hardware scaling

### hardware scaling (scalable performance)
**Meaning:** Detecting host capability and scaling threads, resolutions and effects to fit. PC hardware ranges wider than any console.
**Usage:** "Hardware scaling targets the recommended tier from the benchmark pass."
**Related:** PC-native architecture decisions, hardware capability probing, frame budget

### frame budget (frame time target)
**Meaning:** The millisecond allowance per frame the game must fit within, and how ports allocate it. Budgets change when platforms and APIs change.
**Usage:** "Frame budget allocation shifted to GPU-bound after the translation layer landed."
**Related:** frame pacing, main-thread bottleneck, performance regression

### frame pacing (present timing)
**Meaning:** The timing and spacing of frames presented on a display. Uneven intervals can make motion look jerky even at a high average frame rate.
**Usage:** "The port still averaged 60 frames per second, but uneven frame pacing made the camera stutter."
**Related:** presentation path, frame budget, input latency

### memory budget (memory ceiling)
**Meaning:** The addressable and usable memory limits a port must respect, including fragmentation rules. Ported allocators often need reworking for PC patterns.
**Usage:** "Memory budget assumes a unified pool where the original had fixed arenas."
**Related:** memory allocator porting, arena replacement, heap fragmentation

### memory allocator porting (allocator replacement)
**Meaning:** Replacing platform-specific allocators with PC-appropriate ones, or wrapping them. Allocator swaps expose latent assumptions about lifetime and alignment.
**Usage:** "Memory allocator porting wrapped the original pool to keep pointer stability."
**Related:** memory budget, arena replacement, heap fragmentation

### arena replacement (arena allocator swap)
**Meaning:** Substituting fixed-size arena allocations with the host allocator or a new arena manager. Swaps change failure modes and lifetimes.
**Usage:** "Arena replacement failed loudly when a subsystem outgrew its region."
**Related:** memory allocator porting, memory budget, allocation failure

### heap fragmentation (fragmentation handling)
**Meaning:** Managing long-running allocation churn that fragments memory over hours. Console games rarely fragment; PC sessions do.
**Usage:** "Heap fragmentation surfaced only in the hundred-hour soak test."
**Related:** memory allocator porting, memory budget, soak testing

### allocation failure handling (OOM handling port)
**Meaning:** Reproducing or improving behaviour when allocation fails, per platform conventions. Console OOM often meant crash; PC expects graceful failure.
**Usage:** "Allocation failure handling degrades textures instead of crashing on memory-starved hosts."
**Related:** memory budget, error code mapping, graceful degradation

### middleware replacement (third-party library swap)
**Meaning:** Replacing console middleware (audio, physics, analytics) with equivalents or rewrites on the host. Middleware gaps are usually the schedule driver.
**Usage:** "Middleware replacement took longer than the engine port itself."
**Related:** platform abstraction layer, subsystem replacement, license-free alternative

### subsystem replacement (per-system substitution)
**Meaning:** Replacing one subsystem at a time behind a stable interface, rather than swapping the whole stack at once. Staged replacement keeps the game runnable.
**Usage:** "Subsystem replacement keeps the audio boundary frozen while we swap the engine."
**Related:** middleware replacement, platform abstraction layer, port strategy

### portability seam (portable interface boundary)
**Meaning:** A deliberate interface that isolates platform-specific behaviour so most code compiles anywhere. Seams are where porting effort concentrates.
**Usage:** "Portability seams made the second target a backend exercise, not a fork."
**Related:** platform abstraction layer, backend replacement, port strategy

### backend replacement (backend swap)
**Meaning:** Implementing another backend for an existing seam: another renderer, audio system or platform layer. Backends are independent of game logic.
**Usage:** "Backend replacement proved the seam when it ran on the second target."
**Related:** portability seam, platform abstraction layer, middleware replacement

### behavioral specification (behaviour contract)
**Meaning:** Treating the original game's observable behaviour as the specification the port must satisfy. Specs come from testing, not from docs that never existed.
**Usage:** "The behavioral specification says: same frame, same input, same result."
**Related:** behavioural equivalence testing, legacy bug preservation, accuracy budget

### fidelity preservation (original-look fidelity)
**Meaning:** Reproducing the original's look, feel and timing rather than modernising them. Fidelity is a decision, not a default.
**Usage:** "Fidelity preservation kept the original banding because it was the look."
**Related:** accuracy budget, precision matching, visual parity

### quality-of-life changes (modernisation additions)
**Meaning:** Deliberate improvements (rebinding, widescreen, higher resolutions) layered over faithful behaviour. QoL changes are scoped and reviewable.
**Usage:** "Quality-of-life changes were approved separately from the fidelity work."
**Related:** feature parity matrix, fidelity preservation, PC-native architecture decisions

### feature parity matrix (parity checklist)
**Meaning:** A matrix tracking which features, resolutions, modes and devices each target supports. The matrix exposes gaps before players do.
**Usage:** "The feature parity matrix shows the missing split-screen on the new target."
**Related:** feature parity audit, platform capability comparison, quality-of-life changes

### feature parity audit (parity verification)
**Meaning:** Systematic checking that every feature present in the original exists in the port. Audits walk menus, modes and edge cases deliberately.
**Usage:** "The feature parity audit caught three missing debug features."
**Related:** feature parity matrix, regression against the original build, crash parity

### legacy bug preservation (bug-for-bug compatibility)
**Meaning:** Deliberately reproducing original bugs because gameplay, speedruns or mod compatibility depend on them. Bugs are features when players route around them.
**Usage:** "Legacy bug preservation: the overflow bug at frame zero is how the trick works."
**Related:** behavioural specification, fidelity preservation, speedrun compatibility

### exploit compatibility (trick preservation)
**Meaning:** Preserving techniques players built on original quirks, including physics exploits. Ports that fix bugs can break established play.
**Usage:** "Exploit compatibility requires the exact original collision behaviour."
**Related:** legacy bug preservation, behavioural equivalence testing, speedrun compatibility

### bug inventory (known-quirks list)
**Meaning:** A maintained list of original bugs, their impact, and whether the port preserves or fixes them. The inventory guides every fidelity decision.
**Usage:** "The bug inventory marks this one as preserve, that one as fix."
**Related:** legacy bug preservation, accuracy budget, feature parity matrix

### fidelity versus improvement (fix-or-preserve decision)
**Meaning:** The standing tradeoff between reproducing original behaviour and shipping the corrected version. Decisions are per-bug, documented, and player-consulted.
**Usage:** "Fidelity versus improvement lands on preserve for physics, fix for menus."
**Related:** legacy bug preservation, bug inventory, quality-of-life changes

### mod compatibility surface (modding hooks)
**Meaning:** Keeping data formats and interfaces stable enough that community mods and tools can work. Ports often preserve formats to inherit mod ecosystems.
**Usage:** "Mod compatibility surface keeps the original file formats readable."
**Related:** asset format conversion, save system portability, port strategy

### speedrun compatibility (speedrun parity)
**Meaning:** Preserving exact timing, RNG and physics that speedruns measure and optimise. Any drift invalidates established routes.
**Usage:** "Speedrun compatibility was the reason we kept the original RNG."
**Related:** legacy bug preservation, deterministic replay, RNG seed mapping

### platform compliance port (certification porting)
**Meaning:** Meeting the host platform's requirements (achievement, overlay, suspend, controller) that consoles enforce. Compliance work is mandatory, not optional.
**Usage:** "Platform compliance port blocked launch on the suspend requirement."
**Related:** certification requirements, platform abstraction layer, feature parity audit

### suspension and resume (suspend-resume handling)
**Meaning:** Supporting OS-driven suspend and resume of the process, restoring state cleanly. Consoles rarely suspended; desktop OSes do constantly.
**Usage:** "Suspension and resume restores the audio clock and the input state after resume."
**Related:** platform compliance port, state restoration, windowing layer

### controller hotplug (device hotplug handling)
**Meaning:** Handling controllers and devices connecting and disconnecting mid-play. Consoles had fixed devices; PCs do not.
**Usage:** "Controller hotplug rebinds inputs without restarting the game."
**Related:** device enumeration, input mapping, platform compliance port

### resolution independence (resolution scaling)
**Meaning:** Rendering at arbitrary resolutions with correct aspect, scaling and UI. Consoles had fixed output; PCs span everything.
**Usage:** "Resolution independence covers everything from ultrawide to integrated laptops."
**Related:** windowing layer, UI scaling, PC-native architecture decisions

### display mode enumeration (fullscreen mode discovery)
**Meaning:** Enumerating display modes, refresh rates and HDR capabilities to choose presentation. Ports must probe rather than assume.
**Usage:** "Display mode enumeration prefers the monitor's native mode at native refresh."
**Related:** windowing layer, frame pacing, hardware capability probing

### window management (window lifecycle handling)
**Meaning:** Managing window creation, focus loss, resizing and closing on the host. Focus loss and resize are PC-only failure modes.
**Usage:** "Window management survives focus loss without losing input state."
**Related:** windowing layer, focus loss, suspend-resume handling

### focus loss handling (focus steal response)
**Meaning:** Responding to the window losing input focus: pause, mute, release devices. Focus loss has no console equivalent.
**Usage:** "Focus loss handling pauses the simulation and releases the keyboard grab."
**Related:** window management, suspend-resume handling, input abstraction layer

### window resize handling (dynamic resize)
**Meaning:** Handling runtime window resize without crashes or stale buffers. Consoles never resized; PCs do it constantly.
**Usage:** "Window resize handling reallocates render targets on the size event."
**Related:** window management, framebuffer format mapping, display mode enumeration

### filesystem permissions port (file access port)
**Meaning:** Dealing with host file permission models, read-only installs, and user data directories. Consoles owned the disk; PCs share it.
**Usage:** "Filesystem permissions port moves saves into the user data directory."
**Related:** filesystem abstraction, save system portability, path sanitisation

### read-only install handling (read-only game directory)
**Meaning:** Supporting installs where the game directory is read-only and user data goes elsewhere. Ports must not write to their own directory.
**Usage:** "Read-only install handling routes all writes to the user data path."
**Related:** filesystem permissions port, save system portability

### registry and config port (configuration storage port)
**Meaning:** Moving settings from console storage to host-appropriate config storage. Formats and scopes change with the move.
**Usage:** "Registry and config port converts console settings into a portable config file."
**Related:** configuration persistence, filesystem abstraction

### configuration persistence (settings storage)
**Meaning:** Storing user settings across sessions in a portable, versioned format. Settings persist where platform storage differs.
**Usage:** "Configuration persistence versioned its file when the format changed."
**Related:** configuration storage port, versioned serialisation, save system portability

### platform integration services (platform service glue)
**Meaning:** Achievements, overlays, cloud saves, controller support: the platform services a native build must integrate. Each service has host-specific rules.
**Usage:** "Platform integration services were the last milestone before ship."
**Related:** platform compliance port, platform abstraction layer

### achievement mapping (trophy and achievement translation)
**Meaning:** Mapping original achievement definitions onto host achievement systems. IDs, descriptions and triggers do not carry over automatically.
**Usage:** "Achievement mapping rewrote every trigger condition for the new service."
**Related:** platform integration services, feature parity audit

### cloud save bridge (save sync integration)
**Meaning:** Integrating saves with host cloud-sync services while keeping local-first behaviour. Sync conflicts need resolution rules.
**Usage:** "Cloud save bridge resolves conflicts by timestamp with a local backup."
**Related:** save system portability, platform integration services

### launcher integration (bootstrap integration)
**Meaning:** Startup behaviour (arguments, launch options, mod loaders) expected on the host. Launchers pass state the console never had.
**Usage:** "Launcher integration accepts command-line overrides for resolution and mods."
**Related:** launcher args, platform integration services

### launcher args (command-line options)
**Meaning:** Parsing launch-time arguments for config overrides and diagnostics. Ports expose options consoles never allowed.
**Usage:** "Launcher args override the resolution and disable the intro video."
**Related:** launcher integration, configuration persistence

### mod loader support (mod-loading interface)
**Meaning:** Supporting community content loading through stable interfaces and documented formats. Mod support is a PC-native feature that shapes port decisions.
**Usage:** "Mod loader support keeps the original archive format untouched."
**Related:** mod compatibility surface, asset manifest, asset format conversion

### debug tooling port (developer tools preservation)
**Meaning:** Porting debug menus, dev builds and diagnostics the console team used. Debug tooling preserves the original's dev muscle memory.
**Usage:** "Debug tooling port brings back the overlay the console build had."
**Related:** feature parity audit, debug symbol remnants, platform integration services

### crash reporting port (crash diagnostics integration)
**Meaning:** Adapting crash reporting to host crash symbols, minidumps and telemetry. Symbol formats differ per platform.
**Usage:** "Crash reporting port generates host-compatible symbol files per release."
**Related:** crash parity, platform integration services, release symbol workflow

### release symbol workflow (symbol archival)
**Meaning:** Preserving release symbols alongside shipped builds so crash reports map to code. Ports need their own symbol discipline.
**Usage:** "Release symbol workflow archives every shipped binary's symbols."
**Related:** release symbols, crash parity, crash reporting port
