# Verification and Equivalence

Terms for proving the port matches the original: determinism, replay, regression and accuracy budgets.

### behavioural equivalence testing (behaviour parity testing)
**Meaning:** Testing that the port produces the same observable behaviour as the original for the same inputs. Equivalence is defined by observation, not by code structure.
**Usage:** "Behavioural equivalence testing compares the port against the original on the same input replay."
**Related:** differential testing, deterministic replay, golden-output tests

### differential testing (differential comparison)
**Meaning:** Running the original and the port on identical inputs and comparing their outputs frame by frame. Differences are bugs unless documented as intended.
**Usage:** "Differential testing runs both builds on the same replay and diffs the frames."
**Related:** behavioural equivalence testing, deterministic replay, frame-by-frame comparison

### deterministic replay (replay-based testing)
**Meaning:** Driving a build with a recorded input sequence and requiring identical results. Determinism is what makes replay comparison meaningful.
**Usage:** "Deterministic replay recorded once runs on every build in CI."
**Related:** deterministic execution, input recording, regression against the original build

### deterministic execution (determinism)
**Meaning:** Execution where the same inputs always produce the same state and output, with no timing or address dependence. Porting breaks determinism through threads, seeds and pointers.
**Usage:** "Deterministic execution is the prerequisite for any frame-by-frame comparison."
**Related:** deterministic replay, RNG seed mapping, floating-point determinism

### RNG seed mapping (seed compatibility)
**Meaning:** Preserving or translating the original's random number sequences. Seeds and algorithms must match for replays and tricks to reproduce.
**Usage:** "RNG seed mapping keeps the original generator so replay inputs land the same."
**Related:** deterministic execution, speedrun compatibility, behavioural equivalence testing

### floating-point determinism (FP reproducibility)
**Meaning:** Reproducible floating-point results across builds and hosts, accounting for contraction, FMA and ordering. Porting breaks determinism in the last decimals.
**Usage:** "Floating-point determinism forced a single contraction setting across all builds."
**Related:** floating-point ABI differences, deterministic execution, precision matching

### golden-output tests (golden images)
**Meaning:** Recorded expected outputs (frames, logs, checksums) that the port must match. Goldens are regenerated deliberately, never silently.
**Usage:** "Golden-output tests pin the title screen so regressions are visible."
**Related:** frame-by-frame comparison, regression suite, visual regression testing

### frame-by-frame comparison (frame diff)
**Meaning:** Comparing the port's frames against the original's for the same inputs. Diffs are pixel or checksum based.
**Usage:** "Frame-by-frame comparison narrows a regression to a single frame."
**Related:** differential testing, visual regression testing, golden-output tests

### visual regression testing (visual diff testing)
**Meaning:** Automated image comparison of rendered frames against references. Visual diffs catch what logs miss.
**Usage:** "Visual regression testing flags the alpha change before anyone sees it."
**Related:** golden-output tests, frame-by-frame comparison, perceptual diff

### perceptual diff (perceptual comparison)
**Meaning:** Comparing frames in a way that tolerates invisible precision differences and flags visible ones. Perceptual diffs reduce false positives from rounding.
**Usage:** "Perceptual diff treats last-decimal differences as noise and flags real pixel shifts."
**Related:** visual regression testing, accuracy budget, floating-point determinism

### hash comparison (frame checksum comparison)
**Meaning:** Hashing state or frames for fast equality checks between builds. Hashes compress comparison to a single number per frame.
**Usage:** "Hash comparison reduces a whole level to one checksum per frame."
**Related:** deterministic replay, golden-output tests, regression against the original build

### state hashing (state checksum)
**Meaning:** Hashing simulation state at fixed points to detect divergence cheaply. State hashes localise divergence to a subsystem.
**Usage:** "State hashing narrowed the divergence to physics before any frame diff ran."
**Related:** hash comparison, determinism checkpoints, frame-by-frame comparison

### determinism checkpoints (checkpoint comparison)
**Meaning:** Capturing full state at defined points and comparing between original and port. Checkpoints localise divergence without storing every frame.
**Usage:** "Determinism checkpoints at every level start localise divergence to one subsystem."
**Related:** state hashing, deterministic replay, regression against the original build

### input recording (input capture)
**Meaning:** Recording an input sequence for later replay against any build. Recordings are the seed of replay-based regression.
**Usage:** "Input recording captured the trick run once for the whole test suite."
**Related:** deterministic replay, behavioural equivalence testing

### input replay (replay driver)
**Meaning:** Replaying a recorded input sequence into a build to reproduce a scenario. Replays make rare states testable.
**Usage:** "Input replay drives the same inputs into both builds for comparison."
**Related:** deterministic replay, input recording, regression suite

### regression against the original build (original-binary regression)
**Meaning:** Testing the port against the original build's recorded behaviour on every change. The original is the oracle of the whole port.
**Usage:** "Regression against the original build runs on every commit."
**Related:** golden-output tests, behavioural equivalence testing, differential testing

### regression suite (port regression harness)
**Meaning:** The automated collection of replay, golden and hash checks guarding the port. Suites gate merges and releases.
**Usage:** "The regression suite catches divergence before review ever sees it."
**Related:** deterministic replay, golden-output tests, crash parity

### crash parity (crash behaviour parity)
**Meaning:** Reproducing the original's crash and error behaviour where it is part of the specification. Crash parity matters when bugs are preserved deliberately.
**Usage:** "Crash parity keeps the original's out-of-bounds crash on purpose for the trick."
**Related:** legacy bug preservation, behavioural equivalence testing, error code mapping

### error handling parity (error behaviour match)
**Meaning:** Matching the original's error responses (messages, retries, fallbacks) in the port. Error differences read as bugs even when behaviour is fine.
**Usage:** "Error handling parity covers the disk-full path the original showed a message for."
**Related:** crash parity, behavioural equivalence testing, error code mapping

### soak testing (long-run stability testing)
**Meaning:** Running the port for hours to expose leaks, drift and fragmentation. Soak tests cover what short replays miss.
**Usage:** "Soak testing surfaced the leak that only appears after an hour."
**Related:** memory budget, heap fragmentation, regression suite

### performance regression (performance regression tracking)
**Meaning:** Measuring frame times and load times against a baseline to catch slowdowns. Performance regressions are as real as correctness ones.
**Usage:** "Performance regression tracking caught the two-millisecond regression in the loader."
**Related:** frame budget, benchmark suite, profiling comparison

### benchmark suite (benchmark harness)
**Meaning:** Fixed scenarios with measured times used to track performance across changes. Benchmarks make A/B comparisons repeatable.
**Usage:** "Benchmark suite reports the same three scenarios every night."
**Related:** performance regression, frame budget, profiling comparison

### profiling comparison (profile diffing)
**Meaning:** Comparing host-side profiles of original and port to find performance shifts. Profile diffs point at the exact function that regressed.
**Usage:** "Profiling comparison shows the loader regression was in the decompressor."
**Related:** performance regression, benchmark suite, A/B testing

### A/B testing (before-and-after measurement)
**Meaning:** Running the same measurement on two builds to compare them directly. A/B runs isolate one change's effect.
**Usage:** "A/B testing isolated the allocator change from everything else in the build."
**Related:** profiling comparison, benchmark suite, performance regression

### accuracy budget (fidelity error budget)
**Meaning:** The allowed amount of deviation from original behaviour, set per subsystem. Budgets turn vague fidelity into measurable targets.
**Usage:** "The accuracy budget allows one-pixel drift but no frame-timing slack."
**Related:** fidelity preservation, perceptual diff, frame pacing

### timing parity (timing accuracy)
**Meaning:** Matching the original's frame timing, update cadence and latency. Timing parity is measured, not assumed.
**Usage:** "Timing parity holds the update at the original's cadence exactly."
**Related:** frame pacing, input latency, accuracy budget

### precision matching (numerical exactness)
**Meaning:** Reproducing the original's numerical results, including rounding and operation order. Precision targets are set per subsystem and verified.
**Usage:** "Precision matching keeps the last-decimal results identical for replays."
**Related:** floating-point determinism, accuracy budget, rounding mode mapping

### divergence localisation (bisecting divergence)
**Meaning:** Narrowing where port and original first differ, by checkpoints and bisection. Localisation turns one wrong frame into a subsystem hunt.
**Usage:** "Divergence localisation bisected the replay down to a single physics step."
**Related:** determinism checkpoints, state hashing, differential testing

### state divergence (divergent state)
**Meaning:** The point where port and original state first differ under identical inputs. Divergence is tracked forward to its visible effect.
**Usage:** "State divergence at frame 214 was a single RNG call out of order."
**Related:** determinism checkpoints, behavioural equivalence testing

### visual parity (visual equivalence)
**Meaning:** The port's rendered output matching the original's within the visual budget. Visual parity is judged by pixels, not by code.
**Usage:** "Visual parity was reached after the gamma and alpha fixes."
**Related:** accuracy budget, fidelity preservation, visual regression testing

### audio parity (sound equivalence)
**Meaning:** Matching the original's audio timing, mixing and effects closely enough to be indistinguishable. Audio parity is measured against recorded output.
**Usage:** "Audio parity checked against the original's recorded mix at several points."
**Related:** accuracy budget, timing parity, loop point preservation

### timing model mapping (timing emulation)
**Meaning:** Mapping the original's timing assumptions (update rates, counters) onto the host's. Timing models drive pacing, physics and input.
**Usage:** "Timing model mapping runs the logic at the original's update rate exactly."
**Related:** timing parity, frame pacing, deterministic replay

### update-rate preservation (fixed-step preservation)
**Meaning:** Keeping the original's fixed simulation step after porting. Step changes alter every tuned number.
**Usage:** "Update-rate preservation kept the physics tuned identically."
**Related:** timing model mapping, timing parity, deterministic replay

### RNG compatibility (random sequence parity)
**Meaning:** Preserving the original's random number sequences across the port. RNG parity is required for replays, tricks and daily seeds.
**Usage:** "RNG compatibility reproduces the original's sequence bit for bit."
**Related:** RNG seed mapping, deterministic replay, speedrun compatibility

### speedrun verification (trick replay testing)
**Meaning:** Verifying that established tricks still work by replaying them. Trick replays are the hardest behavioural tests.
**Usage:** "Speedrun verification replays the frame-perfect jump every build."
**Related:** speedrun compatibility, deterministic replay, input replay

### input lag measurement (latency benchmarking)
**Meaning:** Measuring end-to-end input latency with calibrated hardware. Latency benchmarks catch feel regressions that logs miss.
**Usage:** "Input lag measurement showed a two-frame regression after the queue change."
**Related:** input latency, timing parity, benchmark suite

### cross-platform parity (multi-target equivalence)
**Meaning:** Verifying that several ports agree with each other and the original. Cross-platform parity covers console, PC and handheld targets.
**Usage:** "Cross-platform parity compares all three targets on the same replay."
**Related:** behavioural equivalence testing, regression against the original build

### save compatibility testing (save interop testing)
**Meaning:** Verifying saves interoperate between original and port versions. Save tests cover load, resave and migration.
**Usage:** "Save compatibility testing round-trips saves through both builds."
**Related:** save system portability, regression against the original build

### mod compatibility testing (mod interop testing)
**Meaning:** Verifying that original mods and tools still load in the port. Mod tests guard the compatibility surface.
**Usage:** "Mod compatibility testing runs the three most popular mods per release."
**Related:** mod compatibility surface, save compatibility testing

### crash-recovery testing (resume robustness)
**Meaning:** Testing saves, resumes and recovery from interrupted states. Recovery tests cover the states players actually hit.
**Usage:** "Crash-recovery testing covers every interrupt point during a level load."
**Related:** save system portability, suspend-resume handling

### memory leak detection (leak tracking)
**Meaning:** Detecting memory growth over long runs in the port. Leak tracking uses snapshots and growth curves.
**Usage:** "Memory leak detection found the forty-megabytes-per-hour growth."
**Related:** soak testing, heap fragmentation

### performance profiling port (host profiling)
**Meaning:** Profiling the port on host hardware to find its own bottlenecks. Port profiling targets the seams the translation layer added.
**Usage:** "Performance profiling port pointed at the translation layer's barrier insertion."
**Related:** profiling comparison, frame budget, benchmark suite

### frame-time tracking (frame time monitoring)
**Meaning:** Tracking per-frame costs over time to spot pacing regressions. Frame-time graphs show hitches that averages hide.
**Usage:** "Frame-time tracking shows the hitch every third level load."
**Related:** frame pacing, performance regression, benchmark suite

### load time measurement (load benchmarking)
**Meaning:** Measuring asset load times across targets and builds. Load benchmarks catch conversion and packing regressions.
**Usage:** "Load time measurement caught the repack regression in the audio bundle."
**Related:** load-time cost, performance regression, benchmark suite

### determinism verification (determinism audit)
**Meaning:** Repeatedly running the same replay to confirm identical output. Determinism audits catch thread- and address-dependent bugs.
**Usage:** "Determinism verification ran the replay ten times and compared hashes."
**Related:** deterministic replay, state hashing, regression suite

### headless testing (headless simulation run)
**Meaning:** Running the simulation without rendering to test logic fast. Headless runs scale the regression suite.
**Usage:** "Headless testing runs the replay a hundred times without a window."
**Related:** deterministic replay, regression suite

### automated regression (CI regression)
**Meaning:** Running equivalence and regression checks automatically on every change. Automated regression gates merges.
**Usage:** "Automated regression runs the replay suite on every pull request."
**Related:** regression suite, deterministic replay, behavioural equivalence testing

### test scenario coverage (coverage matrix)
**Meaning:** Mapping which game states, modes and inputs the regression tests cover. Coverage matrices expose blind spots.
**Usage:** "Test scenario coverage shows the menu is untested in the replay suite."
**Related:** regression suite, feature parity audit

### edge-case testing (boundary scenario testing)
**Meaning:** Testing the original's edge behaviours: zero items, full menus, rapid input. Edge cases expose assumptions the happy path hides.
**Usage:** "Edge-case testing covers the empty-inventory frame the original survived."
**Related:** crash parity, error handling parity

### stress testing (load stress)
**Meaning:** Pushing the port far beyond normal load to find breaking points. Stress tests expose limits the original never hit.
**Usage:** "Stress testing flooded the scene with particles to find the budget."
**Related:** soak testing, frame budget, performance regression

### compatibility matrix (target compatibility grid)
**Meaning:** Tracking which hosts, resolutions and configurations each build supports. The matrix guides support and regression priorities.
**Usage:** "The compatibility matrix lists the supported host configurations."
**Related:** feature parity matrix, hardware scaling

### regression baseline (golden baseline)
**Meaning:** The recorded reference behaviour that every build is compared against. Baselines are versioned and re-baselined deliberately.
**Usage:** "Regression baseline is updated once per release, with review."
**Related:** golden-output tests, regression against the original build

### re-baselining (baseline update)
**Meaning:** Deliberately updating the reference behaviour when a change is intended. Re-baselining is a reviewable, recorded decision.
**Usage:** "Re-baselining documents every accepted visual difference."
**Related:** golden-output tests, regression baseline

### flaky test triage (non-deterministic test handling)
**Meaning:** Diagnosing tests that pass and fail without code changes. Flaky tests usually hide real determinism bugs.
**Usage:** "Flaky test triage found the thread-order assumption in the loader."
**Related:** deterministic replay, regression suite
