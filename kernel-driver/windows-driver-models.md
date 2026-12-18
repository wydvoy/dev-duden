### WDM (Windows Driver Model)
**Meaning:** An older model for Windows kernel drivers with support for Plug and Play and power management. For new drivers Microsoft recommends KMDF or UMDF instead.
**Usage:** The driver used WDM to register its AddDevice callback with the PnP manager.
**Related:** KMDF, UMDF, IRP, PDO, FDO

### KMDF (Kernel-Mode Driver Framework)
**Meaning:** A higher-level framework built on WDM that simplifies driver development with predefined callback interfaces.
**Usage:** Developers often start with KMDF instead of raw WDM to reduce boilerplate code.
**Related:** WDM, IOCTL, Driver Entry

### UMDF (User-Mode Driver Framework)
**Meaning:** A framework that allows drivers to run in user mode for improved stability and security.
**Usage:** A driver for a simple USB device can be written with UMDF, so that it runs in a driver host process instead of in the kernel.
**Related:** WDM, Driver Unload, IRP

### Driver Stack
**Meaning:** The layered drivers that handle the requests for one device. The bus driver's PDO is at the bottom, the function driver's FDO is above it, and filter drivers can sit above or below the FDO.
**Usage:** The filter driver attaches to the top of the storage device stack.
**Related:** PDO, FDO, Filter Driver, PnP

### PDO (Physical Device Object)
**Meaning:** The device object at the bottom of a device stack. The bus driver creates one for each device that it finds on its bus.
**Usage:** The port driver queries the PDO to determine the device's capabilities.
**Related:** FDO, Bus Driver, Device Tree

### FDO (Functional Device Object)
**Meaning:** The device object that the function driver creates for a device. It sits above the PDO in the device stack and belongs to the main driver of the device.
**Usage:** In its AddDevice routine, the function driver creates the FDO with IoCreateDevice and attaches it above the PDO.
**Related:** PDO, Function Driver, Device Stack

### IRP (I/O Request Packet)
**Meaning:** The fundamental I/O data structure that represents a request from a driver or system component.
**Usage:** The disk driver completes the IRP after finishing the read operation.
**Related:** Stack Location, Completion Routine, Major Function

### IOCTL (Input/Output Control)
**Meaning:** A mechanism for sending device-specific control codes to a driver. On Linux and other Unix systems, ioctl is a system call.
**Usage:** DeviceIoControl with IOCTL_DISK_GET_DRIVE_GEOMETRY returns the geometry of the disk.
**Related:** FSCTL, Major Function, Dispatch Routine

### FSCTL (File System Control)
**Meaning:** A type of IOCTL specific to file system operations.
**Usage:** FSCTL_SET_ZERO_DATA instructs the file system to zero out a range of bytes.
**Related:** IOCTL, File System, Driver Unload

### Driver Entry
**Meaning:** The initial function called when a driver is loaded; the entry point for initialization.
**Usage:** DriverEntry registers the dispatch routines and the AddDevice routine, and AddDevice later creates the device object.
**Related:** Driver Unload, Device Object, Registry

### Driver Unload
**Meaning:** The function that is called before a driver is unloaded from memory. It must free the driver-wide resources that DriverEntry created.
**Usage:** DriverUnload frees the memory that DriverEntry allocated. A PnP driver deletes its device objects earlier, when it handles IRP_MN_REMOVE_DEVICE.
**Related:** Driver Entry, Device Object, Pool Tagging

### SCM (Service Control Manager)
**Meaning:** The Windows component that manages installed services and drivers.
**Usage:** SCM starts all services and drivers with the start type SERVICE_AUTO_START during boot and reads their settings from the registry.
**Related:** INF, Service Table, Start Type

### INF (Information File)
**Meaning:** A text file that describes how to install a driver package, with its files, hardware IDs and registry settings. The signature is not in the INF file but in the catalog file (.cat).
**Usage:** The INF file specifies the service type, start type, and registry settings.
**Related:** SCM, Driver Configuration, Hardware IDs

### Device Object
**Meaning:** Kernel structure representing a device; dispatch routines operate on device objects.
**Usage:** A PnP driver creates its device object in the AddDevice routine using IoCreateDevice.
**Related:** Driver Entry, Stack Location, Power IRP

### Stack Location
**Meaning:** The part of an IRP that belongs to one driver in the device stack. It holds the major and minor function codes and the parameters of the operation.
**Usage:** Each driver processes the stack location matching its position in the device stack.
**Related:** IRP, Major Function, Minor Function

### Completion Routine
**Meaning:** A function called when an IRP completes, allowing the driver to inspect the final status.
**Usage:** A filter driver sets a completion routine with IoSetCompletionRoutine before it passes the IRP down, so that it can check the result of the lower drivers.
**Related:** IRP, Stack Location, I/O Status Block

### PnP (Plug and Play)
**Meaning:** The system for detecting, configuring, and managing hardware devices at runtime.
**Usage:** The driver creates its device object in AddDevice and handles the PnP requests in its dispatch routine for IRP_MJ_PNP.
**Related:** Power IRP, Device Stack, Bus Driver

### Dispatch Routine
**Meaning:** A driver function that handles IRPs with a certain major function code. The driver registers it in its driver object, so it is used for all device objects of the driver.
**Usage:** The driver's read dispatch routine processes IRP_MJ_READ major functions.
**Related:** Major Function, IRP, Device Object

### Major Function
**Meaning:** The IRP major code that indicates the type of I/O operation (e.g., IRP_MJ_READ).
**Usage:** IRP_MJ_DEVICE_CONTROL maps to IOCTL handling in the dispatch.
**Related:** Minor Function, Dispatch Routine, IRP

### Minor Function
**Meaning:** The IRP minor code that further specifies the operation within a major function.
**Usage:** IRP_MN_SET_POWER is a minor function of IRP_MJ_POWER that sets the power state of a device or reports a new system power state.
**Related:** Major Function, Stack Location, IRP

### Registry
**Meaning:** The hierarchical storage used by Windows to store driver configuration and settings.
**Usage:** Driver parameters are stored under HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services.
**Related:** Driver Configuration, Device Registry Key, Start Type

### Service Table
**Meaning:** A list in a user-mode service program that assigns a ServiceMain function to each service name. It is an array of SERVICE_TABLE_ENTRY structures and does not contain drivers.
**Usage:** At startup the service program passes its service table to StartServiceCtrlDispatcher.
**Related:** SCM, Start Type

### Driver Configuration
**Meaning:** Settings that control driver behavior at runtime, read from the registry.
**Usage:** The driver reads its configuration values in DriverEntry using RtlQueryRegistryValues.
**Related:** Registry, Device Registry Key, Parameter Registry Value

### Device Tree
**Meaning:** The hierarchical representation of all devices in the system; used by PnP.
**Usage:** The PnP manager asks each bus driver for its child devices with IRP_MN_QUERY_DEVICE_RELATIONS and adds them to the device tree.
**Related:** PnP, Hardware IDs, Compatible IDs

### Hardware IDs
**Meaning:** Strings that identify a device's hardware; used by PnP to match drivers.
**Usage:** The INF file lists hardware IDs to associate the driver with compatible devices.
**Related:** Device Tree, Compatible IDs, Vendor ID

### Compatible IDs
**Meaning:** Alternative identifiers that a device may report; drivers can match on these.
**Usage:** Windows uses the compatible IDs to find a driver package when no package matches the hardware IDs of the device.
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
**Usage:** An antivirus product uses a file system minifilter driver to scan files when programs open them.
**Related:** Function Driver, Device Stack, Pdo Fdo Relationship

### Volume Device Object
**Meaning:** A device object representing a mounted volume; file system drivers create these.
**Usage:** The file system driver creates a volume device object when a volume is mounted.
**Related:** File System, Device Object, Instance Setup

### Symlink (Symbolic Link)
**Meaning:** A kernel object that provides an alias from one device name to another.
**Usage:** The driver creates a symlink to expose a device name to user mode.
**Related:** Dos Device, Device Object, IoCreateSymbolicLink

### Dos Device
**Meaning:** A namespace mapping from MS-DOS device names to Windows device names.
**Usage:** The drive letter C: is a DOS device name, and in the kernel it is the symbolic link \DosDevices\C: to the device of the volume.
**Related:** Symlink, Device Object, Volume Device Object

### Device Registry Key
**Meaning:** A registry key that stores settings for one device instance, also called the hardware key. It is separate from the service key, which holds settings for the whole driver.
**Usage:** The driver opens the key with IoOpenDeviceRegistryKey and PLUGPLAY_REGKEY_DEVICE to read the settings of one device.
**Related:** Registry, Start Type, Error Control

### Start Type
**Meaning:** Specifies when a driver or service is started (boot, system, automatic, manual, disabled).
**Usage:** The INF file of a PnP driver usually sets the start type to SERVICE_DEMAND_START, so that the driver is loaded when its device is found.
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
**Meaning:** A cache of fixed-size memory blocks that a driver allocates and frees often; reduces pool allocation overhead.
**Usage:** The driver creates a lookaside list for its request contexts in DriverEntry.
**Related:** Pool Allocation, Device Extension, DriverEntry

### Mapped User Buffer
**Meaning:** A user-mode buffer that has been mapped into kernel space.
**Usage:** The driver maps the user buffer to access data via virtual addresses.
**Related:** User Space, Kernel Space, MDL

### Special Pool
**Meaning:** A Driver Verifier option that puts each pool allocation of a driver on its own page next to inaccessible pages. By default an overflow or a use after free crashes at once, and an underflow is found when the memory is freed.
**Usage:** Drivers experiencing use-after-free issues are often run with special pool enabled.
**Related:** Pool Corruption, Use-After-Free, Driver Verifier

### Pool Corruption
**Meaning:** Damage to the pool heap metadata; commonly caused by buffer overflows or double frees.
**Usage:** The system crashes with BAD_POOL_HEADER (0x19) when it finds pool corruption.
**Related:** Special Pool, Use-After-Free, Kernel Bugcheck

### Use-After-Free
**Meaning:** A bug where code continues to use a pointer after the memory has been freed.
**Usage:** Kernel use-after-free often results in unpredictable behavior or crashes.
**Related:** Pool Corruption, Special Pool, Driver Verifier

### DMA (Direct Memory Access)
**Meaning:** A mechanism that allows hardware subsystems to access system memory independently of the CPU.
**Usage:** A network card with bus-master DMA reads the data to send directly from memory, and the driver only gives it the addresses.
**Related:** IOMMU, MSI, Scatter-Gather List

### ACPI (Advanced Configuration and Power Interface)
**Meaning:** An open standard for how the firmware describes the hardware and its power management to the operating system. The firmware provides this information in several tables.
**Usage:** The OS uses ACPI to determine the device's power states and registers.
**Related:** Firmware, Power Management, D-state mapping

### UEFI (Unified Extensible Firmware Interface)
**Meaning:** A modern firmware interface that replaces BIOS; provides boot services and runtime services.
**Usage:** UEFI drivers use EFI_HANDLE and EFI_SYSTEM_TABLE instead of Windows kernel structures.
**Related:** BIOS, Firmware, Boot Services

### Driver Signature
**Meaning:** A cryptographic signature that shows who signed a driver and that it was not changed afterwards.
**Usage:** Since Windows 10 version 1607, a new kernel driver loads by default only if Microsoft signed it through the Hardware Dev Center.
**Related:** Code Signing, Certificate, WHQL

### Test Signing
**Meaning:** A Windows boot option for development that lets drivers signed with a test certificate load; 64-bit Windows still refuses unsigned drivers.
**Usage:** The bcdedit /set testsigning on command enables test signing mode.
**Related:** Driver Signature, WHQL, Certification

### WHQL (Windows Hardware Quality Labs)
**Meaning:** Microsoft's certification program that tests and signs hardware drivers for compatibility.
**Usage:** WHQL-signed drivers are trusted to load without test signing enabled.
**Related:** Driver Signature, Certification, HLK

### HVCI (Hypervisor-Protected Code Integrity)
**Meaning:** A security feature, also called memory integrity, that checks kernel code in an environment isolated by the hypervisor. Kernel memory becomes executable only after this check, and executable pages are never writable.
**Usage:** HVCI forces all kernel-mode code to be signed and validated at runtime.
**Related:** Code Integrity, CET, Kernel Security

### CI (Code Integrity)
**Meaning:** Windows security feature that ensures only signed drivers and binaries can execute in kernel mode.
**Usage:** CI enforces driver signature requirements and blocks vulnerable drivers.
**Related:** HVCI, Driver Signature, Kernel Security

### PPL (Protected Process Light)
**Meaning:** A Windows feature that marks a process as protected, preventing debugging and code modification.
**Usage:** Antivirus services and LSASS can run as PPL, so that even an administrator cannot inject code into them.
**Related:** DRM, Kernel Protection, Anti-Tamper

### Driver Stack Attachment
**Meaning:** The process of adding a driver's device object to the top of a device stack. Function drivers and filter drivers both do this.
**Usage:** In its AddDevice routine, the filter driver uses IoAttachDeviceToDeviceStack to attach its device object to the stack of the device.
**Related:** Filter Driver, Device Stack, Pdo Fdo Relationship

### Pdo Fdo Relationship
**Meaning:** The relationship between a physical device object and its corresponding functional device object.
**Usage:** The bus driver creates a PDO for each child device, and the function driver creates an FDO and attaches it above the PDO.
**Related:** Function Driver, Bus Driver, Device Stack
