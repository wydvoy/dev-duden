# Verification and Equivalence

Terms for proving the port matches the original: determinism, replay, regression and accuracy budgets.

### behavioural equivalence testing (behaviour parity testing)
**Meaning:** Testing that the port produces the same observable behaviour as the original for the same inputs. Equivalence is defined by observation, not by code structure.
**Usage:** "Behavioural equivalence testing compares the port against the original on the same input replay."
**Related:** differential testing, deterministic replay, golden-output tests
**Plain:** Testing whether the port does the same visible things as the original when given the same inputs. Matching is judged by what you see, not how the code looks.
**Simple:** Play the same moves in the old and new versions, and the hero should land in exactly the same spots.

### differential testing (differential comparison)
**Meaning:** Running the original and the port on identical inputs and comparing their outputs frame by frame. Differences are bugs unless documented as intended.
**Usage:** "Differential testing runs both builds on the same replay and diffs the frames."
**Related:** behavioural equivalence testing, deterministic replay, frame-by-frame comparison
**Plain:** The original and the port are fed identical inputs and their outputs compared frame by frame. Any difference counts as a bug unless it's marked as intended.
**Simple:** Two copies of a game play the same recording side by side, and a checker flags any picture that differs.

### deterministic replay (replay-based testing)
**Meaning:** Driving a build with a recorded input sequence and requiring identical results. Determinism is what makes replay comparison meaningful.
**Usage:** "Deterministic replay recorded once runs on every build in CI."
**Related:** deterministic execution, input recording, regression against the original build
**Plain:** A build is run with a recorded list of inputs and must produce exactly the same results each time. Comparisons only mean something when results never vary.
**Simple:** A recorded run of button presses plays back on every new version, and the hero ends up identically every time.

### deterministic execution (determinism)
**Meaning:** Execution where the same inputs always produce the same state and output, with no timing or address dependence. Porting breaks determinism through threads, seeds and pointers.
**Usage:** "Deterministic execution is the prerequisite for any frame-by-frame comparison."
**Related:** deterministic replay, RNG seed mapping, floating-point determinism
**Plain:** Running a program so the same inputs always give the same state and output, whatever the timing or memory layout. Ports often break this through parallel work, random seeds and memory addresses.
**Simple:** Roll a pretend die that always lands the same way for the same starting number, so every replay matches.

### RNG seed mapping (seed compatibility)
**Meaning:** Preserving or translating the original's random number sequences. Seeds and algorithms must match for replays and tricks to reproduce.
**Usage:** "RNG seed mapping keeps the original generator so replay inputs land the same."
**Related:** deterministic execution, speedrun compatibility, behavioural equivalence testing
**Plain:** The original's sequences of random numbers are kept or translated, so the same starting value gives the same results. Both the starting value and the method must match for replays and tricks.
**Simple:** A card game deals the exact same hand in the new version as the old one when started the same way.

### floating-point determinism (FP reproducibility)
**Meaning:** Reproducible floating-point results across builds and hosts, accounting for contraction, FMA and ordering. Porting breaks determinism in the last decimals.
**Usage:** "Floating-point determinism forced a single contraction setting across all builds."
**Related:** floating-point ABI differences, deterministic execution, precision matching
**Plain:** Calculations with decimal numbers give identical results on every build and machine. Ports must control how steps are combined and ordered, since changes alter the final digits.
**Simple:** Two calculators add the same long list in different orders and disagree on the last digit; fixing the order makes them agree.

### golden-output tests (golden images)
**Meaning:** Recorded expected outputs (frames, logs, checksums) that the port must match. Goldens are regenerated deliberately, never silently.
**Usage:** "Golden-output tests pin the title screen so regressions are visible."
**Related:** frame-by-frame comparison, regression suite, visual regression testing
**Plain:** Recorded expected outputs, like pictures, logs or short fingerprints, that the port must match. They are updated only on purpose, never quietly.
**Simple:** A saved picture of the title screen is the answer key; if the new build's title screen differs, the test fails.

### frame-by-frame comparison (frame diff)
**Meaning:** Comparing the port's frames against the original's for the same inputs. Diffs are pixel or checksum based.
**Usage:** "Frame-by-frame comparison narrows a regression to a single frame."
**Related:** differential testing, visual regression testing, golden-output tests
**Plain:** Each picture the port shows is compared against the original's for the same inputs, by checking pixels or short fingerprints of each frame.
**Simple:** Flip through two flipbooks of the same scene, page by page, to find exactly where they stop matching.

### visual regression testing (visual diff testing)
**Meaning:** Automated image comparison of rendered frames against references. Visual diffs catch what logs miss.
**Usage:** "Visual regression testing flags the alpha change before anyone sees it."
**Related:** golden-output tests, frame-by-frame comparison, perceptual diff
**Plain:** Rendered frames are automatically compared against saved reference pictures to catch visual changes. This finds problems that text logs miss.
**Simple:** A robot compares today's screenshot with last week's and spots that a window became slightly see-through.

### perceptual diff (perceptual comparison)
**Meaning:** Comparing frames in a way that tolerates invisible precision differences and flags visible ones. Perceptual diffs reduce false positives from rounding.
**Usage:** "Perceptual diff treats last-decimal differences as noise and flags real pixel shifts."
**Related:** visual regression testing, accuracy budget, floating-point determinism
**Plain:** Frames are compared in a way that ignores tiny differences people can't see and flags ones they can. This cuts false alarms caused by rounding.
**Simple:** Two photos differ by a barely different shade of blue; the checker ignores that but flags a missing tree.

### hash comparison (frame checksum comparison)
**Meaning:** Hashing state or frames for fast equality checks between builds. Hashes compress comparison to a single number per frame.
**Usage:** "Hash comparison reduces a whole level to one checksum per frame."
**Related:** deterministic replay, golden-output tests, regression against the original build
**Plain:** States or frames are turned into a short fingerprint number so builds can be checked for equality quickly. Each frame becomes a single number to compare.
**Simple:** Instead of comparing two whole books, you compare their word counts; matching counts suggest they're the same.

### state hashing (state checksum)
**Meaning:** Hashing simulation state at fixed points to detect divergence cheaply. State hashes localise divergence to a subsystem.
**Usage:** "State hashing narrowed the divergence to physics before any frame diff ran."
**Related:** hash comparison, determinism checkpoints, frame-by-frame comparison
**Plain:** The game's internal state is turned into a short fingerprint at fixed points to spot where two runs start to differ. Separate fingerprints point to the part that went wrong.
**Simple:** Two runs give matching fingerprints for movement but different ones for physics, so the bug is in physics.

### determinism checkpoints (checkpoint comparison)
**Meaning:** Capturing full state at defined points and comparing between original and port. Checkpoints localise divergence without storing every frame.
**Usage:** "Determinism checkpoints at every level start localise divergence to one subsystem."
**Related:** state hashing, deterministic replay, regression against the original build
**Plain:** The game's full state is saved at chosen moments and compared between the original and the port. This shows where they split apart without storing every frame.
**Simple:** At the start of each level, both versions snapshot everything; level three's snapshots differ, so the problem starts there.

### input recording (input capture)
**Meaning:** Recording an input sequence for later replay against any build. Recordings are the seed of replay-based regression.
**Usage:** "Input recording captured the trick run once for the whole test suite."
**Related:** deterministic replay, behavioural equivalence testing
**Plain:** A sequence of button presses and other inputs is recorded so it can be replayed on any build later. These recordings are the starting point for replay tests.
**Simple:** A player's tricky run is recorded once, then replayed automatically on each new version to check it still works.

### input replay (replay driver)
**Meaning:** Replaying a recorded input sequence into a build to reproduce a scenario. Replays make rare states testable.
**Usage:** "Input replay drives the same inputs into both builds for comparison."
**Related:** deterministic replay, input recording, regression suite
**Plain:** A recorded list of button presses is fed back into a game build, so the exact same play session happens again. Rare situations can then be tested on demand.
**Simple:** You record yourself pressing jump, left, jump. Later the game replays those presses and your character makes the same leap again.

### regression against the original build (original-binary regression)
**Meaning:** Testing the port against the original build's recorded behaviour on every change. The original is the oracle of the whole port.
**Usage:** "Regression against the original build runs on every commit."
**Related:** golden-output tests, behavioural equivalence testing, differential testing
**Plain:** Every time the new version changes, its behaviour is checked against what the original game was recorded doing. The original decides what counts as correct.
**Simple:** After each fix, testers compare the new game's opening scene to a recording of the old game. Any difference gets flagged.

### regression suite (port regression harness)
**Meaning:** The automated collection of replay, golden and hash checks guarding the port. Suites gate merges and releases.
**Usage:** "The regression suite catches divergence before review ever sees it."
**Related:** deterministic replay, golden-output tests, crash parity
**Plain:** A set of automatic checks, such as replays, saved reference images and fingerprints of game data, guards the new version. Changes cannot be merged or released until the checks pass.
**Simple:** Before a new version ships, a robot plays fifty recorded levels and compares each screen to saved pictures. One mismatch stops the release.

### crash parity (crash behaviour parity)
**Meaning:** Reproducing the original's crash and error behaviour where it is part of the specification. Crash parity matters when bugs are preserved deliberately.
**Usage:** "Crash parity keeps the original's out-of-bounds crash on purpose for the trick."
**Related:** legacy bug preservation, behavioural equivalence testing, error code mapping
**Plain:** The new version copies the original's crashes and error behaviour on purpose when players depend on them, such as for a known glitch.
**Simple:** Speedrunners crash through a wall in the old game. The remake keeps that exact crash so their shortcut still works.

### error handling parity (error behaviour match)
**Meaning:** Matching the original's error responses (messages, retries, fallbacks) in the port. Error differences read as bugs even when behaviour is fine.
**Usage:** "Error handling parity covers the disk-full path the original showed a message for."
**Related:** crash parity, behavioural equivalence testing, error code mapping
**Plain:** The new version gives the same error messages, retries and backup responses as the original. A different error can look like a bug even when everything else works.
**Simple:** The old game said "Memory card full" when saving failed. The new version shows that same message at that same moment.

### soak testing (long-run stability testing)
**Meaning:** Running the port for hours to expose leaks, drift and fragmentation. Soak tests cover what short replays miss.
**Usage:** "Soak testing surfaced the leak that only appears after an hour."
**Related:** memory budget, heap fragmentation, regression suite
**Plain:** The new version is left running for hours to reveal problems that build up slowly, like memory that is never freed or timing that drifts. Short tests miss these.
**Simple:** A game runs fine for ten minutes, but left on overnight it gets slower and slower until it freezes.

### performance regression (performance regression tracking)
**Meaning:** Measuring frame times and load times against a baseline to catch slowdowns. Performance regressions are as real as correctness ones.
**Usage:** "Performance regression tracking caught the two-millisecond regression in the loader."
**Related:** frame budget, benchmark suite, profiling comparison
**Plain:** Frame times and loading times are measured against earlier results to catch slowdowns. Getting slower counts as a real problem, just like getting something wrong.
**Simple:** Last week a level loaded in three seconds. Today's version takes five, and the chart turns red.

### benchmark suite (benchmark harness)
**Meaning:** Fixed scenarios with measured times used to track performance across changes. Benchmarks make A/B comparisons repeatable.
**Usage:** "Benchmark suite reports the same three scenarios every night."
**Related:** performance regression, frame budget, profiling comparison
**Plain:** A set of standard tests runs repeatedly to measure how fast a system works. Each test checks a specific task, like loading data or processing images, and records how long it takes.
**Simple:** Every day, the app runs the same three tests: loading a picture, sorting a list, and playing a sound. It records how long each takes to see if things get faster or slower.

### profiling comparison (profile diffing)
**Meaning:** Comparing host-side profiles of original and port to find performance shifts. Profile diffs point at the exact function that regressed.
**Usage:** "Profiling comparison shows the loader regression was in the decompressor."
**Related:** performance regression, benchmark suite, A/B testing
**Plain:** Detailed timing reports from the original and the new version are compared side by side. The difference shows which exact function became slower.
**Simple:** Two stopwatch charts list every step of loading a level. Only the unzipping step got longer, so that's where to look.

### A/B testing (before-and-after measurement)
**Meaning:** Running the same measurement on two builds to compare them directly. A/B runs isolate one change's effect.
**Usage:** "A/B testing isolated the allocator change from everything else in the build."
**Related:** profiling comparison, benchmark suite, performance regression
**Plain:** The same measurement is run on two versions of a build to compare them directly. This shows the effect of one single change.
**Simple:** You time a level load with the old memory setup, then with the new one, changing nothing else. The faster one wins.

### accuracy budget (fidelity error budget)
**Meaning:** The allowed amount of deviation from original behaviour, set per subsystem. Budgets turn vague fidelity into measurable targets.
**Usage:** "The accuracy budget allows one-pixel drift but no frame-timing slack."
**Related:** fidelity preservation, perceptual diff, frame pacing
**Plain:** Each part of the new version gets a set limit on how far it may differ from the original. This turns a vague goal like "faithful" into checkable targets.
**Simple:** Graphics may be off by one dot on screen, but game speed must match exactly. Anything beyond that fails the test.

### timing parity (timing accuracy)
**Meaning:** Matching the original's frame timing, update cadence and latency. Timing parity is measured, not assumed.
**Usage:** "Timing parity holds the update at the original's cadence exactly."
**Related:** frame pacing, input latency, accuracy budget
**Plain:** The new version matches the original's frame timing, how often the game updates, and the delay before reacting. This match is measured, never just assumed.
**Simple:** The old game moved enemies sixty times a second. A stopwatch confirms the remake moves them exactly sixty times too.

### precision matching (numerical exactness)
**Meaning:** Reproducing the original's numerical results, including rounding and operation order. Precision targets are set per subsystem and verified.
**Usage:** "Precision matching keeps the last-decimal results identical for replays."
**Related:** floating-point determinism, accuracy budget, rounding mode mapping
**Plain:** The new version reproduces the original's math results exactly, including rounding and the order calculations happen in. Each part has its own target, and results are checked.
**Simple:** The old game computed a ball's speed as 3.14159. The new version must get the same last digit, or replays go off course.

### divergence localisation (bisecting divergence)
**Meaning:** Narrowing where port and original first differ, by checkpoints and bisection. Localisation turns one wrong frame into a subsystem hunt.
**Usage:** "Divergence localisation bisected the replay down to a single physics step."
**Related:** determinism checkpoints, state hashing, differential testing
**Plain:** Checkpoints and repeated halving narrow down the exact moment the new version first differs from the original. One wrong-looking frame becomes a search inside one part of the game.
**Simple:** A replay goes wrong somewhere in ten minutes. Check minute five: fine. Check minute seven: wrong. Keep halving until you find the exact moment.

### state divergence (divergent state)
**Meaning:** The point where port and original state first differ under identical inputs. Divergence is tracked forward to its visible effect.
**Usage:** "State divergence at frame 214 was a single RNG call out of order."
**Related:** determinism checkpoints, behavioural equivalence testing
**Plain:** The first moment the new version's internal game data differs from the original's, given the same inputs. That difference is then followed forward to where it becomes visible.
**Simple:** Both versions play the same replay. At one moment, a dice roll comes out differently, and three seconds later an enemy walks the wrong way.

### visual parity (visual equivalence)
**Meaning:** The port's rendered output matching the original's within the visual budget. Visual parity is judged by pixels, not by code.
**Usage:** "Visual parity was reached after the gamma and alpha fixes."
**Related:** accuracy budget, fidelity preservation, visual regression testing
**Plain:** The new version's screen images match the original's within the allowed limit. Matching is judged by comparing the actual pixels, not by reading code.
**Simple:** Two screenshots of the same scene sit side by side. Slide one over the other and the colours line up perfectly.

### audio parity (sound equivalence)
**Meaning:** Matching the original's audio timing, mixing and effects closely enough to be indistinguishable. Audio parity is measured against recorded output.
**Usage:** "Audio parity checked against the original's recorded mix at several points."
**Related:** accuracy budget, timing parity, loop point preservation
**Plain:** The new version's sound timing, mixing and effects match the original's closely enough that listeners can't tell them apart. This is checked against recordings of the original's sound.
**Simple:** Play the old game's boss music and the remake's at once. The drums hit together and nothing sounds louder or softer.

### timing model mapping (timing emulation)
**Meaning:** Mapping the original's timing assumptions (update rates, counters) onto the host's. Timing models drive pacing, physics and input.
**Usage:** "Timing model mapping runs the logic at the original's update rate exactly."
**Related:** timing parity, frame pacing, deterministic replay
**Plain:** The original's timing assumptions, like how often it updates and its internal counters, are translated to fit the new machine. These rules control game speed, physics and input.
**Simple:** An old game expected exactly fifty updates a second. On a fast new computer, the remake still holds itself to fifty.

### update-rate preservation (fixed-step preservation)
**Meaning:** Keeping the original's fixed simulation step after porting. Step changes alter every tuned number.
**Usage:** "Update-rate preservation kept the physics tuned identically."
**Related:** timing model mapping, timing parity, deterministic replay
**Plain:** The new version keeps the original's fixed step size for each simulation update. Changing that step would change every carefully tuned number in the game.
**Simple:** The old game moved everything in equal ticks. The remake keeps the same tick, so a jump still lands on the same ledge.

### RNG compatibility (random sequence parity)
**Meaning:** Preserving the original's random number sequences across the port. RNG parity is required for replays, tricks and daily seeds.
**Usage:** "RNG compatibility reproduces the original's sequence bit for bit."
**Related:** RNG seed mapping, deterministic replay, speedrun compatibility
**Plain:** The new version produces exactly the same sequence of random numbers as the original. Replays, player tricks and daily challenges with a shared starting number all depend on this.
**Simple:** In the old game, today's daily challenge always gave a sword first. The remake gives that same sword in the same spot.

### speedrun verification (trick replay testing)
**Meaning:** Verifying that established tricks still work by replaying them. Trick replays are the hardest behavioural tests.
**Usage:** "Speedrun verification replays the frame-perfect jump every build."
**Related:** speedrun compatibility, deterministic replay, input replay
**Plain:** Known player tricks are replayed in each new build to confirm they still work. These are among the hardest tests of whether the game behaves the same.
**Simple:** A famous jump needs a button press on one exact frame. Each new version replays it to check the shortcut still works.

### input lag measurement (latency benchmarking)
**Meaning:** Measuring end-to-end input latency with calibrated hardware. Latency benchmarks catch feel regressions that logs miss.
**Usage:** "Input lag measurement showed a two-frame regression after the queue change."
**Related:** input latency, timing parity, benchmark suite
**Plain:** The full delay from pressing a button to seeing the result is measured with carefully set-up equipment. This catches changes in how the game feels that logs miss.
**Simple:** A camera films a finger pressing jump and the screen. Counting frames shows the character now reacts a little later than before.

### cross-platform parity (multi-target equivalence)
**Meaning:** Verifying that several ports agree with each other and the original. Cross-platform parity covers console, PC and handheld targets.
**Usage:** "Cross-platform parity compares all three targets on the same replay."
**Related:** behavioural equivalence testing, regression against the original build
**Plain:** Several versions for different machines are checked to agree with each other and with the original. This can include console, PC and handheld versions.
**Simple:** The same recorded race plays on console, PC and handheld. All three cars cross the finish line at the identical moment.

### save compatibility testing (save interop testing)
**Meaning:** Verifying saves interoperate between original and port versions. Save tests cover load, resave and migration.
**Usage:** "Save compatibility testing round-trips saves through both builds."
**Related:** save system portability, regression against the original build
**Plain:** Checks that saves move correctly between the original and the new version. Tests cover loading, saving again and converting old saves.
**Simple:** You load your old save in the remake, play a bit, save, then open it in the old game. Everything is still there.

### mod compatibility testing (mod interop testing)
**Meaning:** Verifying that original mods and tools still load in the port. Mod tests guard the compatibility surface.
**Usage:** "Mod compatibility testing runs the three most popular mods per release."
**Related:** mod compatibility surface, save compatibility testing
**Plain:** Checks that mods and tools made for the original still load and work in the new version. This protects everything outside the game that depends on it.
**Simple:** A fan-made costume pack worked in the old game. Each new release tries it to make sure the costumes still appear.

### crash-recovery testing (resume robustness)
**Meaning:** Testing saves, resumes and recovery from interrupted states. Recovery tests cover the states players actually hit.
**Usage:** "Crash-recovery testing covers every interrupt point during a level load."
**Related:** save system portability, suspend-resume handling
**Plain:** Tests what happens when saving, resuming or loading is cut off partway. These tests focus on interruptions players really run into.
**Simple:** The power goes out halfway through loading a level. After restarting, the game offers your last save instead of breaking.

### memory leak detection (leak tracking)
**Meaning:** Detecting memory growth over long runs in the port. Leak tracking uses snapshots and growth curves.
**Usage:** "Memory leak detection found the forty-megabytes-per-hour growth."
**Related:** soak testing, heap fragmentation
**Plain:** Watches how much memory the new version uses over long runs to spot growth that never stops. Snapshots taken over time show the growth as a rising curve.
**Simple:** A memory graph climbs steadily during a long play session and never drops back. Something keeps taking memory without giving it back.

### performance profiling port (host profiling)
**Meaning:** Profiling the port on host hardware to find its own bottlenecks. Port profiling targets the seams the translation layer added.
**Usage:** "Performance profiling port pointed at the translation layer's barrier insertion."
**Related:** profiling comparison, frame budget, benchmark suite
**Plain:** The new version is measured on the new machine to find its own slow spots. The focus is the extra layer that converts the old game's code to run there.
**Simple:** A chart shows most time spent in the part that translates old game instructions, not in the game itself.

### frame-time tracking (frame time monitoring)
**Meaning:** Tracking per-frame costs over time to spot pacing regressions. Frame-time graphs show hitches that averages hide.
**Usage:** "Frame-time tracking shows the hitch every third level load."
**Related:** frame pacing, performance regression, benchmark suite
**Plain:** The time each frame takes is recorded over a play session to spot stutters. A frame-by-frame graph shows sudden spikes that an average would hide.
**Simple:** The average looks smooth, but the frame graph shows a tall spike every time a door opens. That's the stutter players notice.

### load time measurement (load benchmarking)
**Meaning:** Measuring asset load times across targets and builds. Load benchmarks catch conversion and packing regressions.
**Usage:** "Load time measurement caught the repack regression in the audio bundle."
**Related:** load-time cost, performance regression, benchmark suite
**Plain:** How long game files take to load is measured on each machine and each build. This catches slowdowns caused by how files were converted or bundled.
**Simple:** The sound files used to load in two seconds. After being repackaged, they take six, and the measurement catches it.

### determinism verification (determinism audit)
**Meaning:** Repeatedly running the same replay to confirm identical output. Determinism audits catch thread- and address-dependent bugs.
**Usage:** "Determinism verification ran the replay ten times and compared hashes."
**Related:** deterministic replay, state hashing, regression suite
**Plain:** The same replay is run again and again to confirm the output is identical every time. This catches bugs that depend on thread order or memory location.
**Simple:** You play the same recording ten times. Nine end with a score of 500, one with 501, so something is unpredictable.

### headless testing (headless simulation run)
**Meaning:** Running the simulation without rendering to test logic fast. Headless runs scale the regression suite.
**Usage:** "Headless testing runs the replay a hundred times without a window."
**Related:** deterministic replay, regression suite
**Plain:** The game's logic runs without drawing anything on screen so tests finish quickly. This lets many more tests run at once.
**Simple:** Instead of showing the race, the computer silently runs it a hundred times in a minute and just reports who won.

### automated regression (CI regression)
**Meaning:** Running equivalence and regression checks automatically on every change. Automated regression gates merges.
**Usage:** "Automated regression runs the replay suite on every pull request."
**Related:** regression suite, deterministic replay, behavioural equivalence testing
**Plain:** Equivalence and regression checks run by themselves on every change. A change cannot be merged until they pass.
**Simple:** Someone submits a fix. Before anyone reviews it, a robot runs every recorded replay and marks the fix green or red.

### test scenario coverage (coverage matrix)
**Meaning:** Mapping which game states, modes and inputs the regression tests cover. Coverage matrices expose blind spots.
**Usage:** "Test scenario coverage shows the menu is untested in the replay suite."
**Related:** regression suite, feature parity audit
**Plain:** A map showing which game situations, modes and inputs the tests actually cover. Empty spots on the map show what nobody is testing.
**Simple:** A checklist grid shows every level and mode. The pause menu square is blank, so no test ever opens it.

### edge-case testing (boundary scenario testing)
**Meaning:** Testing the original's edge behaviours: zero items, full menus, rapid input. Edge cases expose assumptions the happy path hides.
**Usage:** "Edge-case testing covers the empty-inventory frame the original survived."
**Related:** crash parity, error handling parity
**Plain:** Tests the original's behaviour in unusual situations, such as having zero items, a full menu or very fast button presses. These reveal hidden assumptions normal play never touches.
**Simple:** A tester empties their whole backpack, then opens it. The old game showed an empty list; the remake must not crash.

### stress testing (load stress)
**Meaning:** Pushing the port far beyond normal load to find breaking points. Stress tests expose limits the original never hit.
**Usage:** "Stress testing flooded the scene with particles to find the budget."
**Related:** soak testing, frame budget, performance regression
**Plain:** The new version is pushed far past normal use to find where it breaks. This can reveal limits the original never reached.
**Simple:** Testers fill one room with ten thousand sparks until the game slows to a crawl, showing how much it can take.

### compatibility matrix (target compatibility grid)
**Meaning:** Tracking which hosts, resolutions and configurations each build supports. The matrix guides support and regression priorities.
**Usage:** "The compatibility matrix lists the supported host configurations."
**Related:** feature parity matrix, hardware scaling
**Plain:** A table tracking which computers, screen sizes and settings each build supports. It helps decide what to support and what to test first.
**Simple:** A chart has rows for laptops and gaming PCs, columns for screen sizes, and a check mark wherever the game runs.

### regression baseline (golden baseline)
**Meaning:** The recorded reference behaviour that every build is compared against. Baselines are versioned and re-baselined deliberately.
**Usage:** "Regression baseline is updated once per release, with review."
**Related:** golden-output tests, regression against the original build
**Plain:** The saved reference behaviour that every build is compared to. These references are kept with version labels and are replaced only on purpose.
**Simple:** A folder holds the official screenshots of every level. Each new build's screens are compared against those exact pictures.

### re-baselining (baseline update)
**Meaning:** Deliberately updating the reference behaviour when a change is intended. Re-baselining is a reviewable, recorded decision.
**Usage:** "Re-baselining documents every accepted visual difference."
**Related:** golden-output tests, regression baseline
**Plain:** The saved reference is updated on purpose when a change in behaviour is intended. This update is a recorded decision that others can review.
**Simple:** Artists brightened the sky on purpose. The team approves it and replaces the old reference picture, noting why.

### flaky test triage (non-deterministic test handling)
**Meaning:** Diagnosing tests that pass and fail without code changes. Flaky tests usually hide real determinism bugs.
**Usage:** "Flaky test triage found the thread-order assumption in the loader."
**Related:** deterministic replay, regression suite
**Plain:** Finding out why some tests pass sometimes and fail other times with no code changes. These unreliable tests often point to real bugs where results aren't repeatable.
**Simple:** A test passes on Monday and fails on Tuesday with the same code. Digging in shows two tasks sometimes finish in a different order.

### savestate (save state)
**Meaning:** A snapshot of an emulated machine's complete state, including CPU registers, memory and device state, that can be restored instantly. Used for convenience, debugging and comparing behavior between implementations.
**Usage:** "Load the savestate right before the crash and step through with the debugger."
**Related:** emulator, snapshot, determinism, replay
**Plain:** A complete freeze-frame of an emulated system that can be reloaded later to continue exactly from that moment.
**Simple:** Like bookmarking a page and also freezing time, so everything is exactly where it was when you return.

### characterization testing (golden master testing)
**Meaning:** Testing legacy code by recording its current outputs for many inputs and asserting that changed or ported code produces exactly the same outputs, whether or not the behaviour is correct. It enables safe refactoring and porting without a specification.
**Usage:** "Before touching the pricing engine we captured ten thousand golden master outputs as characterization tests."
**Related:** snapshot test (golden file, approval test), regression test, language migration, trace comparison
**Plain:** Recording what an old program currently does, then checking a new version does exactly the same thing, even before anyone knows if that behaviour is right.
**Simple:** Like photographing every room before renovating, then checking afterwards that everything is back where it was.

### test ROM (hardware accuracy test suite)
**Meaning:** A small program written for a specific console or CPU that exercises particular hardware behaviour, such as instruction timing or video quirks, and reports pass or fail. Emulator and port developers run suites of them to measure accuracy.
**Usage:** "We pass every CPU test ROM now, but the PPU timing tests still fail on sprite overflow."
**Related:** cycle-accurate emulation, regression test, scanline timing, MMIO emulation
**Plain:** A tiny program for an old game machine that checks one specific behaviour and shows whether an emulator copies it correctly.
**Simple:** Like a driving test course with set manoeuvres; each cone tells you whether the car handled that turn correctly.

### trace comparison (lockstep tracing)
**Meaning:** Running the original program, usually in a reference emulator, and the port or recompiled version side by side, logging instruction or state traces, and diffing them to find the first point of divergence. It pinpoints translation and emulation bugs.
**Usage:** "Trace comparison shows we diverge at frame 812 when the RNG seed is read one call early."
**Related:** characterization testing, TAS movie replay, differential testing, static recompilation
**Plain:** Running the original and the copy at the same time, writing down every step each takes, and finding the very first step where they disagree.
**Simple:** Like two people following the same recipe side by side, comparing notes after every step to catch who went wrong first.

### vertical blank (VBlank)
**Meaning:** The interval between frames when a display has finished drawing and the beam returns to the top, used by older hardware for safe video updates and as the game loop's timing source. Emulators and ports must reproduce its timing and interrupts.
**Usage:** "The game updates the sprite table in the VBlank interrupt, so our port must fire it at exactly 60 Hz."
**Related:** scanline timing (raster effects), vsync (vertical synchronization), frame pacing, fixed timestep
**Plain:** The short pause between one screen picture and the next. Old games used that pause to update graphics safely and to keep time.
**Simple:** Like the moment a stagehand changes scenery while the curtain is briefly down between scenes.

### TAS movie replay (input movie verification)
**Meaning:** Replaying a recorded file of frame-exact controller inputs, as made for tool-assisted speedruns, on a port or emulator and checking the game reaches the same states. Any divergence reveals timing, randomness or logic differences from the original.
**Usage:** "The port desyncs from the TAS movie replay in level 3, so our collision code differs somewhere."
**Related:** tool-assisted speedrun (TAS), trace comparison, determinism (deterministic lockstep), characterization testing
**Plain:** Playing back a recording of exact button presses on a rebuilt game to see whether everything happens exactly as it did in the original.
**Simple:** Like replaying a chess game move by move on a new board to confirm it ends in the same position.
