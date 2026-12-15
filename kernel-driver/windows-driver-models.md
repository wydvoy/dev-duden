### WDM (Windows Driver Model)
**Meaning:** The original Windows driver architecture providing kernel-mode API for device communication.
**Usage:** The driver used WDM to register its AddDevice callback with the PnP manager.
**Related:** KMDF, UMDF, IRP, PDO, FDO

### KMDF (Kernel-Mode Driver Framework)
**Meaning:** A higher-level framework built on WDM that simplifies driver development with predefined callback interfaces.
**Usage:** Developers often start with KMDF instead of raw WDM to reduce boilerplate code.
**Related:** WDM, IOCTL, Driver Entry

### UMDF (User-Mode Driver Framework)
**Meaning:** A framework that allows drivers to run in user mode for improved stability and security.
**Usage:** The audio driver was converted from WDM to UMDF to simplify interrupt handling.
**Related:** WDM, Driver Unload, IRP

### Driver Stack
**Meaning:** A series of layered devices where each adds its own functionality, with the function device object (FDO) at the top.
**Usage:** The filter driver attaches to the top of the storage device stack.
**Related:** PDO, FDO, Filter Driver, PnP

### PDO (Physical Device Object)
**Meaning:** Represents the physical device; the operating system creates this object for each hardware device.
**Usage:** The port driver queries the PDO to determine the device's capabilities.
**Related:** FDO, Bus Driver, Device Tree

### FDO (Functional Device Object)
**Meaning:** Represents a device instance; drivers create FDOs to manage logical devices.
**Usage:** The function driver creates an FDO after parsing the device tree.
**Related:** PDO, Function Driver, Device Stack

### IRP (I/O Request Packet)
**Meaning:** The fundamental I/O data structure that represents a request from a driver or system component.
**Usage:** The disk driver completes the IRP after finishing the read operation.
**Related:** Stack Location, Completion Routine, Major Function

### IOCTL (Input/Output Control)
**Meaning:** A mechanism for sending device-specific control codes to a driver.
**Usage:** DeviceIoControl with FSCTL_GET_RETRIEVAL_POINTERS retrieves file layout information.
**Related:** FSCTL, Major Function, Dispatch Routine

### FSCTL (File System Control)
**Meaning:** A type of IOCTL specific to file system operations.
**Usage:** FSCTL_SET_ZERO_DATA instructs the file system to zero out a range of bytes.
**Related:** IOCTL, File System, Driver Unload

### Driver Entry
**Meaning:** The initial function called when a driver is loaded; the entry point for initialization.
**Usage:** DriverEntry registers the dispatch routines and creates the device object.
**Related:** Driver Unload, Device Object, Registry

### Driver Unload
**Meaning:** The function called when a driver is removed; must clean up all resources.
**Usage:** DriverUnload removes the device object and frees allocated pools.
**Related:** Driver Entry, Device Object, Pool Tagging

### SCM (Service Control Manager)
**Meaning:** The Windows component that manages installed services and drivers.
**Usage:** SCM starts the driver service during boot based on the INF file.
**Related:** INF, Service Table, Start Type

### INF (Information File)
**Meaning:** A text file that describes how to install a driver; contains driver signature and configuration.
**Usage:** The INF file specifies the service type, start type, and registry settings.
**Related:** SCM, Driver Configuration, Hardware IDs

### Device Object
**Meaning:** Kernel structure representing a device; dispatch routines operate on device objects.
**Usage:** The driver creates a device object in DriverEntry using IoCreateDevice.
**Related:** Driver Entry, Stack Location, Power IRP

### Stack Location
**Meaning:** The part of an IRP that describes the caller and the operation to perform.
**Usage:** Each driver processes the stack location matching its position in the device stack.
**Related:** IRP, Major Function, Minor Function

### Completion Routine
**Meaning:** A function called when an IRP completes, allowing the driver to inspect the final status.
**Usage:** The driver sets a completion routine to synchronize with the I/O system.
**Related:** IRP, Stack Location, I/O Status Block

### PnP (Plug and Play)
**Meaning:** The system for detecting, configuring, and managing hardware devices at runtime.
**Usage:** The driver handles PnP IRPs in its AddDevice and dispatch routines.
**Related:** Power IRP, Device Stack, Bus Driver

### Power IRP
**Meaning:** An IRP related to power management; IRP_MJ_POWER major code.
**Usage:** The driver must handle Power IRPs to transition the device through D0-D3 states.
**Related:** PnP, Device Power State, IRP_MJ_POWER

### Dispatch Routine
**Meaning:** A driver function that handles IRPs for a specific device object and major function code.
**Usage:** The driver's read dispatch routine processes IRP_MJ_READ major functions.
**Related:** Major Function, IRP, Device Object

### Major Function
**Meaning:** The IRP major code that indicates the type of I/O operation (e.g., IRP_MJ_READ).
**Usage:** IRP_MJ_DEVICE_CONTROL maps to IOCTL handling in the dispatch.
**Related:** Minor Function, Dispatch Routine, IRP

### Minor Function
**Meaning:** The IRP minor code that further specifies the operation within a major function.
**Usage:** IRP_MN_SET_DEFAULT is a minor function for power management.
**Related:** Major Function, Stack Location, IRP

### Device Stack Location
**Meaning:** The I/O stack location specific to a device in the driver's device stack.
**Usage:** The driver inspects the device stack location to determine the target device.
**Related:** IRP, Stack Location, Target Device

### Driver Controller
**Meaning:** A component that manages driver loading, unloading, and configuration.
**Usage:** The service controller communicates with the SCM to start drivers.
**Related:** SCM, Service Table, Start Type

### Registry
**Meaning:** The hierarchical storage used by Windows to store driver configuration and settings.
**Usage:** Driver parameters are stored under HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services.
**Related:** Driver Configuration, Device Registry Key, Start Type

### Service Table
**Meaning:** A list of driver entry points and initializations registered with the system.
**Usage:** The service table maps driver names to their entry points.
**Related:** SCM, Driver Entry, Error Control

### Driver Configuration
**Meaning:** Settings that control driver behavior at runtime, read from the registry.
**Usage:** The driver reads its configuration values in DriverEntry using RtlRegistrySearch.
**Related:** Registry, Device Registry Key, Parameter Registry Value

### Device Tree
**Meaning:** The hierarchical representation of all devices in the system; used by PnP.
**Usage:** The driver traverses the device tree to find child devices.
**Related:** PnP, Hardware IDs, Compatible IDs

### Hardware IDs
**Meaning:** Strings that identify a device's hardware; used by PnP to match drivers.
**Usage:** The INF file lists hardware IDs to associate the driver with compatible devices.
**Related:** Device Tree, Compatible IDs, Vendor ID

### Compatible IDs
**Meaning:** Alternative identifiers that a device may report; drivers can match on these.
**Usage:** The driver checks compatible IDs when the primary hardware IDs don't match.
**Related:** Hardware IDs, Device Tree, Driver Binding

### Bus Driver
**Meaning:** A driver that manages devices on a specific bus (PCI, USB, etc.).
**Usage:** The PCI bus driver enumerates all devices on the PCI bus.
**Related:** Device Enumeration, Function Driver, Configuration Space

### Function Driver
**Meaning:** The primary driver for a specific device; implements the device's core functionality.
**Usage:** The function driver for a network adapter handles packet transmission and reception.
**Related:** Device Driver, Bus Driver, Filter Driver

### Filter Driver
**Meaning:** A driver that observes and potentially modifies IRPs as they pass through the device stack.
**Usage:** An antivirus filter driver inspects all IRPs for malicious content.
**Related:** Function Driver, Device Stack, Pdo Fdo Relationship

### Volume Device Object
**Meaning:** A device object representing a mounted volume; file system drivers create these.
**Usage:** The file system driver creates a volume device object when a volume is mounted.
**Related:** File System, Device Object, Instance Setup

### Symlink (Symbolic Link)
**Meaning:** A kernel object that provides an alias from one device name to another.
**Usage:** The driver creates a symlink to expose a device name to user mode.
**Related:** Dos Device, Device Object, CreateSymbolicLink

### Dos Device
**Meaning:** A namespace mapping from MS-DOS device names to Windows device names.
**Usage:** COMMAND.COM uses DOS device names like C: to refer to volumes.
**Related:** Symlink, Device Object, Volume Device Object

### Device Registry Key
**Meaning:** A registry key under the service branch that stores per-driver configuration.
**Usage:** The driver reads its device parameters from its registry key.
**Related:** Registry, Start Type, Error Control

### Start Type
**Meaning:** Specifies when a service is started (boot, system, manual, disabled).
**Usage:** The INF file sets the start type to SERVICE_AUTO_START.
**Related:** Service Table, Error Control, SCM

### Error Control
**Meaning:** Specifies the action the system takes if a driver fails to load.
**Usage:** Error control can be set to error ignored, normal, severe, or critical.
**Related:** Start Type, Service Table, SCM

### Tag
**Meaning:** A four-character code used to identify pool allocations; useful for debugging pool corruption.
**Usage:** The driver allocates pool with tag MyDr to track its allocations.
**Related:** Pool Tagging, Memory Pool, ExAllocatePoolWithTag

### Pool Tagging
**Meaning:** The practice of assigning a unique four-character tag to each pool allocation.
**Usage:** Pool tagging helps identify the source of memory leaks and corruption.
**Related:** Tag, Pool Allocation, Driver Debugging

### Lookaside List
**Meaning:** A cache of frequently allocated kernel objects; reduces pool allocation overhead.
**Usage:** The driver creates a lookaside list for device extensions.
**Related:** Pool Allocation, Device Extension, DriverEntry

### MDL (Memory Descriptor List)
**Meaning:** Describes a physical memory region; used for I/O operations involving user buffers.
**Usage:** The driver builds an MDL for the user buffer before calling CopyBufferToMDL.
**Related:** User Buffer, I/O Operations, MmBuildMdlForNonPagedPool

### Mapped User Buffer
**Meaning:** A user-mode buffer that has been mapped into kernel space.
**Usage:** The driver maps the user buffer to access data via virtual addresses.
**Related:** User Space, Kernel Space, MDL

### Special Pool
**Meaning:** A pool tracking mechanism that detects buffer overflows and underflows by placing memory at high addresses.
**Usage:** Drivers experiencing use-after-free issues are often run with special pool enabled.
**Related:** Pool Corruption, Use-After-Free, Driver Verifier

### Pool Corruption
**Meaning:** Damage to the pool heap metadata; commonly caused by buffer overflows or double frees.
**Usage:** The system crashes with MEMORY_CORRUPTION_USER_MODE if pool corruption is detected.
**Related:** Special Pool, Use-After-Free, Kernel Bugcheck

### Use-After-Free
**Meaning:** A bug where code continues to use a pointer after the memory has been freed.
**Usage:** Kernel use-after-free often results in unpredictable behavior or crashes.
**Related:** Pool Corruption, Special Pool, Driver Verifier

### DMA (Direct Memory Access)
**Meaning:** A mechanism that allows hardware subsystems to access system memory independently of the CPU.
**Usage:** The driver programs the DMA controller to transfer data to the network card.
**Related:** IOMMU, MSI, Scatter-Gather List

### IOMMU (Input-Output Memory Management Unit)
**Meaning:** A hardware unit that provides isolation for DMA devices; prevents unauthorized memory access.
**Usage:** The IOMMU restricts which devices can DMA into which physical memory regions.
**Related:** DMA, Device Isolation, VT-d

### MSI (Message Signaled Interrupt)
**Meaning:** An interrupt mechanism where the device writes a message to a specific memory address to signal an interrupt.
**Usage:** The network card uses MSI-X to signal receive completions.
**Related:** Interrupt, MSIX, Device Driver

### MSI-X
**Meaning:** An extended version of MSI that supports multiple vectors; each vector can have its own trigger address.
**Usage:** The device configures MSI-X vectors through the configuration space.
**Related:** MSI, Interrupt Vector, PCIe

### BAR (Base Address Register)
**Meaning:** A configuration space register that specifies the address and size of a device's memory or I/O region.
**Usage:** The PCIe BAR specifies the 64-bit memory address range for the function.
**Related:** Configuration Space, PCIe, Memory-Mapped I/O

### MMIO (Memory-Mapped I/O)
**Meaning:** A method of accessing device registers by reading/writing to memory addresses.
**Usage:** The driver writes to the control register via MMIO to enable the device.
**Related:** Configuration Space, Register Access, Device Enable

### ACPI (Advanced Configuration and Power Interface)
**Meaning:** A firmware-provided table that describes the system's hardware configuration and power topology.
**Usage:** The OS uses ACPI to determine the device's power states and registers.
**Related:** Firmware, Power Management, D-state mapping

### UEFI (Unified Extensible Firmware Interface)
**Meaning:** A modern firmware interface that replaces BIOS; provides boot services and runtime services.
**Usage:** UEFI drivers use EFI_HANDLE and EFI_SYSTEM_TABLE instead of Windows kernel structures.
**Related:** BIOS, Firmware, Boot Services

### Driver Signature
**Meaning:** A cryptographic signature that validates the driver's authenticity; required for test signing restrictions.
**Usage:** Drivers must be signed with a valid certificate to load on 64-bit Windows.
**Related:** Code Signing, Certificate, WHQL

### Test Signing
**Meaning:** A Windows boot configuration that allows unsigned or test-signed drivers to load.
**Usage:** The bcdedit /set testsigning on command enables test signing mode.
**Related:** Driver Signature, WHQL, Certification

### WHQL (Windows Hardware Quality Labs)
**Meaning:** Microsoft's certification program that tests and signs hardware drivers for compatibility.
**Usage:** WHQL-signed drivers are trusted to load without test signing enabled.
**Related:** Driver Signature, Certification, HLK

### HLK (Hardware Lab Kit)
**Meaning:** A set of tools and tests used to validate hardware compatibility before submitting to WHQL.
**Usage:** The HLK runs automated tests to verify the driver's power management behavior.
**Related:** WHQL, Driver Compatibility, Test Lab

### Secure Boot
**Meaning:** A UEFI feature that ensures only signed binaries execute during the boot process.
**Usage:** Drivers must be signed with a key trusted by Secure Boot to load early in the boot sequence.
**Related:** Firmware, Boot Chain, PKI

### HVCI (Hypervisor-Protected Code Integrity)
**Meaning:** A security feature that protects kernel memory from being modified by unsigned code.
**Usage:** HVCI forces all kernel-mode code to be signed and validated at runtime.
**Related:** Code Integrity, CET, Kernel Security

### CI (Code Integrity)
**Meaning:** Windows security feature that ensures only signed drivers and binaries can execute in kernel mode.
**Usage:** CI enforces driver signature requirements and blocks vulnerable drivers.
**Related:** HVCI, Driver Signature, Kernel Security

### PPL (Protected Process Light)
**Meaning:** A Windows feature that marks a process as protected, preventing debugging and code modification.
**Usage:** DRM and some security drivers use PPL to protect their code integrity.
**Related:** DRM, Kernel Protection, Anti-Tamper

### Kernel Patch Protection (KPP)
**Meaning:** Also known as PatchGuard; a Windows feature that monitors and restricts changes to the kernel.
**Usage:** KPP detects and stops unauthorized modifications to the kernel's core data structures.
**Related:** PatchGuard, Kernel Stability, Security Update

### BYOVD (Bring Your Own Vulnerable Driver)
**Meaning:** A technique where an attacker loads a vulnerable signed driver to execute code in kernel mode.
**Usage:** BYOVD attacks exploit drivers with known vulnerabilities that are signed by trusted CAs.
**Related:** Vulnerable Driver, Kernel Execution, Attack Technique

### Attestation
**Meaning:** The process of verifying a driver's integrity and authenticity before allowing it to load.
**Usage:** The hypervisor may attest the driver's signature before passing control to it.
**Related:** Driver Signature, Secure Boot, Trust Chain

### Driver Stack Attachment
**Meaning:** The process of adding a filter driver to the top of a device stack.
**Usage:** The filter driver uses IoAttachDeviceToDeviceStack to attach to the volume device object.
**Related:** Filter Driver, Device Stack, Pdo Fdo Relationship

### Pdo Fdo Relationship
**Meaning:** The relationship between a physical device object and its corresponding functional device object.
**Usage:** The bus driver creates an FDO for each child device; the function driver binds to the FDO.
**Related:** Function Driver, Bus Driver, Device Stack