### IOMMU (Input-Output Memory Management Unit)
**Meaning:** A hardware unit that provides isolation for DMA devices; prevents unauthorized memory access by peripherals.
**Usage:** The IOMMU restricts which devices can DMA into which physical memory regions.
**Related:** DMA, Device Isolation, VT-d

### MSI (Message Signaled Interrupt)
**Meaning:** An interrupt mechanism where the device writes a message to a specific memory address to signal an interrupt.
**Usage:** The network card uses MSI to signal receive completions to the CPU.
**Related:** Interrupt, Device Driver, CPU Signal

### MSI-X
**Meaning:** An extended version of MSI with up to 2048 vectors instead of 32; each vector has its own address and message data.
**Usage:** The operating system writes the MSI-X vectors into a table in one of the device's memory BARs.
**Related:** MSI, Multiple Vectors, PCIe

### BAR (Base Address Register)
**Meaning:** A PCI/PCIe configuration space register that specifies the address and size of a device's memory or I/O region.
**Usage:** The PCIe 64-bit BAR specifies the memory address range for the function's registers.
**Related:** Configuration Space, PCIe, Memory Region

### MMIO (Memory-Mapped I/O)
**Meaning:** A method of accessing device registers by reading/writing to memory addresses; the CPU accesses device registers as if they were main memory.
**Usage:** The driver writes to the control register via MMIO to enable the device.
**Related:** Register Access, Device Enable, Configuration Space

### Configuration Space
**Meaning:** The PCI configuration space that contains device information including BARs, interrupt lines, and capabilities.
**Usage:** The first 64 bytes (0x00 to 0x3F) are the standard header; PCI has 256 bytes in all and PCIe 4096.
**Related:** Device Enumeration, BARs, Interrupt Lines

### Device Enumeration
**Meaning:** The process by which the BIOS/OS discovers devices on a bus; PCI enumeration scans all possible device functions.
**Usage:** The OS assigns system resources based on the enumeration results.
**Related:** Bus Discovery, Resource Assignment, OS Assignment

### Interrupt Controller
**Meaning:** A hardware component that manages interrupt requests from devices; APIs include APIC and PIC.
**Usage:** The APIC (Advanced Programmable Interrupt Controller) provides per-CPU interrupt routing.
**Related:** APIC, PIC, Interrupt Routing

### IRQ (Interrupt Request)
**Meaning:** A hardware request for CPU attention, sent over an interrupt line or as a message (MSI).
**Usage:** Legacy interrupt lines can be shared between devices, which is one reason MSI replaced them.
**Related:** Hardware Signal, CPU Attention, Unique Line

### Interrupt Vector
**Meaning:** The index into the interrupt descriptor table; maps an IRQ to a specific handler function.
**Usage:** The interrupt vector is programmed in the IDT; used by the kernel to dispatch handlers.
**Related:** IDT, Handler Dispatch, IRQ Mapping

### ISR (Interrupt Service Routine)
**Meaning:** The handler function that executes when an interrupt is received; must complete quickly to avoid latency.
**Usage:** The ISR typically acknowledges the interrupt and defers heavy processing to a bottom half.
**Related:** Interrupt Acknowledgment, Bottom Half, Latency

### Bottom Half
**Meaning:** A deferred interrupt processing mechanism; in Linux, this includes softirqs and tasklets; in Windows, DPCs.
**Usage:** Bottom halves run at a lower priority; ensure the ISR returns quickly.
**Related:** ISR, Deferred Processing, Priority

### Hard IRQ Handler
**Meaning:** The top-half interrupt handler; runs at the device's interrupt level; must be fast and minimal.
**Usage:** The hard IRQ handler acknowledges the interrupt and queues a bottom half for processing.
**Related:** ISR, Top Half, Device Level

### Soft IRQ Handler
**Meaning:** The bottom-half interrupt handler; runs at a lower priority; processes the bulk of the interrupt work.
**Usage:** Softirq handlers must not sleep; work that needs to sleep goes to a workqueue.
**Related:** Bottom Half, Interrupt Context, Non-Real-Time

### DMA Channel
**Meaning:** A dedicated path for DMA transfers; older systems had multiple DMA channels; modern systems use DMA engines.
**Usage:** The DMA controller allocates a channel for the device's exclusive use.
**Related:** DMA Controller, Exclusive Use, Legacy

### DMA Engine
**Meaning:** A modern DMA controller that supports scatter-gather lists; more flexible than legacy DMA channels.
**Usage:** DMA engines are managed by the kernel's DMA API; handle complex transfer patterns.
**Related:** DMA Controller, Scatter-Gather, Complex Transfer

### Scatter-Gather List
**Meaning:** A list of physical memory segments that describe a DMA transfer; allows non-contiguous memory buffers.
**Usage:** The DMA engine programs each segment in the scatter-gather list sequentially.
**Related:** DMA Transfer, Non-Contiguous, Segments

### Coherent DMA
**Meaning:** DMA memory that is kept coherent with the CPU cache; simplifies software management.
**Usage:** Coherent DMA is suitable for buffers that the CPU and device access concurrently.
**Related:** Cache Coherency, CPU/Device Access, Simplified

### Non-Coherent DMA
**Meaning:** DMA memory that is not automatically cache-coherent; requires explicit cache maintenance.
**Usage:** Non-coherent DMA is used for large buffers; software must flush/invalidate the cache.
**Related:** Large Buffers, Cache Maintenance, Explicit

### Cache Flush
**Meaning:** An operation that writes back and invalidates the CPU cache for a given address range; required before DMA transfers.
**Usage:** Cache flush ensures the device sees the most recent data written by the CPU.
**Related:** DMA Transfer, Data Consistency, Write Back

### Cache Invalidate
**Meaning:** An operation that invalidates the CPU cache for a given address range; required after DMA transfers.
**Usage:** Cache invalidate ensures the CPU sees the data written by the device.
**Related:** DMA Transfer, Data Consistency, Invalidate

### TLB (Translation Lookaside Buffer)
**Meaning:** A CPU cache of virtual-to-physical address translations; DMA does not use it, but an IOMMU has its own IOTLB.
**Usage:** Unmapping a DMA buffer requires an IOTLB flush so the device loses access.
**Related:** Page Tables, Mappings, Shootdown

### Page Table
**Meaning:** The data structure that maps virtual addresses to physical addresses.
**Usage:** With an IOMMU, mapping a DMA buffer adds entries to the IOMMU's own page tables, not the CPU's.
**Related:** Virtual-to-Physical, DMA Mapping, Page Entries

### DMA Address
**Meaning:** The address a device uses for DMA, returned by the DMA mapping API; with an IOMMU it is an I/O virtual address, not a physical address.
**Usage:** The DMA address is often different from the CPU virtual address; used by the device.
**Related:** Physical Address, CPU Virtual, Device Use

### CPU Address
**Meaning:** The virtual or physical address that the CPU uses; may differ from the DMA address.
**Usage:** The CPU address is used by the kernel to access the buffer; often mapped via kmap.
**Related:** Virtual Address, Physical, Kernel Access

### DMA Window
**Meaning:** A reserved region of physical memory that devices are allowed to DMA into; enforced by the IOMMU.
**Usage:** The DMA window limits which devices can access which memory regions.
**Related:** IOMMU, Device Isolation, Memory Regions

### Programming Interface
**Meaning:** The set of registers and commands used to configure the DMA controller or engine.
**Usage:** The programming interface varies by DMA controller; include control registers, status registers, and descriptors.
**Related:** DMA Controller, Registers, Descriptors

### Descriptor
**Meaning:** A data structure that describes a DMA transfer; includes source, destination, size, and control fields.
**Usage:** Descriptors are linked together to form a DMA transfer list.
**Related:** DMA Transfer, Linked List, Transfer List

### Ring Buffer
**Meaning:** A circular buffer in DMA memory; used for streaming data between the device and system memory.
**Usage:** The ring buffer uses a head and tail pointer; the device writes data at the tail, the CPU reads from the head.
**Related:** Head/Tail, Streaming Data, Circular Buffer

### Packet Descriptor
**Meaning:** A descriptor that describes a network packet for DMA transfer; used in network drivers.
**Usage:** Packet descriptors include the data buffer address, length, and status flags.
**Related:** Network Driver, Data Buffer, Status Flags

### Queued DMA
**Meaning:** DMA transfers that are queued; the controller processes them in order without CPU intervention.
**Usage:** Queued DMA allows multiple concurrent transfers; improves throughput for storage and network devices.
**Related:** Concurrent Transfers, Storage, Network

### Synchronization
**Meaning:** The coordination between CPU and device DMA operations; includes barriers and completion events.
**Usage:** DMA synchronization ensures the CPU waits for the device to finish before accessing the buffer.
**Related:** CPU/Device, Barriers, Completion

### Completion Event
**Meaning:** A hardware or software event that signals the DMA transfer is complete; used for synchronization.
**Usage:** Completion is signaled by a status bit in the descriptor, a register or an interrupt.
**Related:** Register Bits, Interrupt, Doorbell

### Bus Mastering
**Meaning:** A DMA capability where the device itself controls the bus; modern PCIe devices support bus mastering.
**Usage:** Bus mastering devices can initiate DMA transfers without CPU involvement.
**Related:** Device Initiation, CPU Involvement, PCIe

### DMA Timeout
**Meaning:** A time limit for a DMA transfer; if exceeded, the controller may abort the transfer and generate an error.
**Usage:** DMA timeouts detect hung devices; often result in driver reset or device reinitialization.
**Related:** Hung Device, Driver Reset, Reinitialization

### DMA Error
**Meaning:** An condition where the DMA transfer fails; can be caused by invalid addresses, overflow, or hardware failure.
**Usage:** DMA errors are reported via status registers or interrupt lines.
**Related:** Status Registers, Interrupt Lines, Hardware Failure

### DMA Remapping
**Meaning:** The IOMMU's translation of device DMA addresses to system physical addresses; provides isolation.
**Usage:** DMA remapping ensures that a device can only access authorized memory regions.
**Related:** IOMMU, Device Isolation, Authorized Regions

### SVA (Shared Virtual Addressing)
**Meaning:** A device uses a process's virtual addresses directly, translated by the IOMMU using a PASID.
**Usage:** SVA simplifies DMA by providing a common virtual address space for CPU and device.
**Related:** Heterogeneous Computing, Common VA, CPU/Device

### VMD (Volume Management Device)
**Meaning:** An Intel function in the CPU's root complex that groups NVMe drives behind it, mainly for RAID and hot plug.
**Usage:** With VMD enabled, the operating system needs a VMD driver such as Intel RST to see the NVMe drives.
**Related:** Virtualization, Device Bifurcation, Multiple VMs

### ACS (Access Control Services)
**Meaning:** A PCIe capability that can force peer-to-peer traffic up to the root complex, so the IOMMU can check it.
**Usage:** ACS provides isolation between virtual machines in a virtualized environment.
**Related:** Virtualization, VM Isolation, Access Control

### SR-IOV (Single Root I/O Virtualization)
**Meaning:** A PCIe standard that enables a single PCIe device to appear as multiple separate virtual devices.
**Usage:** SR-IOV allows each virtual function to have its own BAR, interrupt, and DMA resources.
**Related:** Virtual Functions, BAR, Interrupt, DMA Resources

### VF (Virtual Function)
**Meaning:** A lightweight PCIe function created by SR-IOV; shares the physical device's resources but has independent configuration.
**Usage:** Each VF has its own BARs, queues and MSI-X vectors and is usually passed directly to a virtual machine.
**Related:** Physical Function, Independent Config, virtio-net

### PF (Physical Function)
**Meaning:** The primary PCIe function that creates virtual functions via SR-IOV; has full control over the device.
**Usage:** The PF configures the number of VFs; manages allocation of resources to each VF.
**Related:** SR-IOV, VF Configuration, Resource Allocation

### Power Budget
**Meaning:** The maximum power a device can draw from the PCIe bus; enforced by the motherboard firmware.
**Usage:** Exceeding the power budget can cause system instability or thermal throttling.
**Related:** Power, Thermal, System Instability

### Link Width
**Meaning:** The number of PCIe lanes active between two devices; affects bandwidth available for DMA.
**Usage:** Link width is negotiated during link training; x1, x4, x8, x16 are common configurations.
**Related:** Link Training, x1/x4/x8/x16, Bandwidth

### Link Speed
**Meaning:** The data rate of the PCIe link; measured in GT/s (gigatransfers per second).
**Usage:** Link speed is negotiated during link training; Gen1 (2.5 GT/s), Gen2 (5 GT/s), Gen3 (8 GT/s), Gen4 (16 GT/s).
**Related:** Link Training, Gen1/Gen2/Gen3/Gen4, Data Rate

### Electrical Idle
**Meaning:** A low-power link state; the PCIe link enters electrical idle when no data is being transmitted.
**Usage:** Link enters electrical idle after a period of inactivity; reduces power consumption.
**Related:** Power Consumption, Inactivity, Link State

### Latency Tolerance Reporting (LTR)
**Meaning:** A PCIe capability that reports the device's maximum latency tolerance; used for power management.
**Usage:** LTR allows the link to enter low-power states based on the device's tolerance.
**Related:** Power Management, Device Tolerance, Link States

### ASPM (Active State Power Management)
**Meaning:** A PCIe power management feature that transitions the link to low-power states during inactivity.
**Usage:** ASPM can reduce power consumption; aggressive ASPM may cause link instability.
**Related:** Power Consumption, Link Instability, L0/L1 States

### L0 State
**Meaning:** The active state; the PCIe link is fully operational and transmitting data.
**Usage:** L0 is the default link state; no power saving.
**Related:** Active State, Full Operation, No Power Save

### L1 State
**Meaning:** A active power-saving state; the link is powered down but can resume quickly.
**Usage:** L1 provides moderate power savings; exit latency is typically a few microseconds.
**Related:** Power Save, Exit Latency, Microseconds

### L1ss (L1 Substates)
**Meaning:** Refined power states within L1; L1ss provides deeper power savings with longer exit latencies.
**Usage:** L1.1 and L1.2 save more power than L1 at the cost of longer exit times.
**Related:** L1, Power Save, Longer Resume

### D0 Device Power State
**Meaning:** The fully on state for a device; equivalent to D0 in the D-state system.
**Usage:** The device is fully operational; consuming full power.
**Related:** D3, Full On, Power On

### D3 Device Power State
**Meaning:** The device power-off state; equivalent to D3 in the D-state system.
**Usage:** The device consumes minimal power; some context may be retained.
**Related:** D0, Power Off, Minimal Power**
