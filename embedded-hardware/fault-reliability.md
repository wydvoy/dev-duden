# Fault & Reliability

### Brownout
**Meaning:** A supply dip into a range where operation or state retention is no longer guaranteed, distinct from a fully removed supply. Peripheral and memory demands can make firmware activity the trigger.
**Usage:** "The radio burst causes a brownout that resets the MCU while the average supply reading still looks healthy."
**Related:** BOR, load transient, decoupling

### Blackout / power cycle
**Meaning:** Complete supply loss and subsequent restoration during which all volatile state is lost except explicitly retained or stored state. It does not exercise the same marginal-supply paths as a brownout.
**Usage:** "The desk test cycles power cleanly but never reproduces the field brownout failure."
**Related:** brownout, warm reset, cold boot

### Cold boot / warm reset
**Meaning:** Startup from power-off versus restart while rails and some state remain, exposing different initialization assumptions. Retained RAM can make warm-reset-only bugs look random.
**Usage:** "The bug reproduces on warm reset only because cold boot clears the corrupted retention region."
**Related:** retention RAM, reset cause, power cycle

### Reset cause register
**Meaning:** Latched evidence indicating whether watchdog, pin, power, software or other conditions caused the restart. It must be captured before initialization destroys or obscures it.
**Usage:** "Read the reset cause first; clearing it during clock setup erased the only clue."
**Related:** crash record, watchdog reset, brownout

### Reset loop / boot loop
**Meaning:** Repeated restart before stable operation, often because the same fault recurs before recovery state changes. A reset alone is not a recovery strategy.
**Usage:** "The watchdog catches the crash but the same boot loop returns until rollback changes the image."
**Related:** boot attempt counter, rollback, watchdog

### Boot attempt counter
**Meaning:** Persistent accounting of unsuccessful starts used to trigger fallback behavior rather than retrying forever. It must be cleared only after a meaningful health point.
**Usage:** "Increment the boot attempts before starting the app and clear them only after the self-test passes."
**Related:** reset loop, rollback, retention RAM

### Brick / bricked device
**Meaning:** A device left unable to boot or accept useful recovery through its intended interfaces, though low-level recovery may still exist. It is an operational outcome rather than a precise root cause.
**Usage:** "The interrupted update did not damage silicon; it bricked the normal boot path and recovery mode still works."
**Related:** soft brick, hard brick, recovery mode

### Soft brick / hard brick
**Meaning:** A soft brick retains a practical recovery route such as ROM download or a bootloader, while a hard brick lacks one without invasive intervention. The distinction depends on the device's actual recovery design.
**Usage:** "It is only a soft brick because the ROM recovery path can still accept a signed image."
**Related:** boot ROM, chip-off reading, brick

### Recovery mode
**Meaning:** A deliberately preserved path to restore firmware or configuration when normal operation is unavailable. Its access controls must survive both corrupted updates and field security requirements.
**Usage:** "Recovery mode is our last resort, so do not let application code overwrite its authorization data."
**Related:** ROM bootloader recovery, brick, failsafe

### Failsafe (fail-safe)
**Meaning:** Design that brings the system to a defined lower-hazard state when a fault occurs, accepting possible loss of service. Safe shutdown is not always enough to keep a process running.
**Usage:** "On lost communications the outputs go to the validated failsafe state instead of retaining stale commands indefinitely."
**Related:** fail-operational, safe state, heartbeat

### Fail-operational
**Meaning:** Continuing required function through specified failures, usually through redundancy and isolation rather than immediate shutdown. Remaining capacity and later fault handling must be explicit.
**Usage:** "The dual-channel controller is fail-operational after one lane drops out, but a second fault invokes the failsafe state."
**Related:** fail-silent, redundancy, failsafe

### Fail-silent
**Meaning:** A fault behavior where a component stops producing output rather than emitting incorrect or ambiguous data. Silence still needs timeout detection and an appropriate system response.
**Usage:** "The sensor is fail-silent, so the controller needs a freshness timeout to recognize the fault."
**Related:** heartbeat, data quality, failsafe

### Safe state
**Meaning:** The engineered actuator and system condition considered acceptable after a detected fault for a particular process. There is no universal all-outputs-off definition.
**Usage:** "For this heater the safe state removes drive, but the cooling fan must remain active."
**Related:** failsafe, interlock, hazard analysis

### Fault containment region
**Meaning:** A boundary intended to keep one failure from corrupting or disabling unrelated functions through shared resources or propagation. Logical separation without shared-resource analysis is incomplete.
**Usage:** "Both channels share one clock supplier, so the claimed fault containment region has a common-cause hole."
**Related:** common-cause failure, isolation, redundant channel

### Common-cause failure
**Meaning:** One event or shared dependency defeating elements intended to provide independent fault tolerance. Duplicated software or power can recreate the same vulnerability.
**Usage:** "The two MCUs are redundant until the same brownout resets both through their shared rail."
**Related:** redundancy, fault containment region, PVT

### Redundancy (1oo2, 2oo3)
**Meaning:** Replication and voting architectures selected for availability, integrity or safety behavior under defined faults. More channels add comparison, synchronization and common-cause concerns.
**Usage:** "A 2oo3 vote masks one bad channel, but two channels sharing corrupted input data still agree on the wrong result."
**Related:** voting, fail-operational, common-cause failure

### Voting / discrepancy detection
**Meaning:** Comparing redundant results or inputs to select a valid output and expose disagreement. Detecting disagreement is distinct from knowing which channel is right.
**Usage:** "The voter detects the discrepancy but still needs a policy for loss of the remaining trusted channel."
**Related:** redundancy, diagnostics, failsafe

### Fault detection coverage
**Meaning:** The proportion of relevant faults a mechanism can actually detect under stated assumptions, not a claim that some diagnostics exist. Undetected dangerous failures remain in the residual risk.
**Usage:** "The RAM test improves detection coverage but says nothing about a stuck actuator feedback contact."
**Related:** diagnostic coverage, FMEDA, latent fault

### Latent fault
**Meaning:** A hidden fault that does not immediately affect normal operation until another condition or demand exposes it. Periodic tests exist partly to reveal these before an emergency.
**Usage:** "The backup relay has a latent contact fault that only appears when the primary path fails."
**Related:** proof test, fault detection coverage, diagnostic interval

### Diagnostic test interval / proof test
**Meaning:** Scheduled exercise of safety or protection functions to reveal faults not exposed by continuous diagnostics. The test quality and real process coverage matter more than merely running a task.
**Usage:** "The proof test energizes the output but never verifies that the final actuator actually moves."
**Related:** latent fault, proof-test coverage, SIL

### Watchdog supervision strategy
**Meaning:** Deciding exactly whose liveness and what work completion a watchdog represents, rather than letting any running loop feed it. Effective supervision covers critical tasks, deadlines and progress.
**Usage:** "One idle task feeds the watchdog while the acquisition task has been deadlocked for hours."
**Related:** watchdog timer, heartbeat, window watchdog

### Deadlock / livelock
**Meaning:** Deadlock blocks participants waiting on one another; livelock keeps executing without useful progress because repeated reactions prevent completion. Both can survive a simple CPU-busy health check.
**Usage:** "The retry tasks livelock: each keeps running and broadcasting, so neither ever reaches the committed state."
**Related:** watchdog supervision, priority inversion, timeout

### Hang vs crash
**Meaning:** A hang stops useful progress without necessarily taking an exception, while a crash enters a fault or abort path. They require different instrumentation and recovery evidence.
**Usage:** "There is no HardFault record because the device hangs in a driver wait loop rather than crashing."
**Related:** deadlock, watchdog, HardFault

### Assert / failed invariant
**Meaning:** An explicit stop or diagnostic on a condition firmware requires to hold, exposing violated assumptions near their source. Production handling must have a deliberate policy.
**Usage:** "The assert fires in the field, but the release build only logs it and continues with invalid state."
**Related:** invariant, defensive programming, fault escalation

### Fault escalation
**Meaning:** Promotion of a specific fault to a more severe handler when it cannot or is not configured to be handled locally. The final exception name can hide the originating condition.
**Usage:** "The disabled memory fault escalates to HardFault, so decoding only the top handler misses the protection error."
**Related:** HardFault, MemManage fault, assert

### Crash record / black box
**Meaning:** A compact durable fault record capturing reset cause, registers, build identity and progress state for later retrieval. It needs protected storage and a format usable without the live device.
**Usage:** "The black box preserves the stacked PC and reset cause, but the missing build ID makes it unusable."
**Related:** core dump, reset cause register, retention RAM

### Checkpoint / breadcrumb
**Meaning:** Minimal durable progress markers used to reconstruct the last reached stage before a failure. Excess or misplaced logging can itself alter timing and flash endurance.
**Usage:** "The last breadcrumb sits after the flash erase call, narrowing the hang to the following verification step."
**Related:** crash record, instrumentation, watchdog

### Flash wear / endurance
**Meaning:** Finite program/erase lifetime making update and logging patterns reliability concerns, not merely storage-capacity concerns. Worst-case counters and failure records can create hot spots.
**Usage:** "Writing the boot counter every reset wears one flash sector long before the application image area ages."
**Related:** wear leveling, erase cycle, power-loss safety

### Wear leveling
**Meaning:** Distributing writes and erases across storage so a small logical update pattern does not destroy one physical region prematurely. Managed storage may hide, but not eliminate, the behavior.
**Usage:** "The file system spreads application writes, yet the fixed metadata sector still needs wear analysis."
**Related:** flash endurance, bad block, journaling

### Bad block / grown defects
**Meaning:** Storage regions marked unusable initially or after operational failure, requiring management rather than treating the medium as a perfect linear array. Replacement capacity is finite.
**Usage:** "The recovery image assumes contiguous pages and fails when a grown bad block changes the layout."
**Related:** NAND, ECC, wear leveling

### ECC (error-correcting code)
**Meaning:** Detection and correction of a bounded class of data errors, not proof that all memory or storage corruption is handled. Correction statistics also reveal degrading health.
**Usage:** "ECC corrects the reported bit errors, but rising correction counts warn that margin is disappearing."
**Related:** scrubbing, bad block, memory integrity

### Memory scrubbing
**Meaning:** Periodic reading and correction of stored state to catch accumulating errors before access or failure demand reveals them. It must cover infrequently used recovery and safety data too.
**Usage:** "Scrub the dormant recovery image so correctable errors do not accumulate until the emergency boot."
**Related:** ECC, latent fault, patrol read

### Power-loss safety (atomic update)
**Meaning:** Ensuring interruption at any write or erase point leaves a recoverable valid old or new state, with no unexamined half-valid case. Atomicity claims must include metadata and counters.
**Usage:** "The payload update is power-safe, but erasing the only boot flag first still bricks the slot."
**Related:** A/B update, journaling, monotonic counter

### Journaling / copy-on-write
**Meaning:** Structuring storage commits so interruption can be interpreted and recovered without destroying the previous consistent state. It trades extra writes and complexity for recoverability.
**Usage:** "Use a journaled config commit rather than overwriting the only active copy in place."
**Related:** power-loss safety, wear leveling, transaction

### Corrupted configuration recovery
**Meaning:** Validating and falling back from unreadable or semantically invalid configuration instead of repeatedly booting into the same failure. Factory defaults are not always operationally safe defaults.
**Usage:** "The CRC catches corruption, but recovery loads a default network identity that duplicates another device."
**Related:** safe defaults, failsafe, journaling

### Fault injection
**Meaning:** Deliberately introducing failures such as bit flips, dropped messages, stale data or peripheral faults to test handling paths nominal tests miss. The injected condition must be realistic enough to prove the mechanism.
**Usage:** "Inject a timeout after command acceptance to see whether retry creates a duplicate actuator cycle."
**Related:** hardware fault injection, chaos testing, coverage

### Hardware fault injection (glitching)
**Meaning:** Disturbing physical operation through supply, clock, reset or signal manipulation to expose marginal and security behavior. A debug skip of a check is not equivalent to a physical glitch.
**Usage:** "Pulse the reset during metadata commit and verify the image never appears valid half-written."
**Related:** fault injection, brownout, security fault injection

### Error injection vs fault injection
**Meaning:** Introducing corrupted data or error returns is narrower than exercising every underlying failure mode and timing. Both can be useful, but passing error-path tests is not full resilience proof.
**Usage:** "The driver handles an error code, but fault injection shows it hangs when no completion ever arrives."
**Related:** fault injection, timeout, negative testing

### Chaos testing
**Meaning:** Coordinated disruption of services and dependencies under realistic operation to expose systemic recovery weaknesses. Random termination alone does not establish required safety behavior.
**Usage:** "The chaos run kills the link during rollout and reveals campaign state that cannot resume safely."
**Related:** fault injection, soak testing, recovery

### Soak testing
**Meaning:** Sustained operation long enough to reveal leaks, fragmentation, counter rollover, wear and slow degradation hidden by short tests. Repetition count and environmental realism matter.
**Usage:** "The reconnect leak appears only after a multi-day soak, not in the release smoke test."
**Related:** endurance testing, heap fragmentation, reliability

### Stress testing vs load testing
**Meaning:** Load checks expected operating demand, while stress deliberately pushes beyond or disrupts normal conditions to reveal margins and failure behavior. Both need explicit pass criteria.
**Usage:** "The system meets nominal load, but stress testing shows recovery collapses when every node reconnects together."
**Related:** soak testing, backpressure, fault injection

### Accelerated life test
**Meaning:** Using intensified stress to expose lifetime mechanisms in less calendar time without changing the failure mechanism being studied. Excess stress can create irrelevant failures.
**Usage:** "The accelerated test is too hot and now measures a package failure the field enclosure never reaches."
**Related:** HALT, Arrhenius model, wear-out

### HALT (highly accelerated life test)
**Meaning:** An exploratory process applying progressively severe stresses to discover operating and destruct limits and weak design margins. It is not simply a pass/fail production screen.
**Usage:** "HALT found the reset weakness near the combined low-voltage and vibration step that nominal qualification missed."
**Related:** HASS, destruct limit, operating limit

### HASS (highly accelerated stress screening)
**Meaning:** Production screening using selected stresses within demonstrated margins to expose manufacturing defects without consuming excessive product life. Its limits derive from characterization rather than guesswork.
**Usage:** "Set HASS below the destruct margins found in HALT, or screening itself becomes the reliability problem."
**Related:** HALT, ESS, production screening

### ESS (environmental stress screening)
**Meaning:** Exposing produced hardware to environmental stresses to precipitate latent manufacturing defects before shipment. Passing does not prove design margin by itself.
**Usage:** "ESS catches the intermittent solder joint, while the design weakness still needs separate margin testing."
**Related:** HASS, latent fault, production test

### MTBF (mean time between failures)
**Meaning:** An aggregate reliability measure for repairable populations under stated conditions, not a guarantee that each unit lasts that long. Usage profile and failure definition affect its meaning.
**Usage:** "The MTBF estimate excludes update-induced resets, so it does not describe the fleet behavior customers see."
**Related:** failure rate, FIT, availability

### FIT / failure rate
**Meaning:** Normalized measures of expected failures over operating exposure, often used to combine component contributions. A sum of rates is only as good as its assumptions and environment model.
**Usage:** "The FIT budget looks acceptable until the enclosure temperature replaces the benign laboratory assumption."
**Related:** MTBF, derating, reliability prediction

### Availability vs reliability
**Meaning:** Reliability concerns continued failure-free operation; availability also reflects repair and recovery time. Fast recovery can improve availability without removing the underlying fault rate.
**Usage:** "Watchdog recovery improves availability, but the repeated resets still show poor reliability."
**Related:** MTBF, watchdog reset, MTTR

### MTTR (mean time to repair/recovery)
**Meaning:** The expected time to restore service after failure, including detection and access constraints in the real deployment. A remote reset and a site visit have very different recovery costs.
**Usage:** "Automatic rollback cuts MTTR for bad updates but cannot fix a device with no reachable recovery path."
**Related:** availability, recovery mode, fleet management

### FMEA (failure mode and effects analysis)
**Meaning:** Structured examination of how elements fail and what local and system effects follow, used to prioritize mitigations and diagnostics. It requires concrete failure modes, not a generic risk label.
**Usage:** "Add stale output retention after link loss to the FMEA; disconnect alone misses the hazardous effect."
**Related:** FMEDA, hazard analysis, diagnostic coverage

### FMEDA (failure modes effects and diagnostic analysis)
**Meaning:** Hardware failure-mode analysis quantifying failure categories and diagnostic coverage for safety evaluation. It exposes dangerous undetected portions that functional descriptions omit.
**Usage:** "The FMEDA assigns the stuck driver to dangerous undetected because no independent feedback checks the output."
**Related:** FMEA, fault detection coverage, SIL

### Hazard analysis
**Meaning:** Identifying how system behavior can cause harm under normal, faulted and foreseeable misuse conditions so mitigations address actual hazards. Component failure lists alone are insufficient.
**Usage:** "The hazard analysis shows unexpected motion after reconnect is worse than simply entering a silent stopped state."
**Related:** FMEA, safe state, risk assessment

### Single point of failure (SPOF)
**Meaning:** One dependency whose failure defeats the required function despite apparent redundancy elsewhere. It can live in power, timing, identity, shared firmware or recovery infrastructure.
**Usage:** "The duplicated gateway still has a SPOF because both paths trust the same unprotected configuration service."
**Related:** common-cause failure, redundancy, fault containment region

### Graceful degradation
**Meaning:** Reducing features or capacity in a controlled and visible manner while preserving prioritized function under faults or limits. Silent partial failure is not the same thing.
**Usage:** "Drop remote logging before starving the control loop; graceful degradation must protect the primary function."
**Related:** fail-operational, load shedding, health gate

### Recovery testing / restore drill
**Meaning:** Regularly proving that backups, replacement provisioning and recovery workflows work with actual artifacts and access, rather than assuming their existence. Untested recovery is an unverified dependency.
**Usage:** "The restore drill failed because the replacement unit could not obtain the revoked manufacturing credential path."
**Related:** recovery mode, disaster recovery, decommissioning
