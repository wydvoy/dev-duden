# CPU and Platform Internals

Processor and platform mechanisms that kernels, drivers and hypervisors work with directly.

### MSR (model-specific register, RDMSR, WRMSR)
**Meaning:** A numbered x86 CPU register read with RDMSR and written with WRMSR, both kernel-only instructions. MSRs control features such as syscall entry points, power limits and performance counters, and accessing one the CPU lacks raises a general protection fault.
**Usage:** "Check that the CPU supports the feature before you read that MSR, otherwise the driver faults on older machines."
**Related:** CPUID, general protection fault, kernel mode, swapgs
**Plain:** A hidden settings slot inside the processor that only the core of the operating system may read or change.
**Simple:** The service menu on a TV that only the technician's remote can open.

### control registers (CR0, CR3, CR4)
**Meaning:** Privileged x86 registers that switch basic CPU behaviour. CR0 turns on protected mode and paging, CR3 holds the physical address of the top-level page table, and CR4 enables extensions such as SMEP and SMAP.
**Usage:** "The crash dump shows CR3 pointing at another process, so this address was looked up in the wrong address space."
**Related:** page table walk, SMEP / SMAP, MSR, Page Table
**Plain:** A few special processor switches that decide how memory and protection work. Only the operating system's core may change them.
**Simple:** The master switches in a theatre's control booth: flip one and the whole stage works differently.

### page table walk (page walk, PML4, multi-level paging)
**Meaning:** The lookup in which the CPU follows several levels of page tables to translate a virtual address into a physical one. On x86-64 with four levels it goes PML4, PDPT, page directory, page table. It happens on a TLB miss, so poor memory locality makes it costly.
**Usage:** "Half the cycles go into page walks, so let's try huge pages for that buffer."
**Related:** TLB, Page Table, control registers
**Plain:** The processor looks through several nested lists to find where a piece of memory really is.
**Simple:** Finding a flat by going street, building, floor, then door.

### canonical address (non-canonical address)
**Meaning:** A 64-bit x86 address whose unused upper bits all copy the highest implemented bit. Using a non-canonical address raises a general protection fault instead of a page fault, which in a crash often points to a corrupted pointer.
**Usage:** "That pointer isn't even canonical, so something overwrote it with data."
**Related:** general protection fault, virtual address
**Plain:** A memory address written in the one form the processor accepts. Any other form causes an error at once.
**Simple:** A postcode with letters where digits belong is rejected before anyone looks for the street.

### TLB shootdown
**Meaning:** Making other CPU cores drop outdated address translations after a page mapping changes, usually by sending them an interrupt and waiting for replies. Frequent unmapping on machines with many cores can make it a serious slowdown.
**Usage:** "The profile is full of TLB shootdowns because every worker thread keeps calling munmap."
**Related:** TLB, Interprocessor IPI, page table walk, Cache Coherency
**Plain:** When a memory map changes, every processor core is told to forget its old copy, and the sender waits until they have.
**Simple:** Phoning every courier to cross out an old address, and waiting until each one confirms.

### GDT and TSS (Global Descriptor Table, Task State Segment)
**Meaning:** Two x86 structures the kernel sets up for each CPU. The GDT describes memory segments and privilege levels, and the TSS holds the stack pointers the CPU loads when it enters the kernel. In 64-bit mode segmentation is mostly unused, but both are still required.
**Usage:** "The hobby kernel reboots on the first interrupt because the TSS has no valid kernel stack."
**Related:** IDT, interrupt stack table, kernel stack, triple fault
**Plain:** Two small tables that tell the processor which code has which rights and which work area to use when it switches to the operating system.
**Simple:** A door list at a venue: who may go backstage, and which dressing room is theirs.

### interrupt stack table (IST)
**Meaning:** An x86-64 feature that lets chosen interrupts and exceptions always switch to a known good stack. Kernels use it for double faults, NMIs and machine checks, so they can be handled even if the current stack is broken.
**Usage:** "Give the double fault handler its own IST stack, or a stack overflow will just reset the machine."
**Related:** double fault, GDT and TSS, NMI, kernel stack
**Plain:** Reserved spare work space for the most serious processor errors, in case the normal space is damaged.
**Simple:** An emergency exit with its own staircase, usable even when the main stairs are on fire.

### swapgs
**Meaning:** An x86-64 instruction that exchanges the user and kernel base of the GS segment register. Kernels run it on entry and exit to reach their per-CPU data, and doing it once too often or too rarely leads to corrupted state or a security hole.
**Usage:** "The entry path skipped swapgs when the interrupt came from kernel mode, which is correct."
**Related:** Per-CPU Variable, MSR, Syscall, segment registers in x64
**Plain:** A processor command that swaps in the operating system's own data pointer when it takes over, and swaps it back afterwards.
**Simple:** Changing the name plate on a shared desk every time the shift changes.

### NMI (non-maskable interrupt)
**Meaning:** An interrupt that normal interrupt disabling cannot block. It is used for hardware errors, hang detection and profiling. Its handler can interrupt almost any code, so it must not take ordinary locks.
**Usage:** "The watchdog uses an NMI, so it can still report a CPU that is stuck with interrupts off."
**Related:** Hard Lockup, Watchdog Timer, interrupt stack table, IRQ
**Plain:** An alarm signal the processor cannot ignore, even when it has muted all the others.
**Simple:** A fire alarm that still rings when every phone in the office is on silent.

### APIC (Advanced Programmable Interrupt Controller, local APIC, I/O APIC)
**Meaning:** The x86 interrupt controller system. Each CPU core has a local APIC with its own timer that also sends interrupts between cores, while I/O APICs route interrupt lines from devices to a chosen core.
**Usage:** "The local APIC timer drives the scheduler tick on every core."
**Related:** Interrupt Controller, MSI, Interprocessor IPI, interrupt affinity
**Plain:** The part of a PC that collects signals from devices and passes each one to the right processor core.
**Simple:** A switchboard operator who puts every incoming call through to the right desk.

### GIC (Generic Interrupt Controller)
**Meaning:** Arm's standard interrupt controller design. It ranks interrupts by priority and delivers them to CPU cores, and groups them into software-generated, per-core private and shared device interrupts, with message-based ones in newer versions.
**Usage:** "The device tree lists that line as an SPI, so remember the GIC numbers those from 32."
**Related:** APIC, Interrupt Controller, device tree, IRQ
**Plain:** The part of an Arm chip that sorts signals from devices by urgency and hands them to a processor core.
**Simple:** A triage nurse who decides which patient sees which doctor first.

### SMMU (System Memory Management Unit)
**Meaning:** Arm's name for an IOMMU: hardware that translates and checks the memory addresses devices use for DMA. It confines each device to its allowed buffers, and an access outside them is reported as a context or translation fault.
**Usage:** "The SMMU fault means the camera is writing past the buffer we mapped for it."
**Related:** IOMMU, DMA Remapping, DMA Address
**Plain:** A guard in Arm chips that makes sure each device touches only the memory it was given.
**Simple:** A hotel key card that opens your own room and nothing else.

### exception levels (EL0, EL1, EL2, EL3)
**Meaning:** The privilege levels of 64-bit Arm CPUs. Applications run at EL0, the operating system kernel at EL1, a hypervisor at EL2 and secure firmware at EL3. Code moves up through exceptions and system calls, and returns with ERET.
**Usage:** "The bootloader hands over at EL2, but our small kernel is written for EL1, so drop down one level first."
**Related:** kernel mode, Hypercall
**Plain:** Four levels of permission in Arm chips, from ordinary apps up to the most trusted firmware.
**Simple:** Visitor, staff, manager and security badges, each one opening more doors.

### machine check exception (MCE)
**Meaning:** An x86 exception raised when the CPU detects a hardware error, such as an uncorrectable memory or cache fault. Corrected errors are only logged, while uncorrected ones often end in a kernel panic or a WHEA bugcheck.
**Usage:** "The log shows machine checks from the same memory bank, so swap that DIMM before you debug the driver."
**Related:** WHEA, NMI, Kernel Panic, Bugcheck 0x124
**Plain:** The processor reports that the hardware itself, not the software, has made an error.
**Simple:** A car's warning light for the engine itself, not for your driving.

### general protection fault (#GP, GPF)
**Meaning:** An x86 exception for a broken protection rule, such as running a privileged instruction in user mode, using a non-canonical address or writing an invalid MSR value. In user programs it appears as an access violation or segmentation fault.
**Usage:** "It's a general protection fault, not a page fault, so look at the pointer value first."
**Related:** canonical address, page fault, MSR, triple fault
**Plain:** The processor stops a program because it did something it was not allowed to do.
**Simple:** A referee stopping play because someone broke a rule, not because the ball got lost.

### triple fault
**Meaning:** What happens when an x86 CPU fails to deliver even the double fault exception. The processor shuts down and the platform usually resets at once, leaving no crash dump. It is a classic problem in early boot code.
**Usage:** "The kernel triple faults right after paging is enabled, so run it in QEMU with interrupt logging on."
**Related:** double fault, interrupt stack table, IDT, GDT and TSS
**Plain:** An error happens, handling it fails, and handling that failure fails as well. The computer simply restarts.
**Simple:** The smoke alarm fails, the backup alarm fails, so the building cuts all power.

### FRED (Flexible Return and Event Delivery)
**Meaning:** A newer x86 mechanism that replaces interrupt delivery through the IDT and the old return instructions with one simpler, faster entry and exit path between user and kernel mode. Linux gained support in 6.9 and enables it by default from 7.1 on CPUs that have it.
**Usage:** "On the new machines entry goes through FRED, so the test that inspects the IDT needs an update."
**Related:** IDT, swapgs, Syscall, interrupt stack table
**Plain:** A redesigned and quicker way for newer processors to switch between programs and the operating system.
**Simple:** Replacing a winding old staircase between two floors with a straight one.

### SMM (System Management Mode, SMI)
**Meaning:** A hidden x86 CPU mode in which firmware runs code from protected memory after a system management interrupt. The operating system cannot see or block it, so long SMM handlers show up as unexplained pauses.
**Usage:** "The latency spikes come from SMIs, so no change in our driver will remove them."
**Related:** BIOS, UEFI, Interrupt latency, kernel mode
**Plain:** A secret mode where the computer's built-in firmware briefly takes over without telling the operating system.
**Simple:** A stagehand who freezes the play, moves a prop, and nobody on stage remembers it.

### VMCS and VMCB (virtual machine control structure)
**Meaning:** The memory structure that describes one virtual CPU to the hardware: guest state, host state and which events cause a VM exit. Intel calls it VMCS and AMD calls it VMCB. Hypervisor bugs are often a wrong field in it.
**Usage:** "The guest exits on every CR3 write because that bit is still set in the VMCS."
**Related:** VM exit, hardware-assisted virtualization, SLAT, Hypercall
**Plain:** A form that tells the processor how to run a virtual computer and when to hand control back.
**Simple:** A babysitter's note: what the child may do alone, and when to call the parents.

### VM exit (VMEXIT, VM entry)
**Meaning:** The switch from a running guest back to the hypervisor, caused by events such as certain instructions, interrupts or memory faults. A VM entry resumes the guest. Each exit costs many cycles, so hypervisors try to avoid them.
**Usage:** "We cut the VM exits per packet from four to one by batching the doorbell writes."
**Related:** VMCS and VMCB, Hypercall, Virtio, SLAT
**Plain:** A virtual computer pauses so that the software managing it can deal with something.
**Simple:** A trainee driver pulling over each time the instructor has to do something.

### option ROM (expansion ROM)
**Meaning:** Firmware stored on an add-in card that the system firmware runs at boot, for example to show a picture through a graphics card or boot from a network card. With Secure Boot on, UEFI option ROMs must be signed by a trusted key.
**Usage:** "No image before Windows loads, so check whether the card's option ROM is rejected by Secure Boot."
**Related:** UEFI, Secure Boot, BAR, PCI Express
**Plain:** A small program on a plug-in card that lets the computer use the card before the operating system starts.
**Simple:** A rental tool with a quick-start card taped to it, so you can use it before the full manual arrives.

### CPUID
**Meaning:** An x86 instruction that returns the processor's vendor, model and supported features. Kernels and drivers check it before using optional instructions or registers, and a hypervisor can intercept it to decide what a guest believes the CPU can do.
**Usage:** "Check the CPUID feature bit first, otherwise that instruction faults on older machines."
**Related:** model-specific register, x86-64, hypervisor (Type 1, Type 2)
**Plain:** A way for software to ask the processor what it is and what it can do, before relying on a feature.
**Simple:** Asking a rental car whether it has cruise control before you plan your trip around it.

### SLAT (EPT, NPT, nested paging)
**Meaning:** Hardware support for a second level of address translation, from guest physical to real physical memory, managed by the hypervisor. Intel calls it EPT and AMD NPT. Security features also use it to set memory permissions that a compromised guest kernel cannot change.
**Usage:** "With EPT the hypervisor can mark that page non-writable, even if our kernel thinks otherwise."
**Related:** hypervisor (Type 1, Type 2), page table entry (PTE), IOMMU
**Plain:** The processor translates a virtual machine's memory addresses twice, so each virtual machine only reaches the real memory given to it.
**Simple:** A hotel guest says room 5, and the front desk secretly maps that to the real room 312.

### hypervisor (Type 1, Type 2)
**Meaning:** Software that runs virtual machines and controls their access to processor, memory and devices. Type 1 runs directly on the hardware, Type 2 runs on top of a host system. For a driver developer it decides which hardware the kernel really sees and can run above it.
**Usage:** "The machine has Hyper-V on, so even the host kernel is running on top of a hypervisor."
**Related:** KVM (Kernel-based Virtual Machine), Hyper-V, Intel VT-x and AMD-V, hypercall
**Plain:** A layer of software that lets one computer act as several, and keeps those pretend computers apart.
**Simple:** A building manager who splits one house into flats and controls each tenant's access to water and power.

### hypercall
**Meaning:** A deliberate call from a guest kernel or driver into the hypervisor to request a service, such as flushing translations or signaling a virtual device. It plays the role a system call plays between program and kernel, one level further down.
**Usage:** "Batch those notifications, every hypercall is an exit and they add up."
**Related:** hypervisor (Type 1, Type 2), paravirtualized driver (virtio), SYSCALL and SYSRET
**Plain:** The way the system inside a virtual machine asks the software running that machine to do something for it.
**Simple:** A tenant ringing the building manager because only the manager may open the fuse box.

### Hyper-V
**Meaning:** Microsoft's hypervisor. Besides running virtual machines, it underpins Windows features such as virtualization-based security and memory integrity, so drivers often run on top of it even on ordinary PCs and must follow the stricter rules those features enforce.
**Usage:** "The driver loads on my old box but is blocked on the new laptop, where memory integrity runs on Hyper-V."
**Related:** virtualization-based security (VBS), HVCI, hypervisor (Type 1, Type 2)
**Plain:** Microsoft's software for running virtual computers. Windows also uses it behind the scenes to protect itself.
**Simple:** A vault room built under a shop: the shop runs as usual, but the keys sit where a burglar upstairs cannot reach.

### KVM (Kernel-based Virtual Machine)
**Meaning:** A part of the Linux kernel that uses the processor's virtualization features to run guests, turning the host kernel into a hypervisor. A user space program such as QEMU drives it through /dev/kvm and emulates most of the devices.
**Usage:** "Test the module in a KVM guest first, so a panic only kills the virtual machine."
**Related:** Intel VT-x and AMD-V, paravirtualized driver (virtio), hypervisor (Type 1, Type 2)
**Plain:** The feature of Linux that lets it run other computers inside itself at nearly full speed.
**Simple:** A theater that already has stage and lights, so it can host a second show inside without building anything new.

### Intel VT-x and AMD-V
**Meaning:** Processor extensions that let a hypervisor run guest code directly on the CPU and regain control on sensitive events. They must usually be enabled in firmware settings. Only one piece of software controls them at a time, which is why hypervisors can conflict.
**Usage:** "If KVM refuses to load, check that VT-x is enabled in the firmware setup."
**Related:** hypervisor (Type 1, Type 2), SLAT (EPT, NPT, nested paging), KVM (Kernel-based Virtual Machine)
**Plain:** Features built into Intel and AMD processors that make virtual computers run fast and safely.
**Simple:** A driving school car with a second brake pedal: the learner drives, and the teacher can take over whenever needed.

### paravirtualized driver (virtio)
**Meaning:** A driver in a guest system that knows it runs on virtual hardware and exchanges data with the host through shared queues instead of imitating a physical device. Virtio is the common open standard, used for virtual disks, network cards and more.
**Usage:** "Switch the disk to virtio and install the guest driver, the emulated controller is far too slow."
**Related:** KVM (Kernel-based Virtual Machine), hypercall, virtual device driver (software device)
**Plain:** A driver made for virtual computers that talks to the real computer directly, without pretending there is physical hardware.
**Simple:** Colleagues who know they are in the same office pass files by hand instead of mailing them to each other.

### PCID and ASID
**Meaning:** Tags attached to cached address translations so that entries of different address spaces can coexist in the TLB. x86 calls them PCIDs, ARM and AMD virtualization use ASIDs. They reduce how much must be flushed on a context switch or guest switch.
**Usage:** "With PCID the switch between kernel and user page tables no longer throws away the whole TLB."
**Related:** TLB, context switch, page table entry (PTE), Spectre and Meltdown
**Plain:** Labels that let the processor remember address lookups for several programs at once, so it need not start over each time.
**Simple:** Colored sticky tabs per project in one notebook, so switching projects doesn't mean tearing out all your bookmarks.

### NX bit (no-execute, DEP)
**Meaning:** A page table flag that forbids running instructions from a page. Kernels mark data, stacks and pools as non-executable so injected bytes cannot run. Drivers must ask for non-executable memory, and Windows calls the overall protection DEP.
**Usage:** "Allocate that buffer from nonpaged NX pool, there's no reason it should be executable."
**Related:** page table entry (PTE), NonPagedPoolNx, guard page
**Plain:** A mark on memory that says this holds data only, never instructions to run. It blocks a common trick of attackers.
**Simple:** A notepad where you may write anything, but nobody will ever treat what is written there as an order.

### SYSCALL and SYSRET
**Meaning:** The x86-64 instructions for entering the kernel from user mode and returning. SYSCALL jumps to an address the kernel set up in advance and switches privilege, faster than a software interrupt. The entry code then checks the request before any driver sees it.
**Usage:** "The profiler shows most of the cost is the SYSCALL round trip, so batch the requests."
**Related:** user mode (ring 3), system call, IOCTL
**Plain:** The fast special instructions a program uses to hand a request to the core of the system and get back.
**Simple:** A service window with a bell: you ring, the clerk takes over behind the glass, then hands the result back out.

### model-specific errata (microcode update)
**Meaning:** Documented hardware bugs of particular processor models. Many are fixed by microcode updates that firmware or the kernel loads at boot, others need a kernel workaround. A driver developer should consider them when a crash appears only on one CPU stepping.
**Usage:** "It only crashes on that one stepping, so read the errata list and check the microcode version."
**Related:** quirk (hardware quirk, errata), CPUID, firmware
**Plain:** Processors can have design mistakes too. Some are corrected by an update loaded into the processor each time the computer starts.
**Simple:** A misprinted recipe card gets a correction slip that you tuck in each time before you cook.

### Spectre and Meltdown
**Meaning:** Classes of processor flaws in which speculative execution leaves traces that can reveal data across protection boundaries. Kernels responded with separate user page tables, speculation barriers and guarded indirect branches, which cost performance and affect how drivers use untrusted indexes.
**Usage:** "That array index comes from user space, so clamp it with array_index_nospec against Spectre."
**Related:** speculative execution, KPTI, LFENCE and MFENCE (fence instructions)
**Plain:** Flaws in how processors guess ahead that could let one program glimpse another's secrets. Systems were changed to block this.
**Simple:** A waiter who prepares your likely order in advance leaves hints on the counter, even if you never order it.

### LFENCE and MFENCE (fence instructions)
**Meaning:** x86 instructions that impose ordering. MFENCE makes earlier loads and stores visible before later ones. LFENCE orders loads and, on current systems, holds back later instructions until earlier ones finish, so it also serves as a speculation barrier. Drivers normally use the kernel's barrier helpers.
**Usage:** "Don't hand-write an MFENCE, use the kernel's barrier macro so it still builds on ARM."
**Related:** memory barrier, memory ordering (weak ordering on ARM), Spectre and Meltdown
**Plain:** Instructions that tell the processor to finish certain steps before starting the next ones, instead of reordering them.
**Simple:** A "wait here until everyone has arrived" sign on a hiking trail before the group moves on.

### MESI protocol
**Meaning:** A cache coherence scheme in which each cached line is Modified, Exclusive, Shared or Invalid. It keeps CPU cores agreeing on memory contents. It explains why a lock or counter written by many cores bounces between caches and slows a driver.
**Usage:** "Both queues' counters sit in one cache line, so MESI keeps yanking it between cores."
**Related:** cache coherence, false sharing, lock contention
**Plain:** Rules the processor cores follow so that their private copies of memory never quietly disagree.
**Simple:** Flatmates sharing one calendar: before anyone edits it, everyone else's photo of the old page is marked outdated.

### TSC (time stamp counter, RDTSC)
**Meaning:** A per-CPU counter on x86 read with the RDTSC instruction. On modern processors it runs at a constant rate and is the preferred kernel clock, but if it drifts between CPUs or stops in sleep states, the kernel marks it unstable and uses another.
**Usage:** "Don't read RDTSC directly in the driver, use ktime_get so you get a clock the kernel trusts."
**Related:** clocksource (clockevents), HPET and ACPI timer, CPUID
**Plain:** A very fast tick counter inside the processor that the system uses to measure time precisely.
**Simple:** A stopwatch built into each worker's wrist: instant to read, as long as all the watches agree.

### HPET and ACPI timer
**Meaning:** Hardware timers on the PC platform outside the CPU cores. The High Precision Event Timer and the ACPI power management timer are much slower to read than the TSC, so kernels use them mainly for calibration or when the TSC cannot be trusted.
**Usage:** "The kernel fell back to HPET, and now every timestamp costs us far more."
**Related:** TSC (time stamp counter, RDTSC), clocksource (clockevents), ACPI
**Plain:** Extra clocks on the motherboard. They are slower to check than the processor's own counter and serve as a backup.
**Simple:** The clock on the station wall: reliable, but you have to walk over to read it instead of glancing at your wrist.

### clocksource (clockevents)
**Meaning:** Linux abstractions for hardware timekeeping. A clocksource is a counter the kernel reads to know the current time, and a clock event device raises an interrupt at a requested moment to drive timers. The kernel rates the available ones and picks the best.
**Usage:** "Check which clocksource is active in sysfs before you blame our timestamps."
**Related:** TSC (time stamp counter, RDTSC), HPET and ACPI timer, hrtimer
**Plain:** Linux's choice of which hardware clock to read the time from, and which one to use as an alarm.
**Simple:** In a kitchen you pick the best watch to read the time and a separate egg timer to ring you.

### CPU hotplug (CPU online, offline)
**Meaning:** Adding or removing processors from scheduling while the system runs, for power saving, virtual machines or fault handling. Drivers with per-CPU queues or interrupts must register callbacks so they set up resources when a CPU comes online and move work away before it leaves.
**Usage:** "Our per-CPU queue stays empty after the core comes back, we never registered a hotplug callback."
**Related:** per-CPU data, multi-queue NIC, interrupt affinity
**Plain:** Processor cores can be switched off and on while the computer keeps running, and drivers have to cope with that.
**Simple:** A checkout counter closes mid-shift, so its waiting customers must be moved to another one first.

### NUMA node
**Meaning:** A group of processors with the memory closest to them in a machine where access time depends on location. Devices also sit near one node, so drivers try to allocate buffers and place interrupts on the device's node to avoid slower remote access.
**Usage:** "The NIC hangs off node 1, but our ring buffers were allocated on node 0."
**Related:** interrupt affinity, multi-queue NIC, DMA
**Plain:** In big computers each processor has its own nearby memory. Using the nearby one is faster than reaching across.
**Simple:** Tools on your own workbench are quicker to grab than the same tools on a colleague's bench across the hall.

### segment registers in x64 (FS, GS)
**Meaning:** The two x86-64 segment registers that still have a usable base address. Windows uses GS for the thread block in user mode and the processor control region in the kernel. Linux uses FS for user thread-local storage and GS for per-CPU data in the kernel.
**Usage:** "That gs-relative load in the disassembly is just reading per-CPU data."
**Related:** per-CPU data, thread-local storage, SYSCALL and SYSRET
**Plain:** Two special pointers in the processor that let code quickly find information belonging to the current thread or processor core.
**Simple:** A name tag on your chest pointing to your own locker, so the same instruction opens a different locker for each person.

### x2APIC
**Meaning:** The newer operating mode of the x86 local interrupt controller. It is accessed through model-specific registers instead of memory-mapped ones and uses 32-bit processor IDs, which supports very large CPU counts and makes sending interrupts between cores cheaper.
**Usage:** "Above 255 logical processors you need x2APIC mode, so check the firmware setting."
**Related:** APIC, MSI-X, interrupt remapping, IPI
**Plain:** An improved version of the part that delivers interrupt signals to processor cores, made for computers with very many of them.
**Simple:** A phone system upgraded to longer extension numbers once the company outgrew the old three digits.

### AArch64
**Meaning:** The 64-bit execution state of the ARM architecture. A kernel runs at exception level EL1 or EL2, takes system calls through the SVC instruction and uses a weakly ordered memory model, so drivers that skip barriers can work on x86 and fail here.
**Usage:** "It passed for months on x86 and breaks on AArch64, that smells like a missing barrier."
**Related:** memory ordering (weak ordering on ARM), device tree, TrustZone (secure world, TEE)
**Plain:** The 64-bit design of ARM processors, used in phones, many laptops and servers.
**Simple:** A country where traffic drives on the other side: the cars look alike, but habits from home can cause accidents.

### RISC-V supervisor mode (S-mode)
**Meaning:** The privilege level in which a RISC-V operating system kernel runs, between user mode and machine mode. The kernel manages page tables and traps there and asks the machine mode firmware for platform services through the Supervisor Binary Interface.
**Usage:** "In S-mode we can't program that timer directly, the call goes through SBI."
**Related:** protection rings (ring 0 to ring 3), OpenSBI, trap handler
**Plain:** On RISC-V processors, the level of power the system's core has: more than apps, less than the lowest firmware.
**Simple:** A shift manager who runs the shop floor but still asks the owner for the key to the electrical room.

### TrustZone (secure world, TEE)
**Meaning:** An ARM feature that splits the processor and system into a normal world and a secure world. A trusted execution environment runs in the secure world and holds keys or DRM code, and the kernel reaches it only through a defined secure monitor call.
**Usage:** "The driver can't read the key itself, it asks the trusted app in the secure world to sign."
**Related:** AArch64, secure monitor call, TPM (Trusted Platform Module)
**Plain:** A walled-off area inside many ARM chips where secrets are handled, out of reach of the normal system.
**Simple:** A bank teller's window to the vault: you can request a transaction, but you never step inside.

### confidential computing (SEV-SNP, TDX)
**Meaning:** Running virtual machines whose memory is encrypted and integrity protected by the CPU, so the hypervisor and host cannot read or tamper with it. Guest drivers must treat the host as untrusted, validate device data and explicitly share buffers used for DMA.
**Usage:** "Inside a TDX guest the DMA buffers must be shared pages, so data gets bounced through swiotlb."
**Related:** paravirtualized driver (virtio), hypervisor (Type 1, Type 2), bounce buffer
**Plain:** A way to run a virtual computer so that even the owner of the physical machine cannot look inside.
**Simple:** Renting a locker the landlord can move around but cannot open.

### TPM (Trusted Platform Module)
**Meaning:** A security chip or firmware component that stores keys and records measurements of boot components. The kernel talks to it through a TPM driver, and disk encryption can release its key only when the recorded boot state matches what is expected.
**Usage:** "After the bootloader change the TPM wouldn't unseal the disk key, so have the recovery key ready."
**Related:** measured boot, boot chain of trust (verified boot), TrustZone (secure world, TEE)
**Plain:** A small protected vault in the computer that guards secret keys and notes what was loaded at startup.
**Simple:** A safe that only opens if the morning checklist matches exactly. Change one step and it stays shut.

### bootloader (GRUB, Windows Boot Manager)
**Meaning:** The program firmware starts to load an operating system kernel into memory and hand it its settings. It also loads early pieces such as an initramfs or boot-start drivers, and it is where you choose another kernel or enable debugging options.
**Usage:** "Pick the previous kernel in GRUB, the new one panics with our module."
**Related:** boot process, EFI system partition (ESP), BCD (Boot Configuration Data, bcdedit), initramfs
**Plain:** The small program that runs right after you switch on and starts the actual operating system.
**Simple:** The starter motor of a car: it does a short job to get the real engine running, then steps aside.

### boot process
**Meaning:** The sequence from power on to a usable system: firmware initializes hardware, a bootloader loads the kernel, the kernel sets up memory and CPUs, then drivers and system services start. Where a failure happens tells a driver developer which tools still work.
**Usage:** "We crash before the file system is up, so figure out which stage of boot we're in first."
**Related:** bootloader (GRUB, Windows Boot Manager), driver start type, early boot debugging (early printk)
**Plain:** All the steps a computer goes through between pressing the power button and showing the login screen.
**Simple:** Opening a shop: unlock, switch on power, start the register, let the staff in, then open the doors.

### EFI system partition (ESP)
**Meaning:** A FAT-formatted disk partition from which UEFI firmware loads boot programs. It holds the bootloaders of installed systems and sometimes kernels and firmware drivers. A full or damaged one can stop updates or leave the machine unbootable.
**Usage:** "The kernel update failed because the ESP is full of old images."
**Related:** bootloader (GRUB, Windows Boot Manager), MBR and GPT (partition tables), UEFI driver (DXE driver)
**Plain:** A small separate section of the disk that holds the files needed to start the computer.
**Simple:** The little box by the front door with the keys, which you need before you can get into the rest of the house.

### UEFI runtime services (EFI variables)
**Meaning:** Firmware functions that stay callable after the operating system has taken over, mainly for reading and writing nonvolatile variables, getting the time and resetting. Boot entries and Secure Boot keys live in variables, and Linux exposes them through efivarfs.
**Usage:** "efibootmgr just edits EFI variables, the firmware reads them on the next start."
**Related:** EFI system partition (ESP), boot chain of trust (verified boot), efivarfs
**Plain:** A few services the computer's built-in firmware still offers to the running system, such as remembering settings across restarts.
**Simple:** Even after moving in, you can still ask the builder to change the name on the doorbell.

### UEFI driver (DXE driver)
**Meaning:** A driver that runs inside the UEFI firmware before any operating system, giving access to storage, network or graphics during boot. DXE drivers load in the firmware's Driver Execution Environment. They follow the UEFI interfaces and are separate from OS kernel drivers.
**Usage:** "The card shows nothing until the OS loads, because it ships without a UEFI driver."
**Related:** boot process, EFI system partition (ESP), option ROM
**Plain:** A small driver built for the computer's startup software, so devices work before Windows or Linux has loaded.
**Simple:** The temporary lights on a building site, used until the permanent wiring takes over.

### MBR and GPT (partition tables)
**Meaning:** Two on-disk formats that describe where partitions begin and end. MBR is the old format with four primary entries and a 2 TiB limit with 512-byte sectors. GPT supports many more partitions and huge disks, keeps a backup copy and is used with UEFI.
**Usage:** "Our volume filter must not assume MBR, this disk is GPT."
**Related:** EFI system partition (ESP), volume manager, storage stack
**Plain:** The table at the start of a disk that says how it is divided into sections. GPT is the newer kind.
**Simple:** A floor plan on the wall showing which rooms are where. The newer plan fits more rooms and has a spare copy.

### U-Boot
**Meaning:** An open source bootloader widely used on embedded boards. It initializes memory and basic devices, loads the kernel and device tree from flash, card or network, and offers a serial command prompt that driver developers use to try new kernels quickly.
**Usage:** "Stop at the U-Boot prompt and load the new kernel over the network, no need to reflash."
**Related:** device tree, board support package (BSP), serial port driver (UART driver)
**Plain:** The startup program on many small devices such as routers and developer boards, which gets Linux running.
**Simple:** A stagehand who sets up the stage, brings the lead actor on, and leaves.

### measured boot
**Meaning:** A boot method in which each stage records a hash of the next one in the TPM before running it. Nothing is blocked. The recorded values can later release secrets or be checked remotely to see whether the boot chain, including early drivers, was changed.
**Usage:** "Measured boot won't stop the tampered driver, but attestation will show the values changed."
**Related:** TPM (Trusted Platform Module), boot chain of trust (verified boot), remote attestation
**Plain:** While starting, the computer writes down a fingerprint of everything it loads, so later you can tell whether something changed.
**Simple:** A visitor log: it keeps nobody out, but afterwards you can see exactly who came in and in what order.

### boot chain of trust (verified boot)
**Meaning:** A design in which each boot stage verifies the signature of the next before running it, starting from a root built into hardware or firmware. Secure Boot is a common form. It is why unsigned bootloaders, kernels or drivers can be refused.
**Usage:** "Our self-built module won't load with Secure Boot on, so sign it with an enrolled key."
**Related:** Secure Boot, measured boot, driver signing
**Plain:** At startup every piece checks that the next one is genuine before letting it run.
**Simple:** A relay where each runner hands the baton only to someone whose team badge they have checked.

### SMBIOS and DMI
**Meaning:** Firmware tables that describe the machine: vendor, product, board, firmware version and memory slots. Kernels match drivers' quirk tables against these strings, which is how a workaround can apply to one laptop model only. DMI is the older name still used in Linux.
**Usage:** "Add a DMI match for that board so the workaround doesn't hit every machine."
**Related:** quirk (hardware quirk, errata), ACPI, firmware
**Plain:** A list inside the computer that says who made it and which model it is. Software reads it to adapt.
**Simple:** The type plate on an appliance that a repair person reads before choosing the right spare part.

### ACPI method (_STA, _CRS, _DSM)
**Meaning:** A function written in the firmware's ACPI tables that the kernel's interpreter runs for a device. _STA reports whether the device is present, _CRS lists its resources such as addresses and interrupts, and _DSM offers device-specific functions identified by a UUID.
**Usage:** "The device never probes because _STA returns zero on this firmware."
**Related:** ACPI, ACPI table, device enumeration
**Plain:** Small routines stored in the computer's firmware that tell the system about a device and how to operate it.
**Simple:** An instruction card taped to a machine: "Am I plugged in? Which sockets do I use? Press here for extras."

### BCD (Boot Configuration Data, bcdedit)
**Meaning:** The Windows store of boot settings, edited with the bcdedit command. Driver developers use it to enable kernel debugging or test signing and to change boot entries. Changes take effect on the next start, and Secure Boot blocks some of them.
**Usage:** "Run bcdedit to turn on test signing on the target, then reboot."
**Related:** bootloader (GRUB, Windows Boot Manager), test signing, kernel debugger
**Plain:** The list of settings Windows reads when starting up, such as which system to load and with which options.
**Simple:** A note left for the morning shift saying how to open today, read once when the doors are unlocked.

### early boot debugging (early printk)
**Meaning:** Getting messages out of a kernel before the console and driver subsystems work. Linux offers the earlycon and earlyprintk boot parameters, which write straight to a serial port or simple display. Without them an early crash looks like a silent hang.
**Usage:** "Nothing on screen after the bootloader, so add earlycon and watch the serial line."
**Related:** serial port driver (UART driver), boot process, kernel log (dmesg, kernel ring buffer)
**Plain:** A very basic way for a starting system to report what it is doing before normal screen and logging work.
**Simple:** Shouting through the window while the phone line in the new house isn't connected yet.
