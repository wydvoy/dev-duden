# Platform SDKs

### platform SDK (software development kit)
**Meaning:** The platform holder's package of libraries, tools, headers, samples and documentation for building console software. It is versioned, licensed and usually tied to specific hardware and firmware.
**Usage:** "Upgrade the platform SDK only after the build farm passes with the old version."
**Related:** toolchain, system libraries, API versioning, licence agreement
**Plain:** The console maker's package of code collections, tools, sample projects and documentation for building console games. Each version is licensed and usually tied to specific hardware and system software versions.
**Simple:** A model kit comes with parts, glue and instructions that fit only one model of airplane.

### SDK structure
**Meaning:** The layout of a platform SDK into target libraries, host tools, samples, headers and documentation. Structure matters because game code links target libraries but runs tools on the PC host.
**Usage:** "Keep platform-specific headers behind our abstraction; never include SDK headers in shared code."
**Related:** platform SDK, target libraries, host tools, abstraction layer
**Plain:** How a console development package is split into code for the console, tools for the PC, examples, headers (files describing what the code offers) and documentation. Game code runs on the console; tools run on the PC.
**Simple:** A toolbox has one tray of parts that go into the car and another tray of tools that stay in the garage.

### system library (OS library)
**Meaning:** A supplied library implementing console operating-system services such as files, memory, threads, networking and graphics. Games link these instead of using a general-purpose desktop OS.
**Usage:** "Use the system library allocator, not malloc, if you want memory accounted to the game process."
**Related:** platform SDK, OS services, memory model, linking
**Plain:** A code collection supplied with the console that provides system services like saving files, memory, networking and graphics. Games use it instead of a regular computer's operating system.
**Simple:** In a hotel, you ask the front desk for towels and keys instead of bringing your own, because the hotel runs things its way.

### first-party middleware
**Meaning:** Libraries written or endorsed by the platform holder for common needs such as video codecs, networking, physics helpers or UI. They are tested against the SDK but still need game-side integration testing.
**Usage:** "The first-party middleware handles entitlement checks, but our wrapper caches failures."
**Related:** platform SDK, third-party middleware, system libraries, integration
**Plain:** Ready-made code collections written or approved by the console maker for common needs like video playback or networking. They are tested with the console tools, but each game still has to test its own use of them.
**Simple:** A carmaker supplies its own approved roof rack. It fits the car, but you still check it holds your bikes.

### third-party middleware (platform middleware)
**Meaning:** Commercial or open-source libraries adapted for the console SDK, such as engines, renderers and audio tools. Middleware exposes platform differences that games inherit even when hidden.
**Usage:** "Third-party middleware abstracts the PC port, but its console backend still needs profiling."
**Related:** game engine, abstraction layer, platform SDK, porting
**Plain:** Code collections from outside companies or open projects, such as game engines or audio tools, adapted for a console. Console differences can still leak through and affect the game.
**Simple:** A universal phone charger works with many phones, but one model still charges slower through it.

### target libraries
**Meaning:** Prebuilt libraries that run on the console, linked into the game executable or loaded as modules. They must match the SDK version, architecture and calling conventions of the target.
**Usage:** "A target library built against the old SDK will not link with the new headers."
**Related:** SDK structure, linking, platform SDK, ABI
**Plain:** Prebuilt code collections that run on the console itself, built into the game or loaded while it runs. They must match the exact console tool version and hardware they target.
**Simple:** Lego bricks fit only Lego sets. A brick from a different brand looks similar but won't snap in.

### host tools
**Meaning:** PC programs supplied with the SDK for building assets, packaging, deploying and profiling. Host tools run on the workstation, never on the console itself.
**Usage:** "Run the host tools asset validator before packaging, or the console build will be rejected."
**Related:** SDK structure, asset pipeline, packaging tools, target manager
**Plain:** PC programs that come with the console development package for preparing game files, packaging, sending builds to the console and measuring speed. They run on the PC, never on the console.
**Simple:** A baker's mixer and oven stay in the kitchen; only the finished cake gets delivered to the party.

### shader compiler (platform shader compiler)
**Meaning:** The tool translating shader source into console GPU bytecode for a specific shader model and architecture. Compiler version and optimisation flags affect performance and correctness.
**Usage:** "The new shader compiler reordered our math and exposed a precision bug."
**Related:** shader model, GPU bytecode, toolchain, performance
**Plain:** The tool that translates shader code (small drawing programs) into the exact instructions a console's graphics chip understands. Its version and settings can change both speed and results.
**Simple:** A translator turns your recipe into another language. A different translator words it differently, and one step comes out slightly wrong.

### asset compiler (asset cooker, content builder)
**Meaning:** A host tool converting source assets into packed, optimised, console-ready data. It handles compression, alignment, streaming metadata and platform content limits.
**Usage:** "The asset compiler rejects textures that exceed the console's maximum dimension."
**Related:** host tools, cooking, packaging, streaming
**Plain:** A PC tool that turns original game files, like images and models, into packed, console-ready data. Along the way it shrinks files, lines them up properly and checks console limits.
**Simple:** A moving company packs your belongings into labeled boxes that fit the truck, refusing a couch too big for the door.

### cooking (content cooking)
**Meaning:** Transforming authored assets into the binary format the console loads at runtime. Cooked data is platform-specific even when source assets are shared across platforms.
**Usage:** "Cook the console assets separately; the PC cooked format will not load on the kit."
**Related:** asset compiler, platform conversion, packaging, build pipeline
**Plain:** Converting the game's original art and sound files into the exact format a specific console loads while the game runs. The original files can be shared, but each console needs its own converted version.
**Simple:** One cake recipe gets baked into round pans for one party and square pans for another; the batter is the same.

### packaging tool (package builder)
**Meaning:** A host tool assembling game code and cooked assets into an installable console package. It applies manifest data, signing options and content layout rules.
**Usage:** "Run the packaging tool in clean mode so stale files do not enter the submission."
**Related:** host tools, package format, signing, store packaging
**Plain:** A program on a developer's computer bundles a game's code and prepared art and sound into one installable console package. It follows the game's settings file, signing choices and rules for where files go.
**Simple:** You drop the level files, music and game program into one box, seal it, and label it ready to install.

### deployment tool
**Meaning:** An SDK utility that installs a package onto a devkit or testkit and launches it. It may support incremental deployment, rebooting and log capture.
**Usage:** "The deployment tool left the previous version running, so reboot the kit first."
**Related:** target manager, deployment, devkit, package
**Plain:** A tool from the console maker's kit copies a game package onto a test console and starts it. It may send only changed parts, restart the console and collect its logs.
**Simple:** You click one button on your laptop, and the test console in the corner installs the new build and starts the game.

### profiling tools (performance analyser)
**Meaning:** SDK instruments measuring CPU, GPU, memory, storage and network behaviour on target hardware. Console profilers report fixed-budget usage that PC tools cannot infer.
**Usage:** "Open the capture in the profiling tools and sort GPU passes by duration."
**Related:** platform graphics, hardware budgets, performance counters, devkit
**Plain:** Tools from the console maker that measure how hard the processor, graphics chip, memory, storage and network work on the real console. They show how much of the console's fixed limits a game uses.
**Simple:** A racing game stutters on one track. The tool shows a chart where drawing shadows takes most of each frame.

### crash analysis tool (crash viewer)
**Meaning:** A host tool that opens console crash dumps with symbol files and shows stacks, threads and registers. It is the standard path from on-kit failure to source line.
**Usage:** "Load the dump into the crash analysis tool before assigning the bug."
**Related:** crash dump, symbol file, remote debugging, diagnostics
**Plain:** A program on a developer's computer opens the record left when a game crashes on a console. Using matching name files, it shows which functions were running, so engineers can trace the crash to a code line.
**Simple:** The game froze on the test console. The developer opens the saved crash record and sees the exact line that broke.

### API versioning (SDK versioning)
**Meaning:** The scheme by which a platform evolves SDK APIs across releases without breaking shipped games. Version numbers signal compatibility, deprecations and required firmware.
**Usage:** "That API changed name in the latest SDK versioning pass, so update the wrapper once."
**Related:** platform SDK, deprecation, backward compatibility, firmware
**Plain:** The way a console maker changes its programming tools across releases while keeping games that already shipped working. Version numbers show what still fits together, what will be removed, and which console system software is needed.
**Simple:** A game bought last year still runs after the console gets new features, and the box label says which update you need.

### SDK release (SDK version)
**Meaning:** A numbered, tested release of platform libraries and tools for a defined console generation. Studios pin a release per project and milestone rather than tracking latest blindly.
**Usage:** "Pin the SDK release in the project manifest so every build machine matches."
**Related:** API versioning, toolchain pairing, compatibility, release notes
**Plain:** A numbered, tested bundle of the console maker's code and tools for one console family. Studios lock each project to a chosen release instead of always grabbing the newest one.
**Simple:** Every computer on the team builds the game with toolkit version 4.2, even after version 4.3 comes out.

### toolchain pairing (SDK/toolchain pairing)
**Meaning:** The requirement that a specific SDK release works with particular compiler, linker and host-tool versions. Mixing generations causes opaque link, ABI or packaging failures.
**Usage:** "Toolchain pairing forbids the newer compiler with this SDK, whatever the IDE suggests."
**Related:** platform SDK, compiler version, ABI, build configuration
**Plain:** A specific release of the console maker's kit only works with certain versions of the build programs. Mixing versions from different generations causes confusing errors when the game is joined together or packaged.
**Simple:** A team installs the newest build program with an older console kit, and the game refuses to build with a baffling error.

### toolchain (development toolchain)
**Meaning:** The compiler, linker, assembler, libraries and utilities that turn source into a console executable. Console toolchains are platform-supplied and target-specific, not general desktop defaults.
**Usage:** "The console toolchain rejects the extension our PC compiler accepted silently."
**Related:** platform SDK, target libraries, compiler, linker
**Plain:** The set of programs that turn written code into a game the console can run, including the translator, the piece-joiner and supporting code. For consoles, the console maker supplies it for that machine.
**Simple:** You type your game's code, press Build, and the console maker's programs turn it into a file the console can play.

### compiler version pinning
**Meaning:** Fixing the exact compiler release a project uses for a target. Unpinned upgrades can change optimisation, ABI, shader output and floating-point behaviour.
**Usage:** "Compiler version pinning saved us when an upgrade changed inlining across the engine."
**Related:** toolchain pairing, reproducibility, build configuration, optimisation
**Plain:** Locking a project to one exact release of the program that turns code into a runnable game. Upgrading without that lock can quietly change speed, how data is arranged, graphics output and math results.
**Simple:** The team writes down translator version 12.1. A new version comes out, but every build keeps using 12.1.

### headers (SDK headers)
**Meaning:** The C/C++ declarations exposing platform APIs to game code. Console headers often hide implementation details behind opaque handles and versioned structs.
**Usage:** "Include the SDK headers last; they define macros that pollute the shared code."
**Related:** platform SDK, API surface, abstraction layer, system libraries
**Plain:** Files of code declarations that let game code use the console's built-in features (written in C or C++, common game languages). They often hide inner workings, giving the game only opaque tickets (handles) to refer to things.
**Simple:** Like a restaurant menu: the game sees dish names it can order, but never the kitchen's recipes.

### API surface
**Meaning:** The full set of public functions, types and constants a platform SDK exposes. A small, stable surface is replaced on PC by dozens of operating-system APIs.
**Usage:** "Keep the API surface behind our platform layer so the port stays a backend swap."
**Related:** headers, abstraction layer, platform SDK, porting
**Plain:** Every public function, data type and fixed value that a console maker's kit offers to game code. On PC, the same jobs are spread across many separate operating-system features.
**Simple:** A console kit is like one remote with a set number of buttons; everything the game can ask for is on it.

### stub library (stub SDK)
**Meaning:** Placeholder implementations of platform APIs letting code compile or run on a host PC without console hardware. Stubs log calls or return canned results instead of real services.
**Usage:** "The stub library returns fake achievements, so never trust host results for entitlement logic."
**Related:** simulator, mock service, host build, platform abstraction
**Plain:** Stand-in code that pretends to be the console's features so a game can build or run on a normal computer without console hardware. It records requests or gives back pretend answers instead of real ones.
**Simple:** On a laptop, the game asks for trophies and always hears "you have three," though no real console was asked.

### mock service (mock platform service)
**Meaning:** A fake implementation of a platform service, such as accounts or saves, designed for host testing. Mocks must simulate errors and offline states, not only success.
**Usage:** "Extend the mock service to fail sign-in, or the offline path will never be tested."
**Related:** stub library, simulator, platform services, error handling
**Plain:** A pretend version of a console service, like accounts or saved games, built for testing on a normal computer. It should also act out failures and being offline, not just successes.
**Simple:** A tester flips a switch so pretend sign-in fails, and checks the game shows a friendly offline message.

### sample code (samples)
**Meaning:** Platform-supplied example programs demonstrating API use, often minimal and intentionally incomplete as games. Samples show correct ordering, lifetime and error handling for system calls.
**Usage:** "Copy the sample's suspend handling exactly; the docs omit the resume ordering."
**Related:** documentation, reference implementation, system calls, tutorials
**Plain:** Small example programs from the console maker showing how to use its features. They are not full games, but show the right order, timing and error handling for requests to the system.
**Simple:** Like a tiny demo recipe showing exactly when to pause the oven, copied into a big dinner plan.

### reference implementation
**Meaning:** A complete platform or middleware implementation showing intended API usage patterns. It is authoritative for ordering and lifecycle even when performance is not game-ready.
**Usage:** "Follow the reference implementation for package mounting; our first attempt leaked handles."
**Related:** sample code, documentation, lifecycle, handles
**Plain:** A complete working version from the console maker or a tool vendor that shows the intended way to use its features. It is trusted for the right order of steps, even if too slow for a real game.
**Simple:** Like a model kitchen in a furniture store: maybe not fancy, but shows exactly where every cabinet belongs.

### documentation (SDK documentation)
**Meaning:** Platform-holder manuals, API references and guides describing libraries, tools and rules. Console documentation is the contract for behaviour that differs from PC norms.
**Usage:** "The documentation says the call is asynchronous, so do not block the render thread."
**Related:** sample code, API reference, platform SDK, guidelines
**Plain:** The manuals, feature lists and guides from the console maker describing its code, tools and rules. They define how the console behaves where it differs from what PC developers expect.
**Simple:** The manual says saving happens in the background, so the developer keeps the game moving instead of freezing it while waiting.

### API reference
**Meaning:** The precise listing of functions, parameters, return codes and lifetime rules for an SDK. Error codes and threading guarantees live here, not in tutorials.
**Usage:** "Check the API reference for the exact error code before retrying the save."
**Related:** documentation, system calls, error codes, headers
**Plain:** The exact listing of every function, its inputs, the codes it returns and how long things stay valid in a console kit. Error meanings and rules about running tasks at once are found here, not in tutorials.
**Simple:** Saving fails with code 7. The developer looks it up and learns it means "disk full," not "try again."

### release notes
**Meaning:** A per-release list of changes, fixes, deprecations and known issues for SDK components. Engineers check them before upgrading because silent behaviour changes are common.
**Usage:** "The release notes warn that the allocator now fails instead of returning null."
**Related:** SDK release, API versioning, deprecation, known issues
**Plain:** A list for each kit release of what changed, what was fixed, what will be removed and what is known to be broken. Engineers read it before upgrading, because behavior can change without warning.
**Simple:** Before updating, you read the note: "Loading now stops with an error instead of returning nothing." You fix your game first.

### deprecation (API deprecation)
**Meaning:** Marking an API as scheduled for removal in a future SDK while it still works now. Deprecations warn teams to migrate before a forced upgrade.
**Usage:** "That save API is in deprecation, so move to the versioned save calls now."
**Related:** API versioning, migration, backward compatibility, release notes
**Plain:** Marking a feature in a console kit as planned for removal in a later release, while it still works today. It warns teams to switch before they are forced to upgrade.
**Simple:** The save button still works, but a sticky note says "gone next year, use the new button."

### migration guide (upgrade guide)
**Meaning:** Instructions for moving a project from one SDK release to the next, listing breaking changes and replacement patterns. Budget migration time; it is rarely a header-only change.
**Usage:** "Follow the migration guide for the new memory allocator before touching gameplay code."
**Related:** SDK upgrade, API versioning, deprecation, breaking change
**Plain:** Step-by-step instructions for moving a project from one kit release to the next, listing what will break and what to use instead. The work usually takes more than a quick edit.
**Simple:** Moving to a new house: the guide says the old fuse box is gone and shows which new switch replaces each fuse.

### SDK upgrade (platform SDK upgrade)
**Meaning:** Adopting a newer platform SDK release, including toolchain, libraries, samples and firmware expectations. Upgrades require full regression on kits, not a PC compile check.
**Usage:** "Schedule the SDK upgrade between milestones, with a week for kit regression."
**Related:** migration guide, toolchain pairing, regression testing, firmware
**Plain:** Moving a game to a newer console kit release, including its build programs, code, examples and required console system software. Afterwards the game must be fully retested on real consoles, not just built on a PC.
**Simple:** The team installs the new kit, then plays every level again on real consoles to catch anything that broke.

### breaking change (API break)
**Meaning:** An SDK change invalidating existing code, binaries or assets, such as altered layouts, removed calls or new signing rules. Console SDK breaks are managed by version pinning.
**Usage:** "The allocator layout is a breaking change, so every target library must rebuild."
**Related:** API versioning, deprecation, ABI, migration guide
**Plain:** A change in a console kit that makes existing code, built files or game content stop working, such as removed features or new signing rules. Teams handle this by locking to a chosen kit version.
**Simple:** After an update, the old "save game" request no longer exists, and the game won't build until it is changed.

### ABI (application binary interface)
**Meaning:** The agreed binary conventions for calling code across libraries: register use, struct layout, alignment and ownership. Mismatched ABIs link or load yet corrupt memory silently.
**Usage:** "Never mix libraries built with different ABI settings, even if the linker accepts them."
**Related:** toolchain pairing, system libraries, linking, calling convention
**Plain:** The low-level agreement on how separately built pieces of code pass data, arrange information in memory and decide who cleans it up. If pieces disagree, they may still join and run but quietly damage memory.
**Simple:** Two people pack a shared suitcase with different rules for which pocket holds what, and everything ends up in the wrong place.

### calling convention
**Meaning:** The rules for passing arguments, returning values and preserving registers in a platform ABI. Console calling conventions differ from desktop defaults and are fixed by the toolchain.
**Usage:** "The middleware used the wrong calling convention and corrupted the stack on entry."
**Related:** ABI, toolchain, platform SDK, function pointers
**Plain:** Rules for how one piece of code hands inputs to another, gets an answer back, and keeps the caller's working notes safe. Consoles have their own rules, set by their build tools.
**Simple:** One player passes a ball left-handed, the other expects it on the right, so the ball drops and the play falls apart.

### static linking (static libraries)
**Meaning:** Copying library code directly into the game executable at link time. Console games usually link platform and middleware libraries statically for a self-contained package.
**Usage:** "Static linking bloats the executable, so strip symbols into a separate file."
**Related:** linking, target libraries, executable, package size
**Plain:** Copying a library's code (reusable code from others) straight into the game's program file while it is built. Console games usually do this, so the package carries everything it needs.
**Simple:** Instead of borrowing the neighbor's ladder each time, you buy one and keep it in your own garage.

### dynamic linking (shared libraries, modules)
**Meaning:** Loading library code at runtime from a separate module rather than embedding it. Consoles restrict dynamic loading far more than PC, tied to signing and sandbox rules.
**Usage:** "Dynamic linking is not a free escape hatch here; unsigned modules will not load."
**Related:** static linking, module loading, signing, sandboxing
**Plain:** Loading a library (reusable code) from a separate file while the game runs, instead of building it into the game. Consoles allow this much less than PCs, and only for files carrying the console maker's official approval.
**Simple:** A game tries to load an extra add-on file mid-play, and the console refuses because it has no official stamp.

### library version skew
**Meaning:** Linking or loading libraries built against incompatible SDK releases. Symptoms range from link errors to subtle struct-layout corruption at runtime.
**Usage:** "Version skew between the engine and middleware explains the phantom crash."
**Related:** ABI, toolchain pairing, SDK release, breaking change
**Plain:** Joining or loading pieces of code that were built with console kit releases that don't match. Problems range from build errors to hidden memory mix-ups that appear while the game is running.
**Simple:** Two puzzle halves from different printings look alike, but the pieces almost fit and the picture comes out scrambled.

### SDK licence check
**Meaning:** Runtime or build-time validation that the builder is licensed for the SDK and target. Checks can block builds, deployment or tool execution when accounts lapse.
**Usage:** "The SDK licence check failed on the build machine after the organisation rename."
**Related:** licence server, provisioning, platform SDK, developer account
**Plain:** A check, while building or running tools, that the developer has a valid license for the console kit and target console. When an account lapses, it can stop builds, installs or tools from working.
**Simple:** The studio's license runs out overnight, and in the morning the build button just says "not licensed."

### evaluation kit (evaluation SDK)
**Meaning:** A limited SDK or devkit offered to prospective partners for feasibility assessment. Evaluation terms usually forbid shipping and restrict documentation access.
**Usage:** "The evaluation kit proves throughput, but it cannot produce a submission build."
**Related:** devkit, licence agreement, confidentiality, platform SDK
**Plain:** A limited console kit or test console given to possible partners so they can check whether their game idea is doable. Its terms usually forbid releasing a game with it and limit the manuals they can read.
**Simple:** Like a test drive: you can see how fast the car goes, but you can't drive it home.

### platform abstraction layer (platform layer, HAL)
**Meaning:** Game-engine code isolating platform APIs behind a small internal interface, with one backend per target. It is what makes a PC-to-console port a backend exercise instead of a rewrite.
**Usage:** "Put every SDK call behind the platform abstraction layer before adding the console backend."
**Related:** API surface, stub library, porting, system libraries
**Plain:** Game-engine code that hides each console's own features behind one small shared set of requests, with a separate version per platform. Moving a PC game to a console then means writing a new version, not redoing everything.
**Simple:** Like a universal phone charger: the cable stays the same, and you only swap the plug for each country.

### platform backend
**Meaning:** The implementation of a game's platform layer using a specific SDK's calls. Each backend owns threads, files, graphics, input and services for its target.
**Usage:** "The console backend reuses gameplay but rewrites memory, suspend and package handling."
**Related:** platform abstraction layer, porting, system calls, platform SDK
**Plain:** The version of a game's platform layer written with one console maker's kit. It handles that machine's background tasks, files, graphics, controls and online services.
**Simple:** The game says "save now"; on one console a special helper does it one way, on another console a different helper does it.

### feature detection (capability detection)
**Meaning:** Querying at runtime which hardware or OS features a console supports, such as storage speed or display modes. Console feature sets vary by model where PC code assumes one machine.
**Usage:** "Use feature detection for the enhanced model; do not branch on the marketing name."
**Related:** kit configuration, hardware model, compatibility, system libraries
**Plain:** Asking the console, while the game runs, which hardware or system features it has, such as storage speed or screen modes. Models in the same family can differ, while PC code often assumes one fixed machine.
**Simple:** The game asks the console "can you show sharper graphics?" The newer model says yes, so the game turns them on.

### SDK-provided middleware versus engine middleware
**Meaning:** The distinction between platform-holder libraries and game-engine middleware that both sit under gameplay. Confusing the two blames the wrong vendor for platform behaviour.
**Usage:** "Ask whether that video failure is platform middleware or our engine's decoder."
**Related:** first-party middleware, third-party middleware, platform SDK, game engine
**Plain:** The difference between support code from the console maker and support code that comes with the game engine, which both sit beneath the game itself. Mixing them up means blaming the wrong company for a problem.
**Simple:** A cutscene video won't play. The team first checks whether the console's player or their engine's own player is at fault.

### documentation terms (platform terminology)
**Meaning:** The platform holder's precise words for concepts that sound generic on PC, such as package, entitlement or suspend. Using the platform term matters in support, certification and store tooling.
**Usage:** "Use the documentation term 'package', not 'installer', in the submission report."
**Related:** documentation, API reference, platform holder, certification
**Plain:** The console maker's exact words for ideas that sound ordinary on PC, such as package, entitlement (the right to use content) or suspend. Using their words matters when talking to support, passing approval checks and using store tools.
**Simple:** In the release form, the team writes "package" like the console maker does, not "installer," so reviewers know what they mean.

### known issues (SDK known issues)
**Meaning:** Documented SDK defects or limitations with workarounds, listed per release. Reading them prevents rediscovering platform bugs as if they were game bugs.
**Usage:** "The known issues list already covers that profiler hang on the current SDK."
**Related:** release notes, workarounds, platform SDK, debugging
**Plain:** A list for each console kit release of bugs and limits the maker already knows about, with ways around them. Reading it stops teams from chasing the maker's bugs as if they were their own.
**Simple:** A tool keeps freezing. The developer checks the list and finds it's already reported, with a way around it.

### workaround (platform workaround)
**Meaning:** A game-side adjustment avoiding a documented or observed platform limitation without changing the platform. Workarounds must be isolated and removed when the platform fixes the cause.
**Usage:** "Keep the framebuffer workaround behind a flag until the next SDK fixes the driver."
**Related:** known issues, platform SDK, technical debt, conditional compilation
**Plain:** A change in the game that avoids a known problem in the console's system without fixing the console itself. It should be kept separate and removed once the console maker fixes the cause.
**Simple:** A door sticks, so you put a small wedge in it and take the wedge out once the landlord fixes the hinge.

### SDK symbol packages (symbol bundles)
**Meaning:** Debug symbol sets shipped alongside an SDK release for libraries and system components. They let crash stacks cross from game code into platform libraries.
**Usage:** "Install the SDK symbol packages or crashes inside system libraries stay nameless."
**Related:** symbol file, crash dump, platform SDK, debugging
**Plain:** Name files for the console maker's own code, released with each kit version. With them, crash reports can show function names inside the console's code, not just inside the game.
**Simple:** A crash report shows "unknown" where the console's code broke. After installing the name files, it shows the actual function name.

### SDK installation (tool installation)
**Meaning:** Installing platform tools, licences and target libraries on a workstation or build machine. Console SDK installs are often entitlement-gated and machine-bound.
**Usage:** "SDK installation needs admin rights because it registers the target manager service."
**Related:** devkit provisioning, licence server, build farm, toolchain pairing
**Plain:** Setting up the console maker's tools, licenses and code on a developer's computer or build machine. Access usually requires permission, and the install is often tied to one specific machine.
**Simple:** A new developer joins, gets approved, and installs the console tools, which only work on that one work computer.

### version stamp (build stamp)
**Meaning:** Metadata recording SDK, toolchain and source versions inside a build or package. Stamps make a reproduced bug report actionable months later.
**Usage:** "Check the version stamp in the crash report before arguing about which SDK built it."
**Related:** reproducibility, build metadata, SDK release, diagnostics
**Plain:** Information saved inside a built game or package recording which kit, build programs and code versions made it. It lets someone recreate and fix a reported bug long afterwards.
**Simple:** Months later, a bug report arrives. The label inside the game shows exactly which tool versions built it, so the team rebuilds that copy.

### Steamworks (Steamworks SDK)
**Meaning:** Valve's SDK and partner backend for shipping on Steam, giving games APIs for achievements, stats, leaderboards, cloud saves, lobbies and matchmaking, networking, Workshop, DLC ownership checks and DRM wrapping.
**Usage:** "Hook the achievement unlocks into Steamworks and test them with the dev app ID first."
**Related:** achievements (platform achievements), cloud saves (save sync, online save storage), Steam Workshop, platform SDK (software development kit)
**Plain:** The toolkit Valve gives game makers to connect their game to Steam features like achievements, saved games in the cloud and online play.
**Simple:** Like the socket that lets an appliance plug into a house's power and plumbing: the game plugs into Steam's features through it.

### Microsoft GDK (Game Development Kit)
**Meaning:** Microsoft's unified game development kit for Xbox consoles and Windows PC, providing common APIs for Xbox services, input, storage and packaging so one codebase can target Xbox Series X|S and PC through the Microsoft Store and PC Game Pass.
**Usage:** "Moving to the GDK means the PC and Xbox builds share the same save and achievement code."
**Related:** platform SDK (software development kit), achievements (platform achievements), cloud saves (save sync, online save storage), Steamworks (Steamworks SDK)
**Plain:** Microsoft's toolkit for making games that run on Xbox consoles and Windows PCs using mostly the same code.
**Simple:** Like one recipe written so it works in two different kitchens, the console's and the PC's, with only small adjustments.

### DirectStorage (low-overhead storage API)
**Meaning:** A Windows and Xbox API for issuing large batches of small asset reads to fast NVMe storage with little CPU overhead, optionally decompressing data on the GPU or in hardware, so games can stream assets at SSD speeds.
**Usage:** "With DirectStorage we queue thousands of tile reads per frame and decompress them on the GPU."
**Related:** asset streaming, hardware decompression unit (decompression block), NVMe, I/O queue
**Plain:** A system that lets games load lots of small pieces of data from a fast drive very quickly, without tying up the main processor.
**Simple:** Like a conveyor belt from the warehouse straight to the shelves, instead of staff carrying boxes one at a time.

### GDKX (GDK with Xbox Extensions)
**Meaning:** The extended edition of the Microsoft Game Development Kit that adds what is needed to build for Xbox consoles. Unlike the public GDK for PC games, it is available only to developers approved through a Microsoft programme.
**Usage:** "The PC build uses the public GDK; only the console agents have GDKX installed."
**Related:** Microsoft GDK, ID@Xbox, development kit, provisioning
**Plain:** The version of Microsoft's game toolkit that also covers Xbox consoles and is only given to approved studios.
**Simple:** The public cookbook is in every shop, but the chapter for the restaurant kitchen goes only to hired cooks.

### MicrosoftGame.config (game config manifest)
**Meaning:** The XML manifest of a Microsoft GDK title. It declares identity, version, executables, store and title IDs, shell images and optional features, and the tools generate the app package manifest from it.
**Usage:** "Sign-in fails because the title ID in MicrosoftGame.config belongs to the old sandbox."
**Related:** Microsoft GDK, package manifest, title ID, MSIXVC
**Plain:** A settings file that tells Xbox and Windows the game's name, version, icons and features.
**Simple:** The label on a parcel: sender, contents and handling notes, read before anyone opens the box.

### ID@Xbox (independent developer programme)
**Meaning:** Microsoft's programme that lets independent developers self-publish digital games on Xbox and Windows. Members get access to the console tools and Xbox services, and since December 2026 they can activate a retail console as a development kit instead of waiting for dedicated hardware.
**Usage:** "Our ID@Xbox application is approved, so we can activate the office console as a kit today."
**Related:** GDKX, platform concept approval, development kit
**Plain:** A programme that lets small studios release their own games on Xbox without a big publisher.
**Simple:** A market that gives small home bakers their own stall instead of making them sell through a supermarket.

### Xbox Developer Mode (Dev Mode, retail dev mode)
**Meaning:** A mode that turns a retail Xbox into a test device for Universal Windows Platform apps after activation with a developer account. Retail games do not run until the console is switched back. It is separate from the newer option for ID@Xbox members to activate a retail console as a development kit.
**Usage:** "Developer Mode is fine for the media app, but the GDK game needs a real development kit."
**Related:** development kit, retail kit, homebrew, ID@Xbox
**Plain:** A setting that lets you test your own apps on an ordinary Xbox bought in a shop.
**Simple:** A cinema closed for rehearsals: you can try your own show on the stage, but no films run until it reopens.

### GameInput (Microsoft GameInput API)
**Meaning:** A Microsoft input API for Windows and Xbox that delivers gamepads, keyboards, mice, sticks and wheels through one consistent stream of readings. PC games that use the redistributable version should install it with their setup.
**Usage:** "Move to GameInput so wheels and gamepads go through the same code path."
**Related:** XInput, DirectInput, Microsoft GDK, input abstraction layer
**Plain:** One common way for games on Windows and Xbox to read all kinds of controllers.
**Simple:** One reception desk that takes calls, letters and visitors instead of three separate offices.

### GNM and GNMX (PlayStation 4 graphics APIs)
**Meaning:** The publicly known names of the PlayStation 4's graphics interfaces: GNM is the thin low-level API close to the GPU, and GNMX is a more convenient layer on top. Documentation is limited to licensed developers.
**Usage:** "The talk compares GNM's explicit control with what Vulkan gives you on PC."
**Related:** graphics API, driver overhead, explicit versus implicit graphics APIs, NVN
**Plain:** The names of the tools PlayStation 4 games use to talk to the graphics chip, one basic and one easier.
**Simple:** A manual and an automatic gearbox for the same engine.

### NVN (Nintendo Switch graphics API)
**Meaning:** The publicly known name of the low-level graphics API that NVIDIA created for the Nintendo Switch. Engines often support it next to Vulkan, which the console also offers; the detailed documentation is only for licensed developers.
**Usage:** "The renderer has a Vulkan backend for PC and an NVN backend for Switch."
**Related:** graphics API, GNM and GNMX, platform backend, pipeline state object
**Plain:** The name of a graphics interface built specially for the Nintendo Switch.
**Simple:** A steering wheel designed for exactly one car, so it fits better than a universal one.

### game engine
**Meaning:** A reusable base for rendering, physics, audio, input and tools, such as Unreal or Unity. Console support comes through licensed platform modules, but saves, sign-in, performance and certification still need the team's own work.
**Usage:** "The engine supports the console, but you only get that module after platform approval."
**Related:** platform abstraction layer, middleware license, platform backend, access-controlled repository (console source access)
**Plain:** A game engine is ready-made software that handles the common jobs of a game.
**Simple:** A rented film studio with lights and cameras: you still write and shoot your own movie.

### API (application programming interface)
**Meaning:** On a console, the functions and data types the platform SDK offers to games for things like graphics, saves, users and networking. Using them as documented, including error results, is often what certification tests.
**Usage:** "The save API returns an error when storage is full, and we ignore it."
**Related:** API reference, API surface, deprecation (API deprecation), system call (syscall)
**Plain:** An API (application programming interface) is the list of things a program may ask the console's system to do, and how to ask.
**Simple:** The buttons on a vending machine: you use those, without reaching into the machinery.

### compiler (console compiler)
**Meaning:** The tool that turns source code into machine code for a console, usually a platform-supplied version of Clang or Microsoft's compiler pinned to an SDK. Differences from the PC compiler often surface as build errors in ports.
**Usage:** "It builds with MSVC, but the console's Clang rejects that template."
**Related:** compiler version pinning, cross-compilation, toolchain pairing (SDK/toolchain pairing), linker (console linker)
**Plain:** A compiler translates what programmers write into instructions the console can run.
**Simple:** A translator the console maker sends you: a slightly different one may object to phrases others let pass.

### linker (console linker)
**Meaning:** The tool that combines compiled objects, engine and middleware libraries and platform stubs into the title's executable. Library version mismatches and missing platform libraries typically show up here.
**Usage:** "Unresolved symbol at link time, the physics library was built for the old SDK."
**Related:** compiler (console compiler), static linking (static libraries), stub library (stub SDK), library version skew
**Plain:** A linker joins all the separately built pieces of a program into one file that can run.
**Simple:** A bookbinder who sews chapters into a book and complains when a referenced chapter is missing.

### executable format (ELF, SELF, NSO, XEX)
**Meaning:** The file layout of program code. PlayStation uses signed ELF variants called SELF, Switch uses NSO, Xbox 360 used XEX, and current Xbox uses the Windows PE format.
**Usage:** "The symbol tool wants the unsigned ELF, not the SELF from the package."
**Related:** package signing (signing the package), symbol file (debug symbols), ABI (application binary interface), linker (console linker)
**Plain:** These are different file types that hold a program, each understood by its own machine.
**Simple:** Music on vinyl, cassette or CD: each player accepts only its own kind.

### cross-compilation
**Meaning:** Building on a development PC for hardware with a different system, which is the normal case for consoles. Build tools that run on the PC must be kept apart from code that runs on the console.
**Usage:** "The asset generator is being cross-compiled for the console, but it has to run on the host."
**Related:** host tools, target libraries, CMake console toolchain file, deploy (deployment)
**Plain:** You build the program on one computer so that it runs on a different machine.
**Simple:** Writing a recipe and preparing the dough at home, to be baked in a very different oven elsewhere.

### build configuration (debug, profile, retail)
**Meaning:** A named set of compiler settings, defines and libraries. Debug helps find bugs, profile is optimized but keeps measurement hooks, and retail is what ships, with debug features stripped out.
**Usage:** "Don't measure frame time in debug, use the profile configuration."
**Related:** debug code in retail build (retail build hygiene), devkit extra memory (debug memory mode), symbol file (debug symbols), release candidate (RC)
**Plain:** The same game can be built in different ways: one for finding mistakes, one for measuring speed and one for players.
**Simple:** A car in the workshop with panels off, on the test track with sensors, and in the showroom.

### access-controlled repository (console source access)
**Meaning:** A code repository or folder, often holding engine platform support, that only accounts verified as licensed for that console may read. It protects confidential SDK material, so such code must not be copied into shared repositories.
**Usage:** "You'll see the console folder once the platform holder confirms your account to the engine vendor."
**Related:** non-disclosure agreement (NDA), confidentiality (confidential information), developer account, game engine
**Plain:** Some program code is kept behind a lock, and only approved people may see it.
**Simple:** A staff-only room: you get a key after someone confirms you work there.

### FMOD and Wwise
**Meaning:** Two common audio middleware systems where sound designers build events and mixes and code triggers them. Console builds use licensed platform versions and must respect memory, voice and loudness budgets.
**Usage:** "The designer updated the Wwise bank, but we didn't rebuild it for the Switch."
**Related:** middleware license, audio budget (audio memory and CPU), voice budget (voice channels), console loudness target (integrated loudness target)
**Plain:** These are ready-made sound systems that games use to play music and effects at the right moments.
**Simple:** A sound desk where the designer sets up every effect, and the game just presses the right button.

### Havok and Jolt Physics
**Meaning:** Physics libraries for collisions, rigid bodies and characters: Havok is commercial, Jolt is open source. Console teams care about their multithreading, memory use and whether results stay deterministic.
**Usage:** "Give Jolt its own job threads and check the memory it takes in the big brawl."
**Related:** third-party middleware (platform middleware), CPU budget (processor budget), thread model (console threading), middleware license
**Plain:** These are ready-made software packages that make things fall, bump and roll believably in games.
**Simple:** Hiring a specialist to handle all the collisions so you don't have to work out each bounce.

### SDL (Simple DirectMedia Layer on consoles)
**Meaning:** An open library for windows, input, audio and more. Public releases cover desktop and mobile, while ports for closed consoles are shared privately with licensed developers because they contain confidential SDK details.
**Usage:** "The game is built on SDL, so ask for the console port once our developer access is approved."
**Related:** SDL gamepad support (SDL controller mapping), platform abstraction layer, non-disclosure agreement (NDA), Steamworks (Steamworks SDK)
**Plain:** SDL is a free toolkit that helps one game work on many machines. Its console versions are only for approved studios.
**Simple:** A universal remote whose settings for a few private brands are handed out only to authorized dealers.

### Bink Video
**Meaning:** A video format and playback library widely used in games for cutscenes and intro movies, with versions for consoles. It decodes efficiently and can spread work across cores or the GPU.
**Usage:** "Convert the intro movies to Bink and check the audio sync on each console."
**Related:** third-party middleware (platform middleware), middleware license, CPU decode cost (decompression cost), splash screen requirements
**Plain:** It is a ready-made system for playing movie clips inside games.
**Simple:** A built-in film projector made to run smoothly while the rest of the game stands by.

### CMake console toolchain file
**Meaning:** A CMake file that tells a build which compiler, SDK paths, flags and target system to use for a console. It is supplied by the SDK or written by the team and passed at configure time.
**Usage:** "Delete the build folder and reconfigure, CMake cached the PC compiler before the toolchain file."
**Related:** cross-compilation, compiler (console compiler), toolchain (development toolchain), build farm (build lab)
**Plain:** It is a settings file that tells the build tool which machine to make the program for.
**Simple:** A shipping label: the same goods get different packing depending on the destination written on it.
