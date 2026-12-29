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
