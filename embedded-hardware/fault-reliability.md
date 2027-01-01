# Fault & Reliability

### Brownout
**Meaning:** A supply dip into a range where operation or state retention is no longer guaranteed, distinct from a fully removed supply. Peripheral and memory demands can make firmware activity the trigger.
**Usage:** "The radio burst causes a brownout that resets the MCU while the average supply reading still looks healthy."
**Related:** BOR, load transient, decoupling
**Plain:** The power supply sags into a range where a device can't be trusted to work or keep its data, without fully turning off. The device's own heavy activity can cause the sag.
**Simple:** Lights dim when the washing machine starts, and the alarm clock quietly resets to midnight.

### Blackout / power cycle
**Meaning:** Complete supply loss and subsequent restoration during which all volatile state is lost except explicitly retained or stored state. It does not exercise the same marginal-supply paths as a brownout.
**Usage:** "The desk test cycles power cleanly but never reproduces the field brownout failure."
**Related:** brownout, warm reset, cold boot
**Plain:** Power going fully off and then back on, which wipes everything in temporary memory except what was deliberately saved. It doesn't recreate the problems of a partial power sag.
**Simple:** Unplugging the game console erases your unsaved level, but your saved games are still there when it turns back on.

### Cold boot / warm reset
**Meaning:** Startup from power-off versus restart while rails and some state remain, exposing different initialization assumptions. Retained RAM can make warm-reset-only bugs look random.
**Usage:** "The bug reproduces on warm reset only because cold boot clears the corrupted retention region."
**Related:** retention RAM, reset cause, power cycle
**Plain:** A cold boot starts the device from fully off; a warm reset restarts it while power and some memory stay. Leftover memory can make bugs that only appear after a warm reset look random.
**Simple:** Restarting a game from the menu keeps a glitch, but turning the console fully off and on clears it.

### Reset cause register
**Meaning:** Latched evidence indicating whether watchdog, pin, power, software or other conditions caused the restart. It must be captured before initialization destroys or obscures it.
**Usage:** "Read the reset cause first; clearing it during clock setup erased the only clue."
**Related:** crash record, watchdog reset, brownout
**Plain:** A small record in the chip that notes why it last restarted, such as a power drop, a stuck program, or a button press. It must be read before startup code clears it.
**Simple:** A note on the fridge says why dinner was cancelled, but someone tosses it before you get home.

### Reset loop / boot loop
**Meaning:** Repeated restart before stable operation, often because the same fault recurs before recovery state changes. A reset alone is not a recovery strategy.
**Usage:** "The watchdog catches the crash but the same boot loop returns until rollback changes the image."
**Related:** boot attempt counter, rollback, watchdog
**Plain:** A device keeps restarting before it ever settles, usually because the same problem happens again each time. Simply restarting doesn't fix anything unless something changes.
**Simple:** A phone shows its logo, goes black, shows the logo again, over and over.

### Boot attempt counter
**Meaning:** Persistent accounting of unsuccessful starts used to trigger fallback behavior rather than retrying forever. It must be cleared only after a meaningful health point.
**Usage:** "Increment the boot attempts before starting the app and clear them only after the self-test passes."
**Related:** reset loop, rollback, retention RAM
**Plain:** A saved count of failed startups that lets the device switch to a backup plan instead of retrying forever. The count is cleared only after the device shows it is truly working.
**Simple:** After three failed tries starting the new app version, the phone goes back to the old version that worked.

### Brick / bricked device
**Meaning:** A device left unable to boot or accept useful recovery through its intended interfaces, though low-level recovery may still exist. It is an operational outcome rather than a precise root cause.
**Usage:** "The interrupted update did not damage silicon; it bricked the normal boot path and recovery mode still works."
**Related:** soft brick, hard brick, recovery mode
**Plain:** A device that can no longer start up or be fixed through its normal methods. Deeper repair options may still exist; the word describes the result, not what caused it.
**Simple:** A tablet loses power during an update and now shows only a black screen when you press the button.

### Soft brick / hard brick
**Meaning:** A soft brick retains a practical recovery route such as ROM download or a bootloader, while a hard brick lacks one without invasive intervention. The distinction depends on the device's actual recovery design.
**Usage:** "It is only a soft brick because the ROM recovery path can still accept a signed image."
**Related:** boot ROM, chip-off reading, brick
**Plain:** A soft brick can still be repaired through a built-in recovery route; a hard brick has no such route without opening the device. Which one you get depends on how the device was designed.
**Simple:** A frozen console that a special button combo can restore versus one that needs a repair shop.

### Recovery mode
**Meaning:** A deliberately preserved path to restore firmware or configuration when normal operation is unavailable. Its access controls must survive both corrupted updates and field security requirements.
**Usage:** "Recovery mode is our last resort, so do not let application code overwrite its authorization data."
**Related:** ROM bootloader recovery, brick, failsafe
**Plain:** A deliberately protected way to reinstall or repair a device's software when normal startup fails. Its access protections must survive both broken updates and security needs.
**Simple:** A phone won't start, so you hold two buttons and get a repair menu that reinstalls the system.

### Failsafe (fail-safe)
**Meaning:** Design that brings the system to a defined lower-hazard state when a fault occurs, accepting possible loss of service. Safe shutdown is not always enough to keep a process running.
**Usage:** "On lost communications the outputs go to the validated failsafe state instead of retaining stale commands indefinitely."
**Related:** fail-operational, safe state, heartbeat
**Plain:** Designing a system to move into a known, less dangerous condition when something fails, even if it stops working. Simply shutting down isn't always safe for every process.
**Simple:** A garage door stops and reverses when a sensor beam is blocked, even though the door stays open.

### Fail-operational
**Meaning:** Continuing required function through specified failures, usually through redundancy and isolation rather than immediate shutdown. Remaining capacity and later fault handling must be explicit.
**Usage:** "The dual-channel controller is fail-operational after one lane drops out, but a second fault invokes the failsafe state."
**Related:** fail-silent, redundancy, failsafe
**Plain:** A system keeps doing its essential job even after certain parts fail, usually by having backups that are kept separate. How much capacity remains, and what happens at the next failure, must be planned.
**Simple:** A plane keeps flying after one engine fails, using the other engine.

### Fail-silent
**Meaning:** A fault behavior where a component stops producing output rather than emitting incorrect or ambiguous data. Silence still needs timeout detection and an appropriate system response.
**Usage:** "The sensor is fail-silent, so the controller needs a freshness timeout to recognize the fault."
**Related:** heartbeat, data quality, failsafe
**Plain:** When a part breaks, it goes quiet instead of sending wrong or confusing data. Other parts still need to notice the silence, for example by waiting only so long for a reply.
**Simple:** A thermometer stops showing numbers instead of showing a wrong one, so the thermostat notices no update came.

### Safe state
**Meaning:** The engineered actuator and system condition considered acceptable after a detected fault for a particular process. There is no universal all-outputs-off definition.
**Usage:** "For this heater the safe state removes drive, but the cooling fan must remain active."
**Related:** failsafe, interlock, hazard analysis
**Plain:** The specific condition a system's parts should be put into after a problem is detected, chosen for that particular job. Turning everything off isn't automatically safe.
**Simple:** When an oven fails, the heat switches off but the cooling fan keeps running so nothing melts.

### Fault containment region
**Meaning:** A boundary intended to keep one failure from corrupting or disabling unrelated functions through shared resources or propagation. Logical separation without shared-resource analysis is incomplete.
**Usage:** "Both channels share one clock supplier, so the claimed fault containment region has a common-cause hole."
**Related:** common-cause failure, isolation, redundant channel
**Plain:** A boundary meant to stop one failure from spreading into unrelated parts of a system. Separating things on paper isn't enough if they still share something.
**Simple:** Two rooms have separate doors, but a fire spreads anyway through the shared air vent.

### Common-cause failure
**Meaning:** One event or shared dependency defeating elements intended to provide independent fault tolerance. Duplicated software or power can recreate the same vulnerability.
**Usage:** "The two MCUs are redundant until the same brownout resets both through their shared rail."
**Related:** redundancy, fault containment region, PVT
**Plain:** One event or one shared piece knocks out several backups that were supposed to fail independently. Copying the same software or power source can bring the same weakness back.
**Simple:** Two backup flashlights both die because they share the same dead battery pack.

### Redundancy (1oo2, 2oo3)
**Meaning:** Replication and voting architectures selected for availability, integrity or safety behavior under defined faults. More channels add comparison, synchronization and common-cause concerns.
**Usage:** "A 2oo3 vote masks one bad channel, but two channels sharing corrupted input data still agree on the wrong result."
**Related:** voting, fail-operational, common-cause failure
**Plain:** Using several copies of a part and comparing their outputs, like one-of-two or two-of-three. Extra copies need syncing and comparing, and can still all be fooled together.
**Simple:** Three judges score a dive and the majority wins, but all three can be wrong if they saw the same blurry replay.

### Voting / discrepancy detection
**Meaning:** Comparing redundant results or inputs to select a valid output and expose disagreement. Detecting disagreement is distinct from knowing which channel is right.
**Usage:** "The voter detects the discrepancy but still needs a policy for loss of the remaining trusted channel."
**Related:** redundancy, diagnostics, failsafe
**Plain:** Comparing results from duplicate parts to pick a trustworthy output and spot when they disagree. Noticing a disagreement doesn't reveal which copy is correct.
**Simple:** Two clocks in a room show different times; you know one is wrong, but not which.

### Fault detection coverage
**Meaning:** The proportion of relevant faults a mechanism can actually detect under stated assumptions, not a claim that some diagnostics exist. Undetected dangerous failures remain in the residual risk.
**Usage:** "The RAM test improves detection coverage but says nothing about a stuck actuator feedback contact."
**Related:** diagnostic coverage, FMEDA, latent fault
**Plain:** The share of relevant faults that a checking method actually catches under stated conditions. Having some checks isn't the same as catching most faults; the uncaught dangerous ones remain a risk.
**Simple:** A smoke alarm catches kitchen fires, but nothing warns you about a leaking water pipe.

### Latent fault
**Meaning:** A hidden fault that does not immediately affect normal operation until another condition or demand exposes it. Periodic tests exist partly to reveal these before an emergency.
**Usage:** "The backup relay has a latent contact fault that only appears when the primary path fails."
**Related:** proof test, fault detection coverage, diagnostic interval
**Plain:** A hidden fault that causes no trouble during normal use until some other situation needs that part. Regular tests are partly meant to find these before an emergency.
**Simple:** A spare tire has been flat for months, and you only notice on the day you need it.

### Diagnostic test interval / proof test
**Meaning:** Scheduled exercise of safety or protection functions to reveal faults not exposed by continuous diagnostics. The test quality and real process coverage matter more than merely running a task.
**Usage:** "The proof test energizes the output but never verifies that the final actuator actually moves."
**Related:** latent fault, proof-test coverage, SIL
**Plain:** Scheduled tests that actually run a safety feature to uncover faults that constant checks miss. How well the test checks the real action matters more than just running it.
**Simple:** A fire drill checks that the alarm rings but never checks whether the sprinklers actually spray.

### Watchdog supervision strategy
**Meaning:** Deciding exactly whose liveness and what work completion a watchdog represents, rather than letting any running loop feed it. Effective supervision covers critical tasks, deadlines and progress.
**Usage:** "One idle task feeds the watchdog while the acquisition task has been deadlocked for hours."
**Related:** watchdog timer, heartbeat, window watchdog
**Plain:** Deciding exactly which work a watchdog timer (a timer that restarts a stuck device) is vouching for, so it only stays satisfied when critical tasks really make progress.
**Simple:** A lifeguard checks only one swimmer who waves, while another swimmer has been stuck underwater.

### Deadlock / livelock
**Meaning:** Deadlock blocks participants waiting on one another; livelock keeps executing without useful progress because repeated reactions prevent completion. Both can survive a simple CPU-busy health check.
**Usage:** "The retry tasks livelock: each keeps running and broadcasting, so neither ever reaches the committed state."
**Related:** watchdog supervision, priority inversion, timeout
**Plain:** In a deadlock, parts wait on each other forever and stop; in a livelock, they keep reacting to each other without finishing. Both can still pass a simple is-it-busy check.
**Simple:** Two people keep stepping the same way in a hallway and never pass; two cars nose to nose each wait for the other to back up.

### Hang vs crash
**Meaning:** A hang stops useful progress without necessarily taking an exception, while a crash enters a fault or abort path. They require different instrumentation and recovery evidence.
**Usage:** "There is no HardFault record because the device hangs in a driver wait loop rather than crashing."
**Related:** deadlock, watchdog, HardFault
**Plain:** A hang means the program stops making progress without failing outright; a crash means it hits an error and aborts. Each needs different clues and a different recovery.
**Simple:** A frozen video that still shows the play button versus the app suddenly closing with an error.

### Assert / failed invariant
**Meaning:** An explicit stop or diagnostic on a condition firmware requires to hold, exposing violated assumptions near their source. Production handling must have a deliberate policy.
**Usage:** "The assert fires in the field, but the release build only logs it and continues with invalid state."
**Related:** invariant, defensive programming, fault escalation
**Plain:** A check in the code that a required condition is true, stopping or reporting right where an assumption breaks. Finished products need a clear plan for what happens when it fails.
**Simple:** A recipe app checks that the oven is preheated before the cake step, and stops if it isn't.

### Fault escalation
**Meaning:** Promotion of a specific fault to a more severe handler when it cannot or is not configured to be handled locally. The final exception name can hide the originating condition.
**Usage:** "The disabled memory fault escalates to HardFault, so decoding only the top handler misses the protection error."
**Related:** HardFault, MemManage fault, assert
**Plain:** When a specific error can't be handled where it happened, it gets passed up to a more general, more serious handler. The final error name can hide what actually started it.
**Simple:** A help desk can't fix your issue, so it goes to the manager, whose report just says "customer problem."

### Crash record / black box
**Meaning:** A compact durable fault record capturing reset cause, registers, build identity and progress state for later retrieval. It needs protected storage and a format usable without the live device.
**Usage:** "The black box preserves the stacked PC and reset cause, but the missing build ID makes it unusable."
**Related:** core dump, reset cause register, retention RAM
**Plain:** A small saved record of a failure, such as why the device restarted, its last state, and which software version ran, kept for later reading. It needs protected storage and a readable format.
**Simple:** A plane's flight recorder survives the crash so investigators can later see what happened.

### Checkpoint / breadcrumb
**Meaning:** Minimal durable progress markers used to reconstruct the last reached stage before a failure. Excess or misplaced logging can itself alter timing and flash endurance.
**Usage:** "The last breadcrumb sits after the flash erase call, narrowing the hang to the following verification step."
**Related:** crash record, instrumentation, watchdog
**Plain:** Tiny saved markers that show the last step a program reached before failing. Too many of them can slow things down or wear out the storage they're written to.
**Simple:** Dropping pebbles along a forest path shows exactly how far you got before you got lost.

### Flash wear / endurance
**Meaning:** Finite program/erase lifetime making update and logging patterns reliability concerns, not merely storage-capacity concerns. Worst-case counters and failure records can create hot spots.
**Usage:** "Writing the boot counter every reset wears one flash sector long before the application image area ages."
**Related:** wear leveling, erase cycle, power-loss safety
**Plain:** Flash storage can only be erased and rewritten a limited number of times, so how often software writes to it affects lifespan. Repeatedly writing the same spot wears it out first.
**Simple:** Erasing and rewriting the same spot on paper wears a hole there while the rest of the page is fine.

### Wear leveling
**Meaning:** Distributing writes and erases across storage so a small logical update pattern does not destroy one physical region prematurely. Managed storage may hide, but not eliminate, the behavior.
**Usage:** "The file system spreads application writes, yet the fixed metadata sector still needs wear analysis."
**Related:** flash endurance, bad block, journaling
**Plain:** Spreading writes across storage so the same physical spot isn't erased over and over and worn out early. Built-in storage controllers may do this out of sight, but it still matters.
**Simple:** Rotating which tires are in front so all four wear evenly instead of two going bald.

### Bad block / grown defects
**Meaning:** Storage regions marked unusable initially or after operational failure, requiring management rather than treating the medium as a perfect linear array. Replacement capacity is finite.
**Usage:** "The recovery image assumes contiguous pages and fails when a grown bad block changes the layout."
**Related:** NAND, ECC, wear leveling
**Plain:** Parts of storage that are marked unusable, either from the factory or after failing during use. Software must work around them, and there are only so many spare parts to replace them.
**Simple:** A notebook has a few torn pages, so you skip them, and page numbers no longer line up.

### ECC (error-correcting code)
**Meaning:** Detection and correction of a bounded class of data errors, not proof that all memory or storage corruption is handled. Correction statistics also reveal degrading health.
**Usage:** "ECC corrects the reported bit errors, but rising correction counts warn that margin is disappearing."
**Related:** scrubbing, bad block, memory integrity
**Plain:** Extra stored information that lets a computer find and fix certain kinds of data errors, up to a limit. A rising number of fixes is a warning that the memory is weakening.
**Simple:** Your phone autocorrects a few typos in a message, but a sudden rise in fixes warns your keyboard is failing.

### Memory scrubbing
**Meaning:** Periodic reading and correction of stored state to catch accumulating errors before access or failure demand reveals them. It must cover infrequently used recovery and safety data too.
**Usage:** "Scrub the dormant recovery image so correctable errors do not accumulate until the emergency boot."
**Related:** ECC, latent fault, patrol read
**Plain:** Regularly reading through stored data and fixing small errors before they pile up and get used. Rarely used backup or safety data needs this too.
**Simple:** Checking your emergency kit every month, replacing the dead batteries before a storm ever comes.

### Power-loss safety (atomic update)
**Meaning:** Ensuring interruption at any write or erase point leaves a recoverable valid old or new state, with no unexamined half-valid case. Atomicity claims must include metadata and counters.
**Usage:** "The payload update is power-safe, but erasing the only boot flag first still bricks the slot."
**Related:** A/B update, journaling, monotonic counter
**Plain:** If power fails at any point during a save, the device must recover either the complete old version or the complete new one. Details like version numbers must match the recovered data.
**Simple:** Your console loses power while saving. You reopen either level 4 with its old score or level 5 with its new score, never a mixture.

### Journaling / copy-on-write
**Meaning:** Structuring storage commits so interruption can be interpreted and recovered without destroying the previous consistent state. It trades extra writes and complexity for recoverability.
**Usage:** "Use a journaled config commit rather than overwriting the only active copy in place."
**Related:** power-loss safety, wear leveling, transaction
**Plain:** Ways of saving changes so that if power cuts out mid-save, the previous good version can still be recovered. It costs extra writing and complexity in exchange.
**Simple:** Writing a new draft on a fresh page before throwing out the old one, so you never lose both.

### Corrupted configuration recovery
**Meaning:** Validating and falling back from unreadable or semantically invalid configuration instead of repeatedly booting into the same failure. Factory defaults are not always operationally safe defaults.
**Usage:** "The CRC catches corruption, but recovery loads a default network identity that duplicates another device."
**Related:** safe defaults, failsafe, journaling
**Plain:** Checking settings that are unreadable or don't make sense, and falling back to something usable instead of failing on every restart. Factory defaults aren't always safe to run with.
**Simple:** A smart speaker's settings get garbled, so it resets to its factory name, which the speaker next door also uses.

### Fault injection
**Meaning:** Deliberately introducing failures such as bit flips, dropped messages, stale data or peripheral faults to test handling paths nominal tests miss. The injected condition must be realistic enough to prove the mechanism.
**Usage:** "Inject a timeout after command acceptance to see whether retry creates a duplicate actuator cycle."
**Related:** hardware fault injection, chaos testing, coverage
**Plain:** Deliberately causing problems such as flipped data, lost messages or failing parts to test error handling that normal tests never reach. The fake problem must be realistic enough to prove something.
**Simple:** Unplugging the router mid-download to see whether the app resumes properly or starts over.

### Hardware fault injection (glitching)
**Meaning:** Disturbing physical operation through supply, clock, reset or signal manipulation to expose marginal and security behavior. A debug skip of a check is not equivalent to a physical glitch.
**Usage:** "Pulse the reset during metadata commit and verify the image never appears valid half-written."
**Related:** fault injection, brownout, security fault injection
**Plain:** Physically disturbing a device's power, timing, or signals to reveal weak spots, including security weaknesses. Skipping a check in test software isn't the same as a real physical disturbance.
**Simple:** Flicking a lamp's power off and on very quickly to see whether a smart bulb gets confused.

### Error injection vs fault injection
**Meaning:** Introducing corrupted data or error returns is narrower than exercising every underlying failure mode and timing. Both can be useful, but passing error-path tests is not full resilience proof.
**Usage:** "The driver handles an error code, but fault injection shows it hangs when no completion ever arrives."
**Related:** fault injection, timeout, negative testing
**Plain:** Error injection feeds in bad data or error messages; fault injection recreates the underlying failures, including timing. Handling fake errors well doesn't prove a system survives real failures.
**Simple:** An app handles a "no internet" message fine, but freezes when the network just never answers.

### Chaos testing
**Meaning:** Coordinated disruption of services and dependencies under realistic operation to expose systemic recovery weaknesses. Random termination alone does not establish required safety behavior.
**Usage:** "The chaos run kills the link during rollout and reveals campaign state that cannot resume safely."
**Related:** fault injection, soak testing, recovery
**Plain:** Deliberately disrupting parts of a running system, under realistic use, to reveal weak recovery. Randomly shutting things off doesn't by itself prove safety.
**Simple:** During a busy evening, a restaurant suddenly closes one kitchen station to see if orders still get out.

### Soak testing
**Meaning:** Sustained operation long enough to reveal leaks, fragmentation, counter rollover, wear and slow degradation hidden by short tests. Repetition count and environmental realism matter.
**Usage:** "The reconnect leak appears only after a multi-day soak, not in the release smoke test."
**Related:** endurance testing, heap fragmentation, reliability
**Plain:** Running a system continuously for a long time to reveal slow problems, like leaking memory or wearing parts, that short tests miss. Realistic conditions and enough repetition matter.
**Simple:** A new phone works fine for an hour but becomes sluggish after three days without restarting.

### Stress testing vs load testing
**Meaning:** Load checks expected operating demand, while stress deliberately pushes beyond or disrupts normal conditions to reveal margins and failure behavior. Both need explicit pass criteria.
**Usage:** "The system meets nominal load, but stress testing shows recovery collapses when every node reconnects together."
**Related:** soak testing, backpressure, fault injection
**Plain:** Load testing checks a system under normal expected use; stress testing pushes it past normal limits to see how and where it fails. Both need clear pass rules.
**Simple:** A bridge carries everyday traffic fine, then testers pile on far more weight to see where it cracks.

### Accelerated life test
**Meaning:** Using intensified stress to expose lifetime mechanisms in less calendar time without changing the failure mechanism being studied. Excess stress can create irrelevant failures.
**Usage:** "The accelerated test is too hot and now measures a package failure the field enclosure never reaches."
**Related:** HALT, Arrhenius model, wear-out
**Plain:** Using harsher conditions, such as extra heat, to reveal how products wear out in less time. Pushing too hard can create failures that never happen in real use.
**Simple:** Baking a phone case in a hot oven to see aging in a week, but it melts in a way real pockets never cause.

### HALT (highly accelerated life test)
**Meaning:** An exploratory process applying progressively severe stresses to discover operating and destruct limits and weak design margins. It is not simply a pass/fail production screen.
**Usage:** "HALT found the reset weakness near the combined low-voltage and vibration step that nominal qualification missed."
**Related:** HASS, destruct limit, operating limit
**Plain:** An exploratory test that applies harsher and harsher conditions to find where a design stops working and where it breaks. It discovers weak spots rather than giving a simple pass or fail.
**Simple:** Shaking and heating a toy harder each round until it stops working, then noting exactly when.

### HASS (highly accelerated stress screening)
**Meaning:** Production screening using selected stresses within demonstrated margins to expose manufacturing defects without consuming excessive product life. Its limits derive from characterization rather than guesswork.
**Usage:** "Set HASS below the destruct margins found in HALT, or screening itself becomes the reliability problem."
**Related:** HALT, ESS, production screening
**Plain:** A factory check that exposes products to selected stresses, kept within proven safe limits, to reveal building mistakes without using up their lifespan. The limits come from earlier testing.
**Simple:** Shaking every new chair a bit before shipping to find loose screws, but not so hard it weakens good chairs.

### ESS (environmental stress screening)
**Meaning:** Exposing produced hardware to environmental stresses to precipitate latent manufacturing defects before shipment. Passing does not prove design margin by itself.
**Usage:** "ESS catches the intermittent solder joint, while the design weakness still needs separate margin testing."
**Related:** HASS, latent fault, production test
**Plain:** Exposing newly built hardware to conditions like heat or shaking to bring out hidden manufacturing defects before shipping. Passing doesn't prove the design itself has enough safety margin.
**Simple:** Running new lightbulbs hot for a while so the faulty ones burn out at the factory, not at home.

### MTBF (mean time between failures)
**Meaning:** An aggregate reliability measure for repairable populations under stated conditions, not a guarantee that each unit lasts that long. Usage profile and failure definition affect its meaning.
**Usage:** "The MTBF estimate excludes update-induced resets, so it does not describe the fleet behavior customers see."
**Related:** failure rate, FIT, availability
**Plain:** An average measure of how long repairable devices run between failures across a whole group, under stated conditions. It doesn't promise any single unit will last that long.
**Simple:** A brand of printers averages years between jams, yet your printer jams in its first week.

### FIT / failure rate
**Meaning:** Normalized measures of expected failures over operating exposure, often used to combine component contributions. A sum of rates is only as good as its assumptions and environment model.
**Usage:** "The FIT budget looks acceptable until the enclosure temperature replaces the benign laboratory assumption."
**Related:** MTBF, derating, reliability prediction
**Plain:** Measures of how often failures are expected over a set amount of running time, often added up across parts. The total is only as good as its assumptions about conditions.
**Simple:** Adding up each part's expected breakdowns for a car, but assuming mild weather when it'll drive in deserts.

### Availability vs reliability
**Meaning:** Reliability concerns continued failure-free operation; availability also reflects repair and recovery time. Fast recovery can improve availability without removing the underlying fault rate.
**Usage:** "Watchdog recovery improves availability, but the repeated resets still show poor reliability."
**Related:** MTBF, watchdog reset, MTTR
**Plain:** Reliability is running without failing; availability is being usable when needed, which also depends on how fast it recovers. Quick recovery can raise availability without making failures rarer.
**Simple:** A website crashes often but restarts in seconds, so it's usually up yet still unreliable.

### MTTR (mean time to repair/recovery)
**Meaning:** The expected time to restore service after failure, including detection and access constraints in the real deployment. A remote reset and a site visit have very different recovery costs.
**Usage:** "Automatic rollback cuts MTTR for bad updates but cannot fix a device with no reachable recovery path."
**Related:** availability, recovery mode, fleet management
**Plain:** The average time to get service working again after a failure, including noticing it and reaching the device. A remote restart is far faster than a trip to the site.
**Simple:** A router fixed by tapping a button in an app versus one needing a technician to visit.

### FMEA (failure mode and effects analysis)
**Meaning:** Structured examination of how elements fail and what local and system effects follow, used to prioritize mitigations and diagnostics. It requires concrete failure modes, not a generic risk label.
**Usage:** "Add stale output retention after link loss to the FMEA; disconnect alone misses the hazardous effect."
**Related:** FMEDA, hazard analysis, diagnostic coverage
**Plain:** A structured review of how each part can fail and what that does to the whole system, used to decide which fixes and checks matter most. It needs specific failure types.
**Simple:** Listing each way a bike can fail (a chain slipping, a brake cable snapping) and what happens to the rider.

### FMEDA (failure modes effects and diagnostic analysis)
**Meaning:** Hardware failure-mode analysis quantifying failure categories and diagnostic coverage for safety evaluation. It exposes dangerous undetected portions that functional descriptions omit.
**Usage:** "The FMEDA assigns the stuck driver to dangerous undetected because no independent feedback checks the output."
**Related:** FMEA, fault detection coverage, SIL
**Plain:** A hardware failure analysis that counts how failures split into categories, including dangerous ones that checks won't catch. It reveals hidden risks that normal descriptions leave out.
**Simple:** Sorting every way a car's brakes might fail into "warning light comes on" and "fails silently."

### Hazard analysis
**Meaning:** Identifying how system behavior can cause harm under normal, faulted and foreseeable misuse conditions so mitigations address actual hazards. Component failure lists alone are insufficient.
**Usage:** "The hazard analysis shows unexpected motion after reconnect is worse than simply entering a silent stopped state."
**Related:** FMEA, safe state, risk assessment
**Plain:** Figuring out how a system's behavior could cause harm, during normal use, failures and predictable misuse, so the fixes address real dangers. A list of broken parts alone isn't enough.
**Simple:** Thinking through how a robot vacuum could hurt someone, like starting suddenly when a child picks it up.

### Single point of failure (SPOF)
**Meaning:** One dependency whose failure defeats the required function despite apparent redundancy elsewhere. It can live in power, timing, identity, shared firmware or recovery infrastructure.
**Usage:** "The duplicated gateway still has a SPOF because both paths trust the same unprotected configuration service."
**Related:** common-cause failure, redundancy, fault containment region
**Plain:** One part whose failure breaks the whole required function, even when other parts have backups. It can hide in power, timing, shared software or recovery tools.
**Simple:** A house has two front doors but only one key, so losing the key locks everyone out.

### Graceful degradation
**Meaning:** Reducing features or capacity in a controlled and visible manner while preserving prioritized function under faults or limits. Silent partial failure is not the same thing.
**Usage:** "Drop remote logging before starving the control loop; graceful degradation must protect the primary function."
**Related:** fail-operational, load shedding, health gate
**Plain:** Cutting less important features in a controlled and visible way to keep the most important function working during problems. Things quietly half-breaking is not the same.
**Simple:** On a weak connection, a video call turns off video but keeps your voice clear.

### Recovery testing / restore drill
**Meaning:** Regularly proving that backups, replacement provisioning and recovery workflows work with actual artifacts and access, rather than assuming their existence. Untested recovery is an unverified dependency.
**Usage:** "The restore drill failed because the replacement unit could not obtain the revoked manufacturing credential path."
**Related:** recovery mode, disaster recovery, decommissioning
**Plain:** Regularly proving that backups and recovery steps actually work using the real files and access, instead of assuming they do. Untested recovery can't be trusted.
**Simple:** Actually restoring your phone from its backup onto a spare phone to make sure your photos come back.

### manufacturing test (end-of-line test)
**Meaning:** Automated tests run on every unit in production to catch assembly defects before shipping, such as checking rails, programming firmware, exercising peripherals and calibrating. Test time per unit directly affects factory cost.
**Usage:** "End-of-line test caught the swapped crystal on 40 boards before they shipped."
**Related:** bed-of-nails fixture (ICT fixture), board bring-up (hardware bring-up), calibration data
**Plain:** Quick automatic checks done on every product as it comes off the production line, to catch faults before it leaves the factory.
**Simple:** Like a bakery tasting a sample from each tray before it goes to the shop.

### power profiling (current measurement)
**Meaning:** Measuring a device's current draw over time, from sleep microamps to active bursts, with specialized analyzers or shunt-based tools. It reveals which states drain the battery and validates battery-life estimates.
**Usage:** "Power profiling shows the sensor never sleeps because a floating pin keeps waking it."
**Related:** Low-power sleep modes, duty cycling (radio duty cycle), battery (Li-ion, coin cell)
**Plain:** Measuring how much electricity a device uses moment by moment, to find what is draining the battery.
**Simple:** Like checking a smart electricity meter to see which appliance uses the most power each hour.

### bed-of-nails fixture (ICT fixture)
**Meaning:** A test fixture with spring-loaded pins that press onto test points on a PCB, letting automated equipment measure, power and program the board without connectors. Boards need designed-in test points to use one.
**Usage:** "Add test pads for the programming lines so the bed-of-nails fixture can flash every board."
**Related:** manufacturing test (end-of-line test), PCB (printed circuit board), JTAG
**Plain:** A testing rig with many small spring pins that touch a circuit board in many spots at once to check it in seconds.
**Simple:** Like a fakir's bed of nails, but each nail is a tiny probe checking one spot on the board.

### on-target unit testing
**Meaning:** Running unit tests on the actual microcontroller instead of only the development PC, catching compiler, endianness, alignment and peripheral-related issues. Results are reported over a debug or serial link, often driven by CI hardware.
**Usage:** "Host tests passed, but on-target unit testing caught the unaligned access fault."
**Related:** unit test, hardware-in-the-loop (HIL), printf retargeting (stdout redirection)
**Plain:** Testing small pieces of device software on the real chip, not just on a computer, to catch problems that only show up on the hardware.
**Simple:** Like test-driving a car on the real road, not only in the driving simulator.

### self-test (power-on self-test, POST)
**Meaning:** Checks a device runs on itself at start, such as testing memory, verifying the firmware image and confirming that sensors answer. If a check fails, the device reports the problem or stays in a safe state instead of operating with faulty hardware.
**Usage:** "The POST reads every sensor ID once, so a broken solder joint shows up before the unit leaves the factory."
**Related:** fault code (error blink code), checksum over settings (config CRC), watchdog timer
**Plain:** A quick health check the device does every time it is switched on, before it starts its real job.
**Simple:** A car lights up all its warning lamps for a moment when you turn the key, checking itself before you drive.

### fault code (error blink code)
**Meaning:** A short number or LED pattern that names a specific problem the firmware has detected. It lets users and service staff diagnose a device without a debugger, provided each code is documented and stays stable across firmware versions.
**Usage:** "Three long and two short blinks means the temperature sensor is missing."
**Related:** self-test (power-on self-test, POST), logging over serial (ESP_LOG, log levels), field failure (RMA, returned device)
**Plain:** The device's way of saying what is wrong, using a number on a display or a pattern of blinking lights.
**Simple:** A washing machine showing E18 tells the repair person to look at the drain before even opening the cover.

### reliability (product reliability)
**Meaning:** The probability that a device keeps doing its job for a given time under stated conditions. It is shaped by part selection, operating stress, temperature, mechanics, firmware behavior and manufacturing quality, and is estimated with testing and field data.
**Usage:** "The relay is rated for the fewest cycles of anything on the board, so it sets our reliability."
**Related:** bathtub curve, design margin (worst-case analysis), field failure (RMA, returned device)
**Plain:** How likely it is that the device still works after months or years of normal use.
**Simple:** Two light bulbs look the same in the shop, but one brand is usually still shining long after the other has burned out.

### bathtub curve
**Meaning:** A model of how the failure rate of a product changes over its life: high early on because of manufacturing defects, low and roughly constant during useful life, then rising as parts wear out. The shape of the plot resembles a bathtub.
**Usage:** "Most of these returns happen in the first week, that's the left side of the bathtub curve."
**Related:** burn-in, reliability (product reliability), field failure (RMA, returned device)
**Plain:** A picture of when things tend to break: some right at the start, few in the middle and many again when they get old.
**Simple:** New shoes sometimes come apart in the first week. If they survive that, they last until the soles wear through.

### burn-in
**Meaning:** Running newly built units for a while, often at raised temperature and under load, so that weak parts and bad joints fail in the factory instead of at the customer. It costs time and energy, so it is used mainly where early failures are expensive.
**Usage:** "We burn in every power board for a day, and the bad capacitors show up before shipping."
**Related:** bathtub curve, temperature cycling (climate chamber), production test
**Plain:** Letting fresh devices work hard for a while before they are sold, so the faulty ones reveal themselves early.
**Simple:** A trial shift for a new device: if it is going to break down at once, better in the workshop than at the customer's home.

### field failure (RMA, returned device)
**Meaning:** A unit that stops working properly while in use by customers, often sent back under an RMA (return merchandise authorization) number. Each return is evidence about weaknesses in design, production or firmware, especially when several share the same symptom or production batch.
**Usage:** "We've got five RMAs from the same batch, all dead on the USB side."
**Related:** failure analysis (root cause on returned boards), reliability (product reliability), unique device ID (chip ID)
**Plain:** A device that breaks at the customer and comes back. The return number keeps track of which one it is and what happened to it.
**Simple:** A pair of headphones sent back to the shop with a ticket attached, so the maker can see why the left side went silent.

### failure analysis (root cause on returned boards)
**Meaning:** The structured investigation of a failed board to find why it failed, not just which part is broken. It usually moves from non-destructive steps, such as reading logs, visual inspection and measurements, to X-ray or cutting parts open.
**Usage:** "Don't rework the returned board yet, failure analysis needs it untouched."
**Related:** field failure (RMA, returned device), tin whiskers, electromigration, temperature cycling (climate chamber)
**Plain:** Detective work on a broken circuit board to find the real reason, so the same fault doesn't happen again.
**Simple:** A blown fuse is replaced in a minute. Finding the chafed wire that keeps blowing it is the actual job.

### temperature cycling (climate chamber)
**Meaning:** A test that moves a device repeatedly between cold and hot, usually in a climate chamber. Different materials expand by different amounts, so the cycles stress solder joints, connectors and packages and reveal weaknesses that a test at one temperature would miss.
**Usage:** "After a few hundred cycles in the chamber the big ceramic capacitor cracked."
**Related:** burn-in, vibration and drop test, temperature grade (industrial, automotive), failure analysis (root cause on returned boards)
**Plain:** Heating and cooling a device over and over to find parts that will come loose or crack.
**Simple:** A jar lid loosens under hot water because metal and glass grow differently. On a circuit board, that tugging slowly tires the solder.

### vibration and drop test
**Meaning:** Mechanical tests that shake a device on a vibration table or let it fall from defined heights and angles. They expose heavy components that work loose, cracked boards, intermittent connectors and weak enclosures before customers do.
**Usage:** "The drop test broke the battery connector off twice, so we're adding glue and a bracket."
**Related:** temperature cycling (climate chamber), reliability (product reliability), connector
**Plain:** Shaking and dropping the device on purpose to see whether anything breaks or comes loose.
**Simple:** Phone makers drop phones onto hard floors in the lab, because sooner or later someone will do it on the sidewalk.

### electromigration
**Meaning:** The slow movement of metal atoms in a conductor carrying a high current density, mainly inside chips, which can eventually leave gaps or create shorts. Heat speeds it up strongly, so current limits and junction temperature matter for long life.
**Usage:** "Driving that output past its rated current may work for months, then electromigration catches up with you."
**Related:** design margin (worst-case analysis), reliability (product reliability), bathtub curve
**Plain:** Inside a chip, strong current very slowly pushes the metal of the tiny wires along until a wire thins or breaks.
**Simple:** A stream slowly carries soil from one spot of its bank to another, until after years the bank gives way.

### tin whiskers
**Meaning:** Thin, hair-like crystals that can grow spontaneously out of tin-plated surfaces and bridge neighboring contacts, causing shorts. The risk matters more with lead-free finishes and is reduced by suitable plating, coatings and spacing.
**Usage:** "The intermittent short turned out to be a tin whisker between two connector pins."
**Related:** failure analysis (root cause on returned boards), conformal coating, reliability (product reliability)
**Plain:** Tiny metal hairs that can sprout from tin surfaces over time and touch something they shouldn't.
**Simple:** Like a sprout growing from a forgotten potato, a metal hair pokes out slowly and one day reaches the contact next door.

### single event upset (bit flip)
**Meaning:** A change of a stored bit caused by a single energetic particle, such as one from cosmic radiation, without permanent damage. It matters most in space, aviation and safety systems, which use error-correcting memory, redundancy and periodic rewriting to cope.
**Usage:** "ECC corrected a single bit flip in RAM, just log it and move on."
**Related:** ECC memory, checksum over settings (config CRC), watchdog timer
**Plain:** A stray particle from space or radiation can flip one tiny stored 0 into a 1. Nothing is broken, but the value is now wrong.
**Simple:** One light switch in a huge wall of switches gets bumped. It works fine, it is just in the wrong position until someone resets it.

### checksum over settings (config CRC)
**Meaning:** A CRC (cyclic redundancy check) value stored with saved settings and recalculated when they are read. A mismatch shows the data is damaged, for example by a power cut during writing, so the firmware can fall back to a second copy or to defaults.
**Usage:** "Check the config CRC at boot and load factory defaults if it doesn't match, never run with garbage values."
**Related:** configuration struct (settings with version), factory reset, non-volatile storage (NVS, Preferences), CRC
**Plain:** A small control number saved next to the settings. If it no longer fits them, the device knows they got damaged.
**Simple:** You note that a box holds 12 glasses. If you later count 11, you know something happened and don't trust the box blindly.

### factory reset
**Meaning:** An action that returns a device to its delivered state by erasing user settings, stored credentials and paired devices, usually triggered by holding a button or sending a command. It must be hard to trigger by accident and should keep factory data such as calibration and device identity.
**Usage:** "The factory reset wipes the Wi-Fi password but must not erase the calibration values."
**Related:** non-volatile storage (NVS, Preferences), partition table (flash layout), Wi-Fi provisioning (captive portal setup)
**Plain:** Putting a gadget back to how it was when new, forgetting your settings and passwords.
**Simple:** Holding the tiny button on a router until the lights blink: your network name is gone, and the sticker password works again.

### golden image (fallback firmware)
**Meaning:** A known-good copy of the firmware kept in protected storage and started when an update fails or the current image does not boot. It only needs enough function to keep the device safe and able to receive a new update.
**Usage:** "If the new image fails three boots in a row, the bootloader jumps back to the golden image."
**Related:** bootloader mode (download mode), partition table (flash layout), over-the-air update, boot loop
**Plain:** A spare, trusted copy of the device's software that takes over if a new version turns out broken.
**Simple:** A spare key left with a neighbor: you rarely need it, but it saves you when the new lock arrangement goes wrong.

### default-safe output (fail-safe pull resistor)
**Meaning:** A circuit design that holds an output in its harmless state while the microcontroller is in reset, unprogrammed or booting, when pins are usually floating. A pull-up or pull-down resistor on the control line keeps heaters, motors or relays off until firmware takes over.
**Usage:** "Add a pull-down on the MOSFET gate, otherwise the heater can switch on while we're flashing."
**Related:** pull-up resistor, reset circuit (reset button, EN pin), GPIO, undervoltage lockout (UVLO)
**Plain:** A tiny part that makes sure things stay switched off while the device's brain is not yet awake.
**Simple:** A spring that keeps a gas tap closed unless a hand actively holds it open.

### undervoltage lockout (UVLO)
**Meaning:** A circuit function that keeps a chip or power stage switched off until the supply voltage is high enough to work correctly, and shuts it down again if the voltage drops too far. Hysteresis between the two thresholds prevents rapid on and off switching.
**Usage:** "The regulator's UVLO trips when the motor starts, so the supply is sagging more than we thought."
**Related:** brown-out reset, hysteresis, hold-up time (power-fail interrupt), voltage regulator
**Plain:** A guard that keeps electronics off when there is too little voltage, because half-powered circuits can behave strangely.
**Simple:** An elevator that refuses to move when the power is weak, instead of stopping halfway between two floors.

### hold-up time (power-fail interrupt)
**Meaning:** The short time the board keeps running on stored charge after its input power disappears. A voltage monitor can raise a power-fail interrupt at that moment, giving firmware a chance to stop heavy loads and save essential data.
**Usage:** "We only get 20 milliseconds of hold-up, enough for one flash page but not a full sector erase."
**Related:** capacitor, undervoltage lockout (UVLO), non-volatile storage (NVS, Preferences), checksum over settings (config CRC)
**Plain:** The few moments a device still has after the plug is pulled, which it can use to write down what matters.
**Simple:** The store lights go out and a small emergency lamp glows for a few seconds: just long enough to lock the cash drawer, not to count it.

### fault filtering (fault debounce time)
**Meaning:** Requiring an abnormal condition to last for a set time, or occur several times, before the firmware declares a fault. It avoids false alarms from noise and brief spikes, but the delay must stay short enough to protect the hardware.
**Usage:** "Make the overcurrent fault wait for ten samples in a row, the motor startup spike keeps tripping it."
**Related:** debounce, plausibility check (sensor range check), fault code (error blink code)
**Plain:** The device waits a moment to make sure a problem is real before it raises the alarm.
**Simple:** A smoke alarm that ignores a single puff from the toaster but sounds when the smoke stays.

### plausibility check (sensor range check)
**Meaning:** Firmware that tests whether a sensor value can be true, for example by checking its range, how fast it changes or whether it agrees with a second sensor. Implausible readings are rejected or treated as a fault instead of being used for control.
**Usage:** "A room can't go from 21 to 150 degrees in one sample, so throw that reading away and count it."
**Related:** fault filtering (fault debounce time), sensor drift, fault code (error blink code), ADC
**Plain:** The device asks whether a measurement makes sense before believing it.
**Simple:** If a bathroom scale says a grown-up weighs two kilos, you don't start a diet, you check the scale.

### sensor drift
**Meaning:** A slow change in a sensor's output although the real quantity stays the same, caused by aging, temperature, contamination or mechanical stress. It is handled with calibration, temperature compensation, reference measurements or scheduled replacement.
**Usage:** "The gas sensor has drifted since spring, so we need to recalibrate its baseline."
**Related:** calibration, plausibility check (sensor range check), ADC
**Plain:** Over weeks or years a sensor's readings slowly slide away from the truth, even though nothing seems broken.
**Simple:** A cheap clock that gains a minute each month: fine at first, clearly wrong after a year unless you set it again.

### static analysis for firmware (cppcheck, PC-lint)
**Meaning:** Tools that examine C or C++ source without running it and report likely mistakes, such as out-of-bounds access, uninitialized variables and violations of coding rules like MISRA C. It catches problems that are hard to reproduce on the device.
**Usage:** "Run cppcheck in CI and fail the build on new warnings."
**Related:** MISRA C, firmware CI (automated firmware build), unit test (host-based firmware test), buffer overflow in firmware
**Plain:** A program that reads the code like a proofreader and points out likely bugs before anyone runs it.
**Simple:** A spell checker underlines mistakes while the letter is still unsent.

### code coverage on target
**Meaning:** Measuring which lines or branches of firmware were executed while tests ran on the real chip. It needs instrumented code or hardware trace, and the extra size and run time of instrumentation can be a problem on small devices.
**Usage:** "The instrumented build doesn't fit in flash, so we collect coverage one module at a time."
**Related:** MC/DC coverage, hardware-in-the-loop (HIL), unit test (host-based firmware test)
**Plain:** A report showing which parts of the device's program were actually tried during testing and which never ran.
**Simple:** Marking every room you inspected on a floor plan, so you can see the cupboard nobody ever opened.

### design margin (worst-case analysis)
**Meaning:** The distance kept between how a part is used and its rated limits. Worst-case analysis checks that the circuit still works when component tolerances, temperature, supply voltage and aging all push in the most unfavorable direction.
**Usage:** "A 16 V capacitor on a 12 V rail leaves too little margin, use 25 V."
**Related:** reliability (product reliability), temperature grade (industrial, automotive), tolerance
**Plain:** Leaving some headroom, so the device still works on a bad day with hot weather and slightly off parts.
**Simple:** A bridge signed for ten tons is built to carry much more, because trucks and steel are never exactly as planned.
