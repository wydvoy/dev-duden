# MCU & SoC

### MCU (microcontroller unit)
**Meaning:** A chip integrating a CPU core, flash, RAM, timers and peripheral interfaces intended to run control firmware directly. It normally boots without external DRAM or a full OS.
**Usage:** "An MCU is enough for the node; adding a Linux SoC would raise boot time and power for no benefit."
**Related:** SoC, bare metal, peripheral
**Plain:** A single chip that holds a small processor, storage for its program, working memory, timers and connections to other parts. It runs one control program directly, usually without a full operating system.
**Simple:** The tiny brain inside a microwave reads the buttons, counts down the timer and switches the heater on, all from one small chip.

### SoC (system on chip)
**Meaning:** An integration of processors and substantial subsystems such as memory controllers, multimedia or radio into one package. The term covers both MCU-class and application-class parts.
**Usage:** "The SoC has an application cluster and a separate real-time core, so firmware ownership must be split."
**Related:** MCU, application processor, heterogeneous multicore
**Plain:** One chip package that combines processors with other big parts, such as memory controllers, video handling or radio. The name covers both small control chips and powerful chips like those in phones.
**Simple:** A phone's main chip handles apps, the camera, music and the wireless signal, all packed into one small square.

### Application processor
**Meaning:** A processor class aimed at rich operating systems, typically with MMU, caches and external memory support. Determinism and standby behavior differ from small MCUs.
**Usage:** "Move networking to the application processor but keep motor commutation on the MCU."
**Related:** Cortex-A, MMU, MPU vs MCU
**Plain:** A type of processor built to run full operating systems like Linux or Android. It handles plenty of memory and many programs, but its timing is less predictable and it idles differently than small control chips.
**Simple:** A tablet's chip runs a browser, a game and a video call at once, unlike the simple chip blinking a toaster's lights.

### Cortex-M
**Meaning:** ARM's microcontroller-oriented core family optimized for embedded control and interrupt response. Implementations vary widely in privileges, DSP, floating point and security features.
**Usage:** "The Cortex-M starts quickly and services the control ISR without an MMU or external RAM."
**Related:** Cortex-A, Cortex-R, Thumb
**Plain:** ARM's family of processor designs made for small control chips that react quickly to events. Different chips using it vary a lot in extra features, such as security or math support.
**Simple:** Many fitness bands and smart plugs use the same small brain design, but each maker picks different extras to include.

### Cortex-A
**Meaning:** ARM's application-core family designed for feature-rich operating systems and virtual memory. Boot chains and cache management are usually more elaborate than on microcontroller cores.
**Usage:** "Linux runs on the Cortex-A cluster while the Cortex-M handles sensor deadlines."
**Related:** MMU, TrustZone, application processor
**Plain:** ARM's family of processor designs made for full operating systems, where each program gets its own view of memory. Starting up and managing their fast memory copies is usually more involved than on small control chips.
**Simple:** Inside a phone, the big brain runs apps and the home screen, while a smaller helper chip quietly counts your steps.

### Cortex-R
**Meaning:** ARM's real-time core family for deterministic and often safety-oriented processing, with tighter control over memory behavior than application cores. It targets control rather than rich app workloads.
**Usage:** "The safety island uses a Cortex-R so worst-case response is easier to argue."
**Related:** lockstep, real time, Cortex-M
**Plain:** ARM's family of processor designs for jobs that must respond on time, often where safety matters. They give tighter control over memory timing than chips meant for apps, and focus on control rather than apps.
**Simple:** A car's braking helper must react the instant a wheel slips, every time, so it uses a chip built for dependable timing.

### Thumb / Thumb-2 instruction set
**Meaning:** Compact ARM instruction encodings commonly used by microcontroller cores, mixing narrow and wider instructions for code density. Assembly and exception frames must match the architecture.
**Usage:** "The hardfault handler used the wrong return encoding for the Thumb state."
**Related:** Cortex-M, instruction set, exception return
**Plain:** Compact ways of encoding ARM processor instructions, mixing short and longer ones so programs take less space. Hand-written low-level code and error handling must use the exact format the chip expects.
**Simple:** Like writing notes with short abbreviations to fit more on a page; if a reader expects full words, the notes get misread.

### MMU (memory management unit)
**Meaning:** Hardware translating virtual addresses and enforcing page permissions for rich operating systems. It supports process isolation but adds page-table and TLB concerns.
**Usage:** "The driver mapped device memory cacheable through the MMU and hid peripheral updates."
**Related:** MPU, virtual memory, cache
**Plain:** Hardware that translates the memory addresses programs use into real locations and enforces who may read or write each block. This keeps programs apart in full operating systems but adds bookkeeping to manage.
**Simple:** Each hotel guest's room number maps to a real room, and their key card only opens their own door.

### MPU (memory protection unit)
**Meaning:** Region-based access control used where full virtual memory is unnecessary or too costly. It can isolate tasks without address translation.
**Usage:** "Use the MPU to make the network task's stack inaccessible to the parser task."
**Related:** MMU, privilege, memory region
**Plain:** Hardware that marks regions of memory as allowed or forbidden for each task, without translating addresses. It keeps tasks from touching each other's memory where full address translation would be too costly.
**Simple:** An office building where each worker's badge opens only certain rooms, but every room keeps its real number.

### Privilege levels (thread/handler mode)
**Meaning:** Execution modes controlling access to privileged instructions, registers and memory regions. Fault escalation behavior changes with the selected mode.
**Usage:** "Unprivileged thread mode cannot change the interrupt mask used by the kernel."
**Related:** MPU, system call, handler mode
**Plain:** A chip runs code in modes with different rights: a higher mode may use special instructions, settings and memory, while a lower one may not. The chosen mode also changes how errors are handled.
**Simple:** A game's player can move around, but only the game master can pause everyone or change the rules.

### Exception model (faults and system calls)
**Meaning:** Architecture-defined entries for reset, faults, interrupts and supervisor calls, with stacked state and special return behavior. Handlers must preserve the state's intended meaning.
**Usage:** "The system call runs in exception context, so treat it differently from a normal task function."
**Related:** ISR, vector table, privilege levels
**Plain:** The fixed set of entry points a chip uses for startup, errors, outside events and requests to the system. The chip saves some state first, and handlers must return in the special way the chip expects.
**Simple:** A teacher pauses class for a fire alarm, notes the page everyone was on, handles it, then returns to that exact page.

### HardFault
**Meaning:** A severe fault exception reached directly or through escalation of more specific faults. Register state and fault-status bits are needed to identify the actual cause.
**Usage:** "The HardFault is only the symptom; decode the bus fault status and stacked PC."
**Related:** fault escalation, MemManage, UsageFault
**Plain:** A serious error state a small ARM chip enters directly or when a more specific error was not handled. Saved register values and error flags are needed to find the real cause.
**Simple:** A car's engine light comes on, but only the mechanic's code reader tells you which part actually failed.

### MemManage fault
**Meaning:** A memory-protection exception indicating access denied by configured region rules. It points to bad pointers or an incorrect protection layout.
**Usage:** "The MemManage fault fired because the task buffer crossed into a privileged region."
**Related:** MPU, HardFault, access permission
**Plain:** An error raised when code touches memory that the protection settings forbid. It usually points to a wrong memory address in the code or to protection regions set up incorrectly.
**Simple:** An alarm sounds when a guest's key card tries to open a door their badge was never allowed to open.

### BusFault
**Meaning:** An exception for failed memory transactions such as invalid or aborting peripheral and memory accesses. Precise versus imprecise reporting affects where the debugger points.
**Usage:** "The imprecise BusFault appears after the bad write, so the stacked PC is not the instruction at fault."
**Related:** HardFault, imprecise fault, memory map
**Plain:** An error raised when reading or writing memory or a connected device fails. The chip may report it right away or later, which changes where a debugger points.
**Simple:** You mail a letter to a house that doesn't exist; the return notice may arrive days later, after you've sent others.

### UsageFault
**Meaning:** An instruction-usage exception for conditions such as undefined instructions or unaligned accesses where configured. Compiler and ABI mismatches often surface here.
**Usage:** "The UsageFault came from executing data after the function pointer lost its Thumb bit."
**Related:** HardFault, Thumb, alignment
**Plain:** An error raised when the chip is asked to run an instruction it can't, such as an unknown one or a badly placed memory access when that check is on. Mismatched build settings often cause it.
**Simple:** A music box gets a punched card meant for a different model and jams on the first hole it doesn't recognize.

### RISC-V
**Meaning:** An open instruction-set architecture with modular base sets and extensions, implemented by many vendors. ISA openness does not standardize a vendor's peripherals or boot process.
**Usage:** "The core is RISC-V, but the interrupt controller and flash map are still vendor-specific."
**Related:** ISA extension, hart, open hardware
**Plain:** An open, freely usable design for the basic instructions a processor understands, built from a core set plus optional add-ons. Many companies make chips with it, but each still designs its own extra parts and startup steps.
**Simple:** Different toy companies all use the same open brick shape, yet each sells its own wheels, motors and instruction booklets.

### Hart (hardware thread)
**Meaning:** A RISC-V hardware execution context, distinct from an operating-system thread or process. Multi-hart startup and synchronization must be handled by firmware.
**Usage:** "Only one hart runs the boot loader before releasing the others from their wait loop."
**Related:** RISC-V, SMP, boot
**Plain:** In RISC-V chips, a hart is one hardware unit running its own stream of instructions, unlike a software thread. Firmware (the chip's built-in program) must start and coordinate several harts itself.
**Simple:** Four cooks share a kitchen; one sets up the stations first, then waves the others in to start cooking.

### ISA extension
**Meaning:** An optional instruction-set feature set beyond the required base, such as multiplication, atomics or vector work. Binary compatibility depends on actual implemented extensions.
**Usage:** "The compiler emitted compressed instructions the chosen core does not implement."
**Related:** RISC-V, toolchain target, instruction set
**Plain:** An optional group of extra instructions added to a processor's required basic set, such as for multiplication or handling many values together. A program only runs if the chip actually has the extras it uses.
**Simple:** A recipe needs a stand mixer, but your kitchen only has a whisk, so the step can't be done.

### DSP (digital signal processor)
**Meaning:** A processor or core optimized for repeated arithmetic on samples, with addressing, multiply-accumulate and loop features to match. Raw clock speed alone does not indicate signal-processing throughput.
**Usage:** "Keep the filter on the DSP; the control core wastes cycles emulating its saturation arithmetic."
**Related:** MAC, SIMD, fixed point
**Plain:** A processor built to do the same math on streams of measured values (like sound samples) very quickly, with special features for repeating multiply-and-add steps. Clock speed alone doesn't show how well it does this.
**Simple:** A dedicated chip cleans background noise from your earbuds' audio, doing the same quick math on every tiny slice of sound.

### MAC (multiply-accumulate)
**Meaning:** The fundamental multiply-and-add operation used in filtering and transforms, often supported with dedicated data paths and saturation. Throughput depends on operand delivery as well as arithmetic units.
**Usage:** "The kernel is memory-bound, so the extra MAC units will not double performance."
**Related:** DSP, circular buffer, SIMD
**Plain:** The basic step of multiplying two numbers and adding the result to a running total, used heavily in sound and signal processing. Speed also depends on how fast numbers arrive, not just how fast the math runs.
**Simple:** At checkout, each item's price times its quantity gets added to the running total, one line after another.

### SIMD (single instruction multiple data)
**Meaning:** Parallel processing of several lanes with one instruction, useful for media and signal kernels. Lane width, alignment and packing determine actual gains.
**Usage:** "The SIMD version needs aligned vectors and a tail loop for odd sample counts."
**Related:** DSP, NEON, vector extension
**Plain:** One instruction performs the same operation on several values side by side at once. The real speedup depends on how many values fit, and how neatly they are lined up and packed.
**Simple:** A stamp with four letters prints a whole row at once instead of stamping each letter separately.

### NEON
**Meaning:** ARM's SIMD and floating-point architecture extension used in many application cores. Code must match the exact architecture options available on the target.
**Usage:** "The NEON optimization helped the application core but is irrelevant to the MCU partition."
**Related:** SIMD, Cortex-A, DSP
**Plain:** ARM's add-on that lets application processors do the same math on several values at once, plus decimal-number math. Code using it must match the exact features the target chip has.
**Simple:** A photo app brightens many pixels in one go on a phone, but a tiny watch chip lacks that ability.

### Fixed point (Q format)
**Meaning:** Integer arithmetic representing fractional values with an implied binary point and explicit scaling. Overflow, saturation and rounding are part of algorithm design.
**Usage:** "The Q15 coefficient overflowed during accumulation even though each sample looked small."
**Related:** DSP, saturation, floating point
**Plain:** Storing fractions as whole numbers with an agreed scale, like counting cents instead of dollars. Designers must plan for values that overflow, get capped at a limit, or are rounded.
**Simple:** A store tracks prices in cents, so $1.25 becomes 125. Add too many and the counter rolls over like an odometer.

### FPU (floating-point unit)
**Meaning:** Hardware accelerating floating-point operations and adding registers whose state may require context saving in tasks and ISRs. Lazy state saving can expose subtle corruption bugs.
**Usage:** "The ISR used floating point without preserving FPU context and corrupted the control task."
**Related:** context switch, DSP, lazy stacking
**Plain:** Hardware that speeds up math with decimal-point numbers. It has its own storage slots, which must be saved and restored when switching tasks, or values can get quietly mixed up.
**Simple:** Two students share one calculator; if one forgets to note the other's unfinished number before using it, the other's answer comes out wrong.

### FPGA (field-programmable gate array)
**Meaning:** Reconfigurable logic fabric configured by a bitstream to implement custom pipelines, interfaces or accelerators. It is programmed hardware structure, not a sequential firmware image in the usual sense.
**Usage:** "Move the timestamping into the FPGA so packet jitter does not depend on software scheduling."
**Related:** bitstream, HDL, soft core
**Plain:** A chip full of logic blocks whose wiring is set by a loaded configuration file. It can become custom circuits, connections or speed-up hardware, which differs from a program running step by step.
**Simple:** Like a pegboard of switches you can rewire to become a doorbell circuit today and a traffic light controller tomorrow.

### HDL (hardware description language)
**Meaning:** Languages describing hardware structure and concurrency, where assignments represent signals and state rather than ordinary sequential program steps. Synthesizability is a separate constraint from simulation success.
**Usage:** "The HDL simulates correctly but synthesizes a latch because a branch leaves a signal unassigned."
**Related:** FPGA, RTL, synthesis
**Plain:** Languages for describing circuits, where many things happen at the same time and lines describe wires and stored values rather than steps in order. A design that simulates correctly may still not be buildable as real hardware.
**Simple:** Drawing a plan for a busy kitchen where all cooks work at once, instead of writing one recipe followed step by step.

### RTL (register-transfer level)
**Meaning:** A hardware description style expressing state registers and combinational transfers between them. Timing closure and reset behavior must be considered alongside functional code.
**Usage:** "The RTL reset initializes the control state but leaves the datapath registers unknown."
**Related:** HDL, synthesis, FPGA
**Plain:** A way of describing a circuit as storage slots that hold values and the logic that moves values between them each tick. Designers must also check timing and what happens at reset.
**Simple:** A bucket brigade: each person holds one bucket, and on every whistle passes it to the next person.

### Bitstream (FPGA configuration)
**Meaning:** The configuration data loaded into programmable logic to define its operation. Version compatibility with the hardware design and software-visible registers is essential.
**Usage:** "The new bitstream moved a register, so the old driver toggles the wrong logic."
**Related:** FPGA, configuration memory, partial reconfiguration
**Plain:** The configuration data loaded into a programmable logic chip that decides what circuit it becomes. It must match the hardware design and the settings software expects to find.
**Simple:** Swapping the punched card in a player piano changes the tune, but the pianist's sheet music must match the new card.

### Soft core
**Meaning:** A processor implemented within FPGA fabric rather than fixed silicon. Its peripherals, debug and clocking follow the FPGA design.
**Usage:** "The soft core has no flash of its own; the boot image comes from the configuration support logic."
**Related:** FPGA, bitstream, SoC
**Plain:** A processor built from the programmable logic of an FPGA (a rewirable chip) instead of being a fixed chip. Its connected parts, debugging and timing depend on how that logic design is made.
**Simple:** Building a working calculator out of toy blocks inside a bigger block set, rather than buying a ready-made calculator.

### Crossbar / interconnect
**Meaning:** On-chip routing connecting masters to memories and peripherals, with arbitration and possible security checks. Contention and address attributes can affect real-time behavior.
**Usage:** "The DMA and core fight on the same interconnect path, stretching the ISR's worst-case time."
**Related:** bus matrix, DMA, QoS
**Plain:** The on-chip roads linking processors and other active parts to memory and devices, deciding who goes first and sometimes checking permissions. Heavy traffic can delay time-sensitive work.
**Simple:** A busy intersection where trucks and cars share lanes; when trucks crowd in, the ambulance waits longer.

### Cache (I-cache/D-cache)
**Meaning:** Fast local storage of instructions or data that reduces average latency but complicates device memory and DMA coherence. Cache maintenance operations have correctness consequences.
**Usage:** "Clean the D-cache before starting DMA or the peripheral may transmit stale payload bytes."
**Related:** cache coherence, DMA, write buffer
**Plain:** A small fast memory that keeps copies of recently used instructions or data to speed things up. Other hardware may see outdated copies, so the program must sometimes flush or refresh the cache.
**Simple:** You edit your notes on a sticky pad, but your friend reads the old notebook page you haven't updated yet.

### Cache coherence
**Meaning:** Ensuring CPU and other bus masters observe consistent copies of shared memory. Hardware coherence does not eliminate every buffer ownership and maintenance rule.
**Usage:** "The received descriptor is coherent, but the payload buffer still needs the documented ownership handling."
**Related:** cache, DMA, memory barrier
**Plain:** Making sure the processor and other hardware reading shared memory all see the same, current values. Even when hardware keeps copies in sync, programs must still follow rules about who owns each memory area.
**Simple:** Two people edit a shared shopping list; each must see the other's crossed-off items, or someone buys milk twice.

### Write buffer / imprecise fault
**Meaning:** Delayed completion of stores can report a bus error after the processor has advanced beyond the faulting instruction. This makes postmortem addresses approximate.
**Usage:** "Disable the imprecise-fault hiding only for bring-up; it changes the timing we are debugging."
**Related:** BusFault, memory barrier, cache
**Plain:** Saves to memory can finish a little later than the instruction that requested them. If one fails, the error appears after the processor has moved on, so the reported location is only approximate.
**Simple:** You drop letters in a mailbox and keep walking; a bounced letter comes back later, and you can't recall which stop you were at.

### TCM (tightly coupled memory)
**Meaning:** Low-latency local memory closely attached to a core, useful for deterministic code and data placement. It is distinct from cache and generally explicitly addressed.
**Usage:** "Place the motor ISR in TCM so flash wait states do not stretch its response."
**Related:** deterministic latency, cache, linker script
**Plain:** A small, very fast memory attached right next to a processor core, so code and data placed there run with steady timing. Unlike a cache, programs choose exactly what goes there.
**Simple:** A chef keeps the most-used knife clipped to their apron instead of walking to the drawer every time.

### Lockstep cores
**Meaning:** Duplicated processing compared cycle by cycle or checkpoint by checkpoint to detect computation faults. Divergence handling is part of the safety design.
**Usage:** "The lockstep comparator catches core faults, not a defect shared by both copies of the firmware."
**Related:** safety island, ECC, fault detection
**Plain:** Two copies of a processor run the same work, and their results are compared step by step to catch hardware errors. What to do when they disagree is part of the safety plan.
**Simple:** Two cashiers count the same drawer side by side; if totals differ, the manager stops and checks.

### Secure enclave
**Meaning:** A separated processing and storage environment with restricted access from the main system, used for keys and sensitive operations. Its interface and lifecycle are as important as its isolation claims.
**Usage:** "Keep the private key in the secure enclave and expose signing, not key export."
**Related:** TPM, TrustZone, key storage
**Plain:** A secure enclave is a separate area of a device that stores secrets and performs sensitive tasks. The main system has limited ways to ask it for work.
**Simple:** Your phone asks the enclave to sign a payment. It gets back the signature while the private key stays inside.

### TPM (trusted platform module)
**Meaning:** A standardized security component providing protected keys, cryptographic operations and measurements. It supports identity and attestation without making the whole host trustworthy by itself.
**Usage:** "Seal the disk key to the TPM measurements so a changed boot chain blocks decryption."
**Related:** PCR, attestation, secure enclave
**Plain:** A standard security chip that keeps keys protected, performs encryption tasks and records what software started. It helps prove a device's identity and state, but does not make the whole computer trustworthy.
**Simple:** A locked notary box inside a laptop stamps a record of what started up and keeps secret keys out of reach.

### HSM (hardware security module)
**Meaning:** Tamper-resistant hardware for key custody and cryptographic operations, often with operational controls beyond a simple accelerator. Device and backend HSM use cases share concepts but differ in scale.
**Usage:** "Provision the device key from the HSM rather than exporting it into build artifacts."
**Related:** secure enclave, key ceremony, crypto accelerator
**Plain:** Tamper-resistant hardware that holds secret keys and does encryption work with them, usually with strict usage controls. It is used both inside devices and on large servers, at very different scales.
**Simple:** A bank vault where clerks never take the master stamp out; they bring documents in and the vault stamps them.

### TrustZone
**Meaning:** ARM technology partitioning execution and resources between secure and non-secure worlds. Secure software must validate every pointer and service crossing that boundary.
**Usage:** "The non-secure caller passed a secure-only pointer range that the driver forgot to reject."
**Related:** secure world, secure enclave, TEE
**Plain:** ARM technology that splits a chip's work and resources into a protected side and a regular side. Protected code must check every request and memory address passed in from the regular side.
**Simple:** A bank teller works behind glass and checks every slip passed through the slot before acting on it.

### Secure world / normal world
**Meaning:** Execution domains with different resource access under a security partitioning mechanism. Compromise of the normal world should not imply compromise of the secure services.
**Usage:** "Move certificate parsing out of the secure world to reduce its attack surface."
**Related:** TrustZone, TEE, privilege
**Plain:** Two separate areas on a chip with different access rights: a protected one for sensitive services and a normal one for everything else. If the normal side is broken into, the protected services should stay safe.
**Simple:** A house has a locked safe room; a burglar in the living room still can't reach what's inside the safe.

### TEE (trusted execution environment)
**Meaning:** An isolated environment for sensitive code and data, typically exposing narrow services to a larger operating system. Isolation does not remove parsing or update risks.
**Usage:** "The TEE keeps key material isolated, but its command handler still needs bounds checks."
**Related:** TrustZone, secure enclave, trusted application
**Plain:** A walled-off area for sensitive code and data that offers a few narrow services to the main operating system. Being walled off doesn't remove bugs in how it reads requests or gets updated.
**Simple:** A phone's fingerprint check runs in a sealed compartment; apps just ask "match or not?" and never see the fingerprint.

### eFuse
**Meaning:** One-time-programmable on-chip bits used for identity, configuration, keys and security lifecycle state. Programming mistakes can permanently alter debug or boot options.
**Usage:** "Burn the debug-lock eFuse only after confirming recovery and update access."
**Related:** OTP, secure lifecycle, key storage
**Plain:** Tiny bits inside a chip that can be set only once, used for identity, settings, keys and security state. A wrong setting can permanently change how the chip boots or whether it can be debugged.
**Simple:** Snapping off a tab on an old cassette to stop recording over it: once broken, it can't be put back.

### OTP (one-time programmable memory)
**Meaning:** Storage writable only once or monotonically, suited to immutable identity and monotonic security state. It cannot provide arbitrary rewrite semantics.
**Usage:** "Store the device identity in OTP, not in a flash sector the update process can erase."
**Related:** eFuse, anti-rollback, provisioning
**Plain:** Memory that can be written only once, or only changed in one direction. It suits values that must never change, like a device's identity, but can't be freely rewritten.
**Simple:** A name engraved on a trophy stays forever; you can't erase it to write a new one.

### Boot ROM
**Meaning:** Immutable mask-programmed startup code that establishes initial boot and recovery behavior before writable firmware runs. Its trust and limitations shape the rest of the design.
**Usage:** "The boot ROM accepts recovery only on the signed-image path, so the flash layout cannot change casually."
**Related:** root of trust, bootloader, ROM code
**Plain:** Startup code permanently built into the chip during manufacturing. It runs first, deciding how the device starts and recovers before any changeable software runs, and its rules shape the whole design.
**Simple:** A car's ignition always follows the same factory-wired steps before the dashboard software can even load.

### ROM bootloader recovery mode
**Meaning:** A fixed boot path used to load or recover firmware when normal images are absent or invalid. Pin state or download protocols often select it.
**Usage:** "Force the ROM recovery mode with the strap pins and reload a signed image."
**Related:** boot ROM, bootstrap pins, recovery
**Plain:** A fixed startup path built into the chip, used to load or repair the device's program when the normal one is missing or broken. It's often chosen by pin settings or a special download method.
**Simple:** Holding a router's reset button while plugging it in opens a rescue mode for reloading its software.

### Bootstrap pins (strap pins)
**Meaning:** Pins sampled at reset to select boot source or hardware configuration. Later firmware use of the same pins must not disturb their reset-state function.
**Usage:** "The added pull-up changed the strap level and made the board boot from the wrong device."
**Related:** boot ROM, reset sampling, pull-up
**Plain:** Chip pins whose voltage is read at the moment of reset to choose where to start from or how to configure hardware. If later code uses the same pins, it must not change their startup levels.
**Simple:** Flipping a switch before turning on an old game console decides which cartridge slot it starts from.

### Silicon revision (stepping)
**Meaning:** A specific manufactured revision of a chip with its own errata and sometimes different behavior. Firmware assumptions valid on one stepping may fail on the next.
**Usage:** "The workaround applies only to the older silicon revision, so detect it before touching the register."
**Related:** errata, datasheet, revision ID
**Plain:** A specific production version of a chip, with its own known bugs and sometimes different behavior. Software that works on one version may fail on the next.
**Simple:** Two batches of the same toy look identical, but the newer one's button sticks, so the instructions mention a fix for it.

### Errata
**Meaning:** Vendor-documented silicon defects and required workarounds, distinct from application bugs or vague board behavior. Production firmware must handle affected revisions.
**Usage:** "The random DMA stall is in the errata; stop rewriting the driver and apply the workaround."
**Related:** silicon revision, datasheet, workaround
**Plain:** A chip maker's official list of known hardware bugs and the workarounds needed. These are flaws in the chip itself, not in your code, and finished products must handle affected versions.
**Simple:** A board game's printed correction sheet says rule 7 is wrong and explains how to play around it.

### Datasheet / reference manual
**Meaning:** The datasheet defines device characteristics and limits, while a reference manual describes architecture and peripheral operation. Neither replaces board design or errata review.
**Usage:** "The register description is in the reference manual; the electrical limit is in the datasheet."
**Related:** errata, absolute maximum ratings, peripheral register
**Plain:** The datasheet lists a chip's electrical traits and limits, while the reference manual explains how its parts work. Neither replaces checking the circuit board design or the list of known chip bugs.
**Simple:** A car's spec sheet lists top speed and fuel tank size; the owner's manual explains how the dashboard buttons work.

### PVT (process, voltage, temperature)
**Meaning:** The operating envelope variation caused by manufacturing process, supply and temperature. Marginal timing or analog behavior often appears only at its corners.
**Usage:** "The board passes at room temperature but fails the PVT corner at low supply and high heat."
**Related:** derating, timing margin, reliability testing
**Plain:** How a chip's behavior shifts with manufacturing differences, supply voltage and temperature. Borderline timing or analog problems often show up only at the extreme combinations of these.
**Simple:** A garage door opener works fine in spring but fails on the coldest winter morning when the battery is weak.

### Power rail sequencing
**Meaning:** Ordered and timed activation of supply domains required for safe and correct startup. Violations can cause latch-up, back-powering or boot failures.
**Usage:** "The I/O rail comes up before the core rail and back-powers the chip through the debug lines."
**Related:** power-on reset, back-powering, brownout
**Plain:** Turning on a device's separate power supplies in a set order and timing so it starts safely. Getting the order wrong can damage parts, leak power where it shouldn't flow, or stop startup.
**Simple:** Turn on the amplifier last, after the speakers and music player, or you hear a loud pop.

### POR/BOR (power-on/brown-out reset)
**Meaning:** Supervisory reset behavior for initial power and supply drops. Threshold and hysteresis choices affect startup and recovery stability.
**Usage:** "Configure the brown-out threshold above the flash programming minimum or updates may corrupt sectors."
**Related:** reset cause, brownout, power sequencing
**Plain:** Circuits that reset the chip when power first turns on and when the supply voltage dips too low. The chosen voltage levels and margins affect how reliably it starts and recovers.
**Simple:** A ceiling fan stops and restarts cleanly when the power flickers, instead of spinning at a strange half speed.

### ARM architecture (Arm, AArch64, AArch32)
**Meaning:** A family of RISC instruction set architectures licensed by Arm, covering 32-bit (AArch32, Thumb) and 64-bit (AArch64) code. It dominates phones and embedded devices, with Cortex-M cores for microcontrollers and Cortex-A cores for application processors.
**Usage:** "The firmware targets a Cortex-M4, so build with the Thumb-2 toolchain."
**Related:** instruction set architecture, RISC-V, microcontroller, SoC
**Plain:** A family of processor designs whose rules for running programs are used in most phones and many small devices. Many companies license them to build chips.
**Simple:** Like one widely used recipe for engines that many car makers build under their own brands.

### CPU register (register file)
**Meaning:** A small, very fast storage location inside the processor core that holds operands, addresses and status, such as general-purpose registers, the program counter, stack pointer and status flags. Instructions operate mostly on registers.
**Usage:** "In the crash dump, the program counter register points into the middle of a string."
**Related:** program counter, stack pointer, calling convention, instruction set architecture
**Plain:** The tiny, super-fast storage slots inside a processor that hold the numbers it is working on right now.
**Simple:** Like the few items on a chef's cutting board, compared with the pantry of main memory across the kitchen.

### logic gate (AND, OR, NOT, NAND, XOR)
**Meaning:** A basic digital circuit that implements a Boolean function on one or more binary inputs, built from transistors. NAND and NOR are universal: any digital logic, from adders to CPUs, can be built from them.
**Usage:** "The enable line is just an AND gate of the power-good signal and the GPIO."
**Related:** transistor, Boolean logic, flip-flop, truth table
**Plain:** A tiny circuit that takes on/off signals and gives a result by a simple rule, like 'on only if both inputs are on'. Computers are built from huge numbers of them.
**Simple:** Like a room light that only turns on if both the door is closed AND the switch is up.

### clock gating (peripheral clock enable)
**Meaning:** Switching off the clock to unused logic blocks to cut dynamic power; on MCUs each peripheral's clock must be enabled before its registers respond. A forgotten enable is a classic reason a peripheral seems dead.
**Usage:** "The timer registers read zero because its clock isn't enabled in the RCC."
**Related:** Low-power sleep modes, prescaler (clock divider), MCU (microcontroller unit)
**Plain:** Turning off the timing signal to parts of a chip that aren't in use to save power. Each part must be switched on before it works.
**Simple:** Like turning off lights in empty rooms, and remembering to switch them on before you walk in.

### combinational vs sequential logic
**Meaning:** Combinational logic outputs depend only on current inputs, like adders and multiplexers; sequential logic also depends on stored state held in flip-flops, updated on clock edges. Digital designs combine both, with timing set by the paths between registers.
**Usage:** "That path is pure combinational logic, too deep to settle in one clock cycle."
**Related:** flip-flop and latch (bistable storage), RTL (register-transfer level), HDL (hardware description language)
**Plain:** Some digital circuits give answers based only on what goes in right now; others also remember what happened before.
**Simple:** A calculator's add button is combinational; a stopwatch that remembers elapsed time is sequential.

### flip-flop and latch (bistable storage)
**Meaning:** Basic one-bit storage elements: a latch passes its input while enabled and holds it otherwise, while a flip-flop captures input only on a clock edge. Flip-flops form registers and counters; unintended latches are a common HDL mistake.
**Usage:** "Synthesis inferred a latch because the case statement has no default branch."
**Related:** combinational vs sequential logic, synthesis (logic synthesis), HDL (hardware description language)
**Plain:** The tiniest memory cells in a chip, each holding one on/off value until told to change.
**Simple:** Like a light switch that stays where you left it until someone flips it again.

### Harvard vs von Neumann architecture
**Meaning:** Von Neumann designs share one memory and bus for instructions and data; Harvard designs use separate paths so both can be fetched at once. Many MCUs are modified Harvard, with separate buses but one address space.
**Usage:** "On the AVR, constants in flash need special reads because it's a strict Harvard architecture."
**Related:** MCU (microcontroller unit), AXI / AMBA (AHB, APB), SRAM vs DRAM
**Plain:** Two ways of designing a computer: one keeps program and data in the same memory, the other keeps them apart so both can be read at once.
**Simple:** Like one shared door for deliveries and guests, versus separate doors so both can enter together.

### link register (LR)
**Meaning:** A CPU register, used on ARM and other RISC architectures, that holds the return address when a function is called with a branch-and-link instruction. Non-leaf functions push it to the stack, and on Cortex-M special LR values signal exception returns.
**Usage:** "The crash dump shows LR pointing into the UART driver, so that's the caller."
**Related:** instruction pointer (program counter, RIP / PC), stack pointer (RSP / SP), call stack
**Plain:** A spot inside the processor that remembers where to go back to after a small piece of the program finishes.
**Simple:** Like a bookmark you leave in a novel before checking a footnote, so you know where to return.

### SRAM vs DRAM
**Meaning:** SRAM stores each bit in a flip-flop circuit, fast and needing no refresh but large and costly, used for caches and MCU RAM; DRAM stores bits as capacitor charge, dense and cheap but needing periodic refresh and a controller.
**Usage:** "The MCU has 256 KB of on-chip SRAM; frame buffers go in external DRAM."
**Related:** flip-flop and latch (bistable storage), Capacitor, MCU (microcontroller unit)
**Plain:** Two kinds of working memory: one fast and expensive that holds data steadily, the other cheaper and denser that must be refreshed constantly.
**Simple:** Like a notebook (keeps writing) versus a whiteboard in a warm room that needs rewriting every few seconds.

### STM32
**Meaning:** A broad family of 32-bit ARM Cortex-M microcontrollers, ranging from low-power to high-performance parts, with a common toolchain, HAL libraries and configuration tool. Its range and availability make it a common choice in commercial embedded products.
**Usage:** "Prototype on an STM32 Nucleo board, then pick the smallest part in the same series for production."
**Related:** MCU (microcontroller unit), CMSIS (Common Microcontroller Software Interface Standard), ST-Link / J-Link / CMSIS-DAP
**Plain:** A popular family of small computer chips used inside many electronic products, from appliances to industrial equipment.
**Simple:** Like a car model line with economy and sports versions that share the same controls.

### synthesis (logic synthesis)
**Meaning:** The tool step that converts RTL written in an HDL into a gate-level netlist for a target FPGA or chip library, optimizing for timing, area and power. It reports inferred hardware, timing results and constructs it could not map.
**Usage:** "Synthesis trimmed the whole module because its output isn't connected to anything."
**Related:** RTL (register-transfer level), HDL (hardware description language), FPGA (field-programmable gate array)
**Plain:** The step where a written description of a chip's behaviour is automatically turned into an actual circuit design.
**Simple:** Like a compiler for hardware: turning a recipe into the exact list of pots and steps.

### testbench (HDL simulation)
**Meaning:** Non-synthesizable HDL or verification code that drives inputs into a design under test, models its environment and checks outputs in simulation. Testbenches range from simple stimulus files to self-checking, randomized environments such as UVM.
**Usage:** "The testbench caught the FIFO overflow before we wasted a day on the FPGA."
**Related:** Verilog / SystemVerilog, VHDL, synthesis (logic synthesis)
**Plain:** A simulated test setup that feeds signals into a chip design and checks the answers before the chip is ever built.
**Simple:** Like a flight simulator for a new plane design before building the real thing.

### Verilog / SystemVerilog
**Meaning:** Widely used hardware description languages for modeling digital circuits at register-transfer level. SystemVerilog extends Verilog with stronger types, interfaces, assertions and object-oriented verification features.
**Usage:** "Write the RTL in SystemVerilog and use assertions to check the handshake."
**Related:** VHDL, HDL (hardware description language), RTL (register-transfer level), testbench (HDL simulation)
**Plain:** Programming-like languages used to describe how a digital chip should behave, so tools can build or simulate it.
**Simple:** Like an architect's blueprint language, but for circuits inside a chip.

### VHDL
**Meaning:** A strongly typed, verbose hardware description language used to model and synthesize digital designs, common in Europe, aerospace and defense. Its strict typing catches many errors at compile time.
**Usage:** "The legacy FPGA design is VHDL, so the new block is VHDL too."
**Related:** Verilog / SystemVerilog, HDL (hardware description language), FPGA (field-programmable gate array)
**Plain:** A strict, wordy language for describing digital circuits, popular in aerospace and some industries.
**Simple:** Like a formal legal contract language: wordier, but leaves less room for mistakes.

### XIP (execute in place)
**Meaning:** Running code directly from memory-mapped flash instead of copying it into RAM first. It saves RAM, but is slower than RAM unless cached, and code that erases or writes the same flash must run from RAM.
**Usage:** "The flash-write routine must run from RAM; you can't erase flash you're executing in place."
**Related:** QSPI / OSPI flash (quad/octal SPI), flash memory (sector, page, erase), Flash wear / endurance
**Plain:** Running a program straight from its storage chip instead of first copying it into working memory, which saves memory.
**Simple:** Like reading a recipe straight from the cookbook instead of copying it onto a card first.

### AVR / PIC microcontrollers
**Meaning:** Long-established microcontroller families, AVR (from Atmel) and PIC, now both under Microchip, mostly 8-bit with some 16- and 32-bit lines. AVR gained fame through early Arduino boards; both remain common in cost-sensitive designs.
**Usage:** "A tiny 8-bit AVR is plenty for the button and LED; it costs less than a dollar."
**Related:** MCU (microcontroller unit), Arduino, STM32
**Plain:** Older, simple, inexpensive families of small computer chips still widely used in everyday electronics.
**Simple:** Like a basic calculator that never goes out of style because it's cheap and does the job.

### AXI / AMBA (AHB, APB)
**Meaning:** ARM's AMBA family of on-chip bus protocols linking cores, memory and peripherals: AXI for high-performance, burst and out-of-order transfers, AHB for simpler high-speed buses, and APB for low-power register access to slow peripherals.
**Usage:** "Wrap the accelerator with an AXI interface so the DMA can stream data into it."
**Related:** SoC (system on chip), DMA (direct memory access), FPGA (field-programmable gate array)
**Plain:** Standard rules for how the parts inside a chip pass data to each other, with fast routes for heavy traffic and simple ones for slow parts.
**Simple:** Like a city with motorways for trucks and quiet side streets for local deliveries.

### bit-banding
**Meaning:** A Cortex-M3/M4 feature that maps each bit in selected SRAM and peripheral regions to its own word in an alias region, so one write sets or clears a single bit atomically without read-modify-write. Newer cores such as Cortex-M7 and M33 do not provide it.
**Usage:** "Use the bit-band alias to set the flag so an interrupt can't race the read-modify-write."
**Related:** atomic operation, race condition, MCU (microcontroller unit)
**Plain:** A chip feature that lets software change a single on/off bit safely in one step, without disturbing its neighbours.
**Simple:** Like a light panel where each switch has its own button, instead of resetting the whole row to change one.

### CPLD (complex programmable logic device)
**Meaning:** A programmable logic chip built from a few macrocells with an AND-OR array and non-volatile configuration, so it is ready instantly at power-up. It suits glue logic, address decoding and power sequencing too small for an FPGA.
**Usage:** "Put the power-sequencing logic in the CPLD so it runs before the main FPGA has even loaded its bitstream."
**Related:** FPGA (field-programmable gate array), logic gate (AND, OR, NOT, NAND, XOR), Bitstream (FPGA configuration)
**Plain:** A small chip whose internal wiring can be set up to perform simple custom logic. It keeps its setup when power is off, so it works the moment the device turns on.
**Simple:** Like a small switchboard you wire once that keeps its wiring forever, rather than a big one you must rewire every morning.

### IP core (semiconductor intellectual property block)
**Meaning:** A reusable, pre-designed hardware block, such as a CPU core, USB controller or DDR interface, licensed as RTL, netlist or hard layout for integration into an FPGA or chip design. It saves teams from designing standard functions themselves.
**Usage:** "We licensed a PCIe IP core instead of writing the controller ourselves; it already passed compliance testing."
**Related:** SoC (system on chip), FPGA (field-programmable gate array), Net / netlist
**Plain:** A ready-made design for one part of a chip, like a processor or a USB connection, that companies license and drop into their own chip instead of designing it from scratch.
**Simple:** Like a builder buying ready-made window frames instead of carpentering every window by hand for each new house.

### metastability (clock domain crossing, CDC)
**Meaning:** An unstable state where a flip-flop samples a signal that changes too close to its clock edge and settles to 0 or 1 only after an unpredictable delay. Signals crossing between unrelated clock domains need synchronizers, such as two flip-flops in series, to contain it.
**Usage:** "That glitch was metastability on the button input; add a two-stage synchronizer where it crosses into the fast clock domain."
**Related:** timing closure (setup and hold time), clock tree (clock configuration), FPGA (field-programmable gate array)
**Plain:** When a chip reads a signal at the exact moment it is changing, the stored value can hover between 0 and 1 for a while. Extra circuits give it time to settle before it is used.
**Simple:** Like a coin landing on its edge: it wobbles for a moment before falling to heads or tails, so you wait before reading it.

### microcode (CPU microcode, microcode update)
**Meaning:** A layer of low-level instructions inside a processor that implements complex machine instructions as sequences of simpler internal steps. Modern CPUs accept microcode updates at boot to fix bugs and security flaws without new silicon.
**Usage:** "The BIOS update ships new microcode that mitigates the speculative execution bug."
**Related:** firmware, instruction set architecture (ISA), secure boot
**Plain:** Tiny built-in instructions inside a processor that tell it how to carry out its more complicated commands. Makers can send updates to fix problems without changing the chip.
**Simple:** Like a chef's recipe card for a menu item: the menu says "lasagne", the card lists the actual steps, and the card can be rewritten.

### place and route (P&R)
**Meaning:** The design step that assigns each logic element of a synthesized netlist to a physical location on an FPGA or chip (placement) and then connects them through the available wiring (routing). Its result decides whether the design meets timing and fits.
**Usage:** "Place and route takes forty minutes now that the design is at 85 percent utilization."
**Related:** Net / netlist, timing closure (setup and hold time), FPGA (field-programmable gate array)
**Plain:** The step in chip design where every small logic piece is given a spot on the chip and the wires between them are laid out. It decides whether everything fits and runs fast enough.
**Simple:** Like planning a city: first decide where every building goes, then lay the roads between them so traffic flows quickly.

### timing closure (setup and hold time)
**Meaning:** The process of making a digital design meet all timing constraints, so every signal arrives a setup time before and stays stable a hold time after each clock edge. Engineers close timing by changing constraints, pipelining logic or adjusting place and route.
**Usage:** "We can't hit 200 MHz yet; timing closure fails on the multiplier path, so we'll add a pipeline stage."
**Related:** place and route (P&R), metastability (clock domain crossing, CDC), clock tree (clock configuration)
**Plain:** Making sure every signal inside a chip reaches its destination in time for each tick of the clock, not too early or too late, so the chip works at its planned speed.
**Simple:** Like a relay race: each runner must reach the next before the baton handover window closes, or the team is disqualified.

### CPU core
**Meaning:** The part of a microcontroller or system on chip that executes instructions, such as an Arm Cortex-M or a RISC-V core. The same core design appears in chips from many vendors, with different memory and peripherals around it.
**Usage:** "Both chips have a Cortex-M4 core, so the math code moves over, but the drivers don't."
**Related:** instruction set architecture (ISA), system on chip (SoC), dual-core microcontroller (ESP32 cores), peripheral
**Plain:** The thinking part of a chip. Everything else on the chip serves it or connects it to the outside.
**Simple:** The same engine can power cars from several brands, each with different seats, trunk and dashboard.

### CPU clock speed vs power use
**Meaning:** A processor running at a higher clock does work faster but draws more power, partly because switching power grows with frequency and voltage. Battery devices either lower the clock or finish quickly and sleep, and measurement shows which wins.
**Usage:** "Running at 80 MHz instead of 240 saves current, but we stay awake longer, so measure both."
**Related:** deep sleep, clock tree (clock source configuration), current consumption
**Plain:** A faster chip gets things done sooner but uses more energy while doing them.
**Simple:** Sprinting to the shop and then resting, or strolling there: which tires you less depends on how well you can rest.

### clock tree (clock source configuration)
**Meaning:** The network of oscillators, multipliers, dividers and switches that delivers clock signals to the core and each peripheral. A wrong setting shows up as bad baud rates, wrong timer periods or a chip running slower than expected.
**Usage:** "The serial output is garbage because the clock tree assumes an 8 MHz crystal and we fitted 25."
**Related:** PLL (phase-locked loop), internal RC oscillator, crystal oscillator, baud rate
**Plain:** The map of how the chip's heartbeat is created and passed, faster or slower, to each of its parts.
**Simple:** Gears driven by one motor: some wheels turn fast, others slowly, and one wrong gear makes a clock run wrong.

### PLL (phase-locked loop)
**Meaning:** A circuit that generates a higher frequency locked to a slower reference clock, such as turning an 8 MHz crystal into a core clock of over 100 MHz. Firmware configures its factors and waits for lock before switching to it.
**Usage:** "Wait for the PLL ready flag before selecting it as the system clock."
**Related:** clock tree (clock source configuration), crystal oscillator, internal RC oscillator
**Plain:** A part inside the chip that turns a slow, steady beat into a much faster one that stays in step with it.
**Simple:** A drummer playing eight quick taps for every tick of a slow metronome, always lining up with the tick.

### internal RC oscillator
**Meaning:** A clock source built into the chip from resistor and capacitor elements. It needs no external parts and starts quickly, but its frequency varies with temperature, voltage and production, so precise serial or radio timing may need a crystal.
**Usage:** "Serial errors appear when the board gets hot, we're running UART from the internal RC."
**Related:** clock tree (clock source configuration), crystal oscillator, PLL (phase-locked loop)
**Plain:** A built-in timekeeper that costs nothing extra but is not very accurate.
**Simple:** Counting seconds in your head works for boiling an egg, but not for timing a race.

### memory map
**Meaning:** The layout of addresses on a chip, showing where flash, RAM, peripheral registers and system areas appear. Linker scripts and drivers rely on it, because reading or writing a register is just accessing its address.
**Usage:** "That fault address is outside RAM in the memory map, so the pointer is garbage."
**Related:** linker script, register, memory-mapped I/O, HardFault
**Plain:** A list of which address numbers inside the chip lead to which kind of storage or hardware.
**Simple:** House numbers on one long street: low numbers are the archive, higher ones the desks and control switches.

### instruction set architecture (ISA)
**Meaning:** The contract between software and processor: the instructions, registers and rules a processor family understands, such as Armv7-M or RISC-V. Firmware must be compiled for the right one, including optional extensions such as floating point.
**Usage:** "The binary crashes on the smaller chip because it was built for an ISA with an FPU."
**Related:** CPU core, RISC vs CISC, cross-compilation, assembly language (startup assembly)
**Plain:** The list of basic commands a type of processor understands. Programs must be translated into exactly those.
**Simple:** Sheet music for piano is no use to a drummer: each instrument family reads its own notation.

### RISC vs CISC
**Meaning:** Two design styles. RISC (reduced instruction set computer) uses relatively simple instructions with separate load and store, as in Arm and RISC-V. CISC (complex instruction set computer) has richer instructions, as in x86 and 8051.
**Usage:** "On a RISC core, adding to a variable in RAM takes a load, an add and a store, so it isn't atomic."
**Related:** instruction set architecture (ISA), pipeline (instruction pipeline), CPU core
**Plain:** Processors can have a small set of simple commands or a larger set of more elaborate ones.
**Simple:** One recipe says "crack, whisk, fry" as separate steps. Another just says "make an omelet" and hides the steps inside.

### assembly language (startup assembly)
**Meaning:** A human-readable form of machine instructions. In firmware it appears mainly in startup code that sets up the stack and vector table before C runs, in context switching and in a few timing-critical or special-instruction routines.
**Usage:** "The startup assembly copies initialized data to RAM before it calls main."
**Related:** instruction set architecture (ISA), vector table, linker script, program counter and stack pointer
**Plain:** A very low-level way of writing programs, one tiny processor step per line.
**Simple:** Giving directions as "left foot, right foot, turn" instead of "walk to the station".

### program counter and stack pointer
**Meaning:** Two processor registers. The program counter holds the address of the instruction being executed or fetched, and the stack pointer marks the current top of the stack, where return addresses and local data are kept. Both are vital clues after a crash.
**Usage:** "The fault dump shows the program counter in the flash driver and the stack pointer below the stack's limit."
**Related:** register, stack overflow, HardFault, context switch
**Plain:** Two bookmarks inside the chip: one for where it is in the program, one for where it keeps its temporary notes.
**Simple:** A finger on the current line of a recipe, plus the top of a pile of "come back to this" slips.

### pipeline (instruction pipeline)
**Meaning:** A processor technique that overlaps the stages of instructions, such as fetch, decode and execute, so a new one can start before the previous finishes. Branches and data waits can stall it, which makes exact cycle counting harder.
**Usage:** "The delay loop runs faster than calculated, the pipeline and flash cache change the cycle count."
**Related:** CPU core, RISC vs CISC, DWT cycle counter, determinism (predictable timing)
**Plain:** The chip works on several commands at once, each at a different stage, to get more done.
**Simple:** One load of laundry dries while the next one washes, instead of waiting for the first to be folded.

### interrupt controller (GIC, PLIC)
**Meaning:** The hardware that collects interrupt signals, applies enables and priorities and forwards them to processor cores. The GIC (Generic Interrupt Controller) serves larger Arm processors, and the PLIC (Platform-Level Interrupt Controller) is common on RISC-V systems.
**Usage:** "Check the device tree, the GIC interrupt number for that timer is off."
**Related:** NVIC (nested vectored interrupt controller), device tree, interrupt flag (pending bit), CPU core
**Plain:** The part of a chip that sorts all the "attention please" signals and passes them to a processor in order of urgency.
**Simple:** A switchboard operator who takes many incoming calls and puts each through to a free colleague, urgent ones first.

### internal vs external memory (PSRAM)
**Meaning:** Internal RAM and flash sit on the processor chip and are fast, while external memory is a separate die or chip reached over a bus. PSRAM (pseudo-static RAM) adds several megabytes cheaply but is slower and has restrictions, for example for DMA or during flash writes.
**Usage:** "Put the camera frame buffer in PSRAM and keep the interrupt data in internal RAM."
**Related:** memory map, cache, DMA, partition table (flash layout)
**Plain:** A chip has a small amount of fast memory built in, and extra memory can be added outside it, roomier but slower.
**Simple:** Tools on your belt are instantly at hand. The big toolbox in the van holds far more but takes a walk.

### chip variant (part number suffix)
**Meaning:** The letters and digits at the end of a part number that distinguish versions of one chip, such as flash and RAM size, package and pin count, temperature range or packing form. Ordering the wrong suffix can break the design.
**Usage:** "We ordered the 64 KB variant by mistake, the firmware needs the 128 KB one."
**Related:** datasheet, temperature grade (industrial, automotive), silicon vendor (ST, NXP, TI, Microchip), footprint
**Plain:** One chip comes in several versions, and the code at the end of its name tells you which one you are buying.
**Simple:** The same shirt in the shop has tags for size and color. Grab the wrong tag and it won't fit.

### temperature grade (industrial, automotive)
**Meaning:** The temperature range over which a manufacturer guarantees a part to meet its specification. Commercial parts commonly cover 0 to 70 degrees Celsius and industrial ones minus 40 to 85, while automotive grades have their own ranges and qualification.
**Usage:** "This sits in an outdoor cabinet, so every part needs at least industrial grade."
**Related:** chip variant (part number suffix), AEC-Q100 (automotive grade parts), design margin (worst-case analysis)
**Plain:** How hot or cold a chip may get while the maker still promises it works.
**Simple:** A sleeping bag's comfort rating: fine for summer camping does not mean fine on a winter mountain.

### unique device ID (chip ID)
**Meaning:** An identifier programmed into a chip at the factory that differs from unit to unit. Firmware uses it for serial numbers, network names or licensing, but it is usually readable by anyone, so it must not be treated as a secret.
**Usage:** "Append the last bytes of the chip ID to the access point name so units don't collide."
**Related:** unique per-device key, device certificate (X.509, mutual TLS), MAC address
**Plain:** A built-in number that tells one chip apart from all its twins.
**Simple:** The frame number stamped on a bicycle identifies yours, but anyone can read it, so it proves nothing by itself.

### option bytes (fuse bits)
**Meaning:** Non-volatile configuration outside the normal program that controls things such as boot source, clock, brown-out level and read protection. STM32 calls them option bytes and AVR fuse bits, and some settings or true eFuses cannot be undone.
**Usage:** "Double-check the fuse bits before writing, the wrong clock setting can lock out the programmer."
**Related:** readout protection (RDP, flash lock), bootloader mode (download mode), brown-out reset
**Plain:** Basic settings stored inside the chip that decide how it starts up and what outsiders may do with it.
**Simple:** The tiny switches behind a panel that an installer sets once, unlike the everyday buttons on the front.

### readout protection (RDP, flash lock)
**Meaning:** A chip setting that blocks debuggers and loaders from reading firmware out of flash. STM32 calls it RDP (readout protection). It raises the effort of copying a product but is not absolute, and removing it typically erases the flash.
**Usage:** "Enable read protection in the production programming step, not on developer boards."
**Related:** option bytes (fuse bits), firmware extraction (firmware dump), flash encryption, secure boot
**Plain:** A lock that stops people from copying the software out of a finished device.
**Simple:** A sealed recipe box that shreds its contents if someone forces it open.

### reset circuit (reset button, EN pin)
**Meaning:** The hardware that holds the chip in reset until power is stable and restarts it on demand, using a reset or enable pin, a pull-up, a capacitor or a supervisor chip and often a button. On ESP32 boards the pin is called EN.
**Usage:** "The board only starts after pressing EN, the capacitor on the enable line is probably missing."
**Related:** brown-out reset, bootloader mode (download mode), pull-up resistor, undervoltage lockout (UVLO)
**Plain:** The small circuit that gives the chip a clean start, both when power arrives and when you press reset.
**Simple:** A starting gun that only fires once all runners are in place, and can call them back for a fresh start.

### silicon vendor (ST, NXP, TI, Microchip)
**Meaning:** A company that designs and sells chips together with datasheets, SDKs, configuration tools and evaluation boards. Choosing one also commits a project to its software ecosystem, support and supply, which makes switching later costly.
**Usage:** "The vendor's SDK is half the reason we stay with them."
**Related:** datasheet, chip shortage (allocation), board support package (BSP), chip variant (part number suffix)
**Plain:** The maker of the chip, who also provides the manuals and tools you need to use it.
**Simple:** Picking a camera brand also picks your lenses and accessories, so changing later means replacing much more than the body.

### chip shortage (allocation)
**Meaning:** A period when demand for parts exceeds supply, causing long lead times and manufacturers to ration them among customers, called allocation. Teams respond with early orders, approved alternates and flexible board designs.
**Usage:** "That regulator is on allocation, design in a second source footprint."
**Related:** silicon vendor (ST, NXP, TI, Microchip), bill of materials, chip variant (part number suffix), second source
**Plain:** There aren't enough chips for everyone, so buyers wait a long time or get only a share.
**Simple:** When a popular concert sells out, tickets are rationed and you start considering another date.

### ESP32-S3 and ESP32-C3
**Meaning:** Two later members of Espressif's ESP32 family with Wi-Fi and Bluetooth Low Energy. The S3 has two Xtensa cores, vector instructions and native USB, while the C3 is a smaller, cheaper single-core RISC-V chip. Neither supports Bluetooth Classic.
**Usage:** "A C3 is enough for the sensor node, take the S3 for the one with the camera and display."
**Related:** RISC vs CISC, dual-core microcontroller (ESP32 cores), Bluetooth Low Energy (BLE), edge AI (on-device inference)
**Plain:** Two popular small wireless chips: one stronger for heavier jobs, one simpler and cheaper.
**Simple:** A delivery van and a scooter from the same maker: both get parcels there, but only one carries the sofa.

### ATmega328P
**Meaning:** An 8-bit AVR microcontroller with 32 KB of flash and 2 KB of RAM, best known as the chip on the classic Arduino Uno. It usually runs at 16 MHz there and is simple enough to learn registers from its datasheet.
**Usage:** "The sketch is out of RAM, 2 KB on the 328P goes fast with all those strings."
**Related:** ATtiny, fuse bits, SAMD21 (Arduino Zero chip), PROGMEM
**Plain:** The small, well-known brain of the classic Arduino board that many beginners start with.
**Simple:** The trusty old training bicycle: not fast, but easy to understand and found everywhere.

### ATtiny
**Meaning:** A range of small 8-bit AVR microcontrollers with few pins and little memory, used for simple jobs such as blinking, sensing or managing power. They are cheap, frugal and often programmed with the same tools as larger AVRs.
**Usage:** "One ATtiny can handle the power button and wake the main chip."
**Related:** ATmega328P, CH32V003, internal RC oscillator
**Plain:** A tiny, inexpensive computer chip for one small job.
**Simple:** A kitchen timer rather than a full computer: it does one little thing well.

### Renesas RA and RX
**Meaning:** Two microcontroller families from Renesas, common in industrial, appliance and consumer equipment. RA parts use Arm Cortex-M cores, and RX parts use Renesas's own 32-bit core, so code and tools do not carry over between them unchanged.
**Usage:** "The Uno R4 uses an RA chip, so the old AVR register code won't compile."
**Related:** CPU core, silicon vendor (ST, NXP, TI, Microchip), instruction set architecture (ISA)
**Plain:** Two lines of small control chips from a large Japanese chip maker, often found inside machines and appliances.
**Simple:** One maker sells two kinds of coffee machine: one takes standard pods, the other its own.

### TI MSP430
**Meaning:** A 16-bit microcontroller family from Texas Instruments designed for very low power, with several sleep modes and fast wake-up. It has long been used in meters and battery sensors, and some variants include FRAM memory.
**Usage:** "That old meter runs on an MSP430 and a coin cell for years."
**Related:** deep sleep, CPU clock speed vs power use, silicon vendor (ST, NXP, TI, Microchip)
**Plain:** A long-established small chip known for sipping very little battery.
**Simple:** A sleeper who dozes nearly all day, wakes instantly for a quick task and nods off again.

### CH32V003
**Meaning:** A very inexpensive 32-bit RISC-V microcontroller from WCH with 16 KB of flash and 2 KB of RAM. It is programmed over a single-wire debug interface and suits simple, high-volume or hobby tasks.
**Usage:** "For blinking and one sensor a CH32V003 costs less than the connector."
**Related:** ATtiny, RISC vs CISC, RISC-V
**Plain:** An extremely cheap little chip for basic control jobs.
**Simple:** The disposable pen of microcontrollers: it costs so little that you put one wherever a small job needs doing.

### SAMD21 (Arduino Zero chip)
**Meaning:** A 32-bit Arm Cortex-M0+ microcontroller from Microchip, used on the Arduino Zero and many small hobby boards. It runs at up to 48 MHz, has native USB and flexible serial blocks and uses 3.3 V logic.
**Usage:** "Careful, the SAMD21 pins aren't 5 V tolerant like your old Uno wiring assumes."
**Related:** ATmega328P, level shifter, CPU core
**Plain:** A more modern small chip than the classic Arduino's, faster and working at a lower voltage.
**Simple:** A newer phone charger standard: quicker and neater, but don't force the old higher-powered plug into it.

### i.MX RT (crossover MCU)
**Meaning:** NXP's line of high-performance Arm Cortex-M microcontrollers, called crossover because they approach application processor speed while keeping real-time behavior. Most rely on external flash, running code in place or copying it into fast on-chip RAM.
**Usage:** "Put the audio loop in internal RAM, running it from external flash on the i.MX RT is too slow."
**Related:** Rockchip and NXP i.MX processors, cache, internal vs external memory (PSRAM)
**Plain:** A very fast small chip that sits between simple controllers and full computer processors, usually storing its program in a separate memory chip.
**Simple:** A sports motorbike: nearly as quick as a car, still light and nimble, but luggage goes in an add-on box.

### Helium (MVE)
**Meaning:** Arm's M-Profile Vector Extension, marketed as Helium, which lets suitable Cortex-M cores process several data values with one instruction. It speeds up signal processing and machine learning when code or libraries are built to use it.
**Usage:** "Link the DSP library built for Helium, the plain C version ignores the vector unit."
**Related:** SIMD, NPU on microcontroller (Ethos-U), CPU core, CMSIS-DSP
**Plain:** Extra instructions that let a small chip do the same calculation on several numbers at once.
**Simple:** Stamping four envelopes with one press of a wide stamp instead of one at a time.

### NPU on microcontroller (Ethos-U)
**Meaning:** A small neural processing unit beside the microcontroller core that runs neural network operations much faster and with less energy. Arm's Ethos-U is one design, and unsupported operations fall back to the CPU.
**Usage:** "Two layers aren't supported by the Ethos-U compiler, so they run on the core and kill our speedup."
**Related:** edge AI (on-device inference), model quantization (int8 model), Helium (MVE), LiteRT for Microcontrollers (TensorFlow Lite Micro)
**Plain:** A helper unit in a chip made just for the math behind artificial intelligence. NPU means neural processing unit.
**Simple:** A dedicated dishwasher beside the sink: it handles the bulk quickly, while odd pans are still washed by hand.

### edge AI (on-device inference)
**Meaning:** Running a trained model on the device that collects the data, such as detecting a wake word or an unusual vibration, instead of sending raw data to a server. It ranges from camera boxes with a full processor down to TinyML on microcontrollers. It cuts delay, bandwidth and privacy exposure.
**Usage:** "Classify the sound on the sensor and send only the result, not the audio."
**Related:** model quantization (int8 model), NPU on microcontroller (Ethos-U), Edge Impulse, latency (sensor-to-cloud delay)
**Plain:** The device itself does the artificial intelligence work, without asking a computer on the internet.
**Simple:** A doorbell that recognizes a person itself, rather than mailing every picture to someone far away to ask.

### LiteRT for Microcontrollers (TensorFlow Lite Micro)
**Meaning:** Google's runtime for running small neural networks on microcontrollers and other devices with very little memory, formerly called TensorFlow Lite for Microcontrollers. It needs no operating system and uses a memory area, the tensor arena, that you size yourself.
**Usage:** "Allocation failed because the tensor arena is too small for the new model."
**Related:** model quantization (int8 model), edge AI (on-device inference), Edge Impulse
**Plain:** A small software engine that lets tiny chips use a trained artificial intelligence model.
**Simple:** A pocket music player for models: it doesn't compose songs, it only plays the file you load.

### Edge Impulse
**Meaning:** An online platform for building small machine learning models for devices: collect sensor data, label it, train, estimate memory use and speed and export a library or firmware for the target board.
**Usage:** "Record more samples of the fan noise in Edge Impulse and retrain."
**Related:** edge AI (on-device inference), model quantization (int8 model), LiteRT for Microcontrollers (TensorFlow Lite Micro)
**Plain:** A website that helps you teach a small device to recognize things like sounds, gestures or images.
**Simple:** A guided kit: you show examples of knocking and clapping, and get back a piece of code that tells them apart.

### model quantization (int8 model)
**Meaning:** Converting a model's weights and often activations from 32-bit floating point to 8-bit integers. It shrinks the model to roughly a quarter and speeds up inference on small chips, with some possible loss of accuracy that must be checked.
**Usage:** "The int8 model fits in flash, but test its accuracy with real sensor data."
**Related:** LiteRT for Microcontrollers (TensorFlow Lite Micro), NPU on microcontroller (Ethos-U), edge AI (on-device inference)
**Plain:** Storing a model's numbers more coarsely so it takes less space and runs faster on a small chip.
**Simple:** Writing prices rounded to whole coins makes the list shorter and sums quicker, and usually the choice stays the same.

### LUT and DSP slice (FPGA resources)
**Meaning:** Building blocks inside an FPGA. A LUT (lookup table) implements a small logic function by storing its outputs, and a DSP slice is a hardwired multiply and add unit. Synthesis reports show how many a design uses.
**Usage:** "The filter doesn't fit, we're out of DSP slices and the tool is building multipliers from LUTs."
**Related:** FPGA vs microcontroller, high-level synthesis (HLS), Vivado and Quartus, flip-flop
**Plain:** The small pieces an FPGA, a rewirable chip, is made of: some decide simple yes or no logic, others are ready-made calculators.
**Simple:** A box of construction bricks with a few ready-made motors: a design can run out of either.

### FPGA vs microcontroller
**Meaning:** A microcontroller is fixed hardware that runs a program step by step. An FPGA (field-programmable gate array) is configured into custom circuits that work in parallel with exact timing, at the price of harder design and usually more cost and power.
**Usage:** "Don't reach for an FPGA, a microcontroller with a timer and DMA can generate that signal."
**Related:** LUT and DSP slice (FPGA resources), Vivado and Quartus, ASIC (application-specific integrated circuit), high-level synthesis (HLS)
**Plain:** One chip follows a list of instructions. The other is rewired to become the machine you describe.
**Simple:** One chef working through a recipe, versus building a kitchen line where every station does its step at the same time.

### Vivado and Quartus
**Meaning:** The main FPGA design tools of two vendors: Vivado for AMD (formerly Xilinx) devices and Quartus for Altera devices. They handle synthesis, placement and routing, timing analysis and programming the chip.
**Usage:** "Vivado says timing failed, so the bitstream may work on your desk and not in the field."
**Related:** constraints file (XDC, PCF), Yosys and nextpnr (open FPGA toolchain), LUT and DSP slice (FPGA resources)
**Plain:** The programs that turn a hardware description into the settings loaded onto an FPGA, a rewirable chip.
**Simple:** An architect's software that takes your room plan, places everything on the plot and checks that it all fits.

### Yosys and nextpnr (open FPGA toolchain)
**Meaning:** Free, open-source tools for FPGA design. Yosys synthesizes the hardware description into logic cells and nextpnr places and routes them, for supported families such as Lattice iCE40 and ECP5.
**Usage:** "The whole iCE40 build runs in CI with Yosys and nextpnr, no license server needed."
**Related:** Vivado and Quartus, constraints file (XDC, PCF), LUT and DSP slice (FPGA resources)
**Plain:** A free set of tools for turning your chip design into something certain rewirable chips can load.
**Simple:** A community workshop with free tools: it handles only some materials, but you can see how everything works.

### constraints file (XDC, PCF)
**Meaning:** A file telling FPGA tools which design signals connect to which physical pins, their voltage standards and the clock timing that must be met. Vivado uses XDC, and PCF is used for iCE40 pin assignments.
**Usage:** "The LED stays dark because the constraints file still has the pin numbers of the old board."
**Related:** Vivado and Quartus, Yosys and nextpnr (open FPGA toolchain), board support package (BSP)
**Plain:** A list that says which connection of your design goes to which leg of the chip, and how fast things must be.
**Simple:** The seating plan for a wedding: the guests exist either way, but someone must say who sits where.

### waveform viewer (GTKWave)
**Meaning:** A program that displays signals from a hardware simulation as traces over time, so you can see when each changes. GTKWave is a free one that reads formats such as VCD.
**Usage:** "Open the dump in GTKWave and check whether valid rises before ready."
**Related:** testbench, Yosys and nextpnr (open FPGA toolchain), logic analyzer, VCD
**Plain:** A viewer that draws how each signal in a simulated circuit switches on and off over time.
**Simple:** A sleep tracker graph for wires: you scroll back and see exactly when something woke up.

### high-level synthesis (HLS)
**Meaning:** Generating hardware logic for an FPGA or ASIC from C, C++ or similar code. It speeds up algorithm-heavy designs, but good results still need hardware thinking about parallelism, memory access and timing, often guided by pragmas.
**Usage:** "Without the pipeline pragma the HLS block processes one sample every twenty cycles."
**Related:** FPGA vs microcontroller, LUT and DSP slice (FPGA resources), ASIC (application-specific integrated circuit)
**Plain:** Writing something that looks like a normal program and having a tool turn it into a circuit.
**Simple:** Describing the furniture you want and letting software draw the parts, though you still need to know what wood can do.

### ASIC (application-specific integrated circuit)
**Meaning:** A chip designed for one product or purpose. It can be cheaper per unit, smaller and more efficient than an FPGA or general chip, but design and manufacturing setup cost a lot, and mistakes in silicon are expensive to fix.
**Usage:** "An ASIC only pays off at our volume if the design is frozen."
**Related:** FPGA vs microcontroller, system on chip (SoC), chiplet, high-level synthesis (HLS)
**Plain:** A chip custom-made to do one job, worthwhile mainly when very many are needed.
**Simple:** A mold for injection plastic costs a fortune, then each part costs pennies. A 3D print is the opposite.

### chiplet
**Meaning:** A small die that provides part of a system, such as compute or input and output, and is combined with other dies in one package. This allows mixing manufacturing processes and reusing blocks, and can improve yield over one huge die.
**Usage:** "The vendor reuses the same I/O chiplet across the whole product line."
**Related:** system on chip (SoC), ASIC (application-specific integrated circuit), package, die
**Plain:** A small piece of chip that is joined with others to behave like one larger chip.
**Simple:** A sectional sofa: separate modules, each made on its own, pushed together into one piece of furniture.

### GPU in an SoC (embedded graphics)
**Meaning:** A graphics processor built into a system on chip that draws user interfaces and composes layers, often alongside separate video decode blocks. It shares memory with the CPU, and on Linux its features depend heavily on driver support.
**Usage:** "The UI stutters because it's rendering in software, the GPU driver never loaded."
**Related:** framebuffer and DRM/KMS (embedded display), Qt for embedded (EGLFS), system on chip (SoC)
**Plain:** The part of a device's main chip that draws pictures on the screen. GPU means graphics processing unit.
**Simple:** A sign painter working next to the manager: pictures get done quickly while the manager handles everything else.

### heterogeneous multicore (Cortex-A plus Cortex-M)
**Meaning:** A chip combining different kinds of cores, typically Cortex-A cores running Linux and a Cortex-M core running an RTOS or bare-metal code. The small core handles time-critical or low-power work independently of Linux.
**Usage:** "Motor control stays on the M core, so a Linux update can't disturb the timing."
**Related:** mailbox between cores (RPMsg, IPC), real-time Linux (PREEMPT_RT), dual-core microcontroller (ESP32 cores)
**Plain:** One chip with two different kinds of processor: a strong one for the big jobs and a small one for things that must happen on time.
**Simple:** A professor writing reports and a night guard on rounds share a building, each doing what they are good at.

### mailbox between cores (RPMsg, IPC)
**Meaning:** Hardware and software for passing messages between processors on one chip. A mailbox register signals the other core, data sits in shared memory, and protocols such as RPMsg provide channels on top for inter-processor communication (IPC).
**Usage:** "Linux sends the setpoint over RPMsg and the M4 replies with measurements."
**Related:** heterogeneous multicore (Cortex-A plus Cortex-M), shared memory, mailbox (single-item queue), dual-core microcontroller (ESP32 cores)
**Plain:** The way two processors inside one chip leave messages for each other and say "you've got mail".
**Simple:** Two flatmates on different shifts leave notes in a shared drawer and flip a little flag so the other looks.
