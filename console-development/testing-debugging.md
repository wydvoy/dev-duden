# Testing and debugging

Quality assurance, bug reports and debugging on console hardware.

### QA (quality assurance)
**Meaning:** The people and process that find and track problems before submission and release. Console QA also checks the game against platform requirements, since a miss can fail certification and delay launch.
**Usage:** "QA found a hang when the controller disconnects during loading."
**Related:** test plan, bug report (reproduction steps), certification, playtest
**Plain:** QA stands for quality assurance: a team that tries the game hard to find what is broken before players do.
**Simple:** The person who test-sits every chair before it leaves the workshop.

### bug
**Meaning:** A mistake that makes a game behave wrongly, from a visual glitch to a crash or a broken platform rule. On console a bug can block certification, and fixes after release must go through a patch.
**Usage:** "It's a small bug, but it uses the wrong button name, so it has to be fixed before submission."
**Related:** bug report (reproduction steps), bug triage, certification, patch
**Plain:** Something in the game that doesn't work the way it should.
**Simple:** A door that opens the wrong way: small, until it blocks the fire exit.

### bug report (reproduction steps)
**Meaning:** A record of a problem with the exact steps, build number, console model, settings and expected versus actual result, often with video, logs or a crash dump. It lets a developer make the problem happen on a kit.
**Usage:** "Add the build number and repro steps to the report, I can't reproduce it from 'game froze'."
**Related:** repro rate (reproducibility), bug triage, log output (TTY output, debug log), symbolication (symbolicated crash dump)
**Plain:** A note that describes what went wrong and how to make it happen again.
**Simple:** Telling a mechanic "it rattles when I turn left above town speed" instead of "the car is odd".

### repro rate (reproducibility)
**Meaning:** How often following a bug's steps actually triggers it, for example every time or three in ten attempts. Low rates point to timing or memory problems and need more runs before a fix can be trusted.
**Usage:** "Repro is one in twenty, so let the bot loop it overnight after the fix."
**Related:** bug report (reproduction steps), race condition, automated playthrough (bot testing), debug-only bug and release-only bug (Heisenbug)
**Plain:** How reliably a problem shows up when you try to cause it again.
**Simple:** A lamp that flickers once a week is much harder to show the electrician than one that never lights.

### blocker (showstopper)
**Meaning:** A problem serious enough to stop a release, submission or further testing, such as a crash at startup or a certain certification failure. It gets fixed before anything else.
**Usage:** "The save corruption is a blocker, nothing goes to submission until it's gone."
**Related:** bug severity and priority, bug triage, certification, known shippable (won't fix)
**Plain:** A fault so bad that the game can't be released until it is fixed.
**Simple:** A flat tire on the morning of a road trip: nothing else matters until it's changed.

### bug severity and priority
**Meaning:** Severity says how much damage a bug does, and priority says how soon the team will fix it. They differ: a typo in a platform's trademark is harmless to play but urgent, since it can fail certification.
**Usage:** "Low severity, top priority, the platform name is misspelled on the title screen."
**Related:** bug triage, blocker (showstopper), certification, known shippable (won't fix)
**Plain:** One rating for how bad a fault is and another for how quickly it needs attention.
**Simple:** A squeaky hinge on the front door may get fixed today, a cracked attic tile next month.

### bug triage
**Meaning:** Regularly reviewing new bugs to confirm them, set severity and priority, assign an owner and decide whether to fix now, later or not at all. Near submission the bar for accepting a change rises.
**Usage:** "In triage we moved the ladder glitch to the first patch."
**Related:** bug severity and priority, bug report (reproduction steps), known shippable (won't fix), code freeze
**Plain:** The team sorts reported problems and decides what to deal with first.
**Simple:** An emergency room decides who is seen first by how serious each case is.

### bug bash
**Meaning:** A focused session where the whole team, not only testers, plays the game to find problems, often on different consoles and settings. Fresh players catch things that daily testers no longer notice.
**Usage:** "Friday is a bug bash, everyone grabs a kit and tries to break co-op."
**Related:** playtest, QA (quality assurance), bug triage, compatibility testing (accessory and model testing)
**Plain:** Everyone plays the game for a while with one aim: finding things that are broken.
**Simple:** Neighbors walking a park together to pick up litter that the daily cleaner missed.

### smoke test
**Meaning:** A short check run on each new build to confirm it installs, boots on the target console, reaches gameplay and saves. If it fails, the build is rejected before testers spend time on it.
**Usage:** "The nightly failed the smoke test on one console, it crashes right after the logo."
**Related:** nightly build, continuous integration (CI), build break, automated playthrough (bot testing)
**Plain:** A quick first check that a new version of the game starts and basically works.
**Simple:** Turning a newly repaired tap on briefly to see that water comes out before calling it fixed.

### playtest
**Meaning:** Watching people play to learn whether the game is fun, clear and comfortable, for example where they get lost or which controls confuse them. On console it includes how the controller and television viewing distance feel.
**Usage:** "The playtest showed nobody found the dodge button, so the tutorial has to change."
**Related:** usability testing, QA (quality assurance), accessibility, bug bash
**Plain:** People try the game while the makers watch what they enjoy and where they struggle.
**Simple:** Handing a friend your new board game without explaining and watching where they frown.

### functional testing
**Meaning:** Checking that each feature behaves as designed, such as menus, saving, purchases, trophies and multiplayer, by following expected and unusual paths. On console it covers system interactions like sign-out and controller loss too.
**Usage:** "Functional testing passed for the shop, except when you sign out mid-purchase."
**Related:** test plan, QA (quality assurance), smoke test, certification
**Plain:** Trying every feature to see that it does what it is supposed to do.
**Simple:** Pressing every button on a new remote to check that each does its job.

### compatibility testing (accessory and model testing)
**Meaning:** Running the game on all supported console models, display modes, storage types, controllers and accessories to catch problems that appear on only some of them.
**Usage:** "Compatibility testing shows the HUD is cut off on one display setting with the older model."
**Related:** test plan, certification, quality preset per platform (device profile), peripheral support
**Plain:** Checking that the game works with the different versions of the console and the gadgets people plug into it.
**Simple:** Trying a new key copy in every lock it is supposed to open.

### localization testing (LQA)
**Meaning:** Playing each language version to check translations in context, text that overflows or is cut off, missing characters, audio and subtitle matching and culturally unsuitable content. LQA stands for localization quality assurance.
**Usage:** "LQA says the German button label overflows on the handheld layout."
**Related:** localization, language selection, text size requirement (readable font size), pseudo-localization
**Plain:** Speakers of each language play the game to check that the words are right and fit on screen.
**Simple:** Proofreading the printed poster, not just the typed text, so no word falls off the edge.

### automated playthrough (bot testing)
**Meaning:** Scripts or bots that drive the game through levels and menus on PCs or development kits, often overnight, to find crashes, hangs, memory growth and performance drops without a person at the controller.
**Usage:** "The overnight bot run leaked memory after thirty level loads."
**Related:** monkey testing, continuous integration (CI), soak test, crash (title crash)
**Plain:** A computer plays the game by itself, again and again, to find things that break.
**Simple:** A machine in a furniture factory opening and closing a drawer thousands of times.

### monkey testing
**Meaning:** Feeding the game random button presses, stick movements and system interruptions to provoke crashes or hangs that planned tests miss. Logging the random seed and inputs makes a failure repeatable.
**Usage:** "Monkey testing opened the map during a cutscene and hung the title."
**Related:** automated playthrough (bot testing), fuzz testing, random seed, soak test
**Plain:** Buttons are pressed wildly at random to see whether anything makes the game fall over.
**Simple:** Letting a toddler loose on the controller and seeing what breaks.

### test plan
**Meaning:** A written agreement on what will be tested, on which consoles and builds, by whom and what counts as passing. For console releases it includes the platform's certification requirements and system scenarios such as suspend and sign-out.
**Usage:** "Add controller disconnect during saving to the test plan."
**Related:** functional testing, QA (quality assurance), certification, smoke test
**Plain:** A list of what will be checked and how, agreed before testing starts.
**Simple:** A pilot's checklist, written before the flight so nothing depends on memory.

### debug build
**Meaning:** A configuration compiled with little or no optimization, with asserts, extra checks, logging and developer tools enabled. It is easier to step through on a development kit but runs much slower and uses more memory than the shipped game.
**Usage:** "Use a debug build to step through it, but don't judge the frame rate from that."
**Related:** development build (profile build), retail build (shipping build), assert (assertion), debugger
**Plain:** A version of the game made for finding mistakes. It is slow but tells programmers a lot.
**Simple:** A car on a test stand with the hood open and sensors attached.

### development build (profile build)
**Meaning:** A mostly optimized configuration that keeps profiling markers, developer commands and some checks. Teams measure performance in it because it behaves close to the shipped game while still reporting what happens inside.
**Usage:** "Capture the trace on a profile build, debug numbers are useless for that."
**Related:** debug build, retail build (shipping build), profiling marker (scoped event), on-screen stats (performance overlay)
**Plain:** A version that runs almost as fast as the real game and still has measuring tools built in.
**Simple:** A race car practicing at full speed with a data logger on board.

### retail build (shipping build)
**Meaning:** The final configuration players receive, fully optimized, with debug menus, cheats, test code and most logging removed. It is what gets submitted for certification, and it can show bugs that development builds hide.
**Usage:** "Always run the retail build before submission, that assert-free path behaves differently."
**Related:** development build (profile build), certification, debug-only bug and release-only bug (Heisenbug), code signing
**Plain:** The finished version that goes to players, without the makers' testing tools.
**Simple:** The house handed to the buyer after the scaffolding and builders' tools are gone.

### debugger
**Meaning:** A tool on the developer's PC that connects to a development kit to pause the running title, step through code and inspect variables, memory and threads. Retail consoles do not allow it.
**Usage:** "Attach the debugger to the kit and break when the exception fires."
**Related:** breakpoint, call stack (stack trace), development kit, Visual Studio (console debugging)
**Plain:** A program that lets developers freeze the game and look inside to find a mistake.
**Simple:** Pausing a video and going frame by frame to see exactly when the glass slipped.

### breakpoint
**Meaning:** A marker that makes the title on a development kit stop at a chosen code line, or when a piece of memory changes, so the state can be examined. Long stops can trip network timeouts or watchdogs.
**Usage:** "Set a data breakpoint on the health value and see who overwrites it."
**Related:** debugger, call stack (stack trace), watchdog (watchdog timer), assert (assertion)
**Plain:** A spot where you tell the program to pause so you can look around.
**Simple:** A bookmark that makes the story freeze whenever you reach that page.

### call stack (stack trace)
**Meaning:** The chain of function calls active at a given moment, showing how execution reached the point of a stop or crash. With console crash dumps it becomes readable only after matching the build's symbol files.
**Usage:** "The call stack ends in the audio callback, so start looking there."
**Related:** symbolication (symbolicated crash dump), debugger, crash (title crash), thread name
**Plain:** A list showing which step called which, right up to where things went wrong.
**Simple:** A trail of breadcrumbs from the front door to the spot where you dropped your keys.

### assert (assertion)
**Meaning:** A check in code stating something that must always be true, which stops a development build and reports the location if it is false. Retail builds usually strip asserts, so they must not contain needed side effects.
**Usage:** "That assert fired because the inventory index went negative."
**Related:** debug build, breakpoint, retail build (shipping build), error handling
**Plain:** A built-in sanity check that halts the test version as soon as something impossible happens.
**Simple:** A smoke alarm in the workshop that shrieks at the first sign, long before a fire spreads.

### log output (TTY output, debug log)
**Meaning:** Text messages a development build prints to a connected PC or a file, describing events, warnings and errors. Heavy logging can slow the game and hide timing bugs.
**Usage:** "Check the TTY output right before the hang, there's usually a warning."
**Related:** development build (profile build), crash (title crash), log level, debugger
**Plain:** A running diary the game writes while developers test it.
**Simple:** A ship's logbook that the crew reads back to find out when the trouble began.

### crash (title crash)
**Meaning:** The game ends unexpectedly, usually from an unhandled exception, invalid memory access or running out of memory. On console a reproducible crash will normally fail certification, and crash dumps are collected to find the cause.
**Usage:** "It's a crash on boot with a full storage drive, that will fail cert for sure."
**Related:** page fault (access violation), symbolication (symbolicated crash dump), certification, call stack (stack trace)
**Plain:** The game suddenly closes and drops you back to the console's menu or an error screen.
**Simple:** A film that snaps mid-scene and leaves the screen blank.

### GPU hang debugging (GPU breadcrumbs)
**Meaning:** Finding why the graphics processor stopped responding by writing small markers as it progresses through commands. After the hang, the last completed marker narrows down which draw or compute pass was running.
**Usage:** "The breadcrumbs stop inside the particle compute pass, check that dispatch."
**Related:** profiling marker (scoped event), GPU capture, watchdog (watchdog timer), compute shader
**Plain:** The graphics chip leaves little notes as it works, so after a freeze you can see how far it got.
**Simple:** Runners tap each checkpoint, so you know between which two one of them went missing.

### symbolication (symbolicated crash dump)
**Meaning:** Translating the raw addresses in a crash dump into function names, files and line numbers using the symbol files of exactly that build. Teams archive symbols for every build they hand out or ship.
**Usage:** "We can't symbolicate this dump, nobody kept the symbols for that build."
**Related:** symbol file, crash (title crash), call stack (stack trace), build archive
**Plain:** Turning the numbers in a crash report back into names a programmer can read.
**Simple:** Looking up map coordinates in the right edition of an atlas to learn the street name.

### console commands (developer console)
**Meaning:** Typed commands that change a running development build, such as giving items, loading levels or showing statistics. They are stripped or locked in retail builds to prevent cheating and certification problems.
**Usage:** "Type the command to skip to chapter four instead of replaying the intro."
**Related:** development build (profile build), cheat menu, on-screen stats (performance overlay), retail build (shipping build)
**Plain:** Secret text instructions developers type into the game to test things quickly. Here "console" means a command window, not the game machine.
**Simple:** A stage manager calling "skip to act two" during rehearsal.

### on-screen stats (performance overlay)
**Meaning:** Live numbers drawn over the game showing frame time for CPU and GPU, memory use and similar values. It gives a quick hint of where a problem lies before taking a detailed capture.
**Usage:** "Turn on the overlay and watch the GPU time when you look toward the harbor."
**Related:** CPU-bound vs GPU-bound, frame budget, GPU capture, development build (profile build)
**Plain:** Small readouts on top of the game that show how hard the machine is working.
**Simple:** The speedometer and fuel gauge you glance at while driving.

### CPU trace (timing capture)
**Meaning:** A recording over many frames of what each thread and core did and when, including markers, waits and context switches. Developers use it to find long jobs, stalls and idle cores behind missed frames.
**Usage:** "The timing capture shows the game thread waiting on file I/O for half the frame."
**Related:** profiling marker (scoped event), thread scheduler, context switch, PIX
**Plain:** A timeline of everything the processor was busy with, so you can see where time went.
**Simple:** A time-lapse of a kitchen that shows who stood waiting and for how long.

### PIX
**Meaning:** Microsoft's performance tuning and debugging tool for games on Windows and Xbox. It takes timing captures of CPU and GPU work and GPU captures of single frames for inspection.
**Usage:** "Grab a PIX timing capture from the Series kit and look at the longest jobs."
**Related:** GPU capture, CPU trace (timing capture), Direct3D, GDK
**Plain:** A Microsoft program that shows developers where their game spends its time.
**Simple:** A fitness tracker for a game, showing which activity used up the energy.

### Razor (PlayStation profiler)
**Meaning:** The profiling tools in Sony's PlayStation SDK for analyzing CPU and GPU performance on development kits. Details of their features are confidential and available to registered developers.
**Usage:** "Run a Razor capture on the kit before you start guessing which pass is slow."
**Related:** GPU capture, CPU trace (timing capture), platform SDK, development kit
**Plain:** Sony's measuring tool that helps developers see why a PlayStation game runs slowly.
**Simple:** A mechanic's diagnostic computer supplied by the carmaker to its own licensed garages.

### Visual Studio (console debugging)
**Meaning:** Microsoft's development environment, widely used on Windows to write, build and debug console titles. Each platform SDK adds its own integration for deploying to a kit, attaching the debugger and reading crash dumps.
**Usage:** "Select the console platform in Visual Studio, deploy and hit F5."
**Related:** debugger, platform SDK, development kit, build configuration
**Plain:** The program many developers type their code in, which can also send the game to a test console and inspect it.
**Simple:** One workbench with swappable attachments, one for each kind of machine you repair.

### Tracy and Optick
**Meaning:** Open source frame profilers that developers add to their own engine code. Marked sections and thread activity are shown on a timeline in a viewer, and using them on a console may require platform-specific work.
**Usage:** "Add a Tracy zone around the AI update and watch it across frames."
**Related:** instrumentation vs sampling profiler, profiling marker (scoped event), CPU trace (timing capture), frame budget
**Plain:** Free tools that programmers build into a game to time its different parts.
**Simple:** Stopwatches clipped to each station of an assembly line, all reporting to one screen.

### instrumentation vs sampling profiler
**Meaning:** An instrumentation profiler times sections the code explicitly marks, giving exact ranges at some overhead. A sampling profiler interrupts at intervals and records where execution is, covering all code with statistical results.
**Usage:** "Use sampling to find the hot function, then add markers to time it precisely."
**Related:** profiling marker (scoped event), hot loop, CPU trace (timing capture), Tracy and Optick
**Plain:** One way times the parts you label, the other peeks many times a second to see what is running.
**Simple:** Logging each task's start and end, compared with glancing into the office every few minutes.

### profiling marker (scoped event)
**Meaning:** A named begin and end placed around code or GPU work so profiling tools show it as a labeled range. Scoped versions end automatically when the enclosing block is left.
**Usage:** "Put a marker around pathfinding so it shows up in the capture."
**Related:** instrumentation vs sampling profiler, CPU trace (timing capture), GPU capture, thread name
**Plain:** A label stuck around part of the program so its running time appears by name.
**Simple:** Colored tape on a calendar marking when each job began and finished.

### memory tracking (allocation tagging)
**Meaning:** Recording each memory allocation with a category such as audio, textures or AI, so the team can compare usage against budgets and find leaks. It usually runs in development builds through the engine's allocators.
**Usage:** "The tags show animation is forty megabytes over budget."
**Related:** memory budget, memory leak, memory allocator, development build (profile build)
**Plain:** Every piece of memory the game takes gets a label, so you can see who is using how much.
**Simple:** Name stickers on the containers in a shared fridge.

### memory stomp (memory corruption)
**Meaning:** A bug where code writes over memory belonging to something else, such as running past the end of an array. The crash often happens much later and elsewhere, so teams use guard pages and special allocators to catch it.
**Usage:** "Random crashes in unrelated systems smell like a memory stomp."
**Related:** use-after-free, buffer overflow, memory protection (read, write, execute permissions), address sanitizer
**Plain:** One part of the game scribbles on another part's data, and the damage shows up later.
**Simple:** Someone writes past their column in a shared notebook and ruins a neighbor's notes.

### use-after-free
**Meaning:** Accessing memory after it has been released, possibly after something else has reused it. In games it often comes from a pointer to a destroyed object, and may only crash under the tighter, reused memory of a retail console.
**Usage:** "The enemy was despawned but the camera still holds a pointer to it, classic use-after-free."
**Related:** memory stomp (memory corruption), dangling pointer, smart pointer, address sanitizer
**Plain:** The program keeps using something it already threw away.
**Simple:** Letting yourself into your old flat with a spare key after someone new has moved in.

### uninitialized variable
**Meaning:** A variable read before any value was stored in it, so it holds leftover data. Debug setups may happen to fill it with predictable values, which is why the bug can appear only in optimized or retail builds.
**Usage:** "Works in debug, not in shipping, I bet there's an uninitialized flag."
**Related:** debug-only bug and release-only bug (Heisenbug), undefined behavior, compiler warning, retail build (shipping build)
**Plain:** The program uses a box before putting anything into it, and gets whatever happened to be there.
**Simple:** Reading a rented whiteboard as today's plan without wiping or writing it first.

### debug-only bug and release-only bug (Heisenbug)
**Meaning:** A problem that appears in one build configuration or vanishes when observed, typically because optimization, logging or a debugger changes timing or memory layout. Threading mistakes and uninitialized data are frequent causes.
**Usage:** "Add one log line and the crash disappears, what a Heisenbug."
**Related:** race condition, uninitialized variable, retail build (shipping build), repro rate (reproducibility)
**Plain:** A fault that shows up only in some versions of the game, or hides when you look for it.
**Simple:** A rattle that stops the moment the mechanic gets into the car.

### bisecting builds (build bisection)
**Meaning:** Finding when a bug appeared by testing a build halfway between a good and a bad one, then repeating on the half that contains the change. Archived builds make it fast without recompiling.
**Usage:** "Bisect the nightlies and tell me the first build where the audio drops out."
**Related:** nightly build, git bisect, regression, build archive
**Plain:** Testing old versions in a clever order to pin down which change broke something.
**Simple:** Guessing a number by halving the range each time instead of counting up from one.

### hot reload (live update)
**Meaning:** Pushing changed assets, scripts or sometimes code from the PC into a title already running on a development kit, without reinstalling or restarting. It shortens iteration, though large changes still need a fresh build.
**Usage:** "Hot reload the shader on the kit and tweak it while the scene is on screen."
**Related:** iteration time, development kit, asset pipeline, development build (profile build)
**Plain:** You change something on your computer and it appears in the running game right away.
**Simple:** Adjusting stage lights during the rehearsal without sending the actors home.

### code coverage
**Meaning:** A measure of which parts of the code have run during tests. It shows untested areas such as platform error handling, though executed code is not proof that it behaves correctly.
**Usage:** "Coverage shows the full-storage path has never run on any kit."
**Related:** unit test, automated playthrough (bot testing), functional testing, instrumentation
**Plain:** A report of which parts of the program the tests actually visited.
**Simple:** A map where visited streets are colored in, leaving the unexplored ones plain.

### unit test
**Meaning:** A small automatic check of one function or component, run on PC for speed and sometimes on development kits to catch differences in compilers or processors. It covers logic such as save serialization better than gameplay feel.
**Usage:** "Run the serialization unit test on the kit too, the padding might differ."
**Related:** continuous integration (CI), code coverage, save compatibility across platforms, functional testing
**Plain:** A tiny test that checks one small piece of the program does its job.
**Simple:** Testing a single light bulb before fitting it into the chandelier.

### continuous integration (CI)
**Meaning:** Servers that automatically build and test the game for every target platform after changes are submitted. Console builds need machines with the licensed SDKs installed, handled under the platform holder's confidentiality terms.
**Usage:** "CI went red on one console only, someone used a header that platform doesn't have."
**Related:** build break, nightly build, smoke test, unit test
**Plain:** Computers rebuild and check the game whenever someone adds a change, so problems show up early.
**Simple:** A proofreader who checks every new page the moment it is handed in.

### nightly build
**Meaning:** A build of every platform made automatically each day from the latest changes, so testers start with fresh packages in the morning and problems can be traced to a narrow time span.
**Usage:** "The fix went in late, so it'll be in tonight's nightly."
**Related:** continuous integration (CI), smoke test, build break, bisecting builds (build bisection)
**Plain:** Each night a new version of the game is put together for the team to try the next day.
**Simple:** A bakery preparing fresh bread overnight so it's on the shelf at opening.

### build break
**Meaning:** A submitted change that stops the project from compiling, linking or packaging, often on just one platform because its compiler is stricter or an API is missing. Fixing or reverting it comes first since others are blocked.
**Usage:** "I broke the build on one console with a missing include, fix is going in now."
**Related:** continuous integration (CI), conditional compilation, revert, nightly build
**Plain:** A change that means the game can no longer be put together until someone repairs it.
**Simple:** One wrong-sized part stops the whole assembly line.

### test account (sandbox account)
**Meaning:** A developer-only user account created through the platform's developer tools, used to try online features, purchases and trophies in a test environment without real money. It generally cannot be mixed with retail services.
**Usage:** "Use a fresh test account, that one has already unlocked all the trophies."
**Related:** development sandbox (Xbox sandbox), entitlement, trophy, development kit
**Plain:** A pretend player account used only for testing, with no real money involved.
**Simple:** Play money at a training till in a shop.

### development sandbox (Xbox sandbox)
**Meaning:** An isolated area of Xbox services identified by a sandbox ID, where unreleased titles, products and test accounts live apart from retail. A kit or PC set to the wrong sandbox cannot see the title's content.
**Usage:** "Sign-in fails because the kit is still set to the retail sandbox."
**Related:** test account (sandbox account), Xbox services, development kit, entitlement
**Plain:** A private practice area online where an unreleased game can be tested without the public seeing it.
**Simple:** A closed rehearsal hall behind the theater, with its own guest list.

### known shippable (won't fix)
**Meaning:** A bug the team has reviewed and decided to release with, because its impact is low or a late fix would risk more than it solves. The decision is recorded, and anything breaking platform requirements still needs a fix or an approved exception.
**Usage:** "The cloth clipping is known shippable, don't reopen it."
**Related:** bug triage, bug severity and priority, code freeze, waiver
**Plain:** A small flaw that everyone knows about and agrees to leave in.
**Simple:** Opening the new café even though one tile has a tiny chip.

### RenderDoc
**Meaning:** A free, open source graphics debugger that captures a frame and lets developers inspect each draw call, texture and pipeline state. Console teams use it mainly on PC and other supported builds, relying on vendor tools for the consoles themselves.
**Usage:** "Reproduce it on the PC build and open the capture in RenderDoc."
**Related:** GPU capture, draw call, PIX, Vulkan
**Plain:** A tool that lets you replay how one picture of the game was drawn, step by step.
**Simple:** Rewinding a sketch stroke by stroke to find the line that spoiled it.
