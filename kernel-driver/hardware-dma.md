### IOMMU (Input-Output Memory Management Unit)
**Meaning:** A hardware unit that provides isolation for DMA devices; prevents unauthorized memory access by peripherals.
**Usage:** The IOMMU restricts which devices can DMA into which physical memory regions.
**Related:** DMA, Device Isolation, VT-d
**Plain:** A hardware part that controls which memory each device may reach directly, blocking devices from memory they were not allowed to use.
**Simple:** A hotel key card opens only your own room, so guests can't wander into other rooms.

### MSI (Message Signaled Interrupt)
**Meaning:** An interrupt mechanism where the device writes a message to a specific memory address to signal an interrupt.
**Usage:** The network card uses MSI to signal receive completions to the CPU.
**Related:** Interrupt, Device Driver, CPU Signal
**Plain:** A way for a device to signal the processor that it needs attention by writing a message to a specific memory address.
**Simple:** The kitchen slips a note saying 'order ready' into the waiter's mailbox to call them over.

### MSI-X
**Meaning:** An extended version of MSI with up to 2048 vectors instead of 32; each vector has its own address and message data.
**Usage:** The operating system writes the MSI-X vectors into a table in one of the device's memory BARs.
**Related:** MSI, Multiple Vectors, PCIe
**Plain:** An extended form of MSI (signaling by writing a message to memory) that allows up to 2048 separate signals instead of 32, each with its own address and message.
**Simple:** Instead of one shared doorbell, every apartment gets its own buzzer with its own sound.

### BAR (Base Address Register)
**Meaning:** A PCI/PCIe configuration space register that specifies the address and size of a device's memory or I/O region.
**Usage:** The PCIe 64-bit BAR specifies the memory address range for the function's registers.
**Related:** Configuration Space, PCIe, Memory Region
**Plain:** A setting in a PCI or PCIe device (an expansion card) that records where its memory or input/output area sits in the address range, and how big it is.
**Simple:** A sign at a storage building says which unit numbers belong to one tenant and how many units they rent.

### MMIO (Memory-Mapped I/O)
**Meaning:** A method of accessing device registers by reading/writing to memory addresses; the CPU accesses device registers as if they were main memory.
**Usage:** The driver writes to the control register via MMIO to enable the device.
**Related:** Register Access, Device Enable, Configuration Space
**Plain:** A way of controlling a device where the processor reads and writes the device's settings as if they were ordinary memory addresses.
**Simple:** Writing 'on' in box 5 of a notebook makes the lamp turn on, as if the page were the switch.

### Configuration Space
**Meaning:** The PCI configuration space that contains device information including BARs, interrupt lines, and capabilities.
**Usage:** The first 64 bytes (0x00 to 0x3F) are the standard header; PCI has 256 bytes in all and PCIe 4096.
**Related:** Device Enumeration, BARs, Interrupt Lines
**Plain:** The block of information every PCI device provides, listing details such as its memory ranges, interrupt lines (attention signals) and extra features.
**Simple:** A product's info label lists its model, which plug it needs and which extras it supports.

### Device Enumeration
**Meaning:** The process by which the BIOS/OS discovers devices on a bus; PCI enumeration scans all possible device functions.
**Usage:** The OS assigns system resources based on the enumeration results.
**Related:** Bus Discovery, Resource Assignment, OS Assignment
**Plain:** When a computer starts, its startup software or operating system checks each connection slot (bus) to find which devices are attached, so it can then hand each one the resources it needs.
**Simple:** A teacher calls the roll on the first day, checking every seat to learn who is actually in class.

### Interrupt Controller
**Meaning:** A hardware component that manages interrupt requests from devices; APIs include APIC and PIC.
**Usage:** The APIC (Advanced Programmable Interrupt Controller) provides per-CPU interrupt routing.
**Related:** APIC, PIC, Interrupt Routing
**Plain:** A hardware part sits between devices and the processor, collecting their requests for attention and deciding which request reaches which processor and in what order.
**Simple:** A receptionist takes calls from many phones and decides which manager gets each call, and who waits.

### IRQ (Interrupt Request)
**Meaning:** A hardware request for CPU attention, sent over an interrupt line or as a message (MSI).
**Usage:** Legacy interrupt lines can be shared between devices, which is one reason MSI replaced them.
**Related:** Hardware Signal, CPU Attention, Unique Line
**Plain:** A device sends the processor a signal asking for attention, either along a dedicated wire or as a short message, so the processor pauses to deal with it.
**Simple:** Your washing machine beeps when the load finishes, pulling you away from the TV to handle it.

### Interrupt Vector
**Meaning:** The index into the interrupt descriptor table; maps an IRQ to a specific handler function.
**Usage:** The interrupt vector is programmed in the IDT; used by the kernel to dispatch handlers.
**Related:** IDT, Handler Dispatch, IRQ Mapping
**Plain:** Each incoming request for attention carries a number. The processor uses that number to look up a table and jump to the matching handler code.
**Simple:** A hotel phone shows extension 12, so the front desk checks its list and sends room service.

### ISR (Interrupt Service Routine)
**Meaning:** The handler function that executes when an interrupt is received; must complete quickly to avoid latency.
**Usage:** The ISR typically acknowledges the interrupt and defers heavy processing to a bottom half.
**Related:** Interrupt Acknowledgment, Bottom Half, Latency
**Plain:** The ISR is the small piece of code that runs the moment an interrupt arrives. It must finish quickly so other work is not held up.
**Simple:** The doorbell rings; you sign for the parcel at the door and leave unpacking it for later.

### Bottom Half
**Meaning:** A deferred interrupt processing mechanism; in Linux, this includes softirqs and tasklets; in Windows, DPCs.
**Usage:** Bottom halves run at a lower priority; ensure the ISR returns quickly.
**Related:** ISR, Deferred Processing, Priority
**Plain:** After the first quick response to an interrupt, the heavier remaining work is postponed and run later at lower priority, so the system can react to new interrupts sooner.
**Simple:** You sign for a parcel quickly, then open and sort its contents after dinner.

### Hard IRQ Handler
**Meaning:** The top-half interrupt handler; runs at the device's interrupt level; must be fast and minimal.
**Usage:** The hard IRQ handler acknowledges the interrupt and queues a bottom half for processing.
**Related:** ISR, Top Half, Device Level
**Plain:** The first handler that runs when a device interrupts, at the device's own urgent priority. It does only the minimum, like acknowledging the signal, and schedules the rest for later.
**Simple:** A waiter hears your wave, nods to show they noticed, and promises to come back with the menu.

### Soft IRQ Handler
**Meaning:** The bottom-half interrupt handler; runs at a lower priority; processes the bulk of the interrupt work.
**Usage:** Softirq handlers must not sleep; work that needs to sleep goes to a workqueue.
**Related:** Bottom Half, Interrupt Context, Non-Real-Time
**Plain:** The second, lower-priority part of handling a hardware signal (an interrupt). After a quick first response finishes, it does most of the remaining work.
**Simple:** After noting your wave, the waiter returns and takes your whole order, staying at your table until it's finished.

### DMA Channel
**Meaning:** A dedicated path for DMA transfers; older systems had multiple DMA channels; modern systems use DMA engines.
**Usage:** The DMA controller allocates a channel for the device's exclusive use.
**Related:** DMA Controller, Exclusive Use, Legacy
**Plain:** A dedicated path a device uses to move data straight to or from memory without the processor copying it. Older computers had a fixed set; modern ones use more flexible engines.
**Simple:** A private conveyor belt carries boxes from the truck to the warehouse shelves while the manager does other work.

### DMA Engine
**Meaning:** A modern DMA controller that supports scatter-gather lists; more flexible than legacy DMA channels.
**Usage:** DMA engines are managed by the kernel's DMA API; handle complex transfer patterns.
**Related:** DMA Controller, Scatter-Gather, Complex Transfer
**Plain:** A modern controller that moves data between devices and memory by itself. Unlike older fixed channels, it can follow a list of scattered memory pieces in one transfer.
**Simple:** A delivery robot follows a list of five shelf spots, dropping parts at each without asking anyone.

### Scatter-Gather List
**Meaning:** A list of physical memory segments that describe a DMA transfer; allows non-contiguous memory buffers.
**Usage:** The DMA engine programs each segment in the scatter-gather list sequentially.
**Related:** DMA Transfer, Non-Contiguous, Segments
**Plain:** A list of separate memory pieces, each with a location and size, that together describe one transfer. A device can move data to or from them without them being side by side.
**Simple:** A pizza driver gets one list of five houses on different streets and delivers to each in order.

### Coherent DMA
**Meaning:** DMA memory that is kept coherent with the CPU cache; simplifies software management.
**Usage:** Coherent DMA is suitable for buffers that the CPU and device access concurrently.
**Related:** Cache Coherency, CPU/Device Access, Simplified
**Plain:** Memory shared by the processor and a device is kept automatically in sync with the processor's fast local copy (cache), so software doesn't need to refresh it by hand.
**Simple:** A shared online document updates instantly for you and your friend, so neither ever sees an old version.

### Non-Coherent DMA
**Meaning:** DMA memory that is not automatically cache-coherent; requires explicit cache maintenance.
**Usage:** Non-coherent DMA is used for large buffers; software must flush/invalidate the cache.
**Related:** Large Buffers, Cache Maintenance, Explicit
**Plain:** Memory shared with a device is not kept in sync with the processor's fast local copy (cache) automatically. Software must save or discard that copy at the right moments.
**Simple:** You and a friend edit printed copies of a plan; you must swap pages yourselves or one works from old notes.

### Cache Flush
**Meaning:** An operation that writes back and invalidates the CPU cache for a given address range; required before DMA transfers.
**Usage:** Cache flush ensures the device sees the most recent data written by the CPU.
**Related:** DMA Transfer, Data Consistency, Write Back
**Plain:** The processor writes its recently changed fast-copy data (cache) back to main memory for a range of addresses and clears it, so a device reading memory gets the newest data.
**Simple:** Before a friend borrows your notebook, you copy your sticky notes into it so they see your latest ideas.

### Cache Invalidate
**Meaning:** An operation that invalidates the CPU cache for a given address range; required after DMA transfers.
**Usage:** Cache invalidate ensures the CPU sees the data written by the device.
**Related:** DMA Transfer, Data Consistency, Invalidate
**Plain:** The processor throws away its fast local copies (cache) for a range of memory, so its next reads fetch the fresh data a device just wrote there.
**Simple:** After a friend updates the shared calendar, you rip off your old sticky note and check the calendar again.

### TLB (Translation Lookaside Buffer)
**Meaning:** A CPU cache of virtual-to-physical address translations; DMA does not use it, but an IOMMU has its own IOTLB.
**Usage:** Unmapping a DMA buffer requires an IOTLB flush so the device loses access.
**Related:** Page Tables, Mappings, Shootdown
**Plain:** A small, fast memory inside the processor remembers recent translations from the addresses programs use to real memory locations. Devices using direct transfers bypass it, though an address translator for devices keeps its own similar memory.
**Simple:** Your phone's contacts remember that “Mom” means a certain number, so you don't look it up every time.

### Page Table
**Meaning:** The data structure that maps virtual addresses to physical addresses.
**Usage:** With an IOMMU, mapping a DMA buffer adds entries to the IOMMU's own page tables, not the CPU's.
**Related:** Virtual-to-Physical, DMA Mapping, Page Entries
**Plain:** A page table keeps track of where data is stored in memory. It translates the addresses a program uses into the actual memory locations.
**Simple:** A chef uses a map to find where each ingredient is stored in the kitchen, then goes there to get it.

### DMA Address
**Meaning:** The address a device uses for DMA, returned by the DMA mapping API; with an IOMMU it is an I/O virtual address, not a physical address.
**Usage:** The DMA address is often different from the CPU virtual address; used by the device.
**Related:** Physical Address, CPU Virtual, Device Use
**Plain:** The address a device uses to reach a memory buffer during a direct transfer. It comes from the system's mapping step and, with a device address translator, may not be the real memory location.
**Simple:** The courier uses a locker number, while the building manager knows which actual room that locker sits in.

### CPU Address
**Meaning:** The virtual or physical address that the CPU uses; may differ from the DMA address.
**Usage:** The CPU address is used by the kernel to access the buffer; often mapped via kmap.
**Related:** Virtual Address, Physical, Kernel Access
**Plain:** The address the processor uses to reach a piece of memory. It can be different from the address a device uses for that same memory.
**Simple:** You call the café “the corner spot,” while delivery drivers know it by its street number. Same café.

### DMA Window
**Meaning:** A reserved region of physical memory that devices are allowed to DMA into; enforced by the IOMMU.
**Usage:** The DMA window limits which devices can access which memory regions.
**Related:** IOMMU, Device Isolation, Memory Regions
**Plain:** A region of memory that devices are allowed to write into or read from directly, with the limits enforced by a hardware address checker (IOMMU) that blocks access outside it.
**Simple:** A delivery driver may only leave parcels in the lobby; a guard stops them from walking into apartments.

### Programming Interface
**Meaning:** The set of registers and commands used to configure the DMA controller or engine.
**Usage:** The programming interface varies by DMA controller; include control registers, status registers, and descriptors.
**Related:** DMA Controller, Registers, Descriptors
**Plain:** The set of control slots (registers) and commands that software uses to set up and start a data-moving controller. Each controller has its own set.
**Simple:** A washing machine's dials and buttons: you pick temperature and spin, press start, and watch the status light.

### Descriptor
**Meaning:** A data structure that describes a DMA transfer; includes source, destination, size, and control fields.
**Usage:** Descriptors are linked together to form a DMA transfer list.
**Related:** DMA Transfer, Linked List, Transfer List
**Plain:** A small record that tells a data-moving controller what to transfer: where from, where to, how much, plus settings. Several can be chained into a list.
**Simple:** A shipping label says from, to, weight and “fragile,” so the courier knows exactly how to move the box.

### Ring Buffer
**Meaning:** A circular buffer in DMA memory; used for streaming data between the device and system memory.
**Usage:** The ring buffer uses a head and tail pointer; the device writes data at the tail, the CPU reads from the head.
**Related:** Head/Tail, Streaming Data, Circular Buffer
**Plain:** A fixed block of memory used in a loop: a device writes new data at one end while the processor reads from the other, wrapping back to the start when reaching the end.
**Simple:** A sushi conveyor belt: the chef adds plates at one spot, diners take them farther along, and the belt keeps circling.

### Packet Descriptor
**Meaning:** A descriptor that describes a network packet for DMA transfer; used in network drivers.
**Usage:** Packet descriptors include the data buffer address, length, and status flags.
**Related:** Network Driver, Data Buffer, Status Flags
**Plain:** A descriptor for a single network message, used by network drivers. It records where the message data sits in memory, how long it is, and status markers.
**Simple:** Each envelope in a mail tray gets a tag saying which shelf it's on, its size, and whether it's been sent.

### Queued DMA
**Meaning:** DMA transfers that are queued; the controller processes them in order without CPU intervention.
**Usage:** Queued DMA allows multiple concurrent transfers; improves throughput for storage and network devices.
**Related:** Concurrent Transfers, Storage, Network
**Plain:** Several direct memory transfers are lined up for the controller, which works through them in order by itself, without the processor stepping in between each one.
**Simple:** You drop ten photos into a print queue and walk away; the printer prints them one after another.

### Synchronization
**Meaning:** The coordination between CPU and device DMA operations; includes barriers and completion events.
**Usage:** DMA synchronization ensures the CPU waits for the device to finish before accessing the buffer.
**Related:** CPU/Device, Barriers, Completion
**Plain:** The processor and a device coordinate their use of shared memory, using ordering rules and finish signals so neither reads data before the other has finished writing it.
**Simple:** You wait for the oven timer to ding before taking out the cake, instead of opening it halfway through.

### Completion Event
**Meaning:** A hardware or software event that signals the DMA transfer is complete; used for synchronization.
**Usage:** Completion is signaled by a status bit in the descriptor, a register or an interrupt.
**Related:** Register Bits, Interrupt, Doorbell
**Plain:** A signal that a data transfer has finished, such as a status marker being set or an interrupt firing, so waiting software knows the data is ready.
**Simple:** Your microwave beeps when the popcorn is done, so you know it's safe to open.

### Bus Mastering
**Meaning:** A DMA capability where the device itself controls the bus; modern PCIe devices support bus mastering.
**Usage:** Bus mastering devices can initiate DMA transfers without CPU involvement.
**Related:** Device Initiation, CPU Involvement, PCIe
**Plain:** A device takes control of the shared connection (bus) itself and moves data to or from memory on its own, instead of waiting for the processor to do it.
**Simple:** A trusted delivery driver has a key and stocks the store shelves directly, without the manager unlocking the door.

### DMA Timeout
**Meaning:** A time limit for a DMA transfer; if exceeded, the controller may abort the transfer and generate an error.
**Usage:** DMA timeouts detect hung devices; often result in driver reset or device reinitialization.
**Related:** Hung Device, Driver Reset, Reinitialization
**Plain:** A time limit on a direct memory transfer. If the transfer takes longer, the controller may stop it and report an error, which can reveal a stuck device.
**Simple:** Your food order hasn't arrived after the promised window, so the app cancels it and tells you.

### DMA Error
**Meaning:** An condition where the DMA transfer fails; can be caused by invalid addresses, overflow, or hardware failure.
**Usage:** DMA errors are reported via status registers or interrupt lines.
**Related:** Status Registers, Interrupt Lines, Hardware Failure
**Plain:** A direct memory transfer fails, for example because it pointed to a bad address, overflowed its space, or the hardware broke. The failure is reported through status markers or signals.
**Simple:** A courier is handed a nonexistent address, can't deliver the box, and marks the package “failed” in the app.

### DMA Remapping
**Meaning:** The IOMMU's translation of device DMA addresses to system physical addresses; provides isolation.
**Usage:** DMA remapping ensures that a device can only access authorized memory regions.
**Related:** IOMMU, Device Isolation, Authorized Regions
**Plain:** A hardware address translator (IOMMU) converts the addresses a device uses into real memory locations, and only allows those it has been told about, keeping each device inside its permitted area.
**Simple:** A hotel key card only opens your room; the lock checks it before letting you in anywhere.

### SVA (Shared Virtual Addressing)
**Meaning:** A device uses a process's virtual addresses directly, translated by the IOMMU using a PASID.
**Usage:** SVA simplifies DMA by providing a common virtual address space for CPU and device.
**Related:** Heterogeneous Computing, Common VA, CPU/Device
**Plain:** A device uses the same addresses a running program uses, and a hardware translator converts them using a tag that identifies the program, so both share one view of memory.
**Simple:** You and a friend use the same street names on a shared map app, so directions work for both.

### VMD (Volume Management Device)
**Meaning:** An Intel function in the CPU's root complex that groups NVMe drives behind it, mainly for RAID and hot plug.
**Usage:** With VMD enabled, the operating system needs a VMD driver such as Intel RST to see the NVMe drives.
**Related:** Virtualization, Device Bifurcation, Multiple VMs
**Plain:** An Intel feature built into the processor's connection hub that groups fast storage drives behind it, mainly to combine drives and allow swapping them while running. The operating system then needs a special driver.
**Simple:** Drives sit behind a locked hallway door; your computer needs a special key to see them.

### ACS (Access Control Services)
**Meaning:** A PCIe capability that can force peer-to-peer traffic up to the root complex, so the IOMMU can check it.
**Usage:** ACS provides isolation between virtual machines in a virtualized environment.
**Related:** Virtualization, VM Isolation, Access Control
**Plain:** Inside a PC, some devices can exchange data directly. An ACS setting can route that traffic through the computer’s central connection so hardware can check memory access permissions.
**Simple:** A network card sends data toward a graphics card. The switch redirects it up to the computer for a permission check.

### SR-IOV (Single Root I/O Virtualization)
**Meaning:** A PCIe standard that enables a single PCIe device to appear as multiple separate virtual devices.
**Usage:** SR-IOV allows each virtual function to have its own BAR, interrupt, and DMA resources.
**Related:** Virtual Functions, BAR, Interrupt, DMA Resources
**Plain:** A standard that lets one physical expansion card present itself as several separate virtual cards, each of which can be handed to a different virtual computer.
**Simple:** One fridge split into labeled shelves, so each roommate gets what looks like their own mini fridge.

### VF (Virtual Function)
**Meaning:** A lightweight PCIe function created by SR-IOV; shares the physical device's resources but has independent configuration.
**Usage:** Each VF has its own BARs, queues and MSI-X vectors and is usually passed directly to a virtual machine.
**Related:** Physical Function, Independent Config, virtio-net
**Plain:** A lightweight virtual copy of a device, created by splitting one physical card. It shares the card's hardware but has its own separate settings, often given directly to a virtual machine.
**Simple:** One roommate's labeled shelf in a shared fridge: same fridge, but their own space and contents.

### PF (Physical Function)
**Meaning:** The primary PCIe function that creates virtual functions via SR-IOV; has full control over the device.
**Usage:** The PF configures the number of VFs; manages allocation of resources to each VF.
**Related:** SR-IOV, VF Configuration, Resource Allocation
**Plain:** The main, full-featured function of a splittable device. It creates the virtual copies, decides how many there are, and divides the device's resources among them.
**Simple:** The fridge owner decides how many labeled shelves to create and which roommate gets which shelf.

### Power Budget
**Meaning:** The maximum power a device can draw from the PCIe bus; enforced by the motherboard firmware.
**Usage:** Exceeding the power budget can cause system instability or thermal throttling.
**Related:** Power, Thermal, System Instability
**Plain:** The most power an expansion card is allowed to draw from its slot. Drawing more than that limit can make the system unstable or force it to slow down from heat.
**Simple:** A power strip rated for three gadgets; plug in a heater too and the whole strip trips off.

### Link Width
**Meaning:** The number of PCIe lanes active between two devices; affects bandwidth available for DMA.
**Usage:** Link width is negotiated during link training; x1, x4, x8, x16 are common configurations.
**Related:** Link Training, x1/x4/x8/x16, Bandwidth
**Plain:** The number of parallel data lanes connecting two devices. More lanes means more data can travel at once; both sides agree on the count when the connection starts.
**Simple:** A highway with four lanes moves more cars at once than a one-lane road at the same speed.

### Link Speed
**Meaning:** The data rate of the PCIe link; measured in GT/s (gigatransfers per second).
**Usage:** Link speed is negotiated during link training; Gen1 (2.5 GT/s), Gen2 (5 GT/s), Gen3 (8 GT/s), Gen4 (16 GT/s).
**Related:** Link Training, Gen1/Gen2/Gen3/Gen4, Data Rate
**Plain:** How fast data moves along each lane of a connection between devices. Both ends agree on the speed when the link starts up.
**Simple:** Same number of highway lanes, but raising the speed limit lets each car arrive sooner.

### Electrical Idle
**Meaning:** A low-power link state; the PCIe link enters electrical idle when no data is being transmitted.
**Usage:** Link enters electrical idle after a period of inactivity; reduces power consumption.
**Related:** Power Consumption, Inactivity, Link State
**Plain:** A low-power state a connection enters when no data is being sent, saving energy until traffic resumes.
**Simple:** Your phone screen goes dark when you stop touching it, then lights up when a message arrives.

### Latency Tolerance Reporting (LTR)
**Meaning:** A PCIe capability that reports the device's maximum latency tolerance; used for power management.
**Usage:** LTR allows the link to enter low-power states based on the device's tolerance.
**Related:** Power Management, Device Tolerance, Link States
**Plain:** A device tells the system how long it can tolerate waiting for a response. The system uses that to decide how deeply the connection can sleep to save power.
**Simple:** You tell a friend, “I can wait ten minutes,” so they take a short nap before answering.

### ASPM (Active State Power Management)
**Meaning:** A PCIe power management feature that transitions the link to low-power states during inactivity.
**Usage:** ASPM can reduce power consumption; aggressive ASPM may cause link instability.
**Related:** Power Consumption, Link Instability, L0/L1 States
**Plain:** A power-saving feature that puts the connection between devices into lower-power states when it is not busy. Aggressive settings save more energy but can make the connection unreliable.
**Simple:** Hallway lights dim when nobody walks by; set too eager, they keep switching off while people pass.

### L0 State
**Meaning:** The active state; the PCIe link is fully operational and transmitting data.
**Usage:** L0 is the default link state; no power saving.
**Related:** Active State, Full Operation, No Power Save
**Plain:** The fully active state of a connection between devices: it is completely on and moving data, with no power saving.
**Simple:** Shop lights all on, door open, staff at the counter serving customers.

### L1 State
**Meaning:** A active power-saving state; the link is powered down but can resume quickly.
**Usage:** L1 provides moderate power savings; exit latency is typically a few microseconds.
**Related:** Power Save, Exit Latency, Microseconds
**Plain:** A power-saving state where the connection is mostly switched off but can wake up again quickly when needed.
**Simple:** A laptop with its lid closed sleeps, then springs back to life moments after you open it.

### L1ss (L1 Substates)
**Meaning:** Refined power states within L1; L1ss provides deeper power savings with longer exit latencies.
**Usage:** L1.1 and L1.2 save more power than L1 at the cost of longer exit times.
**Related:** L1, Power Save, Longer Resume
**Plain:** Deeper sub-levels of the power-saving state, which save more energy than the basic level but take longer to wake up.
**Simple:** Napping on the couch versus deep sleep in bed: bed saves more energy, but waking takes longer.

### D0 Device Power State
**Meaning:** The fully on state for a device; equivalent to D0 in the D-state system.
**Usage:** The device is fully operational; consuming full power.
**Related:** D3, Full On, Power On
**Plain:** The fully on power state for a device: it is completely working and using its full power.
**Simple:** A lamp switched on at full brightness.

### D3 Device Power State
**Meaning:** The device power-off state; equivalent to D3 in the D-state system.
**Usage:** The device consumes minimal power; some context may be retained.
**Related:** D0, Power Off, Minimal Power
**Plain:** The off power state for a device, where it uses minimal power; some of its settings may be kept.
**Simple:** A TV on standby: screen dark, barely using power, still remembering your channel.

### hardware register (control register, status register, CSR)
**Meaning:** A small storage location inside a device, usually reached through memory-mapped or port I/O, that a driver writes to configure or command the device and reads to learn its status. Accesses often have side effects, so ordering matters.
**Usage:** "Write the reset bit in the control register, then poll the status register until ready goes high."
**Related:** MMIO (Memory-Mapped I/O), BAR (Base Address Register), device driver, interrupt
**Plain:** A tiny slot inside a piece of hardware that software writes to give it orders, or reads to see what it is doing.
**Simple:** The switches and warning lights on a washing machine's control panel.

### PCI Express (PCIe, PCI)
**Meaning:** The standard high-speed serial expansion bus connecting CPUs to GPUs, NVMe drives, network cards and other devices through point-to-point lanes. It succeeded parallel PCI while keeping its configuration-space and enumeration model.
**Usage:** "The NIC trained at x4 instead of x8, so we're capped by PCIe bandwidth."
**Related:** Configuration Space, BAR (Base Address Register), Link Width, PCI Driver
**Plain:** PCIe (Peripheral Component Interconnect Express) is the standard high-speed connection inside a computer that links the main processor to add-on parts like graphics cards and fast drives.
**Simple:** Like a motorway with several lanes connecting a city centre to its suburbs.

### AER (Advanced Error Reporting)
**Meaning:** An optional PCI Express capability that records and reports detailed link and transaction errors, classified as correctable, non-fatal or fatal, to the operating system. It enables logging and recovery such as resetting the link instead of crashing.
**Usage:** "The logs are full of AER correctable errors from the NVMe slot; reseat the card or check the riser."
**Related:** PCI Express (PCIe, PCI), WHEA (Windows Hardware Error Architecture), Bugcheck 0x124, error recovery
**Plain:** A feature of the fast connections inside a computer that reports detailed errors to the system, so it can log them and often recover.
**Simple:** A car's dashboard warning lights that say which part is failing, rather than the car just stopping.

### BIOS (Basic Input/Output System)
**Meaning:** The legacy PC firmware stored on the motherboard that runs at power-on, initializes and tests hardware, then loads a boot sector from a disk in 16-bit real mode. It has largely been replaced by UEFI, though BIOS is still used loosely for firmware settings.
**Usage:** "That old VM image only boots in legacy BIOS mode because the disk is MBR-partitioned."
**Related:** UEFI (Unified Extensible Firmware Interface), boot loader, firmware, MBR (master boot record)
**Plain:** The basic built-in program older computers run first when switched on, which checks the hardware and starts the operating system.
**Simple:** A building's caretaker who turns on the lights and unlocks the doors before the staff arrive.

### bounce buffer (swiotlb)
**Meaning:** An intermediate buffer in memory a device can reach, used when a DMA target buffer is outside the device's addressable range or must be kept private. Data is copied through it; Linux's swiotlb provides this in software, at a copying cost.
**Usage:** "Throughput tanked because the 32-bit device forced every transfer through swiotlb bounce buffers."
**Related:** DMA mask (DMA addressing capability), DMA (Direct Memory Access), IOMMU (Input-Output Memory Management Unit), confidential computing
**Plain:** A middle storage area that data is copied through when a device can't reach the memory where the data really is.
**Simple:** A parcel locker: the courier can't enter your flat, so they drop the package where both of you can reach.

### submission queue and completion queue (SQ/CQ)
**Meaning:** A paired-ring interface, used by NVMe and also io_uring, where the host places commands in a submission queue and rings a doorbell, and the device posts results into a completion queue. Many queue pairs per device allow parallel, lock-free I/O per CPU.
**Usage:** "Each CPU core gets its own NVMe submission and completion queue pair, so there's no lock contention."
**Related:** doorbell register, Ring buffer (circular buffer), io_uring, interrupt affinity (smp_affinity)
**Plain:** Two shared lists between a computer and a device: one where the computer posts jobs, one where the device reports back what's done.
**Simple:** An order rail and a pick-up counter at a café: you post tickets on one, collect finished drinks at the other.

### CXL (Compute Express Link)
**Meaning:** An open interconnect standard running over the PCIe physical layer that adds cache-coherent memory access between CPUs and devices. It enables memory expansion, pooled memory shared across hosts and coherent accelerators.
**Usage:** "We added CXL memory expanders so the database server gets another terabyte without more DIMM slots."
**Related:** PCI Express (PCIe, PCI), cache coherence, NUMA (non-uniform memory access), memory pooling
**Plain:** A fast connection standard that lets processors, extra memory and add-in cards share memory while keeping everyone's copy of the data up to date.
**Simple:** Adding a shared annex to your kitchen pantry, with a system so everyone sees exactly what's on every shelf.

### DMA mask (DMA addressing capability)
**Meaning:** A driver-declared value stating which physical or bus address range a device can reach with DMA, such as 32-bit or 64-bit. The kernel uses it to allocate or map buffers the device can access, falling back to an IOMMU or bounce buffer otherwise.
**Usage:** "Set the DMA mask to 64 bits; with the default 32-bit mask everything above 4 GB gets bounced."
**Related:** DMA (Direct Memory Access), bounce buffer (swiotlb), IOMMU (Input-Output Memory Management Unit), DMA Address
**Plain:** A setting a driver gives that says which parts of memory a device can reach directly.
**Simple:** A delivery van that only covers postcodes up to a certain number, so parcels beyond go through a depot.

### doorbell register
**Meaning:** A device register, usually memory-mapped, that the host writes to tell the device new work is available, for example the new tail index of a submission queue. Writing it is the cheap signal that triggers the device to fetch commands.
**Usage:** "Batch the commands and ring the doorbell once; one MMIO write per command is killing throughput."
**Related:** submission queue and completion queue (SQ/CQ), MMIO (memory-mapped I/O), Ring buffer (circular buffer), device driver
**Plain:** A special spot in a device the computer writes to, just to say "there's new work waiting for you".
**Simple:** Ringing a shop's bell at the counter so the staff come out to see your order.

### interrupt affinity (IRQ affinity, smp_affinity)
**Meaning:** The set of CPUs allowed to handle a given hardware interrupt, configurable on Linux through /proc/irq/N/smp_affinity or irqbalance and on Windows through policies. Aligning interrupts with the cores and NUMA node running the workload improves cache locality and throughput.
**Usage:** "Pin the NIC queue interrupts to the cores on its NUMA node; right now they all land on CPU 0."
**Related:** IRQ (Interrupt Request), MSI-X, NUMA (non-uniform memory access), CPU pinning
**Plain:** A setting that decides which of the computer's processors handle signals from a particular device.
**Simple:** Assigning each checkout lane to particular shop staff, so one cashier isn't swamped while others idle.

### PCIe hotplug (hot-plug, hot-swap)
**Meaning:** The ability to add or remove a PCIe device while the system runs; the slot or port signals presence changes and the OS enumerates or tears down the device and its driver. Drivers must handle surprise removal cleanly.
**Usage:** "The NVMe drive is hotplug-capable, so test that remove() runs cleanly when someone yanks it from the bay."
**Related:** PCI Express (PCIe), Surprise Removal, Device Enumeration, probe and remove callbacks
**Plain:** Plugging in or pulling out an expansion card or drive while the computer stays on. The system notices the change and starts or stops the matching driver.
**Simple:** Swapping a drive in a running server is like changing a light bulb without switching off the whole house.

### port-mapped I/O (PMIO, in/out instructions)
**Meaning:** An x86 mechanism where devices live in a separate 64K I/O address space accessed with special IN and OUT instructions rather than ordinary memory loads and stores. Mostly legacy today; modern devices use memory-mapped I/O.
**Usage:** "That old UART is port-mapped, so use inb() and outb() instead of readl() on the register."
**Related:** MMIO (Memory-Mapped I/O), hardware register, BAR (Base Address Register)
**Plain:** A way for the processor to talk to some devices using a separate set of numbered doors and special commands, instead of ordinary memory addresses. It is mostly used by older hardware.
**Simple:** Instead of mailing letters to street addresses, you pass notes through numbered hatches in a separate wall.

### DMA attack (Thunderbolt DMA attack)
**Meaning:** An attack where a malicious device on an external PCIe-capable port such as Thunderbolt uses direct memory access to read or write system memory, bypassing the OS. IOMMU-based kernel DMA protection is the main defense.
**Usage:** "Enable kernel DMA protection so a rogue Thunderbolt dock cannot do a DMA attack on a locked laptop."
**Related:** DMA (Direct Memory Access), IOMMU (Input-Output Memory Management Unit), Thunderbolt, DMA Remapping
**Plain:** An attack where a harmful gadget plugged into a fast port reads or changes the computer's memory directly, without the operating system checking. Hardware memory guards stop it.
**Simple:** A visitor plugging into your laptop's port and walking straight into the vault, skipping the front desk.

### USB endpoint (control, bulk, interrupt, isochronous)
**Meaning:** An addressable data channel on a USB device, described in its descriptors, with a direction and a transfer type: control, bulk, interrupt or isochronous. Drivers send and receive data by submitting transfers to specific endpoints.
**Usage:** "The sensor streams over a bulk IN endpoint, but configuration goes through endpoint zero."
**Related:** USB descriptor, USB driver (URB), USB enumeration
**Plain:** A USB device has several numbered channels, each for one direction and one kind of traffic, such as settings, big files or steady audio. Software talks to the device through these channels.
**Simple:** Like separate counters at a post office: one for questions, one for parcels, one for urgent letters.

### PCI vendor ID and device ID (VID/DID)
**Meaning:** Two 16-bit numbers in a PCI/PCIe device's configuration space identifying its manufacturer and model. The OS matches them, along with subsystem IDs and class codes, against driver tables to choose which driver binds.
**Usage:** "Add the new board revision's device ID to the pci_device_id table or the driver will never probe."
**Related:** Configuration Space, Hardware IDs, PCI Driver, Device Enumeration
**Plain:** Every expansion card carries two numbers: one for the company that made it and one for the model. The system reads them to pick the right driver.
**Simple:** Like a barcode on a product telling the shop the brand and exact model, so it lands on the right shelf.

### posted write flush (MMIO read-back)
**Meaning:** PCI memory writes are posted: the CPU continues before the write reaches the device. Reading back a register on the same device forces earlier writes to complete, a common pattern before delays or when ordering matters.
**Usage:** "Do a dummy read of the status register after disabling interrupts, otherwise the posted write may still be in flight."
**Related:** MMIO (Memory-Mapped I/O), Memory Barrier, hardware register, PCI Express (PCIe)
**Plain:** When the processor sends a setting to a device, it does not wait for it to arrive. Reading something back from the device makes sure the earlier message really got there.
**Simple:** Dropping letters in a postbox, then phoning the recipient: once they answer, you know your letters arrived first.

### streaming DMA mapping (dma_sync)
**Meaning:** A Linux DMA mapping made for a particular transfer of an existing buffer and unmapped afterwards. While mapped, the buffer belongs to the device. To read or reuse it without unmapping, the driver passes ownership with the dma_sync calls for CPU and device.
**Usage:** "Call dma_sync_single_for_cpu before parsing the packet, or ARM hands you stale cache data."
**Related:** DMA direction (to device, from device), coherent DMA, DMA buffer alignment (cache line sharing), IOMMU
**Plain:** A temporary permit for a device to use a piece of memory, with a clear handover each time the processor wants a look.
**Simple:** A shared notebook passed back and forth: only whoever holds it may write, and you hand it over explicitly.

### DMA direction (to device, from device)
**Meaning:** The flag given when mapping or syncing a DMA buffer that says which way data flows. The kernel uses it to clean or invalidate CPU caches and to set IOMMU permissions, so a wrong value can corrupt data on some machines only.
**Usage:** "The receive buffer is mapped to-device, that's why we read zeros on the ARM board."
**Related:** streaming DMA mapping (dma_sync), IOMMU, cache coherence
**Plain:** A label saying whether data goes from memory to the device or from the device into memory.
**Simple:** A one-way sign on a loading ramp: set it wrong and goods get unloaded before the truck is even filled.

### DMA buffer alignment (cache line sharing)
**Meaning:** The rule that a DMA buffer should not share a CPU cache line with other data. On machines without hardware coherence, cache cleaning or invalidation works on whole lines, so a neighbor variable can be lost or stale data written over device results.
**Usage:** "Give that status word its own kmalloc, it shares a cache line with the DMA buffer."
**Related:** streaming DMA mapping (dma_sync), false sharing, cache coherence
**Plain:** Memory a device writes into should not sit right next to other data, or they can overwrite each other.
**Simple:** Two people's notes on one sheet of paper: when one sheet is replaced, the other person's notes vanish too.

### hardware reset (function level reset, FLR)
**Meaning:** Returning a device to a known state, by a device register, a bus reset or PCIe Function Level Reset, which resets one function without disturbing others. Drivers use it to recover hangs and before handing a device to a virtual machine, then reprogram it.
**Usage:** "Do an FLR after the timeout and rebuild the rings, don't just retry the command."
**Related:** device timeout (hung device), device passthrough (PCI passthrough), PCIe capability list
**Plain:** A way to restart just one piece of hardware without restarting the whole computer.
**Simple:** Flipping the breaker for one room instead of cutting power to the whole house.

### register map
**Meaning:** The table of a device's registers with their offsets, bit fields, access types and reset values. A driver is largely written against it, usually as named constants, and Linux's regmap helper can handle the access over MMIO, I2C or SPI.
**Usage:** "Copy the offsets from the register map carefully, one wrong hex digit cost me a day."
**Related:** datasheet (programming manual), bit field and mask (GENMASK, BIT), MMIO
**Plain:** A list of the control points inside a device, saying where each one is and what it does.
**Simple:** The labeled diagram of a mixing desk: which knob sits where and what turning it changes.

### read-modify-write on a register
**Meaning:** Changing some bits of a device register by reading it, altering the value and writing it back. If two threads or an interrupt do this at once, one change is lost, so drivers protect it with a lock and take care with self-clearing bits.
**Usage:** "The ISR and the ioctl both do read-modify-write on CTRL without a lock."
**Related:** race condition (driver race), write-1-to-clear bit (W1C), register map, KeAcquireSpinLock and KeReleaseSpinLock
**Plain:** To flip one setting you copy the whole group of settings, change one and put it back. Two at once can undo each other.
**Simple:** Two people photograph a whiteboard, each adds a line to their copy and redraws it. One line disappears.

### write-1-to-clear bit (W1C)
**Meaning:** A status bit that the hardware sets and software clears by writing a one to it, while writing zero leaves it alone. Writing back a whole read value can therefore clear other pending flags by accident.
**Usage:** "It's W1C, so write only the bit you handled, not the whole status you read."
**Related:** interrupt status register, read-modify-write on a register, register map
**Plain:** A flag inside a device that you switch off by writing a one to it, which surprises many beginners.
**Simple:** A row of "ticket waiting" lamps where pressing a lamp's button turns that one off. Pressing all turns all off.

### interrupt status register
**Meaning:** A device register whose bits say which events are pending. The interrupt handler reads it to learn whether its device raised the interrupt and why, acknowledges those bits and defers the remaining work.
**Usage:** "Read the status register first, and return not-handled if none of our bits are set."
**Related:** write-1-to-clear bit (W1C), shared interrupt, hard IRQ handler
**Plain:** A small panel in a device that tells the system why it is asking for attention.
**Simple:** Your phone buzzes, and you check the notification list to see whether it was a call, a message or nothing for you.

### device timeout (hung device)
**Meaning:** The case where hardware does not finish an operation or answer in the expected time. A driver must never wait forever: it bounds every poll and wait, then reports an error, resets the device and completes the outstanding requests.
**Usage:** "That while loop has no timeout, so a hung device takes the whole CPU with it."
**Related:** hardware reset (function level reset, FLR), busy waiting (polling loop, udelay), watchdog driver (/dev/watchdog)
**Plain:** The hardware stops responding, and the software must notice, give up waiting and try to revive it.
**Simple:** If a vending machine takes your coin and does nothing, you don't stand there all week. You press the refund.

### PCI bridge and root port
**Meaning:** A bridge connects one PCI bus to another. In PCIe a root port is the bridge at the processor side from which a link to a device or switch starts. Errors, power states and address windows at these points affect every device below.
**Usage:** "The AER messages come from the root port, so look at the device behind it."
**Related:** PCIe capability list, link training, IOMMU group
**Plain:** Connection points inside a computer that link expansion devices to the processor.
**Simple:** A junction on a water pipe: a problem there is felt at every tap further along.

### PCIe capability list
**Meaning:** A linked list in a device's configuration space where each entry describes an optional feature such as MSI-X, power management or error reporting. Drivers search it with helper functions rather than using fixed offsets, and broken hardware can loop or lie.
**Usage:** "Walk the capability list to find MSI-X, don't hardcode the offset."
**Related:** configuration space, MSI-X, hardware reset (function level reset, FLR)
**Plain:** A chain of short records in a device that lists its extra features.
**Simple:** A treasure hunt where each clue names one feature and points to where the next clue is.

### link training
**Meaning:** The automatic negotiation when a high speed link such as PCIe comes up, in which both ends synchronize and agree on speed and lane width. Signal problems can make a link train slower or narrower than expected, or not at all.
**Usage:** "The card trained at x1 instead of x16, so reseat it before you profile the driver."
**Related:** PCI bridge and root port, PCIe lane, hot plug
**Plain:** Two connected parts test the line between them and settle on the fastest way both can reliably talk.
**Simple:** Two people on a bad phone call try talking fast, then slow down until both understand each other.

### GPIO pin
**Meaning:** A general purpose input or output line on a chip. A driver can read its level, drive it high or low, or have it raise an interrupt on a change, typically to reset a device, enable power or detect a button.
**Usage:** "Toggle the reset GPIO pin low for a moment before talking to the chip."
**Related:** GPIO controller driver, edge-triggered vs level-triggered interrupt, device tree
**Plain:** A single wire on a chip that software can switch on or off, or watch for a signal.
**Simple:** A light switch and a doorbell button in one wire: you can flip it, or wait for someone to press it.

### I2C (Inter-Integrated Circuit)
**Meaning:** A two-wire serial bus with a data and a clock line, shared by a controller and several addressed chips. Drivers use it for sensors, power chips and other low speed parts. A missing acknowledgment usually means wrong address, no power or a wiring fault.
**Usage:** "The chip doesn't ACK on I2C, check that its regulator is on first."
**Related:** I2C bus driver (adapter), SPI (Serial Peripheral Interface), device tree
**Plain:** A simple connection using two wires that lets a main chip talk to several small chips one at a time.
**Simple:** A teacher calls a student by number, and only that one answers while everyone shares the same room.

### SPI (Serial Peripheral Interface)
**Meaning:** A synchronous serial bus with clock, data out, data in and a chip select line per device. It is full duplex and much faster than I2C, with no built-in acknowledgment, so a driver must verify that the chip is actually there, for example by reading an ID.
**Usage:** "All reads come back as 0xFF over SPI, so nobody is driving the data line."
**Related:** SPI controller driver, I2C (Inter-Integrated Circuit), DMA
**Plain:** A fast wired connection between chips, where the main chip picks one partner and both send data at once.
**Simple:** Two people pass notes both ways at the same moment, and a tap on the shoulder picks who takes part.

### Thunderbolt and USB4
**Meaning:** High speed external links that can tunnel PCIe, so a plugged-in device may behave like an internal card with DMA access. Drivers must survive surprise removal, where register reads return all ones, and systems use authorization and the IOMMU against hostile devices.
**Usage:** "On a Thunderbolt dock, treat all-ones from a register as the card being gone."
**Related:** Kernel DMA Protection, IOMMU group, hot plug
**Plain:** Fast external ports that can connect devices almost as if they were inside the computer, which brings risks too.
**Simple:** A side door that leads straight into the workshop: handy for big machines, so you check who comes through.

### Kernel DMA Protection
**Meaning:** A Windows feature that uses the IOMMU to stop externally connected PCIe devices, such as Thunderbolt ones, from reaching memory they were not given. Devices whose drivers do not support DMA remapping are blocked by default until an authorized user signs in or unlocks the screen.
**Usage:** "Our Thunderbolt card only starts after login, because the driver doesn't declare DMA remapping support."
**Related:** IOMMU, Thunderbolt and USB4, DMA remapping
**Plain:** A guard in Windows that keeps plugged-in devices from reading memory they have no business reading.
**Simple:** A delivery person may drop parcels at the one assigned shelf but cannot wander into the other rooms.

### RDMA (remote direct memory access)
**Meaning:** A technique where a network adapter moves data directly between application memory on two machines, bypassing the remote CPU and much of the kernel. The driver registers and pins memory regions and sets up queues, while the data path often runs from user space.
**Usage:** "Registering memory is the expensive part of RDMA, so reuse the regions."
**Related:** peer-to-peer DMA (P2PDMA), NIC driver (network adapter driver), InfiniBand
**Plain:** One computer's network card writes data straight into another computer's memory without bothering its processor.
**Simple:** A courier with a key to your pantry shelf who restocks it without ringing the bell.

### device passthrough (PCI passthrough)
**Meaning:** Giving a virtual machine direct control of a physical device, whose guest driver then talks to it without emulation. The IOMMU confines its DMA to the guest's memory, and on Linux the host binds the device to vfio-pci first.
**Usage:** "Bind the card to vfio-pci on the host and pass it through, then test our driver in the guest."
**Related:** IOMMU group, KVM (Kernel-based Virtual Machine), hardware reset (function level reset, FLR)
**Plain:** A virtual computer gets one real piece of hardware all to itself, such as a graphics card.
**Simple:** Lending one real kitchen stove to a single tenant instead of letting everyone share it through a helper.

### IOMMU group
**Meaning:** The smallest set of devices that the IOMMU can isolate from the rest. Devices that could reach each other's DMA without passing through the IOMMU share a group, and passthrough must hand over the whole group together.
**Usage:** "The GPU shares an IOMMU group with its audio function, so both go to the guest."
**Related:** device passthrough (PCI passthrough), IOMMU, PCI bridge and root port
**Plain:** A bundle of devices that cannot be fenced off from each other, so they must be given away together.
**Simple:** Rooms connected by an unlocked inner door can only be rented to the same tenant.

### peer-to-peer DMA (P2PDMA)
**Meaning:** A transfer in which one PCIe device reads or writes another's memory directly, without staging the data in system RAM, for example from a storage device to a GPU or NIC. It works only where the PCIe topology and IOMMU settings allow it.
**Usage:** "P2PDMA only works here if both cards sit behind the same switch."
**Related:** RDMA (remote direct memory access), PCI bridge and root port, IOMMU
**Plain:** Two devices pass data straight to each other without stopping at the computer's main memory.
**Simple:** Two neighbors hand a box over the fence instead of both driving to the post office.

### JTAG (hardware debugger)
**Meaning:** A hardware debug interface that lets an external probe halt processor cores, read memory and registers and set breakpoints, independent of the running software. It is used for bring-up and for hangs where no kernel debugger can respond, and production devices often disable it.
**Usage:** "The board freezes before the console is up, so hook up the JTAG probe."
**Related:** logic analyzer, early boot debugging (early printk), kernel debugger
**Plain:** A special connector that lets engineers stop the processor and look inside it from outside.
**Simple:** A surgeon's camera that can look inside even when the patient cannot say anything.

### logic analyzer
**Meaning:** An instrument that records digital signals on wires over time and can decode protocols such as I2C, SPI or UART. It shows what really happened on the bus, which settles whether the driver sent the wrong thing or the chip answered wrongly.
**Usage:** "Put the logic analyzer on the SPI lines, the clock polarity looks wrong to me."
**Related:** JTAG (hardware debugger), SPI (Serial Peripheral Interface), I2C (Inter-Integrated Circuit), oscilloscope
**Plain:** A device that records the electrical signals between chips so you can see who said what and when.
**Simple:** A recording of a phone call that ends the argument over who said the wrong number.
