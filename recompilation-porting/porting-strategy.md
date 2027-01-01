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

### porting (port)
**Meaning:** Changing existing software so it runs on a system it wasn't built for, while keeping what it does. The work covers compiling for the new processor and replacing platform libraries, graphics, sound, input and file handling. The result is called a port.
**Usage:** "Porting the engine took two weeks, getting the controls to feel right took two months."
**Related:** portability, target platform, source platform (original platform), platform-specific code
**Plain:** Porting means adapting a program so it works on another kind of computer or device. It behaves the same but many inner parts change.
**Simple:** Rebuilding a treehouse in a different tree: same house, but the supports must be cut to fit new branches.

### portability
**Meaning:** How easily code can be moved to another operating system, processor or compiler. Code with platform details kept in small, separate layers and no hidden assumptions about sizes or byte order is far cheaper to port.
**Usage:** "Keeping all file access behind one interface helps portability a lot."
**Related:** porting (port), platform-specific code, platform macro (_WIN32, __linux__, __APPLE__)
**Plain:** A measure of how much effort it takes to make a program run somewhere new.
**Simple:** A lamp with a removable plug travels easily. One wired into the wall has to be torn out first.

### platform-specific code
**Meaning:** Code that only works on one operating system, processor or device, such as direct system calls, vendor libraries or inline assembly. Porters locate it, isolate it behind an interface and write a replacement for each new target.
**Usage:** "Most of the platform-specific code sits in two folders, that's our porting to-do list."
**Related:** portability, platform macro (_WIN32, __linux__, __APPLE__), preprocessor maze (ifdef hell)
**Plain:** The parts of a program that rely on one particular kind of machine. These are the parts that must be rewritten when moving.
**Simple:** In a move, the books fit any home, but the curtains were cut for the old windows.

### remaster versus remake
**Meaning:** A remaster keeps the original code and design and improves resolution, assets or controls, while a remake rebuilds the game from scratch, often with changed design. The choice decides whether old behavior must be preserved or may be reinvented.
**Usage:** "It's a remaster, so we keep the original physics even where they feel dated."
**Related:** enhanced port, official port, porting (port)
**Plain:** A remaster polishes the old game. A remake builds a new game based on the old one.
**Simple:** Restoring an old painting versus painting the same scene again on a new canvas.

### enhanced port
**Meaning:** A port that keeps the original game but adds improvements such as higher resolution, widescreen, unlocked frame rate, remappable controls or faster loading. Each addition can disturb logic that assumed the old limits.
**Usage:** "The enhanced port has widescreen support, with an option to turn everything back to original."
**Related:** remaster versus remake, field of view scaling (FOV), frame rate dependent logic (physics tied to frame rate)
**Plain:** The same game brought to a new machine, with some comforts and visual upgrades added.
**Simple:** Moving a beloved old armchair into a new house and fitting it with fresh cushions.

### unofficial port (fan port)
**Meaning:** A port made by volunteers without the rights holder's involvement. Projects that want to last usually distribute only their own code and require players to provide game data from a copy they own, which lowers but does not remove legal risk.
**Usage:** "The fan port won't start until you point it at a dump of your own disc."
**Related:** official port, copyright in porting, cease and desist letter, piracy and ROM distribution
**Plain:** Fans bring a game to a new device on their own. The company that owns the game didn't ask for it and may object.
**Simple:** Building your own stand for a favorite appliance: your work is yours, but the appliance design isn't.

### official port
**Meaning:** A version for another platform released or licensed by the owner of the software. The team can usually work from original source and assets, and has to meet the platform holder's certification requirements.
**Usage:** "The official port had the original source, so they didn't need to reverse engineer anything."
**Related:** unofficial port (fan port), porting (port), remaster versus remake
**Plain:** The company that owns a program, or a partner it chose, releases it for a new device.
**Simple:** An author's own publisher producing a translation, with the original manuscript on the desk.

### backport
**Meaning:** Bringing a fix, feature or whole program from a newer version or platform to an older one. The older target often lacks libraries, language features or performance, so parts have to be reworked.
**Usage:** "We backported the widescreen fix to the old release branch."
**Related:** forward port, upstream and downstream, polyfill (compat shim)
**Plain:** Taking something new and making it work on something older.
**Simple:** Fitting a modern seat belt into a classic car that was never designed for one.

### forward port
**Meaning:** Moving changes written for an older code base onto a newer one. Forks and port projects do this to keep their own modifications while picking up later upstream work, resolving conflicts where the code has since changed.
**Usage:** "Our input patches need a forward port, upstream rewrote that whole module."
**Related:** backport, upstream and downstream, fork
**Plain:** Carrying your older improvements over to the newest edition of a program.
**Simple:** Copying your margin notes from an old cookbook edition into the new one, where some recipes have changed.

### upstream and downstream
**Meaning:** Upstream is the project that others build on, such as the decompilation repository, and downstream is a project that takes its code, such as a PC port. Downstream teams pull updates and ideally send general fixes back.
**Usage:** "Fix that bug upstream in the decomp, then every downstream port gets it."
**Related:** fork, vendoring, forward port
**Plain:** Work flows from an original project to those built on it, like water down a river. Fixes are best made near the source.
**Simple:** If the spring is cleaned, every village further down the stream gets clearer water.

### legacy code
**Meaning:** Old code that people still depend on but find risky to change, often because it has few tests, missing authors or ties to obsolete platforms. Porting it usually starts with recording how it behaves now.
**Usage:** "Before we touch the legacy code, let's capture its outputs so we can compare later."
**Related:** legacy system migration (modernization), regression test, strangler fig pattern
**Plain:** Old program code that still does important work but that nobody feels comfortable changing.
**Simple:** An old fuse box that powers the whole house, with half its labels faded.

### legacy system migration (modernization)
**Meaning:** Moving an old business system to a current language, database or platform while the business keeps running. Besides converting code, it means carrying over data, interfaces and undocumented rules that only the old system knows.
**Usage:** "The modernization stalled when we found billing rules nobody had written down."
**Related:** incremental migration, big-bang rewrite, COBOL modernization (mainframe migration), strangler fig pattern
**Plain:** Replacing an aging computer system with a modern one without losing what it does or what it stores.
**Simple:** Renovating a shop while it stays open, with every shelf item and unwritten habit moved over.

### big-bang rewrite
**Meaning:** Replacing an entire system with a newly written one in a single switch. Nothing is delivered until the end, hidden behavior of the old system surfaces late, and the two versions drift apart meanwhile, so it is considered risky.
**Usage:** "A big-bang rewrite means a year without releases, I'd rather replace one module at a time."
**Related:** incremental migration, strangler fig pattern, legacy system migration (modernization)
**Plain:** Throwing out the old program and building a new one to swap in all at once.
**Simple:** Tearing down your only bridge and hoping the new one is ready and correct on opening day.

### incremental migration
**Meaning:** Moving a program to a new language, framework or platform in small steps, with a working version after each one. Old and new code coexist for a while, which takes glue code but makes problems easier to find and undo.
**Usage:** "We're doing an incremental migration, one screen per release."
**Related:** strangler fig pattern, big-bang rewrite, feature flag
**Plain:** Changing over bit by bit while the program keeps working the whole time.
**Simple:** Replacing a fence one panel at a time, so the garden is never left open.

### strangler fig pattern
**Meaning:** A migration approach where new code gradually takes over functions of an old system, with calls routed to whichever side handles each one, until the old part can be removed. It is named after figs that grow around a host tree.
**Usage:** "Put a router in front and apply the strangler fig pattern, endpoint by endpoint."
**Related:** incremental migration, feature flag, legacy code
**Plain:** The new system grows around the old one and takes over its jobs one by one, until the old one can be switched off.
**Simple:** A new staff member takes on a retiring colleague's tasks one at a time until none are left.

### lift and shift
**Meaning:** Moving software to new infrastructure, such as from owned servers to a cloud, with as few code changes as possible. It is quick and preserves behavior, but old limits come along and later redesign may be needed.
**Usage:** "For now we just lift and shift the old server into a virtual machine."
**Related:** legacy system migration (modernization), incremental migration, framework migration
**Plain:** Moving a program to a new home as it is, without redesigning it.
**Simple:** Carrying a packed cupboard into the new apartment without sorting what's inside.

### proof of concept port
**Meaning:** A rough, quick attempt to get part of a program running on the new platform, to find out whether the full port is feasible and where the hard problems are. Its code is often thrown away.
**Usage:** "Spend a week on a proof of concept port before we promise a release."
**Related:** vertical slice port, first pixel (first frame), porting (port)
**Plain:** A small experiment that shows whether moving a program is possible at all.
**Simple:** Carrying one chair up the narrow staircase first, to see whether the furniture will fit.

### vertical slice port
**Meaning:** Porting one level or feature completely, with graphics, sound, input, saving and performance, before the rest. It exposes problems across all layers early and gives a realistic basis for estimating the remaining work.
**Usage:** "The vertical slice port of level one showed that audio is the real bottleneck."
**Related:** proof of concept port, playable state (in-game status), incremental migration
**Plain:** One small part of a program is moved and finished fully, to learn what the whole job will involve.
**Simple:** Completely finishing one room, paint and wiring included, before renovating the rest of the house.

### first pixel (first frame)
**Meaning:** The moment a port or emulator first shows real output from the program on screen. It proves that loading, code execution and a basic graphics path work together, although most of the work usually remains.
**Usage:** "We got first pixel tonight, the logo shows up upside down but it's there."
**Related:** proof of concept port, playable state (in-game status), graphics API
**Plain:** The first time anything from the moved program appears on screen, a small but exciting milestone.
**Simple:** The first green shoot in a garden bed: the seeds took, but harvest is far off.

### playable state (in-game status)
**Meaning:** The stage where a port or emulated program gets past menus and can be used in real play. Compatibility lists distinguish it from merely booting or being in-game with serious bugs, though the exact labels differ between projects.
**Usage:** "It's in-game but not in a playable state, it crashes after the second level."
**Related:** first pixel (first frame), playtesting a port (full playthrough), softlock
**Plain:** The program runs well enough that someone can actually use it, not just watch it start.
**Simple:** A car that starts is not yet one you can drive to work and back.

### hardware-dependent code (hardware register access)
**Meaning:** Code that talks directly to the original machine's chips, usually by reading and writing fixed memory addresses. A port has no such chips, so each access must be replaced with calls to a library or trapped and emulated.
**Usage:** "This function writes straight to a video register, we need to replace the whole thing."
**Related:** busy loop on hardware (polling loop), volatile access pattern, platform-specific code
**Plain:** Parts of a program that push the buttons of one specific machine directly. On another machine those buttons don't exist.
**Simple:** Instructions saying "flip the third switch by the door" make no sense in a different house.

### busy loop on hardware (polling loop)
**Meaning:** Code that repeatedly reads a status register or flag until a chip reports that it is done. In a port nothing ever sets the flag, so the program hangs unless the loop is replaced with a proper wait or simulated.
**Usage:** "It freezes in a polling loop waiting for the disc drive, which the PC build doesn't have."
**Related:** hardware-dependent code (hardware register access), volatile access pattern, softlock
**Plain:** The program keeps asking "are you done yet?" to a part that isn't there anymore, and waits forever.
**Simple:** Standing at a bus stop on a route that has been canceled, checking the road again and again.

### game loop
**Meaning:** The repeating cycle that reads input, updates the game and draws a frame. A port has to keep its order and pace, and on some targets, such as browsers, must restructure it so the platform calls it instead of it looping forever.
**Usage:** "The web build froze the tab until we turned the game loop into a per-frame callback."
**Related:** delta time, fixed timestep, WebAssembly port (browser port)
**Plain:** A game repeats the same cycle many times a second: check the controls, move things, draw. A new system must run that cycle correctly.
**Simple:** A lighthouse keeper's round that repeats all night, each step in the same order.

### delta time
**Meaning:** The time elapsed since the previous frame, used to scale movement so speed stays the same at any frame rate. Ports that remove an old frame limit often have to add it where the original moved a fixed amount per frame.
**Usage:** "Multiply the turn speed by delta time or the camera spins twice as fast at 60."
**Related:** frame rate dependent logic (physics tied to frame rate), fixed timestep, game loop
**Plain:** The program measures how long the last picture took, so things move the same distance per second on fast and slow machines.
**Simple:** A walker covers ground according to how long they've walked, not how many times someone looked at them.

### frame rate dependent logic (physics tied to frame rate)
**Meaning:** Game code that advances by a fixed amount each frame, so raising the frame rate makes movement, timers or physics run differently. It is a main obstacle to high frame rate support in ports of older games.
**Usage:** "At high frame rates the jump is shorter, some of the physics is still tied to frame rate."
**Related:** delta time, fixed timestep, PAL speed difference (50 Hz vs 60 Hz)
**Plain:** The game counts pictures as if they were seconds. Draw more pictures and everything speeds up or behaves oddly.
**Simple:** Flipping a flipbook faster makes the drawn runner sprint, whether you meant it or not.

### fixed timestep
**Meaning:** Running game logic in equal time steps, independent of how often frames are drawn. Ports use it to keep original behavior at its intended rate while rendering faster, often interpolating object positions between logic steps.
**Usage:** "Keep the logic on a fixed timestep at the original rate and interpolate the rendering."
**Related:** delta time, frame rate dependent logic (physics tied to frame rate), game loop
**Plain:** The game's rules tick at a steady beat, while the screen may redraw more often in between.
**Simple:** A clock's second hand ticks once a second however often you glance at it.

### field of view scaling (FOV)
**Meaning:** Adjusting how much of the 3D scene the camera shows to suit a new screen shape. Widening it sideways on wide displays avoids cropping, but may reveal objects popping in or areas the original never drew.
**Usage:** "With the wider FOV you can see enemies spawning at the edges."
**Related:** aspect ratio, ultrawide support, HUD scaling, overscan
**Plain:** FOV means field of view, how wide the game's camera sees. A wider screen can show more, including things meant to stay hidden.
**Simple:** Opening curtains wider than planned and catching a stagehand waiting in the wings.

### aspect ratio
**Meaning:** The proportion of screen width to height. Older games assume 4:3, so a port for 16:9 displays must add side bars, stretch the picture or change the camera, menus and culling to fill the width properly.
**Usage:** "Don't stretch 4:3 to fill the screen, either add bars or fix the aspect ratio properly."
**Related:** field of view scaling (FOV), HUD scaling, ultrawide support, integer scaling
**Plain:** The shape of the screen, such as nearly square or wide. A picture made for one shape doesn't automatically fit the other.
**Simple:** A square family photo in a wide frame needs borders, stretching or more scenery at the sides.

### HUD scaling
**Meaning:** Resizing and repositioning on-screen information such as health bars, maps and counters for new resolutions and screen shapes. Old games often use fixed pixel coordinates, so each element may need a new anchor.
**Usage:** "The minimap sits in the middle of the screen at ultrawide, HUD scaling isn't anchoring it to the corner."
**Related:** aspect ratio, ultrawide support, button prompts
**Plain:** HUD means heads-up display, the info drawn over the game. It has to stay readable and in place on bigger or wider screens.
**Simple:** Sticky notes placed for a small monitor end up in odd spots on a large one unless moved.

### ultrawide support
**Meaning:** Making a game work on very wide monitors, beyond the usual 16:9. It involves widening the camera view, fixing culling, moving interface elements and deciding how cutscenes and 2D backgrounds that were never drawn that wide should appear.
**Usage:** "Ultrawide support works in gameplay, but the cutscenes still need side bars."
**Related:** aspect ratio, field of view scaling (FOV), HUD scaling
**Plain:** Letting an old game fill an extra wide screen without stretching or showing broken edges.
**Simple:** Extending a stage on both sides means new scenery is needed where the audience can now see.

### mouse look
**Meaning:** Steering the camera directly with mouse movement, added to a game designed for a control stick. The port must feed raw movement into camera code without the stick's speed limits, acceleration or frame-based smoothing.
**Usage:** "Mouse look feels sluggish because the input still goes through the stick's turn speed curve."
**Related:** gyro aiming, dead zone, delta time
**Plain:** You turn the view by moving the mouse. A game made for a thumbstick needs changes so this feels natural.
**Simple:** Swapping a ship's slow wheel for a handlebar means removing the gears that slowed the turn.

### dead zone
**Meaning:** A range around a stick's center that is ignored so small drift doesn't move anything. Ports have to retune it, since original values suited different hardware and stacking them on a modern controller's settings feels unresponsive.
**Usage:** "The original dead zone is huge on a new gamepad, make it a setting."
**Related:** mouse look, SDL gamepad mapping (gamecontrollerdb), XInput and DirectInput
**Plain:** A small area where pushing the stick does nothing, so a slightly loose stick doesn't move your character.
**Simple:** A car's steering wheel has a little play before the wheels actually turn.

### button prompts
**Meaning:** On-screen icons telling the player which button to press. A port has to replace the original console's symbols with ones matching the connected controller or keyboard, ideally switching when the player changes input device.
**Usage:** "The button prompts still show the console's buttons even when you play on a keyboard."
**Related:** HUD scaling, SDL gamepad mapping (gamecontrollerdb), touch controls (virtual gamepad)
**Plain:** Little pictures that say "press this". They should show the buttons you actually have in your hands.
**Simple:** A sign saying "use the red handle" confuses people when the new door has a blue knob.

### touch controls (virtual gamepad)
**Meaning:** Buttons and sticks drawn on a touchscreen so a game built for a controller can be played on a phone. A good port lets players move and resize them, hides them when a real controller is connected and adapts menus to tapping.
**Usage:** "The virtual gamepad covers the health bar, let people drag the buttons around."
**Related:** mobile port, button prompts, gyro aiming
**Plain:** Fake buttons shown on the glass, which you press with your thumbs instead of using a real controller.
**Simple:** A cardboard piano keyboard drawn on a table: the layout is there, but your fingers feel no edges.

### gyro aiming
**Meaning:** Using a controller's or device's motion sensors for fine camera and aim adjustments, often together with a stick. Ports add it by converting rotation speed into camera movement, with calibration to stop drift.
**Usage:** "The port adds gyro aiming, so you nudge the controller for the last bit of precision."
**Related:** mouse look, dead zone, SDL gamepad mapping (gamecontrollerdb)
**Plain:** You aim by tilting or turning the controller. Sensors inside notice the motion.
**Simple:** Shifting a flashlight slightly with your wrist to hit exactly the spot you want.

### SDL gamepad mapping (gamecontrollerdb)
**Meaning:** SDL translates each controller's raw buttons and axes into one standard gamepad layout using mapping strings. The community-maintained gamecontrollerdb file adds entries for many devices, and ports ship it so unusual controllers work.
**Usage:** "Update the gamecontrollerdb file and that off-brand pad should map correctly."
**Related:** button prompts, XInput and DirectInput, dead zone
**Plain:** SDL is a common library for games. It keeps a list that says which button is which on many different controllers.
**Simple:** A phrasebook for controllers: whatever each calls its buttons, the game hears the same words.

### Dear ImGui
**Meaning:** A small open-source C++ library for building interfaces that are redrawn every frame. Ports and recompilation projects use it for settings menus, cheat panels and debug windows because it plugs into an existing renderer with little code.
**Usage:** "Throw a Dear ImGui window on top so we can tweak the FOV while the game runs."
**Related:** game loop, graphics API, HUD scaling
**Plain:** A toolkit for quickly adding menus and control panels on top of a game.
**Simple:** A clip-on tray of knobs and switches that attaches to a machine without rebuilding it.

### graceful degradation
**Meaning:** Keeping a program usable when the target offers less than it hoped for, by falling back to a simpler path. A port might drop an effect, lower a resolution or use a plainer renderer instead of crashing.
**Usage:** "If the driver lacks that feature, degrade gracefully and use the slower blending path."
**Related:** polyfill (compat shim), driver bug workaround, feature flag
**Plain:** When a device can't do something fancy, the program does a simpler version and keeps going.
**Simple:** An escalator that stops still works as a staircase.

### polyfill (compat shim)
**Meaning:** A piece of code that provides a function or interface the new platform lacks, implemented with what it does offer. In ports, shims let original calls stay unchanged while a thin layer redirects them.
**Usage:** "Write a compat shim for the missing string function instead of editing two hundred call sites."
**Related:** graceful degradation, platform-specific code, platform macro (_WIN32, __linux__, __APPLE__)
**Plain:** A small stand-in that gives a program something it expects but the new system doesn't have.
**Simple:** A folded napkin under a short table leg: the table behaves as if nothing were missing.

### feature flag
**Meaning:** A setting that switches between code paths without removing either. During a migration or port it lets the team enable a new implementation for some builds or users, compare behavior and switch back quickly if it fails.
**Usage:** "The new audio mixer is behind a feature flag until we've compared the output."
**Related:** incremental migration, strangler fig pattern, regression
**Plain:** An on/off switch inside a program that chooses between the old way and the new way.
**Simple:** Keeping the old key on your ring while trying the new lock, just in case.

### platform macro (_WIN32, __linux__, __APPLE__)
**Meaning:** A name the C or C++ compiler predefines to indicate the system it is building for. Porters test these in preprocessor conditions to include the right code, noting that _WIN32 is also defined on 64-bit Windows.
**Usage:** "Guard the Windows header with the platform macro or the Linux build fails."
**Related:** preprocessor maze (ifdef hell), platform-specific code, portability
**Plain:** A built-in label the compiler sets so code can tell whether it is being built for Windows, Linux or Apple systems.
**Simple:** A form that already says which country you're in, so you read only the section for it.

### preprocessor maze (ifdef hell)
**Meaning:** Code cluttered with nested conditional compilation for platforms, versions and options until it is hard to tell what actually gets built. Porting teams untangle it by moving differences into separate files behind a common interface.
**Usage:** "Adding another console here is ifdef hell, let's split the backends into their own files."
**Related:** platform macro (_WIN32, __linux__, __APPLE__), platform-specific code, region and revision differences (version differences)
**Plain:** So many "only if" markers are stacked inside each other that nobody can easily read the code.
**Simple:** A recipe where every line has exceptions for different ovens, until you can't find the actual steps.

### fork
**Meaning:** An independent copy of a project that develops on its own. Many ports are forks of a decompilation or source release, and they need a plan for pulling upstream changes or they drift apart.
**Usage:** "The Android version is a fork, so fixes from the main repo have to be merged by hand."
**Related:** upstream and downstream, forward port, vendoring
**Plain:** Someone takes a copy of a project and takes it in their own direction.
**Simple:** Photocopying a family recipe and then changing your copy, while the original keeps changing too.

### vendoring
**Meaning:** Copying a dependency's source into your own repository instead of fetching it at build time. Ports do it to pin a known version and carry platform patches, at the cost of updating and tracking those copies by hand.
**Usage:** "We vendored the library because the console build needs two small patches."
**Related:** fork, upstream and downstream, self-contained app bundle
**Plain:** Keeping your own copy of other people's code inside your project, so it can't change or disappear unexpectedly.
**Simple:** Keeping spare bulbs of the exact type at home instead of trusting the shop to still stock them.

### abandonware
**Meaning:** An informal label for software that is no longer sold or supported by its owner. It usually remains under copyright, so the label gives no legal right to copy it or to distribute its files with a port.
**Usage:** "Calling it abandonware doesn't make it free, someone still owns the rights."
**Related:** copyright in porting, software preservation (game preservation), piracy and ROM distribution
**Plain:** Old software that seems forgotten by its maker. It still belongs to someone under the law.
**Simple:** A parked car nobody has moved in years still isn't yours to drive away.

### software preservation (game preservation)
**Meaning:** Keeping old software usable and understandable after its media and hardware fail, through verified dumps, documentation, emulators and ports. Accuracy matters, since the goal is to keep how the original actually behaved.
**Usage:** "For preservation we want the original bugs available too, not just the cleaned-up version."
**Related:** abandonware, original hardware testing, decompilation project (decomp project)
**Plain:** Making sure old programs and games can still be experienced when the machines they ran on are gone.
**Simple:** A museum copying fragile film reels so people can watch them after the originals crumble.

### Java to Kotlin conversion
**Meaning:** Rewriting Java code in Kotlin, which interoperates with it on the same platform, so files can move one at a time. IDE converters do a first pass, and developers then fix nullability and make the result idiomatic.
**Usage:** "Run the converter on that class, then clean up all the forced non-null operators."
**Related:** incremental migration, JavaScript to TypeScript migration, framework migration
**Plain:** Moving a program from one programming language to a related newer one, piece by piece, with a tool doing the rough first draft.
**Simple:** Updating a club's rulebook page by page into plainer wording while both versions still apply together.

### JavaScript to TypeScript migration
**Meaning:** Adding static types to an existing JavaScript project, usually file by file with lenient compiler settings that are tightened later. The compiler can then catch many mistakes, and the output is still ordinary JavaScript.
**Usage:** "We allow JS files for now and turn on strict mode once the migration is further along."
**Related:** incremental migration, Java to Kotlin conversion, framework migration
**Plain:** Adding labels that say what kind of data goes where, so mistakes are caught before the program runs.
**Simple:** Labeling kitchen jars one shelf at a time, so nobody mistakes salt for sugar.

### COBOL modernization (mainframe migration)
**Meaning:** Moving business programs written in COBOL, often on mainframes, to newer platforms or languages. Teams must preserve exact decimal arithmetic, data layouts and batch schedules, and uncover rules that exist only in the code.
**Usage:** "The totals are off by a cent because the rewrite used floats instead of decimal arithmetic."
**Related:** legacy system migration (modernization), lift and shift, legacy code
**Plain:** COBOL is an old language still running much business software. Modernizing means moving it without changing a single result.
**Simple:** Transferring decades of handwritten ledgers into a new accounting system, where every cent must still add up.

### VB6 migration
**Meaning:** Moving applications written in Visual Basic 6 to a current platform such as .NET. Automatic converters rarely finish the job, because old controls, COM components and loose error handling have no direct equivalents.
**Usage:** "The VB6 migration is blocked on a third-party grid control nobody sells anymore."
**Related:** legacy system migration (modernization), framework migration, big-bang rewrite
**Plain:** Many old Windows office programs were written in Visual Basic 6. Keeping them alive means rebuilding them with newer tools.
**Simple:** Moving to a new house where half the old light fittings have no matching socket.

### framework migration
**Meaning:** Replacing the framework an application is built on, or moving to a very different major version. Since the framework shapes structure, routing and lifecycle, changes reach much of the code and are best done in stages.
**Usage:** "The framework migration touches every screen, so we're running both routers side by side for now."
**Related:** incremental migration, strangler fig pattern, feature flag
**Plain:** Changing the foundation a program is built on while keeping what it does for users.
**Simple:** Putting a new frame under a sofa: the cushions stay, but nearly every joint is touched.

### 32-bit support removal
**Meaning:** An operating system or chip dropping the ability to run 32-bit programs. Old software without a 64-bit build then needs recompiling, fixing pointer and size assumptions, or running through emulation or a compatibility layer.
**Usage:** "The system update removed 32-bit support, so the old launcher won't even start."
**Related:** porting (port), ARM64 port (native ARM build), compatibility layer
**Plain:** Newer systems sometimes stop running older kinds of programs. Those programs must be updated or run through a helper.
**Simple:** A station that removes the old narrow track leaves old trains needing new wheels.

### ARM64 port (native ARM build)
**Meaning:** Compiling software directly for 64-bit ARM processors instead of running its x86 build through emulation. It usually runs faster and saves power, but inline assembly, vector code, memory ordering assumptions and binary libraries may need work.
**Usage:** "The native ARM build is much easier on the battery than running it under emulation."
**Related:** platform-specific code, 32-bit support removal, mobile port
**Plain:** Making a version of a program built for ARM chips, common in phones and many newer laptops.
**Simple:** A book printed in your own language reads faster than one someone translates aloud as you go.

### WebAssembly port (browser port)
**Meaning:** Compiling native code such as C, C++ or Rust to WebAssembly so it runs in a browser. The port has to adapt the main loop, file access, threading, graphics and sound to what web pages are allowed to do.
**Usage:** "The browser port loads the game files you pick and stores saves in browser storage."
**Related:** WebGL and WebGPU, game loop, portability
**Plain:** Turning a normal program into one that runs inside a web page, with no installation.
**Simple:** Adapting a stage play for a puppet theater: same story, but everything must work within the small box.

### mobile port
**Meaning:** Adapting desktop or console software to phones and tablets. Beyond compiling for ARM, it means touch input, small screens, limited memory, heat and battery limits, interruptions by calls and app store rules.
**Usage:** "The mobile port has to save whenever the app goes to the background."
**Related:** touch controls (virtual gamepad), ARM64 port (native ARM build), HUD scaling
**Plain:** Bringing a program to phones. It has to work with fingers, a small screen and a battery.
**Simple:** Turning a full dining table meal into a lunch box: same food, packed to fit and travel.

### Linux port (native Linux build)
**Meaning:** A version compiled to run directly on Linux, as opposed to running the Windows build through Proton or Wine. It needs its own testing across distributions and libraries, which is why some teams rely on the compatibility layer.
**Usage:** "The native Linux build broke after a library update, while the Windows one under Proton kept working."
**Related:** compatibility layer, AppImage and Flatpak, self-contained app bundle
**Plain:** A real Linux version of a program, not a Windows version running through a translator.
**Simple:** A local branch of a shop, instead of ordering from abroad through a forwarding service.

### Switch port
**Meaning:** A version of software for the Nintendo Switch, a console used both handheld and docked. Compared with a desktop it has tight memory, processing and power budgets, so ports reduce assets and settings and handle both modes.
**Usage:** "The Switch port drops the shadow resolution in handheld mode to hold the frame rate."
**Related:** target platform, ARM64 port (native ARM build), graceful degradation
**Plain:** Bringing a game to Nintendo's portable console, which has less power than a big computer.
**Simple:** Packing for a trip with only a carry-on: everything must be trimmed to fit.

### self-contained app bundle
**Meaning:** A package that includes the program together with the libraries and resources it needs. Ports use it so users don't have to install dependencies, at the cost of larger downloads and updating the bundled libraries themselves.
**Usage:** "Ship it as a self-contained bundle so nobody has to hunt for the right SDL version."
**Related:** AppImage and Flatpak, vendoring, Linux port (native Linux build)
**Plain:** One package that brings everything the program needs with it.
**Simple:** A camping kit with its own stove and pots works at any site.

### AppImage and Flatpak
**Meaning:** Two ways of distributing Linux desktop programs across distributions. An AppImage is a single runnable file carrying most of its dependencies, while a Flatpak is installed with a shared runtime and runs in a sandbox.
**Usage:** "The port ships as an AppImage, just make it executable and run it."
**Related:** self-contained app bundle, Linux port (native Linux build)
**Plain:** Two popular ways to package Linux programs so they work on many different Linux setups.
**Simple:** One is a lunch box with everything inside, the other a meal served using a shared, standard tray.

### copyright in porting
**Meaning:** The rules on who owns the original code, art, music and names, which limit what a port may distribute. Decompiled code derives from the original, so even a port without assets can carry legal risk.
**Usage:** "Don't commit any textures to the repo, copyright in porting is the reason players extract their own."
**Related:** DMCA takedown, fair use and interoperability exceptions, unofficial port (fan port), open-source license of a port (GPL, MIT)
**Plain:** The original work still belongs to its owner, even after someone makes it run elsewhere. That limits what may be shared.
**Simple:** Building a new shelf for someone's record collection doesn't make you the owner of the records.

### DMCA takedown
**Meaning:** A notice under the US Digital Millennium Copyright Act asking a hosting service to remove material claimed to infringe. Port and emulator repositories can be taken offline this way, and owners of the project may file a counter notice.
**Usage:** "The repo disappeared after a DMCA takedown, luckily people had local clones."
**Related:** cease and desist letter, copyright in porting, source code leak
**Plain:** A formal legal request telling a website to remove something because it is said to break copyright.
**Simple:** A landlord of a notice board takes a poster down after someone says it copies their artwork.

### fair use and interoperability exceptions
**Meaning:** Legal limits on copyright that in some countries allow analyzing software, for example to make other programs work with it. Their scope differs widely and rarely covers redistributing the original, so projects should get legal advice.
**Usage:** "An interoperability exception might cover the analysis, but not shipping their assets."
**Related:** copyright in porting, DMCA takedown, reverse engineering
**Plain:** Some laws let you study or use protected work for certain purposes without permission. What is allowed depends on where you are.
**Simple:** You may often measure a part to make something that fits it, but not mass-copy the owner's product.

### piracy and ROM distribution
**Meaning:** Sharing copyrighted games or their ROM images without permission. Serious decompilation, emulator and port projects ban links and uploads of such files and require users to dump their own copies, partly to protect the project.
**Usage:** "No ROM links in the chat, piracy gets the whole project shut down."
**Related:** copyright in porting, unofficial port (fan port), abandonware
**Plain:** Handing out copies of games that you don't have the right to share. A ROM is a file copy of a game's contents.
**Simple:** Singing a song from memory for friends is one thing, handing out photocopies of the whole songbook to strangers is another.

### cease and desist letter
**Meaning:** A formal demand from a rights holder or its lawyers to stop an activity, with legal action implied otherwise. For a volunteer port it often ends development, and it should be discussed with a lawyer before replying.
**Usage:** "The team got a cease and desist letter and pulled the downloads the same day."
**Related:** DMCA takedown, copyright in porting, unofficial port (fan port)
**Plain:** A written warning telling you to stop something or face legal trouble.
**Simple:** A neighbor's formal letter saying to stop using their driveway before they take it further.

### open-source license of a port (GPL, MIT)
**Meaning:** The terms under which a port's own code may be used and shared. The GPL requires distributed derivatives to offer source under the same terms, while MIT is permissive. Neither can license the original game's content.
**Usage:** "That renderer is GPL, so we can't copy it into our MIT project."
**Related:** copyright in porting, vendoring, fork
**Plain:** A license says what others may do with the code you wrote. It can't give away things that belong to someone else.
**Simple:** You can let friends borrow the frame you built, but not claim rights to the painting inside it.

### audio backend
**Meaning:** The part of a port or emulator that delivers generated sound to the host's audio system. Keeping it behind a small interface lets one code base use different libraries or system APIs on each platform.
**Usage:** "Switch the audio backend in settings if you hear crackling."
**Related:** audio buffer size, SDL_mixer and miniaudio, XAudio2 and DirectSound replacement
**Plain:** The piece that passes the program's sound on to your computer so you can hear it.
**Simple:** The delivery driver between the bakery and your door: swap drivers and the bread stays the same.

### audio buffer size
**Meaning:** The amount of sound prepared ahead of playback. Small buffers keep delay low but run dry and crackle if the port stalls, while large ones are safer but make sounds lag behind the action.
**Usage:** "Raise the audio buffer size a bit, the handheld can't keep up with such a tiny one."
**Related:** audio crackling (buffer underrun), audio backend, audio synchronization (sync to audio)
**Plain:** How much sound is lined up before it plays. Too little causes gaps, too much causes delay.
**Simple:** A water tank over a tap: a tiny one runs dry, a huge one delivers yesterday's water.

### audio synchronization (sync to audio)
**Meaning:** Pacing an emulator or recompiled program by how fast the sound device consumes samples, so emulation waits when the audio queue is full. It gives smooth sound, though video can judder when audio and display rates disagree.
**Usage:** "We sync to audio, so the game speed follows the sound card's clock."
**Related:** audio buffer size, vsync and refresh rate, audio crackling (buffer underrun)
**Plain:** The sound sets the tempo for the whole program, which keeps music free of breaks.
**Simple:** Rowers keeping time with the drum: they wait for the beat instead of rowing ahead.

### XAudio2 and DirectSound replacement
**Meaning:** Swapping Microsoft's Windows audio interfaces, the older DirectSound or the newer XAudio2, for a portable layer when porting. The replacement must reproduce looping, streaming, volume and 3D positioning the game relies on.
**Usage:** "The DirectSound replacement plays everything, but the looping points are slightly off."
**Related:** OpenAL, SDL_mixer and miniaudio, audio backend
**Plain:** Windows games often use Windows-only sound tools. To run elsewhere, those calls need stand-ins.
**Simple:** Replacing a built-in speaker system with a portable one that must still answer the same buttons.

### OpenAL
**Meaning:** A cross-platform programming interface for positional 3D audio, with sources, a listener and distance effects. Ports use an implementation such as OpenAL Soft to replace platform-specific 3D sound on several systems at once.
**Usage:** "We mapped the old 3D sound calls onto OpenAL, and footsteps pan correctly again."
**Related:** audio backend, XAudio2 and DirectSound replacement, SDL_mixer and miniaudio
**Plain:** A sound library that can make noises seem to come from a certain direction, on many kinds of computers.
**Simple:** A stage manager who places each sound somewhere around you, whichever theater the show visits.

### SDL_mixer and miniaudio
**Meaning:** Two portable open-source audio libraries often used in ports. SDL_mixer adds channel mixing and music playback on top of SDL, while miniaudio is a compact single-file library for playback, capture and mixing.
**Usage:** "For the port we dropped the vendor sound library and used miniaudio."
**Related:** audio backend, OpenAL, XAudio2 and DirectSound replacement
**Plain:** Ready-made tools that handle playing music and sound effects, so porters don't write that themselves.
**Simple:** Buying a ready-made mixing box instead of soldering one for every new room.

### XInput and DirectInput
**Meaning:** Windows interfaces for game controllers. DirectInput is the older, generic one, and XInput is the newer one for Xbox-style pads. Ports replace them with a portable library or make old games see modern controllers properly.
**Usage:** "The game only speaks DirectInput, so the triggers on this pad show up as one axis."
**Related:** SDL gamepad mapping (gamecontrollerdb), button prompts, dead zone
**Plain:** Two Windows methods for reading what you press on a controller. Older games may not understand newer pads without help.
**Simple:** Two kinds of wall sockets from different decades: new devices may need an adapter for the old one.

### networking replacement (online revival)
**Meaning:** Rebuilding a game's online features after the official services have shut down, by redirecting the game to new servers or swapping its network code for peer-to-peer or modern libraries. The old protocol usually has to be reverse engineered.
**Usage:** "The online revival works by patching the server address and reimplementing matchmaking."
**Related:** private server (server emulator), rollback netcode, reverse engineering
**Plain:** When a game's official online service closes, volunteers build another way for people to play together.
**Simple:** The town's only phone exchange closes, so neighbors set up their own switchboard using the same telephones.

### private server (server emulator)
**Meaning:** Community-written server software that imitates a game's official server so the original client keeps working. It is built by studying the protocol and behavior, and running one may breach the game's terms or copyright.
**Usage:** "The server emulator handles login and movement, but quests aren't implemented yet."
**Related:** networking replacement (online revival), reverse engineering, copyright in porting
**Plain:** A homemade stand-in for the company's game server. The game talks to it as if it were the real one.
**Simple:** An understudy playing the other side of a phone call, having learned all the expected answers.

### rollback netcode
**Meaning:** An online technique that predicts the other player's input, continues immediately and, if wrong, rewinds and replays frames. Adding it to a port requires deterministic game logic and fast saving and restoring of the full state.
**Usage:** "Rollback netcode is possible once we can snapshot the whole game state every frame."
**Related:** desync, fixed timestep, networking replacement (online revival)
**Plain:** The game guesses what the other player did so it feels instant, and quietly corrects itself if the guess was wrong.
**Simple:** Penciling in your friend's likely chess move to think ahead, then erasing and redoing if they chose another.

### Expansion Pak (N64 memory expansion)
**Meaning:** A Nintendo 64 accessory that doubled the console's memory from 4 to 8 megabytes. Some games required it and others used it for higher resolution, so emulators, recompilations and mods must state which memory size they assume.
**Usage:** "This mod needs the Expansion Pak, set the emulator to 8 MB."
**Related:** Nintendo 64 (N64), Transfer Pak and Rumble Pak (controller accessories), native code mod (code mod)
**Plain:** A plug-in that gave the old console more memory. Software has to know whether it is there.
**Simple:** An extra table in a workshop: some projects only fit when it's set up.

### native code mod (code mod)
**Meaning:** A modification written as compiled code that a recompiled or ported game loads as a library, hooking or replacing its functions. It can change behavior far beyond asset swaps, and runs with the same access as the game.
**Usage:** "The camera change ships as a code mod, drop it in the mods folder."
**Related:** static recompilation, feature flag, enhanced port
**Plain:** An add-on that contains real program code, so it can change how a game works. Only install ones you trust.
**Simple:** Adding a new gear inside a clock rather than just painting its face.
