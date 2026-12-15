# MCU & SoC

### MCU (microcontroller unit)
**Meaning:** A chip integrating a CPU core, flash, RAM, timers and peripheral interfaces intended to run control firmware directly. It normally boots without external DRAM or a full OS.
**Usage:** "An MCU is enough for the node; adding a Linux SoC would raise boot time and power for no benefit."
**Related:** SoC, bare metal, peripheral

### SoC (system on chip)
**Meaning:** An integration of processors and substantial subsystems such as memory controllers, multimedia or radio into one package. The term covers both MCU-class and application-class parts.
**Usage:** "The SoC has an application cluster and a separate real-time core, so firmware ownership must be split."
**Related:** MCU, application processor, heterogeneous multicore

### Application processor
**Meaning:** A processor class aimed at rich operating systems, typically with MMU, caches and external memory support. Determinism and standby behavior differ from small MCUs.
**Usage:** "Move networking to the application processor but keep motor commutation on the MCU."
**Related:** Cortex-A, MMU, MPU vs MCU

### Cortex-M
**Meaning:** ARM's microcontroller-oriented core family optimized for embedded control and interrupt response. Implementations vary widely in privileges, DSP, floating point and security features.
**Usage:** "The Cortex-M starts quickly and services the control ISR without an MMU or external RAM."
**Related:** Cortex-A, Cortex-R, Thumb

### Cortex-A
**Meaning:** ARM's application-core family designed for feature-rich operating systems and virtual memory. Boot chains and cache management are usually more elaborate than on microcontroller cores.
**Usage:** "Linux runs on the Cortex-A cluster while the Cortex-M handles sensor deadlines."
**Related:** MMU, TrustZone, application processor

### Cortex-R
**Meaning:** ARM's real-time core family for deterministic and often safety-oriented processing, with tighter control over memory behavior than application cores. It targets control rather than rich app workloads.
**Usage:** "The safety island uses a Cortex-R so worst-case response is easier to argue."
**Related:** lockstep, real time, Cortex-M

### Thumb / Thumb-2 instruction set
**Meaning:** Compact ARM instruction encodings commonly used by microcontroller cores, mixing narrow and wider instructions for code density. Assembly and exception frames must match the architecture.
**Usage:** "The hardfault handler used the wrong return encoding for the Thumb state."
**Related:** Cortex-M, instruction set, exception return

### MMU (memory management unit)
**Meaning:** Hardware translating virtual addresses and enforcing page permissions for rich operating systems. It supports process isolation but adds page-table and TLB concerns.
**Usage:** "The driver mapped device memory cacheable through the MMU and hid peripheral updates."
**Related:** MPU, virtual memory, cache

### MPU (memory protection unit)
**Meaning:** Region-based access control used where full virtual memory is unnecessary or too costly. It can isolate tasks without address translation.
**Usage:** "Use the MPU to make the network task's stack inaccessible to the parser task."
**Related:** MMU, privilege, memory region

### Privilege levels (thread/handler mode)
**Meaning:** Execution modes controlling access to privileged instructions, registers and memory regions. Fault escalation behavior changes with the selected mode.
**Usage:** "Unprivileged thread mode cannot change the interrupt mask used by the kernel."
**Related:** MPU, system call, handler mode

### Exception model (faults and system calls)
**Meaning:** Architecture-defined entries for reset, faults, interrupts and supervisor calls, with stacked state and special return behavior. Handlers must preserve the state's intended meaning.
**Usage:** "The system call runs in exception context, so treat it differently from a normal task function."
**Related:** ISR, vector table, privilege levels

### HardFault
**Meaning:** A severe fault exception reached directly or through escalation of more specific faults. Register state and fault-status bits are needed to identify the actual cause.
**Usage:** "The HardFault is only the symptom; decode the bus fault status and stacked PC."
**Related:** fault escalation, MemManage, UsageFault

### MemManage fault
**Meaning:** A memory-protection exception indicating access denied by configured region rules. It points to bad pointers or an incorrect protection layout.
**Usage:** "The MemManage fault fired because the task buffer crossed into a privileged region."
**Related:** MPU, HardFault, access permission

### BusFault
**Meaning:** An exception for failed memory transactions such as invalid or aborting peripheral and memory accesses. Precise versus imprecise reporting affects where the debugger points.
**Usage:** "The imprecise BusFault appears after the bad write, so the stacked PC is not the instruction at fault."
**Related:** HardFault, imprecise fault, memory map

### UsageFault
**Meaning:** An instruction-usage exception for conditions such as undefined instructions or unaligned accesses where configured. Compiler and ABI mismatches often surface here.
**Usage:** "The UsageFault came from executing data after the function pointer lost its Thumb bit."
**Related:** HardFault, Thumb, alignment

### RISC-V
**Meaning:** An open instruction-set architecture with modular base sets and extensions, implemented by many vendors. ISA openness does not standardize a vendor's peripherals or boot process.
**Usage:** "The core is RISC-V, but the interrupt controller and flash map are still vendor-specific."
**Related:** ISA extension, hart, open hardware

### Hart (hardware thread)
**Meaning:** A RISC-V hardware execution context, distinct from an operating-system thread or process. Multi-hart startup and synchronization must be handled by firmware.
**Usage:** "Only one hart runs the boot loader before releasing the others from their wait loop."
**Related:** RISC-V, SMP, boot

### ISA extension
**Meaning:** An optional instruction-set feature set beyond the required base, such as multiplication, atomics or vector work. Binary compatibility depends on actual implemented extensions.
**Usage:** "The compiler emitted compressed instructions the chosen core does not implement."
**Related:** RISC-V, toolchain target, instruction set

### DSP (digital signal processor)
**Meaning:** A processor or core optimized for repeated arithmetic on samples, with addressing, multiply-accumulate and loop features to match. Raw clock speed alone does not indicate signal-processing throughput.
**Usage:** "Keep the filter on the DSP; the control core wastes cycles emulating its saturation arithmetic."
**Related:** MAC, SIMD, fixed point

### MAC (multiply-accumulate)
**Meaning:** The fundamental multiply-and-add operation used in filtering and transforms, often supported with dedicated data paths and saturation. Throughput depends on operand delivery as well as arithmetic units.
**Usage:** "The kernel is memory-bound, so the extra MAC units will not double performance."
**Related:** DSP, circular buffer, SIMD

### SIMD (single instruction multiple data)
**Meaning:** Parallel processing of several lanes with one instruction, useful for media and signal kernels. Lane width, alignment and packing determine actual gains.
**Usage:** "The SIMD version needs aligned vectors and a tail loop for odd sample counts."
**Related:** DSP, NEON, vector extension

### NEON
**Meaning:** ARM's SIMD and floating-point architecture extension used in many application cores. Code must match the exact architecture options available on the target.
**Usage:** "The NEON optimization helped the application core but is irrelevant to the MCU partition."
**Related:** SIMD, Cortex-A, DSP

### Fixed point (Q format)
**Meaning:** Integer arithmetic representing fractional values with an implied binary point and explicit scaling. Overflow, saturation and rounding are part of algorithm design.
**Usage:** "The Q15 coefficient overflowed during accumulation even though each sample looked small."
**Related:** DSP, saturation, floating point

### FPU (floating-point unit)
**Meaning:** Hardware accelerating floating-point operations and adding registers whose state may require context saving in tasks and ISRs. Lazy state saving can expose subtle corruption bugs.
**Usage:** "The ISR used floating point without preserving FPU context and corrupted the control task."
**Related:** context switch, DSP, lazy stacking

### FPGA (field-programmable gate array)
**Meaning:** Reconfigurable logic fabric configured by a bitstream to implement custom pipelines, interfaces or accelerators. It is programmed hardware structure, not a sequential firmware image in the usual sense.
**Usage:** "Move the timestamping into the FPGA so packet jitter does not depend on software scheduling."
**Related:** bitstream, HDL, soft core

### HDL (hardware description language)
**Meaning:** Languages describing hardware structure and concurrency, where assignments represent signals and state rather than ordinary sequential program steps. Synthesizability is a separate constraint from simulation success.
**Usage:** "The HDL simulates correctly but synthesizes a latch because a branch leaves a signal unassigned."
**Related:** FPGA, RTL, synthesis

### RTL (register-transfer level)
**Meaning:** A hardware description style expressing state registers and combinational transfers between them. Timing closure and reset behavior must be considered alongside functional code.
**Usage:** "The RTL reset initializes the control state but leaves the datapath registers unknown."
**Related:** HDL, synthesis, FPGA

### Bitstream (FPGA configuration)
**Meaning:** The configuration data loaded into programmable logic to define its operation. Version compatibility with the hardware design and software-visible registers is essential.
**Usage:** "The new bitstream moved a register, so the old driver toggles the wrong logic."
**Related:** FPGA, configuration memory, partial reconfiguration

### Soft core
**Meaning:** A processor implemented within FPGA fabric rather than fixed silicon. Its peripherals, debug and clocking follow the FPGA design.
**Usage:** "The soft core has no flash of its own; the boot image comes from the configuration support logic."
**Related:** FPGA, bitstream, SoC

### Crossbar / interconnect
**Meaning:** On-chip routing connecting masters to memories and peripherals, with arbitration and possible security checks. Contention and address attributes can affect real-time behavior.
**Usage:** "The DMA and core fight on the same interconnect path, stretching the ISR's worst-case time."
**Related:** bus matrix, DMA, QoS

### Cache (I-cache/D-cache)
**Meaning:** Fast local storage of instructions or data that reduces average latency but complicates device memory and DMA coherence. Cache maintenance operations have correctness consequences.
**Usage:** "Clean the D-cache before starting DMA or the peripheral may transmit stale payload bytes."
**Related:** cache coherence, DMA, write buffer

### Cache coherence
**Meaning:** Ensuring CPU and other bus masters observe consistent copies of shared memory. Hardware coherence does not eliminate every buffer ownership and maintenance rule.
**Usage:** "The received descriptor is coherent, but the payload buffer still needs the documented ownership handling."
**Related:** cache, DMA, memory barrier

### Write buffer / imprecise fault
**Meaning:** Delayed completion of stores can report a bus error after the processor has advanced beyond the faulting instruction. This makes postmortem addresses approximate.
**Usage:** "Disable the imprecise-fault hiding only for bring-up; it changes the timing we are debugging."
**Related:** BusFault, memory barrier, cache

### TCM (tightly coupled memory)
**Meaning:** Low-latency local memory closely attached to a core, useful for deterministic code and data placement. It is distinct from cache and generally explicitly addressed.
**Usage:** "Place the motor ISR in TCM so flash wait states do not stretch its response."
**Related:** deterministic latency, cache, linker script

### Lockstep cores
**Meaning:** Duplicated processing compared cycle by cycle or checkpoint by checkpoint to detect computation faults. Divergence handling is part of the safety design.
**Usage:** "The lockstep comparator catches core faults, not a defect shared by both copies of the firmware."
**Related:** safety island, ECC, fault detection

### Secure enclave
**Meaning:** A separated processing and storage environment with restricted access from the main system, used for keys and sensitive operations. Its interface and lifecycle are as important as its isolation claims.
**Usage:** "Keep the private key in the secure enclave and expose signing, not key export."
**Related:** TPM, TrustZone, key storage

### TPM (trusted platform module)
**Meaning:** A standardized security component providing protected keys, cryptographic operations and measurements. It supports identity and attestation without making the whole host trustworthy by itself.
**Usage:** "Seal the disk key to the TPM measurements so a changed boot chain blocks decryption."
**Related:** PCR, attestation, secure enclave

### HSM (hardware security module)
**Meaning:** Tamper-resistant hardware for key custody and cryptographic operations, often with operational controls beyond a simple accelerator. Device and backend HSM use cases share concepts but differ in scale.
**Usage:** "Provision the device key from the HSM rather than exporting it into build artifacts."
**Related:** secure enclave, key ceremony, crypto accelerator

### TrustZone
**Meaning:** ARM technology partitioning execution and resources between secure and non-secure worlds. Secure software must validate every pointer and service crossing that boundary.
**Usage:** "The non-secure caller passed a secure-only pointer range that the driver forgot to reject."
**Related:** secure world, secure enclave, TEE

### Secure world / normal world
**Meaning:** Execution domains with different resource access under a security partitioning mechanism. Compromise of the normal world should not imply compromise of the secure services.
**Usage:** "Move certificate parsing out of the secure world to reduce its attack surface."
**Related:** TrustZone, TEE, privilege

### TEE (trusted execution environment)
**Meaning:** An isolated environment for sensitive code and data, typically exposing narrow services to a larger operating system. Isolation does not remove parsing or update risks.
**Usage:** "The TEE keeps key material isolated, but its command handler still needs bounds checks."
**Related:** TrustZone, secure enclave, trusted application

### eFuse
**Meaning:** One-time-programmable on-chip bits used for identity, configuration, keys and security lifecycle state. Programming mistakes can permanently alter debug or boot options.
**Usage:** "Burn the debug-lock eFuse only after confirming recovery and update access."
**Related:** OTP, secure lifecycle, key storage

### OTP (one-time programmable memory)
**Meaning:** Storage writable only once or monotonically, suited to immutable identity and monotonic security state. It cannot provide arbitrary rewrite semantics.
**Usage:** "Store the device identity in OTP, not in a flash sector the update process can erase."
**Related:** eFuse, anti-rollback, provisioning

### Boot ROM
**Meaning:** Immutable mask-programmed startup code that establishes initial boot and recovery behavior before writable firmware runs. Its trust and limitations shape the rest of the design.
**Usage:** "The boot ROM accepts recovery only on the signed-image path, so the flash layout cannot change casually."
**Related:** root of trust, bootloader, ROM code

### ROM bootloader recovery mode
**Meaning:** A fixed boot path used to load or recover firmware when normal images are absent or invalid. Pin state or download protocols often select it.
**Usage:** "Force the ROM recovery mode with the strap pins and reload a signed image."
**Related:** boot ROM, bootstrap pins, recovery

### Bootstrap pins (strap pins)
**Meaning:** Pins sampled at reset to select boot source or hardware configuration. Later firmware use of the same pins must not disturb their reset-state function.
**Usage:** "The added pull-up changed the strap level and made the board boot from the wrong device."
**Related:** boot ROM, reset sampling, pull-up

### Silicon revision (stepping)
**Meaning:** A specific manufactured revision of a chip with its own errata and sometimes different behavior. Firmware assumptions valid on one stepping may fail on the next.
**Usage:** "The workaround applies only to the older silicon revision, so detect it before touching the register."
**Related:** errata, datasheet, revision ID

### Errata
**Meaning:** Vendor-documented silicon defects and required workarounds, distinct from application bugs or vague board behavior. Production firmware must handle affected revisions.
**Usage:** "The random DMA stall is in the errata; stop rewriting the driver and apply the workaround."
**Related:** silicon revision, datasheet, workaround

### Datasheet / reference manual
**Meaning:** The datasheet defines device characteristics and limits, while a reference manual describes architecture and peripheral operation. Neither replaces board design or errata review.
**Usage:** "The register description is in the reference manual; the electrical limit is in the datasheet."
**Related:** errata, absolute maximum ratings, peripheral register

### PVT (process, voltage, temperature)
**Meaning:** The operating envelope variation caused by manufacturing process, supply and temperature. Marginal timing or analog behavior often appears only at its corners.
**Usage:** "The board passes at room temperature but fails the PVT corner at low supply and high heat."
**Related:** derating, timing margin, reliability testing

### Power rail sequencing
**Meaning:** Ordered and timed activation of supply domains required for safe and correct startup. Violations can cause latch-up, back-powering or boot failures.
**Usage:** "The I/O rail comes up before the core rail and back-powers the chip through the debug lines."
**Related:** power-on reset, back-powering, brownout

### POR/BOR (power-on/brown-out reset)
**Meaning:** Supervisory reset behavior for initial power and supply drops. Threshold and hysteresis choices affect startup and recovery stability.
**Usage:** "Configure the brown-out threshold above the flash programming minimum or updates may corrupt sectors."
**Related:** reset cause, brownout, power sequencing
