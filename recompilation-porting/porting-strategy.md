# Porting Strategy

Terms for choosing and executing a port: wrapper, source port or rewrite, and the PC-native decisions it entails.

### emulation wrapper (wrapper port)
**Meaning:** A port that runs the original binary under an emulator on modern hardware. It preserves the binary exactly and pays runtime translation cost.
**Usage:** "The emulation wrapper shipped first to validate the pipeline, then a native port followed."
**Related:** source port, full rewrite, static recompilation, dynamic binary translation
**Plain:** A port that runs the original, unchanged program inside an emulator (software that imitates the old hardware) on modern machines. It keeps the program exact but costs speed for translating as it runs.
**Simple:** An old arcade game plays on your laptop inside a pretend arcade cabinet, exactly the same, just making the laptop work harder.

### source port (source-level port)
**Meaning:** A port that moves original source code to the new platform, changing build, libraries and platform seams. Source ports preserve structure but require the original code.
**Usage:** "The source port reused ninety percent of the game logic untouched."
**Related:** emulation wrapper, full rewrite, decompilation project, middleware replacement
**Plain:** A port that moves the game's original written code to a new platform, changing how it's built, the helper code it uses, and the platform-specific parts. It needs the original code.
**Simple:** Moving house with your own furniture: you keep every piece, but swap plugs and lamps to fit the new home.

### full rewrite (ground-up rewrite)
**Meaning:** Reimplementing the game's logic on new architecture while treating behaviour as a specification. Rewrites trade fidelity risk for maintainability.
**Usage:** "The full rewrite dropped the old engine and rebuilt gameplay on a data-driven core."
**Related:** source port, emulator reimplementation, behavioural specification
**Plain:** A new version of the game's logic is written from scratch on a new design, using the original's behaviour as the guide. It risks small differences but is easier to maintain.
**Simple:** Rebuilding an old treehouse with new wood, matching every room and ladder so kids can't tell, but sturdier.

### emulator reimplementation (clean-room reimplementation)
**Meaning:** Writing a fresh emulator or port from behavioural research rather than any original code. Clean-room work avoids licensing entanglements.
**Usage:** "Emulator reimplementation documents every hardware quirk it verifies."
**Related:** clean-room, behavioural equivalence testing, full rewrite
**Plain:** A new emulator or port written only from studying how the hardware or game behaves, never from its original code. This avoids licensing problems.
**Simple:** A chef tastes a famous sauce and recreates it at home without ever seeing the secret recipe.

### port strategy (porting approach)
**Meaning:** The chosen combination of wrapper, source port and rewrite per subsystem, with migration order. Strategies are mixed in practice, not pure.
**Usage:** "Port strategy wraps the engine but rewrites the save system."
**Related:** source port, emulation wrapper, full rewrite, subsystem replacement
**Plain:** The plan for how each part of a game gets ported, choosing between wrapping, moving the code, or rewriting, plus the order. Real plans usually mix these.
**Simple:** Moving house: you keep the sofa, repaint the kitchen, and build a new shed, deciding the order room by room.

### reimplementation versus recompilation (reimpl-versus-recomp tradeoff)
**Meaning:** The decision between reproducing a binary's behaviour with new code and translating its actual code. Recompilation preserves quirks; reimplementation cleans them.
**Usage:** "Reimplementation versus recompilation: we recomp the audio because its quirks are the rhythm."
**Related:** static recompilation, full rewrite, legacy bug preservation
**Plain:** The choice between writing new code that behaves like the old program, or translating its actual code. Translating keeps its oddities; rewriting removes them.
**Simple:** Retyping a song from the sheet music, cleaning wrong notes, versus recording the original vinyl, crackles and all.

### native PC port (PC-native build)
**Meaning:** A build designed around PC assumptions: larger memory, variable hardware, keyboard and mouse, standard windowing. Native builds are not console builds with a flag.
**Usage:** "The native PC port dropped the frame lock and embraced variable refresh."
**Related:** console port flags, PC-native architecture decisions, hardware scaling
**Plain:** A build of a game designed for computers: more memory, varied hardware, keyboard and mouse, and normal windows. It is more than a console build with one switch flipped.
**Simple:** A game built for computers lets you resize its window, use a mouse, and choose graphics to suit your machine.

### PC-native architecture decisions (native design choices)
**Meaning:** Deliberate design calls for PC: windowed display, config files, mod support, scalable graphics. Each decision trades fidelity for platform fit.
**Usage:** "PC-native architecture decisions include resolution independence and controller-optional UI."
**Related:** emulation wrapper, windowing layer, input mapping, save system portability
**Plain:** Deliberate design choices when making a game for computers: windowed play, settings files, mod support and adjustable graphics. Each choice trades some faithfulness to the original for a better fit.
**Simple:** A remade console game adds a window you can drag, a settings file, and a slider to lower graphics.

### windowing layer (window and display abstraction)
**Meaning:** The seam where display mode, resolution, refresh rate and fullscreen behaviour are chosen per platform. PC windowing has many modes consoles never had.
**Usage:** "The windowing layer negotiates fullscreen and borderless modes at launch."
**Related:** platform abstraction layer, display mode enumeration, frame pacing, input focus
**Plain:** The part of a game that decides, per platform, the screen mode, resolution, refresh speed and fullscreen behaviour. Computers offer many window modes consoles never had.
**Simple:** When a game starts, it asks: full screen, borderless window, or a small window? Then it picks the screen size.

### input mapping (control remapping layer)
**Meaning:** Mapping game actions to arbitrary PC devices (keyboard, mouse, gamepad) with remapping. Legacy button identities and mouse acceleration are porting pitfalls.
**Usage:** "Input mapping treats every device as an action source, never a raw button list."
**Related:** input abstraction layer, action mapping, device enumeration, remappable bindings
**Plain:** Game actions are linked to any keyboard, mouse or gamepad, and players can change those links. Old fixed button names and mouse speed-up behaviour often cause problems.
**Simple:** In settings, you change Jump from the spacebar to a mouse button, and the game follows.

### input abstraction layer (input seam)
**Meaning:** The interface between game logic and raw device events, hiding keyboard, gamepad and pointer differences. It enables remapping and device hotplug.
**Usage:** "The input abstraction layer swallows hotplug events before gameplay ever sees them."
**Related:** input mapping, device enumeration, platform abstraction layer
**Plain:** A layer between the game's logic and the raw signals from devices, hiding differences between keyboard, gamepad and pointer. This allows remapping and plugging in devices mid-game.
**Simple:** The game only hears "jump", whether you tapped space, pressed A on a gamepad, or clicked.

### action mapping (intent-based input)
**Meaning:** Binding gameplay actions rather than physical inputs so any device can trigger them. Action mapping is the PC-native replacement for fixed button tables.
**Usage:** "Action mapping lets us support controllers the original never shipped with."
**Related:** input mapping, remappable bindings, input abstraction layer
**Plain:** Controls are tied to game actions instead of specific buttons, so any device can trigger them. On computers this replaces the fixed button lists consoles used.
**Simple:** "Open map" works whether you press M on the keyboard or Select on a gamepad.

### device enumeration (device discovery)
**Meaning:** Detecting available input devices, capabilities and hotplug events on the host. Consoles had fixed pads; PCs have arbitrary topologies.
**Usage:** "Device enumeration and hotplug broke the original fixed-pad assumptions."
**Related:** input mapping, input abstraction layer, remappable bindings
**Plain:** A game finds which input devices are connected, what they can do, and when they're plugged in or out. Consoles had set controllers; computers can have anything.
**Simple:** You plug in a gamepad mid-level and the game notices, showing a little controller icon.

### remappable bindings (key rebinding)
**Meaning:** User-customizable input configuration with conflict detection and persistence. Consoles rarely shipped rebinding; PC players expect it.
**Usage:** "Remappable bindings need conflict warnings when two actions share a key."
**Related:** input mapping, configuration persistence, UI localisation
**Plain:** Players can change which key does which action, the game warns when two actions share a key, and the choices are saved. Computer players expect this.
**Simple:** You set Reload to R, but R already means Run, so the game warns you before saving.

### raw input polling (direct input sampling)
**Meaning:** Reading device state every frame without buffering, matching low-level console input. Buffered input introduces latency the original did not have.
**Usage:** "Raw input polling replaced the queued events to match console latency."
**Related:** input latency, device polling, input mapping
**Plain:** A game reads each device's current state once per frame, without queuing events, as old consoles did. A queue would add delay the original did not have.
**Simple:** Many times a second, the game glances at the controller: button down or up? With no waiting line, your press is seen right away.

### input latency (input lag budget)
**Meaning:** The end-to-end delay from physical action to visible effect, including buffering and frame pacing. Ports change latency when they change any stage of the chain.
**Usage:** "Input latency regressed when the port added an event queue."
**Related:** raw input polling, frame pacing, buffered input
**Plain:** The total delay from pressing a button to seeing the result, including queues and frame timing. Changing any step on the way changes the delay.
**Simple:** You press jump, but your character leaves the ground a moment later. That gap is what players feel.

### buffered input (queued input events)
**Meaning:** Input delivered through a queue with timing, as some console APIs do. Converting to polled input changes feel, not just code.
**Usage:** "Buffered input made combo windows work; the polled rewrite lost them."
**Related:** input latency, raw input polling, input mapping
**Plain:** Inputs arrive in a queue with the time each happened, as some consoles provided. Switching to checking the controller once per frame changes how the game feels.
**Simple:** A fighting game notes when each button was pressed, so a fast three-button combo still counts.

### filesystem abstraction (file path abstraction)
**Meaning:** The seam isolating save paths, mounts, case rules and separators from game code. Console filesystems are fixed; PCs have user directories and case quirks.
**Usage:** "Filesystem abstraction isolates the save-directory policy from everything else."
**Related:** save system portability, path sanitisation, case sensitivity, platform abstraction layer
**Plain:** A layer that keeps save locations, drives, letter-case rules and folder separators away from game code. Console storage is fixed; computers have user folders and naming quirks.
**Simple:** The game simply says "save my progress", and a helper decides which folder that is on each computer.

### path sanitisation
**Meaning:** Normalising and validating file paths across platform rules: separators, upper and lower case, lengths, forbidden characters. Wrong path handling is a common reason why a ported game silently fails to save.
**Usage:** "Path sanitisation rejects traversal attempts on the PC build."
**Related:** filesystem abstraction, save system portability, security hardening
**Plain:** File paths are cleaned and checked against each platform's rules: separators, upper and lower case, length and banned characters. Wrong handling often makes a ported game quietly fail to save.
**Simple:** A save named "Level:1?" gets rejected on one computer because of the colon, so the game tidies the name first.

### case sensitivity handling (case-insensitive path handling)
**Meaning:** Reproducing console case-insensitive file lookups on case-sensitive host filesystems. Mismatched case loads blank textures and audio.
**Usage:** "Case sensitivity handling maps the original asset paths onto a manifest."
**Related:** filesystem abstraction, asset manifest, asset format conversion
**Plain:** Old consoles found files no matter how letters were capitalised. On computers where capitals matter, a port recreates that, otherwise mismatched names load blank textures and silent sounds.
**Simple:** The game asks for "Grass.png" but the file is "grass.png", and a field shows up blank until names are matched.

### asset manifest (asset index file)
**Meaning:** A generated table of asset names and locations used to resolve lookups portably. Manifests replace console filesystem conventions. In a conversion pipeline the manifest also records each conversion and its target format, so the run can be checked and repeated.
**Usage:** "The asset manifest resolved the renamed asset paths at load time."
**Related:** filesystem abstraction, asset format conversion, asset repacking
**Plain:** A generated list of every game file's name and location, used to find files the same way on any platform. During conversion it also records each file's conversion and target format.
**Simple:** Like a library catalog: ask for "forest music", and it points to exactly which shelf and box holds it.

### save system portability (save migration layer)
**Meaning:** Making saves portable and migratable across platform layouts and versions. Portable saves require versioning and translation, not paths.
**Usage:** "Save system portability added version tags so old saves still load."
**Related:** save file format conversion, filesystem abstraction, versioned serialisation
**Plain:** Save files are made to work across platforms and game versions. That needs version labels and conversion steps, not just new file locations.
**Simple:** Your old save from the original release still loads in the new version, picking up where you left off.

### save file format conversion (save migration)
**Meaning:** Translating existing save files to the new platform's format and paths. Conversion preserves player progress across the port.
**Usage:** "Save file format conversion runs once, on first launch of the port."
**Related:** save system portability, versioned serialisation, endian-aware parsers
**Plain:** Existing save files are converted to the new platform's format and locations, so players keep their progress after a port.
**Simple:** You launch the new release and your old save, with all fifty hours of progress, is waiting for you.

### versioned serialisation (format versioning)
**Meaning:** Tagging serialised data with its format version so readers can migrate old data. Versioning is required wherever formats change during a port.
**Usage:** "Versioned serialisation lets the port read both the original and converted saves."
**Related:** save file format conversion, endian-aware parsers, migration script
**Plain:** Stored data is labelled with which format version it uses, so newer code can recognise and upgrade old data. Needed whenever formats change during a port.
**Simple:** A recipe card says "version 2", so the cook knows it uses cups, not grams, and converts as needed.

### threading model (thread architecture)
**Meaning:** The choice of how work is spread across host threads: worker pools, job systems, coroutines. Ports often replace console fixed thread counts.
**Usage:** "The threading model moved physics onto a job system after porting."
**Related:** thread pool, job graph, main-thread bottleneck
**Plain:** The plan for how a game splits work across a computer's parallel workers, using pools of helpers, task systems or pausable routines. Ports often replace a console's fixed number of workers.
**Simple:** Instead of one cook doing everything, a kitchen splits chopping, frying and plating among several cooks.

### main-thread bottleneck (single-threaded hot path)
**Meaning:** Game logic that must run on one thread and dominates frame cost. Ports inherit it and cannot parallelise it away.
**Usage:** "The main-thread bottleneck caps the port at the original's simulation cost."
**Related:** threading model, job graph, frame budget
**Plain:** Game logic that must run in one line of work and takes most of each frame's time. Ports inherit it and can't spread it across helpers.
**Simple:** Ten cashiers are open, but one manager must sign every receipt, so the line moves at the manager's pace.

### job graph (work dependency graph)
**Meaning:** A dataflow graph of tasks with dependencies, executed across worker threads. Replacing console thread assignments with a job graph is a common porting step.
**Usage:** "The job graph parallelised the loading steps the console ran serially."
**Related:** threading model, thread pool, dependency scheduling
**Plain:** A map of tasks and which ones must finish first, run across many helper workers. Replacing a console's fixed worker assignments with one is a common porting step.
**Simple:** Bake the cake and whip the cream at once, but frost only after both are done.

### thread pool (worker pool)
**Meaning:** A fixed set of host threads executing queued work items. Pool sizes and priorities differ per platform policy.
**Usage:** "Thread pool sizing reads the CPU topology at startup."
**Related:** threading model, job graph, hardware scaling
**Plain:** A set number of workers that take jobs from a shared queue. How many workers and which jobs go first differ per platform.
**Simple:** Four delivery drivers take the next package from a pile whenever they return to the depot.

### hardware scaling (scalable performance)
**Meaning:** Detecting host capability and scaling threads, resolutions and effects to fit. PC hardware ranges wider than any console.
**Usage:** "Hardware scaling targets the recommended tier from the benchmark pass."
**Related:** PC-native architecture decisions, hardware capability probing, frame budget
**Plain:** A game checks how strong the machine is and adjusts helpers, resolution and effects to fit. Computers vary far more than any console.
**Simple:** On a powerful PC the game shows rain and shadows; on an old laptop it switches to fewer raindrops.

### frame budget (frame time target)
**Meaning:** The millisecond allowance per frame the game must fit within, and how ports allocate it. Budgets change when platforms and APIs change.
**Usage:** "Frame budget allocation shifted to GPU-bound after the translation layer landed."
**Related:** frame pacing, main-thread bottleneck, performance regression
**Plain:** The time allowed to finish each frame, measured in milliseconds, and how a port divides it among tasks. The allowance shifts when platforms or graphics systems change.
**Simple:** A game must finish drawing each picture before the next one is due. If drawing runs long, the motion stutters.

### frame pacing (present timing)
**Meaning:** The timing and spacing of frames presented on a display. Uneven intervals can make motion look jerky even at a high average frame rate.
**Usage:** "The port still averaged 60 frames per second, but uneven frame pacing made the camera stutter."
**Related:** presentation path, frame budget, input latency
**Plain:** Frame pacing describes how evenly an animation’s pictures appear on screen. Two games can show the same number of pictures each second and still feel different.
**Simple:** One game spaces 60 pictures evenly across a second. Another shows 60 in bursts with gaps. The second game looks jerky.

### memory budget (memory ceiling)
**Meaning:** The addressable and usable memory limits a port must respect, including fragmentation rules. Ported allocators often need reworking for PC patterns.
**Usage:** "Memory budget assumes a unified pool where the original had fixed arenas."
**Related:** memory allocator porting, arena replacement, heap fragmentation
**Plain:** The limits on memory a port can reach and use, including how scattered free space must be handled. Memory managers from the original often need reworking for computers.
**Simple:** A suitcase has a weight limit: pack a big coat and you have less room for everything else.

### memory allocator porting (allocator replacement)
**Meaning:** Replacing platform-specific allocators with PC-appropriate ones, or wrapping them. Allocator swaps expose latent assumptions about lifetime and alignment.
**Usage:** "Memory allocator porting wrapped the original pool to keep pointer stability."
**Related:** memory budget, arena replacement, heap fragmentation
**Plain:** A console's special memory-handout code is replaced with one suited to computers, or wrapped. The swap reveals hidden assumptions about how long memory lives and how it's lined up.
**Simple:** A new parking lot hands out spaces differently, and suddenly a truck that assumed space 12 has nowhere to park.

### arena replacement (arena allocator swap)
**Meaning:** Substituting fixed-size arena allocations with the host allocator or a new arena manager. Swaps change failure modes and lifetimes.
**Usage:** "Arena replacement failed loudly when a subsystem outgrew its region."
**Related:** memory allocator porting, memory budget, allocation failure
**Plain:** Fixed-size memory regions from the original are replaced with the computer's normal memory handling or a new region manager. This changes how failures happen and how long memory lives.
**Simple:** Each kid had a fixed drawer; now they share a big closet, so overflowing a drawer behaves differently.

### heap fragmentation (fragmentation handling)
**Meaning:** Managing long-running allocation churn that fragments memory over hours. Console games rarely fragment; PC sessions do.
**Usage:** "Heap fragmentation surfaced only in the hundred-hour soak test."
**Related:** memory allocator porting, memory budget, soak testing
**Plain:** Memory gets broken into scattered small gaps when it's reserved and freed repeatedly over hours. Consoles rarely hit this; long computer sessions do, and ports must manage it.
**Simple:** After hours of parking and leaving, a lot has many single gaps but no spot big enough for a bus.

### allocation failure handling (OOM handling port)
**Meaning:** Reproducing or improving behaviour when allocation fails, per platform conventions. Console OOM often meant crash; PC expects graceful failure.
**Usage:** "Allocation failure handling degrades textures instead of crashing on memory-starved hosts."
**Related:** memory budget, error code mapping, graceful degradation
**Plain:** Deciding what happens when the game can't get more memory, following each platform's habits. Consoles often just crashed; computers are expected to fail gently.
**Simple:** When memory runs low, the game shows blurrier walls instead of crashing back to the desktop.

### middleware replacement (third-party library swap)
**Meaning:** Replacing console middleware (audio, physics, analytics) with equivalents or rewrites on the host. Middleware gaps are usually the schedule driver.
**Usage:** "Middleware replacement took longer than the engine port itself."
**Related:** platform abstraction layer, subsystem replacement, license-free alternative
**Plain:** Outside ready-made parts used on consoles, like sound, physics or usage tracking, are replaced with versions or rewrites that work on the new machine. These gaps often set the schedule.
**Simple:** A game's borrowed physics kit only works on the old console, so the team must find or build a new one.

### subsystem replacement (per-system substitution)
**Meaning:** Replacing one subsystem at a time behind a stable interface, rather than swapping the whole stack at once. Staged replacement keeps the game runnable.
**Usage:** "Subsystem replacement keeps the audio boundary frozen while we swap the engine."
**Related:** middleware replacement, platform abstraction layer, port strategy
**Plain:** One part of the game is replaced at a time behind an unchanged connection point, instead of everything at once. The game keeps working between steps.
**Simple:** Renovating one room at a time, so the family can keep living in the house throughout.

### portability seam (portable interface boundary)
**Meaning:** A deliberate interface that isolates platform-specific behaviour so most code compiles anywhere. Seams are where porting effort concentrates.
**Usage:** "Portability seams made the second target a backend exercise, not a fork."
**Related:** platform abstraction layer, backend replacement, port strategy
**Plain:** A planned dividing line that keeps platform-specific code in one place, so most code builds anywhere. Porting work gathers at these lines.
**Simple:** A lamp plugs into a socket; to move countries you only swap the plug, not rewire the lamp.

### backend replacement (backend swap)
**Meaning:** Implementing another backend for an existing seam: another renderer, audio system or platform layer. Backends are independent of game logic.
**Usage:** "Backend replacement proved the seam when it ran on the second target."
**Related:** portability seam, platform abstraction layer, middleware replacement
**Plain:** Another version of one platform-specific part, such as drawing, sound or system code, is written behind an existing dividing line. The game's own logic stays unaware of the swap.
**Simple:** Swap a car's engine for an electric motor, and the steering wheel and pedals still work the same.

### behavioral specification (behaviour contract)
**Meaning:** Treating the original game's observable behaviour as the specification the port must satisfy. Specs come from testing, not from docs that never existed.
**Usage:** "The behavioral specification says: same frame, same input, same result."
**Related:** behavioural equivalence testing, legacy bug preservation, accuracy budget
**Plain:** The original game's visible behaviour becomes the rulebook the port must match. The rules come from testing the original, since written documents often never existed.
**Simple:** Press jump on frame ten in the old game, the hero lands on the ledge; the remake must do the same.

### fidelity preservation (original-look fidelity)
**Meaning:** Reproducing the original's look, feel and timing rather than modernising them. Fidelity is a decision, not a default.
**Usage:** "Fidelity preservation kept the original banding because it was the look."
**Related:** accuracy budget, precision matching, visual parity
**Plain:** A port keeps the original's look, feel and timing instead of modernising them. This is a deliberate choice, not automatic.
**Simple:** A remaster keeps the chunky pixel art and slightly slow jumps exactly as fans remember them.

### quality-of-life changes (modernisation additions)
**Meaning:** Deliberate improvements (rebinding, widescreen, higher resolutions) layered over faithful behaviour. QoL changes are scoped and reviewable.
**Usage:** "Quality-of-life changes were approved separately from the fidelity work."
**Related:** feature parity matrix, fidelity preservation, PC-native architecture decisions
**Plain:** Planned improvements, like changeable controls, wider screens or sharper images, added on top of faithful behaviour. Each is limited in scope and can be reviewed.
**Simple:** The old game plays the same, but now you can choose widescreen and set your own buttons.

### feature parity matrix (parity checklist)
**Meaning:** A matrix tracking which features, resolutions, modes and devices each target supports. The matrix exposes gaps before players do.
**Usage:** "The feature parity matrix shows the missing split-screen on the new target."
**Related:** feature parity audit, platform capability comparison, quality-of-life changes
**Plain:** A table tracking which features, resolutions, modes and devices each target platform supports. It reveals missing features before players find them.
**Simple:** A grid of checkmarks shows two-player split screen works on consoles but is blank for the new PC version.

### feature parity audit (parity verification)
**Meaning:** Systematic checking that every feature present in the original exists in the port. Audits walk menus, modes and edge cases deliberately.
**Usage:** "The feature parity audit caught three missing debug features."
**Related:** feature parity matrix, regression against the original build, crash parity
**Plain:** A careful check that every feature in the original also exists in the port, deliberately going through menus, modes and unusual cases.
**Simple:** A tester opens every menu of both versions side by side and notices the new one lacks a sound test.

### legacy bug preservation (bug-for-bug compatibility)
**Meaning:** Deliberately reproducing original bugs because gameplay, speedruns or mod compatibility depend on them. Bugs are features when players route around them.
**Usage:** "Legacy bug preservation: the overflow bug at frame zero is how the trick works."
**Related:** behavioural specification, fidelity preservation, speedrun compatibility
**Plain:** Original bugs are copied on purpose because gameplay, speedrunners or mods rely on them. A bug players use becomes a feature.
**Simple:** In the old game, jumping into one wall corner lets you skip a level; the new version keeps that glitch.

### exploit compatibility (trick preservation)
**Meaning:** Preserving techniques players built on original quirks, including physics exploits. Ports that fix bugs can break established play.
**Usage:** "Exploit compatibility requires the exact original collision behaviour."
**Related:** legacy bug preservation, behavioural equivalence testing, speedrun compatibility
**Plain:** Tricks players built on the original's odd behaviour, including physics glitches, are kept working. Fixing those bugs could break ways people play.
**Simple:** Players bounce off a ramp to fly over a castle wall; the port keeps the exact bounce so it still works.

### bug inventory (known-quirks list)
**Meaning:** A maintained list of original bugs, their impact, and whether the port preserves or fixes them. The inventory guides every fidelity decision.
**Usage:** "The bug inventory marks this one as preserve, that one as fix."
**Related:** legacy bug preservation, accuracy budget, feature parity matrix
**Plain:** A maintained list of the original's bugs, how much each matters, and whether the port keeps or fixes it. It guides every faithfulness decision.
**Simple:** A notebook lists each glitch with "keep" or "fix" written beside it, and the team follows it.

### fidelity versus improvement (fix-or-preserve decision)
**Meaning:** The standing tradeoff between reproducing original behaviour and shipping the corrected version. Decisions are per-bug, documented, and player-consulted.
**Usage:** "Fidelity versus improvement lands on preserve for physics, fix for menus."
**Related:** legacy bug preservation, bug inventory, quality-of-life changes
**Plain:** The ongoing choice between copying the original's behaviour and shipping a corrected version. Each bug is decided separately, written down, and discussed with players.
**Simple:** The team keeps the odd jump physics fans love but fixes the menu that froze sometimes.

### mod compatibility surface (modding hooks)
**Meaning:** Keeping data formats and interfaces stable enough that community mods and tools can work. Ports often preserve formats to inherit mod ecosystems.
**Usage:** "Mod compatibility surface keeps the original file formats readable."
**Related:** asset format conversion, save system portability, port strategy
**Plain:** Data formats and connection points are kept stable enough that fan-made add-ons and tools keep working. Ports often keep old formats to inherit those add-ons.
**Simple:** Fan-made costume packs from the old game drop straight into the new version and still show up.

### speedrun compatibility (speedrun parity)
**Meaning:** Preserving exact timing, RNG and physics that speedruns measure and optimise. Any drift invalidates established routes.
**Usage:** "Speedrun compatibility was the reason we kept the original RNG."
**Related:** legacy bug preservation, deterministic replay, RNG seed mapping
**Plain:** A port keeps the exact timing, random number behaviour and physics that speedrunners measure. Any small change breaks routes players have already worked out.
**Simple:** A speedrunner's favourite shortcut still takes exactly the same number of steps in the new version.

### platform compliance port (certification porting)
**Meaning:** Meeting the host platform's requirements (achievement, overlay, suspend, controller) that consoles enforce. Compliance work is mandatory, not optional.
**Usage:** "Platform compliance port blocked launch on the suspend requirement."
**Related:** certification requirements, platform abstraction layer, feature parity audit
**Plain:** Work to meet a platform's required rules, such as achievements, overlays, pausing when suspended, and controller support. This work can't be skipped.
**Simple:** A game can't launch on a store until it pauses properly when the player switches the device to sleep.

### suspension and resume (suspend-resume handling)
**Meaning:** Supporting OS-driven suspend and resume of the process, restoring state cleanly. Consoles rarely suspended; desktop OSes do constantly.
**Usage:** "Suspension and resume restores the audio clock and the input state after resume."
**Related:** platform compliance port, state restoration, windowing layer
**Plain:** The operating system can freeze the game and later wake it, and the game must restore its state cleanly. Consoles rarely did this; computers do it all the time.
**Simple:** You close your laptop mid-race, open it later, and the music and controls pick up right where they stopped.

### controller hotplug (device hotplug handling)
**Meaning:** Handling controllers and devices connecting and disconnecting mid-play. Consoles had fixed devices; PCs do not.
**Usage:** "Controller hotplug rebinds inputs without restarting the game."
**Related:** device enumeration, input mapping, platform compliance port
**Plain:** The game copes with controllers and devices being plugged in or unplugged during play. Consoles had fixed devices; computers don't.
**Simple:** Your gamepad's battery dies mid-match; you plug in another and keep playing without restarting.

### resolution independence (resolution scaling)
**Meaning:** Rendering at arbitrary resolutions with correct aspect, scaling and UI. Consoles had fixed output; PCs span everything.
**Usage:** "Resolution independence covers everything from ultrawide to integrated laptops."
**Related:** windowing layer, UI scaling, PC-native architecture decisions
**Plain:** The game draws at any screen size with the right shape, scaling and menus. Consoles had one fixed output; computers have screens of every size.
**Simple:** The same game fills a super-wide monitor and a small laptop screen, with menus readable on both.

### display mode enumeration (fullscreen mode discovery)
**Meaning:** Enumerating display modes, refresh rates and HDR capabilities to choose presentation. Ports must probe rather than assume.
**Usage:** "Display mode enumeration prefers the monitor's native mode at native refresh."
**Related:** windowing layer, frame pacing, hardware capability probing
**Plain:** The game lists the screen sizes, refresh speeds and colour abilities a display offers, then chooses how to show itself. Ports must ask instead of assuming.
**Simple:** Before going full screen, the game asks the monitor what it supports, then picks its sharpest setting.

### window management (window lifecycle handling)
**Meaning:** Managing window creation, focus loss, resizing and closing on the host. Focus loss and resize are PC-only failure modes.
**Usage:** "Window management survives focus loss without losing input state."
**Related:** windowing layer, focus loss, suspend-resume handling
**Plain:** Handling a game window being created, losing focus, resized and closed on a computer. Losing focus and resizing are problems only computers have.
**Simple:** You click over to a chat app, then back, and the game window still responds to your keys.

### focus loss handling (focus steal response)
**Meaning:** Responding to the window losing input focus: pause, mute, release devices. Focus loss has no console equivalent.
**Usage:** "Focus loss handling pauses the simulation and releases the keyboard grab."
**Related:** window management, suspend-resume handling, input abstraction layer
**Plain:** What the game does when its window stops receiving keyboard and mouse input: pause, mute, or let go of devices. Consoles had nothing like this.
**Simple:** You switch to a browser, and the game pauses, goes quiet, and frees your mouse pointer.

### window resize handling (dynamic resize)
**Meaning:** Handling runtime window resize without crashes or stale buffers. Consoles never resized; PCs do it constantly.
**Usage:** "Window resize handling reallocates render targets on the size event."
**Related:** window management, framebuffer format mapping, display mode enumeration
**Plain:** The game handles its window changing size while running, without crashing or showing old, wrong-sized images. Console screens never resized; computer windows do constantly.
**Simple:** You drag the game window's corner bigger, and the picture redraws sharply to fill the new size.

### filesystem permissions port (file access port)
**Meaning:** Dealing with host file permission models, read-only installs, and user data directories. Consoles owned the disk; PCs share it.
**Usage:** "Filesystem permissions port moves saves into the user data directory."
**Related:** filesystem abstraction, save system portability, path sanitisation
**Plain:** A port adapts to computer file permissions, install folders that can't be changed, and per-user data folders. Consoles controlled the whole disk; computers share it.
**Simple:** The game can't write in its locked install folder, so it saves progress in your personal documents folder.

### read-only install handling (read-only game directory)
**Meaning:** Supporting installs where the game directory is read-only and user data goes elsewhere. Ports must not write to their own directory.
**Usage:** "Read-only install handling routes all writes to the user data path."
**Related:** filesystem permissions port, save system portability
**Plain:** The game supports installs where its own folder can't be changed, storing user data somewhere else. A port must never write into its own folder.
**Simple:** The game sits in a locked cupboard, so your saves and settings go in a drawer marked with your name.

### registry and config port (configuration storage port)
**Meaning:** Moving settings from console storage to host-appropriate config storage. Formats and scopes change with the move.
**Usage:** "Registry and config port converts console settings into a portable config file."
**Related:** configuration persistence, filesystem abstraction
**Plain:** Settings move from console storage to a storage spot suited to the computer. Their format and who they apply to change along the way.
**Simple:** Volume and brightness settings from the console move into a small text file the computer version reads.

### configuration persistence (settings storage)
**Meaning:** Storing user settings across sessions in a portable, versioned format. Settings persist where platform storage differs.
**Usage:** "Configuration persistence versioned its file when the format changed."
**Related:** configuration storage port, versioned serialisation, save system portability
**Plain:** User settings are saved between play sessions in a portable format labelled with its version. They stay saved even though each platform stores things differently.
**Simple:** You turn subtitles on, quit, and next week they're still on when you start the game.

### platform integration services (platform service glue)
**Meaning:** Achievements, overlays, cloud saves, controller support: the platform services a native build must integrate. Each service has host-specific rules.
**Usage:** "Platform integration services were the last milestone before ship."
**Related:** platform compliance port, platform abstraction layer
**Plain:** Achievements, overlays, cloud saves and controller support: the services a computer build must hook into. Each service has its own rules.
**Simple:** The PC version pops up an achievement badge and backs your save up online through the game store.

### achievement mapping (trophy and achievement translation)
**Meaning:** Mapping original achievement definitions onto host achievement systems. IDs, descriptions and triggers do not carry over automatically.
**Usage:** "Achievement mapping rewrote every trigger condition for the new service."
**Related:** platform integration services, feature parity audit
**Plain:** Original achievements are matched onto the new platform's achievement system. Names, descriptions and the conditions that unlock them must be set up again by hand.
**Simple:** "Beat the dragon" was a trophy on console; on PC someone must create that badge and its unlock rule again.

### cloud save bridge (save sync integration)
**Meaning:** Integrating saves with host cloud-sync services while keeping local-first behaviour. Sync conflicts need resolution rules.
**Usage:** "Cloud save bridge resolves conflicts by timestamp with a local backup."
**Related:** save system portability, platform integration services
**Plain:** Saves connect to the platform's online syncing service while still working locally first. When two copies differ, rules decide which one wins.
**Simple:** You play on two computers; the game finds two different saves and uses a clear rule to pick one.

### launcher integration (bootstrap integration)
**Meaning:** Startup behaviour (arguments, launch options, mod loaders) expected on the host. Launchers pass state the console never had.
**Usage:** "Launcher integration accepts command-line overrides for resolution and mods."
**Related:** launcher args, platform integration services
**Plain:** The startup behaviour expected on computers, such as start-up options, launch settings and mod loaders. Launchers pass in information a console never provided.
**Simple:** A game store's Play button starts the game with your chosen language and your fan-made add-ons already switched on.

### launcher args (command-line options)
**Meaning:** Parsing launch-time arguments for config overrides and diagnostics. Ports expose options consoles never allowed.
**Usage:** "Launcher args override the resolution and disable the intro video."
**Related:** launcher integration, configuration persistence
**Plain:** The game reads options given when it starts, to override settings or turn on troubleshooting. Ports offer options consoles never allowed.
**Simple:** A shortcut tells the game to skip the intro video and start in a small window.

### mod loader support (mod-loading interface)
**Meaning:** Supporting community content loading through stable interfaces and documented formats. Mod support is a PC-native feature that shapes port decisions.
**Usage:** "Mod loader support keeps the original archive format untouched."
**Related:** mod compatibility surface, asset manifest, asset format conversion
**Plain:** The game loads fan-made content through stable connection points and documented formats. Mod support is a computer-first feature that shapes how a port is built.
**Simple:** Fans drop a new level file into a folder, and it appears in the game's level menu.

### debug tooling port (developer tools preservation)
**Meaning:** Porting debug menus, dev builds and diagnostics the console team used. Debug tooling preserves the original's dev muscle memory.
**Usage:** "Debug tooling port brings back the overlay the console build had."
**Related:** feature parity audit, debug symbol remnants, platform integration services
**Plain:** The hidden menus, test builds and troubleshooting tools the console team used are brought over to the port, keeping familiar ways of working.
**Simple:** Pressing a secret key opens a menu showing speed numbers and a level picker, just like the original team used.

### crash reporting port (crash diagnostics integration)
**Meaning:** Adapting crash reporting to host crash symbols, minidumps and telemetry. Symbol formats differ per platform.
**Usage:** "Crash reporting port generates host-compatible symbol files per release."
**Related:** crash parity, platform integration services, release symbol workflow
**Plain:** Crash reports are adapted to the computer's crash records and maps that link crashes back to code. Those map formats differ per platform.
**Simple:** When the game crashes, it saves a small report that developers can trace back to the exact broken line.

### release symbol workflow (symbol archival)
**Meaning:** Preserving release symbols alongside shipped builds so crash reports map to code. Ports need their own symbol discipline.
**Usage:** "Release symbol workflow archives every shipped binary's symbols."
**Related:** release symbols, crash parity, crash reporting port
**Plain:** The lookup maps that link compiled program code back to its original source are archived with every released build. Ports need their own careful archiving.
**Simple:** Every released version gets its matching map filed away, so any later crash report can be decoded.

### conditional compilation (#ifdef)
**Meaning:** Including or excluding source code at build time based on defined symbols or configuration, typically with preprocessor directives such as #if and #ifdef in C/C++ or cfg attributes in Rust. Used for platform-specific code.
**Usage:** "Wrap the Windows path code in an ifdef so the Linux build doesn't see it."
**Related:** preprocessor, build configuration, feature flag, cross-platform
**Plain:** Marking parts of a program so they are only included when building for certain systems or settings.
**Simple:** A printed manual with a "Europe only" page that's left out of copies printed for the US.

### SDL (Simple DirectMedia Layer)
**Meaning:** A cross-platform C library that abstracts windowing, input, audio, timers and basic graphics or GPU context setup across Windows, macOS, Linux, mobile and consoles. Widely used in games, emulators and ports.
**Usage:** "Moving the input and audio code to SDL got the port running on Linux in a week."
**Related:** cross-platform, porting, OpenGL, game loop
**Plain:** A free toolkit that handles windows, keyboard, controllers and sound the same way on many systems, so games are easier to move between them.
**Simple:** A universal remote that works with any TV brand, so you learn one set of buttons.

### Apple Silicon transition (Intel-to-ARM Mac migration)
**Meaning:** The migration of macOS software from Intel x86-64 to Apple's ARM64 chips, involving native ARM64 builds, universal binaries containing both architectures, and Rosetta 2 translation for code not yet ported. Dependencies and plugins often set the pace.
**Usage:** "We ship a universal binary now; the last blocker in the Apple Silicon transition was a closed-source audio plugin."
**Related:** Rosetta 2, Universal Binary (fat binary), AArch64 (ARM64), ARM64EC
**Plain:** The move of Mac programs from Intel chips to Apple's own chips. Developers rebuild their apps, while older apps run through a built-in translator.
**Simple:** Like a country switching from one plug shape to another: new appliances use the new plug, old ones keep working through adapters.

### big-endian to little-endian port (endianness port)
**Meaning:** Porting code from big-endian platforms such as PowerPC or some MIPS-based consoles to little-endian x86 or ARM, which requires byte-swapping multi-byte values read from files, network data and memory-mapped structures. Missed swaps cause corrupted numbers.
**Usage:** "Half the bugs in the big-endian to little-endian port were save files loading with swapped integers."
**Related:** endianness (byte order), byte swapping (byteswap), XenonRecomp, endian-aware parsers (byte-order readers)
**Plain:** Some computers store multi-byte numbers biggest part first, others smallest part first. Moving code between them means flipping the order whenever data is read.
**Simple:** Like moving between countries that write dates day-month and month-day; every date must be flipped or the 3rd of April becomes March 4th.

### codemod (automated code modification)
**Meaning:** An automated, syntax-aware rewrite applied across a whole codebase, usually by transforming the abstract syntax tree, to perform migrations such as API renames or framework upgrades. It turns thousands of manual edits into one reviewable change.
**Usage:** "Do not fix the call sites by hand, write a codemod and run it across the monorepo."
**Related:** refactoring (cleanup, improvement), AST (abstract syntax tree), language migration, transpiler
**Plain:** A small program that automatically rewrites many files of code in the same way, for example to switch every use of an old feature to a new one.
**Simple:** Like find-and-replace that understands grammar, so it fixes every sentence correctly instead of blindly swapping words.

### Cygwin / MSYS2
**Meaning:** Environments that provide a POSIX-like shell, tools and libraries on Windows. Cygwin runs Unix programs through a compatibility DLL, while MSYS2 offers a Unix-style shell and package manager mainly used to build native Windows binaries with MinGW-w64 toolchains.
**Usage:** "Build the Windows release from the MSYS2 UCRT64 shell so it does not depend on the Cygwin DLL."
**Related:** MinGW-w64 (Minimalist GNU for Windows), POSIX (Portable Operating System Interface), Wine (Wine Is Not an Emulator), cross-compilation
**Plain:** Tools that give Windows a Unix-style command window and programs, so software written for Linux or Unix can be built or run there.
**Simple:** Like a travel adapter kit that lets your home appliances work abroad without rewiring them.

### Emscripten
**Meaning:** An open-source compiler toolchain, based on LLVM, that compiles C and C++ to WebAssembly plus JavaScript glue, emulating POSIX, OpenGL ES and SDL APIs on top of browser features. It is widely used to port native engines and libraries to the web.
**Usage:** "The web build compiles the engine with Emscripten and maps our OpenGL ES calls to WebGL."
**Related:** WebAssembly (Wasm), LLVM, SDL (Simple DirectMedia Layer), WebGL
**Plain:** A free tool that converts programs written for regular computers into a form that runs inside a web browser.
**Simple:** Like adapting a stage play for radio, so the same story works in a completely different medium.

### frame rate unlock (60 fps patch)
**Meaning:** A change that decouples a game's simulation, animation and timers from a fixed frame rate, often 30 fps, so a port or patch can render at 60 fps or higher without the game running too fast. It usually means scaling per-frame logic by delta time.
**Usage:** "The frame rate unlock broke the jump height because gravity was still applied per frame."
**Related:** delta time (deltaTime, dt), fixed timestep, frame pacing, widescreen hack
**Plain:** A fix that lets an old game draw more pictures per second for smoother motion, without everything in the game speeding up too.
**Simple:** Like replaying a flip-book with more pages in between, so motion looks smoother while the story still takes the same time.

### GLFW
**Meaning:** An open-source, lightweight C library for creating windows and graphics contexts and handling keyboard, mouse and gamepad input on Windows, macOS and Linux. It supports OpenGL and Vulkan and is common in tools, samples and small engines.
**Usage:** "The sample uses GLFW for the window and input, so it runs the same on all three desktops."
**Related:** SDL (Simple DirectMedia Layer), OpenGL, Vulkan, frame pacing
**Plain:** A free building block that opens a window and reads keyboard and mouse input the same way on Windows, Mac and Linux, so graphics programs can focus on drawing.
**Simple:** Like a standard picture frame that fits any wall; you just slot in your painting.

### language migration (code translation)
**Meaning:** Porting a codebase from one programming language to another, for example C to Rust or COBOL to Java, by manual rewrite, automated translators or incremental replacement behind stable interfaces. Behaviour is usually guarded by characterization tests.
**Usage:** "The language migration goes module by module behind the FFI, so we never have a big-bang rewrite."
**Related:** transpiler, c2rust (C-to-Rust translation), characterization testing, codemod
**Plain:** Moving a program from one programming language to another while keeping it doing exactly the same thing.
**Simple:** Like translating a long novel into another language chapter by chapter, checking each one still tells the same story.

### MinGW-w64 (Minimalist GNU for Windows)
**Meaning:** A GCC-based toolchain with Windows headers and import libraries for building native Windows executables without a POSIX runtime. It is widely used for cross-compiling Windows binaries from Linux and supersedes the original MinGW project.
**Usage:** "CI cross-compiles the Windows build on Linux with MinGW-w64 and tests it under Wine."
**Related:** Cygwin / MSYS2, cross-compilation, GCC (GNU Compiler Collection), Wine (Wine Is Not an Emulator)
**Plain:** A free set of tools that builds regular Windows programs using the open-source GCC compiler, even from a Linux computer.
**Simple:** Like a kitchen abroad that can still bake your home country's bread, using local ovens and imported recipes.

### Python 2 to 3 migration
**Meaning:** The large porting effort to move code from Python 2 to Python 3, which changed text into separate str and bytes types, made print a function, changed integer division and reorganised parts of the standard library. Python 2 reached end of life in 2020.
**Usage:** "Most of the Python 2 to 3 migration was untangling where we mixed bytes and text."
**Related:** language migration, codemod, characterization testing, Unicode (code point)
**Plain:** The move of programs from an old version of the Python programming language to a newer one that works differently, especially with text.
**Simple:** Like updating a house's wiring to a new standard: most rooms are simple, but every old socket has to be checked.

### c2rust (C-to-Rust translation)
**Meaning:** An open-source tool that automatically translates C code into equivalent but unsafe Rust that compiles and behaves the same. It serves as a starting point for migration, after which the code is refactored incrementally into safe, idiomatic Rust.
**Usage:** "c2rust got us a working Rust build in a day; making it safe Rust is the real project."
**Related:** language migration, transpiler, characterization testing
**Plain:** A free tool that converts programs written in C into the Rust language automatically, producing a rough version people then improve to make safer.
**Simple:** Like a word-for-word translation of a manual: it works, but someone still rewrites it to read naturally.

### libretro core
**Meaning:** An emulator, game engine or game packaged as a module against the libretro API, which standardises video, audio, input and save handling. Frontends such as RetroArch load cores to provide shared features like shaders, netplay and rewind.
**Usage:** "Port the emulator as a libretro core and you get rewind and shaders from the frontend for free."
**Related:** emulator (embedded sense, e.g. QEMU), SDL (Simple DirectMedia Layer), plugin architecture, emulation
**Plain:** A game or emulator packaged as a plug-in for a shared front-end app that handles the screen, sound and controllers for everything plugged into it.
**Simple:** Like cartridges for one console: each brings its own game, while the console provides the screen and controllers.

### clean-room reverse engineering (two-team method)
**Meaning:** A process in which one group studies the original and writes a specification, and a separate group implements it without having seen the original code. It provides evidence that code was not copied, but it is a legal safeguard and not a guarantee.
**Usage:** "Anyone who has read the leaked source can't join the clean-room implementation team."
**Related:** behavioral specification, emulator reimplementation, decompilation, source port
**Plain:** One team describes what a program does, and another rebuilds it from that description alone.
**Simple:** One person tastes a soup and describes it; another, who never saw the recipe, cooks it.

### engine reimplementation (open-source engine recreation)
**Meaning:** A newly written engine that loads the original data files of a game, such as OpenMW for Morrowind or OpenRA for early Command & Conquer titles. Players need the original assets unless they are free, and quirks of the old engine must be rediscovered.
**Usage:** "An engine reimplementation gives us modern platforms, but the scripts rely on old engine bugs."
**Related:** bring your own assets, source port, legacy bug preservation, ScummVM
**Plain:** A new program that plays an old game using the old game's files.
**Simple:** Building a new record player for an old record collection.

### ScummVM
**Meaning:** An open-source collection of reimplemented engines for classic adventure and role-playing games, which run on many platforms from the original data files. It replaces the game's executable instead of emulating the old computer.
**Usage:** "Don't wrap the DOS version; the engine is already supported by ScummVM."
**Related:** engine reimplementation, DOSBox, bring your own assets, libretro core
**Plain:** A free program that lets you play old point-and-click adventures on modern devices.
**Simple:** A new actor who knows all the old scripts, instead of a restored old theatre.

### wasm2c (WebAssembly to C)
**Meaning:** A tool from the WebAssembly Binary Toolkit that converts a WebAssembly module into C source. It allows ahead-of-time native builds without a Wasm runtime and is also used to sandbox C libraries by compiling them to Wasm and back.
**Usage:** "Run the codec through wasm2c so a memory bug stays inside its sandbox."
**Related:** WebAssembly, Emscripten, static binary translation, WASI
**Plain:** A tool that turns a compiled web program module into C code that an ordinary compiler can build.
**Simple:** Translating a letter into a strict official language and back again, so that nothing forbidden slips through.

### Asyncify (Emscripten Asyncify)
**Meaning:** An Emscripten and Binaryen transformation that lets synchronous C or C++ code pause and resume, so that a blocking call can wait for an asynchronous browser API. It increases code size and slows affected functions, so limit it to those that need it.
**Usage:** "The port still has a blocking main loop, so use Asyncify until we have split it up."
**Related:** Emscripten, main-thread bottleneck, WebAssembly, blocking call
**Plain:** A method that lets an older program wait inside a browser without freezing the page.
**Simple:** Putting a bookmark in a book when the doorbell rings and later continuing at exactly that line.

### Cosmopolitan Libc (Actually Portable Executable, APE)
**Meaning:** A C library and build approach that produces one executable file able to run natively on several operating systems, including Linux, macOS, Windows and BSD. It suits command-line tools and servers more than graphical applications.
**Usage:** "With Cosmopolitan Libc we ship one file for the tool instead of six downloads."
**Related:** fat binary, POSIX, cross-compilation
**Plain:** A technique for building one program file that runs on several operating systems.
**Simple:** One travel plug with foldable pins that fits the sockets of five countries.

### HIPIFY (CUDA to HIP porting)
**Meaning:** AMD's tools that translate CUDA source code into HIP, which can run on AMD GPUs. The API calls convert largely automatically, while inline assembly, assumptions about warp size and vendor libraries need manual work.
**Usage:** "HIPIFY converted the kernels, but the reduction still assumes 32 lanes."
**Related:** codemod, language migration, GPU architecture, compute shader
**Plain:** A tool that rewrites programs for NVIDIA graphics cards so that they can run on AMD cards.
**Simple:** Rewriting a left-hand-drive manual for right-hand drive: mostly swapping words, but the pedals need thought.

### .NET modernization (.NET Framework to modern .NET)
**Meaning:** Moving an application from the Windows-only .NET Framework to the current cross-platform .NET. Libraries and simple services usually move easily, while Web Forms, server-side WCF and remoting need replacements, so projects are often converted in stages.
**Usage:** "The class libraries are done; .NET modernization now hangs on the Web Forms pages."
**Related:** language migration, strangler fig pattern, codemod, compatibility matrix
**Plain:** Moving a program from Microsoft's old programming platform to the current one.
**Simple:** Moving to a new flat: the boxes go quickly, but the built-in wardrobe has to be rebuilt.

### weak memory ordering bug (x86-to-ARM race)
**Meaning:** A concurrency error that stays hidden on x86, with its strong ordering, and appears after a port to ARM, where the processor may reorder more reads and writes. The fix is proper atomics with acquire and release semantics, not random delays.
**Usage:** "The queue corrupts only on ARM, which smells like a weak memory ordering bug."
**Related:** memory model mapping, x86 TSO emulation, barrier translation, Apple Silicon transition
**Plain:** A hidden error that appears only on processors that are freer in the order of their work steps.
**Simple:** Your flatmate always buys milk before ticking it off the list. A new flatmate ticks first, and you find an empty fridge.
