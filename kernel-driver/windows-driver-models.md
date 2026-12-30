### WDM (Windows Driver Model)
**Meaning:** An older model for Windows kernel drivers with support for Plug and Play and power management. For new drivers Microsoft recommends KMDF or UMDF instead.
**Usage:** The driver used WDM to register its AddDevice callback with the PnP manager.
**Related:** KMDF, UMDF, IRP, PDO
**Plain:** An older way to build Windows drivers (programs that control hardware) that supports plugging devices in and power saving. Microsoft now recommends its newer driver frameworks for new drivers.
**Simple:** An old car with a manual crank still runs fine, but new drivers are told to buy models that start with a button.

### KMDF (Kernel-Mode Driver Framework)
**Meaning:** A higher-level framework built on WDM that simplifies driver development with predefined callback interfaces.
**Usage:** Developers often start with KMDF instead of raw WDM to reduce boilerplate code.
**Related:** WDM, IOCTL, Driver Entry
**Plain:** A toolkit built on top of the older driver model that makes writing Windows drivers easier. It supplies ready-made slots where the driver fills in its own responses.
**Simple:** A cake mix gives you flour, sugar and steps already measured. You just add eggs and choose the frosting.

### UMDF (User-Mode Driver Framework)
**Meaning:** A framework that allows drivers to run in user mode for improved stability and security.
**Usage:** A driver for a simple USB device can be written with UMDF, so that it runs in a driver host process instead of in the kernel.
**Related:** WDM, Driver Unload, IRP
**Plain:** A toolkit that lets drivers run outside the core of Windows, like a regular program. If the driver crashes, the whole computer is less likely to go down.
**Simple:** A food truck cooks outside the restaurant. If its grill catches fire, the main kitchen keeps serving.

### Driver Stack
**Meaning:** The layered drivers that handle the requests for one device. The bus driver's PDO is at the bottom, the function driver's FDO is above it, and filter drivers can sit above or below the FDO.
**Usage:** The filter driver attaches to the top of the storage device stack.
**Related:** PDO, FDO, Filter Driver, PnP
**Plain:** The layers of drivers that handle requests for one device. The bus driver sits at the bottom, the device's main driver above it, and optional filter drivers above or below that.
**Simple:** A letter passes from the mailroom clerk, to the department secretary, to the manager. Each layer handles its part before passing it on.

### PDO (Physical Device Object)
**Meaning:** The device object at the bottom of a device stack. The bus driver creates one for each device that it finds on its bus.
**Usage:** The port driver queries the PDO to determine the device's capabilities.
**Related:** FDO, Bus Driver, Device Tree
**Plain:** The record at the bottom of a device's driver layers. The driver for the connection type, such as the USB driver, creates one for each device it finds.
**Simple:** A school secretary writes a name card for each new student who arrives. Teachers build their class lists on top of those cards.

### FDO (Functional Device Object)
**Meaning:** The device object that the function driver creates for a device. It sits above the PDO in the device stack and belongs to the main driver of the device.
**Usage:** In its AddDevice routine, the function driver creates the FDO with IoCreateDevice and attaches it above the PDO.
**Related:** PDO, Function Driver, Device Stack
**Plain:** The record the device's main driver creates for that device. It sits just above the bottom record in the driver layers.
**Simple:** The front desk gives each new hotel guest a room card; then the guest's own assistant sets up a folder clipped on top of it.

### IRP (I/O Request Packet)
**Meaning:** The fundamental I/O data structure that represents a request from a driver or system component.
**Usage:** The disk driver completes the IRP after finishing the read operation.
**Related:** Stack Location, Completion Routine, Major Function
**Plain:** A package that describes one input or output request, such as reading from a disk. Windows and drivers pass it along to get the work done.
**Simple:** A restaurant order ticket goes from the waiter to the kitchen. The cook marks it done after the dish is ready.

### IOCTL (Input/Output Control)
**Meaning:** A mechanism for sending device-specific control codes to a driver. On Linux and other Unix systems, ioctl is a system call.
**Usage:** DeviceIoControl with IOCTL_DISK_GET_DRIVE_GEOMETRY returns the geometry of the disk.
**Related:** FSCTL, Major Function, Dispatch Routine
**Plain:** A way for a program to send a device-specific command code to a driver, for requests that don't fit simple reading or writing.
**Simple:** Besides play and pause, a TV remote has a special button that only this TV model understands, like switching its picture mode.

### FSCTL (File System Control)
**Meaning:** A type of IOCTL specific to file system operations.
**Usage:** FSCTL_SET_ZERO_DATA instructs the file system to zero out a range of bytes.
**Related:** IOCTL, File System, Driver Unload
**Plain:** A kind of special device command meant specifically for file system operations, such as how files are stored on a disk.
**Simple:** A librarian gets a special request card that only shelving staff understand, like clearing a whole shelf section.

### Driver Entry
**Meaning:** The initial function called when a driver is loaded; the entry point for initialization.
**Usage:** DriverEntry registers the dispatch routines and the AddDevice routine, and AddDevice later creates the device object.
**Related:** Driver Unload, Device Object, Registry
**Plain:** The first function that runs when a driver is loaded. It sets the driver up, telling Windows which functions handle which kinds of requests.
**Simple:** A new employee's first morning: they get a desk, a phone and a list of which calls go to them.

### Driver Unload
**Meaning:** The function that is called before a driver is unloaded from memory. It must free the driver-wide resources that DriverEntry created.
**Usage:** DriverUnload frees the memory that DriverEntry allocated. A PnP driver deletes its device objects earlier, when it handles IRP_MN_REMOVE_DEVICE.
**Related:** Driver Entry, Device Object, Pool Tagging
**Plain:** The function that runs just before a driver is removed from memory. It must release the resources the driver set up when it started.
**Simple:** Before leaving a rented apartment, you return the keys, cancel the internet and empty the fridge.

### SCM (Service Control Manager)
**Meaning:** The Windows component that manages installed services and drivers.
**Usage:** SCM starts all services and drivers with the start type SERVICE_AUTO_START during boot and reads their settings from the registry.
**Related:** INF, Service Table, Start Type
**Plain:** The Windows component that keeps track of installed background services and drivers, and starts them at the right time, such as during boot.
**Simple:** A theater stage manager knows every performer and calls each one on stage at their scheduled moment.

### INF (Information File)
**Meaning:** A text file that describes how to install a driver package, with its files, hardware IDs and registry settings. The signature is not in the INF file but in the catalog file (.cat).
**Usage:** The INF file specifies the service type, start type, and registry settings.
**Related:** SCM, Driver Configuration, Hardware IDs
**Plain:** A text file describing how to install a driver package: which files to copy, which devices it fits and which settings to record. The signature is stored in a separate file.
**Simple:** A furniture assembly sheet lists which parts go where and which model it fits. The store's seal of approval sits on a separate tag.

### Device Object
**Meaning:** Kernel structure representing a device; dispatch routines operate on device objects.
**Usage:** A PnP driver creates its device object in the AddDevice routine using IoCreateDevice.
**Related:** Driver Entry, Stack Location, Power IRP
**Plain:** A record inside Windows that represents one device. Drivers' request-handling functions work on these records.
**Simple:** A gym keeps a membership card for each member. Every request, like booking a class, is handled using that card.

### Stack Location
**Meaning:** The part of an IRP that belongs to one driver in the device stack. It holds the major and minor function codes and the parameters of the operation.
**Usage:** Each driver processes the stack location matching its position in the device stack.
**Related:** IRP, Major Function, Minor Function
**Plain:** The section of a request package that belongs to one driver in the stack. It holds what kind of operation is wanted and its details.
**Simple:** A relay baton has a sticky note for each runner. Each runner reads only their own note before passing it on.

### Completion Routine
**Meaning:** A function called when an IRP completes, allowing the driver to inspect the final status.
**Usage:** A filter driver sets a completion routine with IoSetCompletionRoutine before it passes the IRP down, so that it can check the result of the lower drivers.
**Related:** IRP, Stack Location, I/O Status Block
**Plain:** A function a driver asks to be run when a request it passed down is finished. It lets the driver check how the request turned out.
**Simple:** You hand your shoes to a repair shop and ask them to text you when done, so you can check the work.

### PnP (Plug and Play)
**Meaning:** The system for detecting, configuring, and managing hardware devices at runtime.
**Usage:** The driver creates its device object in AddDevice and handles the PnP requests in its dispatch routine for IRP_MJ_PNP.
**Related:** Power IRP, Device Stack, Bus Driver
**Plain:** The Windows system that notices hardware being added or removed while the computer runs, and sets it up automatically.
**Simple:** You plug in a game controller and the console instantly recognizes it and lets you play, without restarting.

### Dispatch Routine
**Meaning:** A driver function that handles IRPs with a certain major function code. The driver registers it in its driver object, so it is used for all device objects of the driver.
**Usage:** The driver's read dispatch routine processes IRP_MJ_READ major functions.
**Related:** Major Function, IRP, Device Object
**Plain:** A driver function that handles one kind of request, such as reads. The driver registers it once, and it serves all the driver's devices.
**Simple:** A call center routes every billing question to the billing team, no matter which store the customer called about.

### Major Function
**Meaning:** The IRP major code that indicates the type of I/O operation (e.g., IRP_MJ_READ).
**Usage:** IRP_MJ_DEVICE_CONTROL maps to IOCTL handling in the dispatch.
**Related:** Minor Function, Dispatch Routine, IRP
**Plain:** The main code in a request package that says what kind of operation it is, such as reading or writing.
**Simple:** Mail sorted into bins labeled Letters, Packages and Returns. The bin label tells staff the basic job.

### Minor Function
**Meaning:** The IRP minor code that further specifies the operation within a major function.
**Usage:** IRP_MN_SET_POWER is a minor function of IRP_MJ_POWER that sets the power state of a device or reports a new system power state.
**Related:** Major Function, Stack Location, IRP
**Plain:** A second code in a request package that narrows down the exact operation within its main kind.
**Simple:** Inside the Packages bin, a sticker says Fragile or Oversized, telling staff exactly how to handle it.

### Registry
**Meaning:** The hierarchical storage used by Windows to store driver configuration and settings.
**Usage:** Driver parameters are stored under HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services.
**Related:** Driver Configuration, Device Registry Key, Start Type
**Plain:** A large tree of settings where Windows stores configuration, including how drivers should behave.
**Simple:** A filing cabinet with drawers, folders and labeled cards inside, where the office keeps every rule and preference.

### Service Table
**Meaning:** A list in a user-mode service program that assigns a ServiceMain function to each service name. It is an array of SERVICE_TABLE_ENTRY structures and does not contain drivers.
**Usage:** At startup the service program passes its service table to StartServiceCtrlDispatcher.
**Related:** SCM, Start Type
**Plain:** A list inside a background service program that pairs each service name with the function that starts it. It does not include drivers.
**Simple:** A receptionist's sheet says which employee answers which department's calls when the office opens.

### Driver Configuration
**Meaning:** Settings that control driver behavior at runtime, read from the registry.
**Usage:** The driver reads its configuration values in DriverEntry using RtlQueryRegistryValues.
**Related:** Registry, Device Registry Key, Parameter Registry Value
**Plain:** Settings that control how a driver behaves while running. The driver reads them from Windows' settings store.
**Simple:** A coffee machine checks its settings card each morning to know how strong to brew and what size cups to fill.

### Device Tree
**Meaning:** The hierarchical representation of all devices in the system; used by PnP.
**Usage:** The PnP manager asks each bus driver for its child devices with IRP_MN_QUERY_DEVICE_RELATIONS and adds them to the device tree.
**Related:** PnP, Hardware IDs, Compatible IDs
**Plain:** A branching map of every device in the computer, showing which device is connected through which. Windows uses it to manage plug-in hardware.
**Simple:** A family tree shows each grandparent, their children and grandchildren. Each device sits under the one it's plugged into.

### Hardware IDs
**Meaning:** Strings that identify a device's hardware; used by PnP to match drivers.
**Usage:** The INF file lists hardware IDs to associate the driver with compatible devices.
**Related:** Device Tree, Compatible IDs, Vendor ID
**Plain:** Text labels a device reports to describe exactly what hardware it is. Windows uses them to find the right driver.
**Simple:** A shoe box label lists brand, model and size, so the store clerk grabs the exact matching laces.

### Compatible IDs
**Meaning:** Alternative identifiers that a device may report; drivers can match on these.
**Usage:** Windows uses the compatible IDs to find a driver package when no package matches the hardware IDs of the device.
**Related:** Hardware IDs, Device Tree, Driver Binding
**Plain:** Backup labels a device can report besides its exact identity. When no driver matches the exact labels, Windows tries these broader ones.
**Simple:** If the store has no laces for your exact shoe model, the clerk grabs any laces labeled for running shoes.

### Bus Driver
**Meaning:** A driver that manages devices on a specific bus (PCI, USB, etc.).
**Usage:** The PCI bus driver enumerates all devices on the PCI bus.
**Related:** Device Enumeration, Function Driver, Configuration Space
**Plain:** A driver that manages one type of connection, such as USB, and discovers the devices plugged into it.
**Simple:** A power strip notices every plug pushed into its sockets and reports which outlets are now in use.

### Function Driver
**Meaning:** The primary driver for a specific device; implements the device's core functionality.
**Usage:** The function driver for a network adapter handles packet transmission and reception.
**Related:** Device Driver, Bus Driver, Filter Driver
**Plain:** The main driver for a device. It provides what the device actually does, such as sending and receiving network data.
**Simple:** In a band, the lead guitarist plays the song; others help with sound, but the guitarist makes the music.

### Filter Driver
**Meaning:** A driver that observes and potentially modifies IRPs as they pass through the device stack.
**Usage:** An antivirus product uses a file system minifilter driver to scan files when programs open them.
**Related:** Function Driver, Device Stack, Pdo Fdo Relationship
**Plain:** A driver that sits in the stack and watches, and may change, requests passing through to a device.
**Simple:** A mail screener at an office opens incoming packages, checks them, and passes them on or holds back suspicious ones.

### Volume Device Object
**Meaning:** A device object representing a mounted volume; file system drivers create these.
**Usage:** The file system driver creates a volume device object when a volume is mounted.
**Related:** File System, Device Object, Instance Setup
**Plain:** A record representing a mounted disk area (volume). The file system's driver creates it when the volume is made usable.
**Simple:** When a new bookshelf is put up, the librarian makes a card for it before any books get catalogued.

### Symlink (Symbolic Link)
**Meaning:** A kernel object that provides an alias from one device name to another.
**Usage:** The driver creates a symlink to expose a device name to user mode.
**Related:** Dos Device, Device Object, IoCreateSymbolicLink
**Plain:** A small entry that gives a device an extra, easier name pointing to its real name.
**Simple:** A speed dial entry "Mom" points to her full phone number, so you don't have to type the long version.

### Dos Device
**Meaning:** A namespace mapping from MS-DOS device names to Windows device names.
**Usage:** The drive letter C: is a DOS device name, and in the kernel it is the symbolic link \DosDevices\C: to the device of the volume.
**Related:** Symlink, Device Object, Volume Device Object
**Plain:** A naming map that links old-style names like drive letters to the device names Windows uses internally.
**Simple:** Your street address "Apt C" is what visitors use, while the building manager's map knows it as unit 3-West.

### Device Registry Key
**Meaning:** A registry key that stores settings for one device instance, also called the hardware key. It is separate from the service key, which holds settings for the whole driver.
**Usage:** The driver opens the key with IoOpenDeviceRegistryKey and PLUGPLAY_REGKEY_DEVICE to read the settings of one device.
**Related:** Registry, Start Type, Error Control
**Plain:** A settings spot for one particular device, separate from the settings that apply to the driver as a whole.
**Simple:** Each kid in a class has their own locker for personal things, apart from the shared classroom supply closet.

### Start Type
**Meaning:** Specifies when a driver or service is started (boot, system, automatic, manual, disabled).
**Usage:** The INF file of a PnP driver usually sets the start type to SERVICE_DEMAND_START, so that the driver is loaded when its device is found.
**Related:** Service Table, Error Control, SCM
**Plain:** A setting saying when a driver or service starts: during boot, at system start, automatically, only when needed, or never.
**Simple:** Some lights turn on at dawn, some when you walk in, and some stay off until you flip them.

### Error Control
**Meaning:** Specifies the action the system takes if a driver fails to load.
**Usage:** Error control can be set to error ignored, normal, severe, or critical.
**Related:** Start Type, Service Table, SCM
**Plain:** A setting telling Windows how seriously to react if a driver fails to load, from ignoring it to treating it as critical.
**Simple:** If a backup singer is missing, the show goes on; if the lead singer is missing, the concert is cancelled.

### Tag
**Meaning:** A four-character code used to identify pool allocations; useful for debugging pool corruption.
**Usage:** The driver allocates pool with tag MyDr to track its allocations.
**Related:** Pool Tagging, Memory Pool, ExAllocatePoolWithTag
**Plain:** A four-character code a driver attaches to memory it borrows. It helps track down who caused a memory problem.
**Simple:** Each family labels its dishes at a potluck with their initials, so leftovers get back to the right home.

### Pool Tagging
**Meaning:** The practice of assigning a unique four-character tag to each pool allocation.
**Usage:** Pool tagging helps identify the source of memory leaks and corruption.
**Related:** Tag, Pool Allocation, Driver Debugging
**Plain:** Attaching a unique four-character label to every memory block a driver borrows, to trace leaks and damage back to their source.
**Simple:** Every kid writes their name on their lunchbox, so a lunchbox left behind can be traced to its owner.

### Lookaside List
**Meaning:** A cache of fixed-size memory blocks that a driver allocates and frees often; reduces pool allocation overhead.
**Usage:** The driver creates a lookaside list for its request contexts in DriverEntry.
**Related:** Pool Allocation, Device Extension, DriverEntry
**Plain:** A reserve of same-size memory blocks a driver keeps on hand because it borrows and returns them often. This saves asking the system for memory each time.
**Simple:** A café keeps a stack of clean mugs by the counter instead of fetching each one from the back storeroom.

### Mapped User Buffer
**Meaning:** A user-mode buffer that has been mapped into kernel space.
**Usage:** The driver maps the user buffer to access data via virtual addresses.
**Related:** User Space, Kernel Space, MDL
**Plain:** Memory belonging to an ordinary program that has been made reachable from the core of Windows, so a driver can read or write it directly.
**Simple:** A neighbor gives you a window into their garden so you can water their plants without walking around the house.

### Special Pool
**Meaning:** A Driver Verifier option that puts each pool allocation of a driver on its own page next to inaccessible pages. By default an overflow or a use after free crashes at once, and an underflow is found when the memory is freed.
**Usage:** Drivers experiencing use-after-free issues are often run with special pool enabled.
**Related:** Pool Corruption, Use-After-Free, Driver Verifier
**Plain:** A Driver Verifier option that puts each memory block a driver borrows on its own page, surrounded by off-limits space, so most memory mistakes show up quickly.
**Simple:** Each kid gets an island seat with lava around it. Stepping one foot off the island sets off an alarm instantly.

### Pool Corruption
**Meaning:** Damage to the pool heap metadata; commonly caused by buffer overflows or double frees.
**Usage:** The system crashes with BAD_POOL_HEADER (0x19) when it finds pool corruption.
**Related:** Special Pool, Use-After-Free, Kernel Bugcheck
**Plain:** Damage to the hidden bookkeeping that tracks borrowed memory blocks, often caused by writing too far or freeing a block twice.
**Simple:** Someone scribbles over the library's checkout cards, so nobody can tell which books are out, and the system breaks down.

### Use-After-Free
**Meaning:** A bug where code continues to use a pointer after the memory has been freed.
**Usage:** Kernel use-after-free often results in unpredictable behavior or crashes.
**Related:** Pool Corruption, Special Pool, Driver Verifier
**Plain:** A bug where code keeps using memory after it has already given that memory back.
**Simple:** You return a rental car, then later try to drive it again. Someone else now has it, and chaos follows.

### DMA (Direct Memory Access)
**Meaning:** A mechanism that allows hardware subsystems to access system memory independently of the CPU.
**Usage:** A network card with bus-master DMA reads the data to send directly from memory, and the driver only gives it the addresses.
**Related:** IOMMU, MSI, Scatter-Gather List
**Plain:** Hardware, such as a network card, reads or writes the computer's memory directly, without the main processor copying each piece. The driver only tells it where the data is.
**Simple:** A delivery driver gets the warehouse address and loads the boxes themselves, instead of the manager carrying each box out.

### ACPI (Advanced Configuration and Power Interface)
**Meaning:** An open standard for how the firmware describes the hardware and its power management to the operating system. The firmware provides this information in several tables.
**Usage:** The OS uses ACPI to determine the device's power states and registers.
**Related:** Firmware, Power Management, D-state mapping
**Plain:** A standard for how the computer's built-in startup software describes its hardware and power controls to the operating system, using several tables of information.
**Simple:** A new house comes with a binder listing every light switch, outlet, and how to turn each room's power off.

### UEFI (Unified Extensible Firmware Interface)
**Meaning:** A modern firmware interface that replaces BIOS; provides boot services and runtime services.
**Usage:** UEFI drivers use EFI_HANDLE and EFI_SYSTEM_TABLE instead of Windows kernel structures.
**Related:** BIOS, Firmware, Boot Services
**Plain:** The modern built-in startup software that replaced the old BIOS. It starts the computer and also offers some services while the operating system runs.
**Simple:** A modern car's start button replaced the old key ignition, and it still runs the dashboard after the engine starts.

### Driver Signature
**Meaning:** A cryptographic signature that shows who signed a driver and that it was not changed afterwards.
**Usage:** Since Windows 10 version 1607, a new kernel driver loads by default only if Microsoft signed it through the Hardware Dev Center.
**Related:** Code Signing, Certificate, WHQL
**Plain:** A digital seal on a driver that shows who signed it and proves it has not been changed since.
**Simple:** A sealed jar of jam with the maker's label. A broken seal tells you someone opened it after it left the factory.

### Test Signing
**Meaning:** A Windows boot option for development that lets drivers signed with a test certificate load; 64-bit Windows still refuses unsigned drivers.
**Usage:** The bcdedit /set testsigning on command enables test signing mode.
**Related:** Driver Signature, WHQL, Certification
**Plain:** A development setting in Windows that lets drivers signed with a test certificate (a practice digital ID) load. Completely unsigned drivers are still refused on 64-bit Windows.
**Simple:** During rehearsal, the theater accepts crew practice passes at the door. People with no pass at all still can't get in.

### WHQL (Windows Hardware Quality Labs)
**Meaning:** The former name of Microsoft's test and certification program for drivers and devices. It is now the Windows Hardware Compatibility Program, but the name lives on in phrases such as "WHQL driver".
**Usage:** "Get the WHQL driver from the vendor, the other one is a beta."
**Related:** WHCP, HLK, WHQL Signature, Driver Signature
**Plain:** The old name of Microsoft's program that tests drivers and signs the ones that pass. Many people still say it.
**Simple:** A toy is lab-tested for safety, and only after passing does it get the official safety sticker on its box.

### HVCI (Hypervisor-Protected Code Integrity)
**Meaning:** A security feature, also called memory integrity, that checks kernel code in an environment isolated by the hypervisor. Kernel memory becomes executable only after this check, and executable pages are never writable.
**Usage:** HVCI forces all kernel-mode code to be signed and validated at runtime.
**Related:** Code Integrity, CET, Kernel Security
**Plain:** Windows checks code for its core in an isolated area before allowing it to run. Memory holding that running code stays protected against changes.
**Simple:** You install a printer driver. Windows checks it separately before letting it run inside the operating system’s core.

### CI (Code Integrity)
**Meaning:** Windows security feature that ensures only signed drivers and binaries can execute in kernel mode.
**Usage:** CI enforces driver signature requirements and blocks vulnerable drivers.
**Related:** HVCI, Driver Signature, Kernel Security
**Plain:** Windows checks the digital signature on drivers and programs before they run at the deepest level of the system. Anything unsigned, or known to be unsafe, is blocked.
**Simple:** A new mouse program lacks its maker's seal. The computer refuses to run it deep inside, like a guard turning away someone without a badge.

### PPL (Protected Process Light)
**Meaning:** A Windows feature that marks a process as protected, preventing debugging and code modification.
**Usage:** Antivirus services and LSASS can run as PPL, so that even an administrator cannot inject code into them.
**Related:** DRM, Kernel Protection, Anti-Tamper
**Plain:** Windows can mark a program as protected. Other programs, even ones run by an administrator, cannot inspect it while it runs or change its code.
**Simple:** Your antivirus sits in a locked case. Even the computer's owner cannot peek inside it or slip anything in.

### Driver Stack Attachment
**Meaning:** The process of adding a driver's device object to the top of a device stack. Function drivers and filter drivers both do this.
**Usage:** In its AddDevice routine, the filter driver uses IoAttachDeviceToDeviceStack to attach its device object to the stack of the device.
**Related:** Filter Driver, Device Stack, Pdo Fdo Relationship
**Plain:** A driver (software that talks to a device) adds its own piece to the top of a pile of driver pieces for one device. Requests then pass through it first.
**Simple:** A new checkpoint is placed at the front of a building's entrance line. Every visitor now stops there before going further inside.

### Pdo Fdo Relationship
**Meaning:** The relationship between a physical device object and its corresponding functional device object.
**Usage:** The bus driver creates a PDO for each child device, and the function driver creates an FDO and attaches it above the PDO.
**Related:** Function Driver, Bus Driver, Device Stack
**Plain:** For each device, one piece of software records that the device exists, and the driver that makes it work sits on top of that record. They form a matched pair.
**Simple:** A school lists a new student on the roster. Then a teacher is assigned to that exact name and handles the student's lessons.

### BSOD (blue screen of death, stop error)
**Meaning:** The Windows stop screen shown when the kernel hits an unrecoverable error and halts with a bugcheck code. The system typically writes a crash dump that can be analysed to find the faulty driver or hardware.
**Usage:** "The BSOD says DRIVER_IRQL_NOT_LESS_OR_EQUAL; grab the minidump and run !analyze."
**Related:** Bugcheck Code, crash dump, Bugcheck 0xD1 (DRIVER_IRQL_NOT_LESS_OR_EQUAL), device driver
**Plain:** BSOD (blue screen of death) is the blue error screen Windows shows when it hits a serious problem and has to stop completely.
**Simple:** A car's engine cutting out with every warning light on at once.

### Hardware Abstraction Layer (Windows HAL, hal.dll)
**Meaning:** The low-level Windows kernel layer that hides platform-specific hardware details such as interrupt controllers, timers and multiprocessor setup from the rest of the kernel and drivers. It lets one kernel run on different chipsets.
**Usage:** "That timer behaviour comes from the HAL, not our driver; it differs between ACPI platforms."
**Related:** operating system kernel, ACPI (Advanced Configuration and Power Interface), Interrupt Controller, WDM (Windows Driver Model)
**Plain:** A bottom layer of Windows that hides differences between computer hardware, so the rest of the system works the same on many machines.
**Simple:** A universal travel adapter that lets one plug work in any country's socket.

### NTSTATUS (STATUS_SUCCESS)
**Meaning:** The 32-bit status code type returned by Windows kernel and native APIs, encoding severity, facility and code. STATUS_SUCCESS is 0, and drivers test results with NT_SUCCESS(), which treats success and informational codes as passing.
**Usage:** "Return the NTSTATUS from IoCallDriver instead of hardcoding STATUS_SUCCESS."
**Related:** IRP (I/O Request Packet), Completion Routine, Dispatch Routine, exit code
**Plain:** A numeric result code Windows system code returns to say whether an operation worked, and if not, what went wrong.
**Simple:** A delivery slip ticked "delivered", "left with neighbour" or "address not found".

### WDF (Windows Driver Frameworks)
**Meaning:** Microsoft's object-based driver framework family, made up of KMDF for kernel-mode and UMDF for user-mode drivers. It handles Plug and Play, power management and I/O queueing defaults, cutting much of the boilerplate raw WDM requires.
**Usage:** "Write it as a WDF driver; hand-rolling PnP and power IRPs in WDM isn't worth it."
**Related:** KMDF (Kernel-Mode Driver Framework), UMDF (User-Mode Driver Framework), WDM (Windows Driver Model), WDK (Windows Driver Kit)
**Plain:** WDF (Windows Driver Frameworks) is a ready-made toolkit that handles the routine parts of writing Windows hardware drivers, so developers only write the device-specific bits.
**Simple:** A flat-pack kitchen kit with hinges and drawers pre-made; you only choose the doors.

### WDK (Windows Driver Kit)
**Meaning:** Microsoft's kit of headers, libraries, build integration, samples and tools such as Driver Verifier and signing utilities for developing, testing and deploying Windows drivers. It plugs into Visual Studio alongside the Windows SDK.
**Usage:** "Install the WDK matching the target OS build or the INF validation will fail."
**Related:** WDF (Windows Driver Frameworks), Driver Signature, INF (Information File), Test Signing
**Plain:** WDK (Windows Driver Kit) is the official bundle of tools and files needed to build and test hardware drivers for Windows.
**Simple:** A model kit with the parts, glue, paint and instructions all in one box.

### AddDevice routine
**Meaning:** In the Windows Driver Model, the callback the PnP manager calls when a device the driver supports appears. It creates the functional device object (FDO) and attaches it to the device stack.
**Usage:** "AddDevice just creates the FDO and attaches it; hardware init waits for IRP_MN_START_DEVICE."
**Related:** WDM (Windows Driver Model), FDO, Driver Stack, EvtDriverDeviceAdd (KMDF)
**Plain:** The step where a Windows driver gets told a new device has appeared and sets itself up to handle it.
**Simple:** Like a new employee getting a desk and a name badge on day one, before any real work arrives.

### buffered I/O vs direct I/O
**Meaning:** Two ways Windows passes data buffers to drivers: buffered I/O copies user data into a system buffer, while direct I/O locks the user's pages and gives the driver a memory descriptor list (MDL). Direct I/O suits large transfers; buffered I/O suits small ones.
**Usage:** "Use direct I/O for the 4 MB frame reads; copying them through a system buffer doubles the cost."
**Related:** METHOD_BUFFERED / METHOD_IN_DIRECT / METHOD_NEITHER, MDL (memory descriptor list), IRP
**Plain:** Two ways to hand data to a driver: make a copy for it, or let it work straight on the original after locking it in place.
**Simple:** Photocopying a short letter is fine, but for a thick book you lend the original and tape it shut so no pages move.

### catalog file (.cat)
**Meaning:** A signed file in a Windows driver package that contains hashes of all the package's files. Windows checks the signature and hashes when installing and loading the driver.
**Usage:** "You changed the INF after signing, so the hash no longer matches the catalog file and install fails."
**Related:** INF file, Attestation Signing, WHQL Signature
**Plain:** A signed list of fingerprints for every file in a driver package. Windows uses it to check nothing has been changed.
**Simple:** Like a sealed packing slip listing every item in a box; if something was swapped, the slip won't match.

### class driver
**Meaning:** A generic driver that implements the common behaviour of a whole device class, such as HID, USB mass storage or audio, so devices that follow the class specification work without a vendor-specific driver.
**Usage:** "The device is USB Audio Class 2 compliant, so the inbox class driver handles it and we don't ship anything."
**Related:** Driver Stack, miniport driver (port/miniport model), Filter Driver
**Plain:** A general-purpose driver that works for all devices of one standard type, so each device does not need its own special driver.
**Simple:** Like a universal remote that works with any TV following the standard, without buying a special remote for each brand.

### DbgPrint / KdPrint
**Meaning:** Windows kernel routines that send formatted debug messages to the kernel debugger or a capture tool. KdPrint is a macro that compiles to DbgPrint only in debug builds.
**Usage:** "Wrap the trace in KdPrint so it disappears from the release build."
**Related:** kernel debugger (KD), WPP software tracing / TraceLogging, printk and dynamic debug (pr_debug, dev_dbg)
**Plain:** Commands that let a Windows driver write messages for developers to read while debugging.
**Simple:** Like leaving sticky notes for the repair crew that are removed before the house is sold.

### device instance ID (device instance path)
**Meaning:** A string Windows assigns to identify one specific device instance, combining the bus enumerator, hardware ID and an instance-specific part, for example a USB path with a serial number. It is stable across reboots.
**Usage:** "Look up the device instance ID in the setup log to see which of the two identical adapters failed."
**Related:** hardware ID, Device Manager, pnputil / devcon
**Plain:** A unique name Windows gives to each individual device, so two identical devices can still be told apart.
**Simple:** Like a car's registration number: two cars of the same model still have different plates.

### device interface (device interface class GUID)
**Meaning:** A Windows mechanism where a driver registers an interface identified by a GUID for its device, and applications enumerate that GUID to find and open the device instead of relying on a fixed name.
**Usage:** "Don't hardcode the symbolic link; enumerate our device interface GUID and open whatever path comes back."
**Related:** IoCreateDevice / IoCreateSymbolicLink, GUID, DeviceIoControl
**Plain:** A way for a driver to announce 'I offer this kind of service' under a unique code, so programs can find the device without knowing its exact name.
**Simple:** Like listing your shop under 'plumbers' in a directory, so customers find you by category, not by street address.

### Device Manager (devmgmt.msc)
**Meaning:** The Windows administrative tool that lists devices by type, shows their drivers, status and error codes, and lets users update, roll back, disable or uninstall drivers.
**Usage:** "Device Manager shows code 10 on the adapter, so the start IRP failed."
**Related:** pnputil / devcon, device instance ID (device instance path), driver package
**Plain:** The Windows window that shows all the hardware in a computer and whether each part's driver is working.
**Simple:** Like a building's panel showing every room's lights and alarms, with a warning light on anything broken.

### DeviceIoControl
**Meaning:** The Win32 function an application calls to send an IOCTL code with input and output buffers to a driver through an open device handle. The driver receives it as an IRP_MJ_DEVICE_CONTROL request.
**Usage:** "The tool calls DeviceIoControl with our custom IOCTL to read the sensor registers."
**Related:** IOCTL (Input/Output Control), IRP_MJ_CREATE / READ / WRITE / DEVICE_CONTROL, METHOD_BUFFERED / METHOD_IN_DIRECT / METHOD_NEITHER
**Plain:** The Windows command a program uses to send a special request straight to a device's driver.
**Simple:** Like using a service hatch to pass a specific work order directly to the mechanics in the back.

### Windows Drivers principles (DCH: declarative, componentized, hardware support apps)
**Meaning:** Microsoft's rules for modern driver packages: installation is declarative INF only, optional parts ship as separate components, and UI comes as separate apps. Driver package isolation adds that drivers keep their files and state in isolated locations.
**Usage:** "No more co-installers; the package has to be DCH-compliant to pass submission."
**Related:** INF file, DriverStore, driver package
**Plain:** Modern rules for how Windows drivers are packaged: simple install instructions, optional parts kept separate, and settings apps delivered on their own.
**Simple:** Like flat-pack furniture with a clear parts list and no hidden tools, so any home can assemble it the same way.

### DriverStore (driver store)
**Meaning:** The protected system folder where Windows keeps verified copies of staged driver packages. Devices are installed from it, so a driver must be staged there before Windows can use it.
**Usage:** "pnputil /add-driver stages the package in the DriverStore; it installs when a matching device shows up."
**Related:** pnputil / devcon, catalog file (.cat), Windows Drivers principles (DCH: declarative, componentized, hardware support apps)
**Plain:** A protected storage room in Windows where approved drivers are kept, ready to install when matching hardware appears.
**Simple:** Like a pharmacy's locked shelf: medicine is checked when stocked, then handed out when a matching prescription arrives.

### EvtDriverDeviceAdd (KMDF device add callback)
**Meaning:** The KMDF callback the framework calls when a supported device is found. The driver sets up its callbacks, creates its WDFDEVICE object and I/O queues there, replacing the WDM AddDevice routine.
**Usage:** "Create the default queue in EvtDriverDeviceAdd and leave hardware setup to EvtDevicePrepareHardware."
**Related:** AddDevice routine, KMDF, WDFDEVICE / WDFQUEUE / WDFREQUEST
**Plain:** The step where a modern Windows driver is told about a new device and creates the objects it needs to serve it.
**Simple:** Like setting up a new shop counter and a ticket queue when a branch opens, before any customers arrive.

### Filter Manager (fltmgr) and minifilter altitude
**Meaning:** The Windows component that hosts file system minifilter drivers and calls them in an order set by each one's altitude, a number assigned by Microsoft. Higher altitudes see requests first on the way down.
**Usage:** "Our scanner sits at a higher altitude than the encryption filter, so it sees plaintext."
**Related:** Minifilter Driver, Filter Driver, File-system minifilter (filter driver telemetry)
**Plain:** A Windows part that manages small add-on drivers watching file activity, and decides the order they get to look, using a fixed rank number.
**Simple:** Like floors in a building: a letter sent down stops at each floor in order, top floor first.

### KMDF I/O queue (sequential, parallel, manual dispatch)
**Meaning:** A framework object that receives I/O requests for a device and delivers them to driver callbacks. Sequential queues give one request at a time, parallel queues many at once, and manual queues hold requests until the driver fetches them.
**Usage:** "Make the control queue sequential so we never have two register writes in flight."
**Related:** WDFDEVICE / WDFQUEUE / WDFREQUEST, KMDF, pending IRP (STATUS_PENDING, IoMarkIrpPending)
**Plain:** A line where requests for a device wait. The driver chooses to handle them one at a time, many at once, or pick them up when ready.
**Simple:** Like a bakery deciding whether to serve customers one by one, open many counters, or take numbers and call them later.

### IoCallDriver / IoCompleteRequest
**Meaning:** WDM routines for moving an IRP through a device stack: IoCallDriver passes it to the next lower driver, and IoCompleteRequest marks it finished and returns it up the stack with a status.
**Usage:** "After IoCompleteRequest the IRP belongs to someone else, so never touch it again."
**Related:** IRP, Driver Stack, pending IRP (STATUS_PENDING, IoMarkIrpPending)
**Plain:** Two commands in a Windows driver: one passes a request down to the next driver, the other says the request is finished.
**Simple:** Like handing a form to the next desk, or stamping it 'done' and sending it back to the person who asked.

### IoCreateDevice / IoCreateSymbolicLink
**Meaning:** WDM routines that create a device object for a driver and give it a user-visible name, such as a link under \DosDevices, so applications can open it with CreateFile.
**Usage:** "The control device gets created in DriverEntry with IoCreateDevice plus a symbolic link for the CLI tool."
**Related:** device interface (device interface class GUID), DeviceIoControl, Object Manager (kernel objects)
**Plain:** Commands that create a device inside Windows and give it a name that ordinary programs can use to reach it.
**Simple:** Like opening a new office and putting a nameplate on the door so visitors can find it.

### I/O Kit (IOKit)
**Meaning:** Apple's object-oriented C++ framework for device drivers in the macOS and iOS kernel, built around a registry of driver objects that match and attach to device nubs. User-space apps access it through the IOKit framework.
**Usage:** "Check the I/O Registry to see whether our driver actually matched the USB device."
**Related:** macOS kext and DriverKit, device driver, Driver Stack
**Plain:** Apple's system for writing drivers on Mac and iPhone, which matches each device to the right driver and lets apps talk to it.
**Simple:** Like a matchmaking service that pairs each new piece of hardware with the right helper program.

### IRP cancellation (cancel routine, cancel-safe queue)
**Meaning:** The mechanism for cancelling a pending IRP when its thread exits or the request is aborted. Drivers holding IRPs set a cancel routine or use cancel-safe queues to avoid races between completion and cancellation.
**Usage:** "Use a cancel-safe queue; our hand-rolled cancel routine races with completion and double-frees the IRP."
**Related:** pending IRP (STATUS_PENDING, IoMarkIrpPending), IoCallDriver / IoCompleteRequest, race condition
**Plain:** How a Windows driver handles a request that was given up on while still waiting, without mixing it up with finishing it normally.
**Simple:** Like a restaurant cancelling an order: the kitchen must not serve the dish to the table after it's been called off.

### IRP major function codes (IRP_MJ_CREATE, IRP_MJ_READ, IRP_MJ_WRITE, IRP_MJ_DEVICE_CONTROL)
**Meaning:** The most common major request types in an IRP: open a handle, read data, write data and device-specific control (IOCTL). A WDM driver sets a dispatch routine for each code it supports in its MajorFunction table.
**Usage:** "We never handled IRP_MJ_CLEANUP, so pending reads hang after the app closes the handle."
**Related:** IRP, IRP_MJ_POWER, DeviceIoControl
**Plain:** Labels on requests sent to a Windows driver saying what is wanted: open, read, write, or a special command.
**Simple:** Like envelope stamps saying 'new account', 'withdrawal', 'deposit' or 'special request', sorted to the right clerk.

### KMDF object hierarchy and context space
**Meaning:** In KMDF every framework object has a parent, and deleting a parent deletes its children, which manages lifetimes. Each object can also carry a typed context area where the driver stores its own per-object data.
**Usage:** "Put the ring buffer pointer in the device context so it's freed when the WDFDEVICE goes away."
**Related:** WDFDEVICE / WDFQUEUE / WDFREQUEST, KMDF, object lifetime
**Plain:** In modern Windows drivers, objects are arranged like a family tree so removing one removes everything under it. Each object also has a pocket for the driver's own notes.
**Simple:** Like closing a folder that also closes its subfolders, where each folder has a sticky note for your own reminders.

### macOS kext and DriverKit (kernel extensions, system extensions)
**Meaning:** A kext is a bundle of code loaded into the macOS kernel; DriverKit is Apple's replacement that runs drivers as user-space system extensions with a restricted API. Apple deprecates kexts where DriverKit offers an alternative.
**Usage:** "Port the kext to DriverKit; newer macOS versions warn users about legacy extensions."
**Related:** I/O Kit (IOKit), UMDF (User-Mode Driver Framework), kernel module
**Plain:** Two ways to write drivers on a Mac: the old way puts code inside the system core, the new way runs it outside, so a crash hurts less.
**Simple:** Like moving a noisy workshop from inside the house to a garden shed: if something breaks, the house is fine.

### IOCTL transfer types (METHOD_BUFFERED, METHOD_IN_DIRECT, METHOD_OUT_DIRECT, METHOD_NEITHER)
**Meaning:** The buffer method encoded in a Windows IOCTL code, telling the I/O manager whether to copy data through a system buffer, lock user pages with an MDL, or pass raw user pointers. METHOD_NEITHER requires the driver to probe and capture buffers itself.
**Usage:** "Switch that IOCTL off METHOD_NEITHER; we're dereferencing user pointers without probing them."
**Related:** buffered I/O vs direct I/O, DeviceIoControl, ProbeForRead / ProbeForWrite
**Plain:** Settings in each special driver command that say how the data is handed over: copied, locked in place, or passed raw and checked by the driver.
**Simple:** Like choosing to mail a copy, lend a sealed original, or just give an address and let the courier check it.

### ntoskrnl.exe (NT kernel and executive)
**Meaning:** The Windows kernel image that contains the kernel and the executive subsystems such as the memory, I/O, object and process managers. Drivers link against its exported routines.
**Usage:** "The crash stack ends in ntoskrnl, but the real culprit is our driver one frame up."
**Related:** Object Manager (kernel objects), kernel, bugcheck (BSOD)
**Plain:** The core file of Windows that runs memory, devices, programs and security. Drivers rely on the services it provides.
**Simple:** Like the engine block of a car: almost every other part bolts on to it and depends on it.

### Object Manager (kernel objects)
**Meaning:** The Windows executive component that manages named and reference-counted kernel objects such as files, processes, events and devices, and the namespace they live in. Handles in user mode refer to these objects.
**Usage:** "Look in the Object Manager namespace with WinObj to see if our device name was created."
**Related:** ObReferenceObject / ObDereferenceObject, handle, ntoskrnl.exe (NT kernel and executive)
**Plain:** The part of Windows that keeps track of its internal items like open files and running programs, names them, and knows how many users each has.
**Simple:** Like a library catalogue that tracks every book, where it sits and how many people have it checked out.

### ObReferenceObject / ObDereferenceObject
**Meaning:** Windows kernel routines that increment and decrement the reference count of a kernel object, keeping it alive while a driver uses it. A missing dereference leaks the object; an extra one can free it while still in use.
**Usage:** "Every ObReferenceObjectByHandle needs a matching ObDereferenceObject, or the process object leaks."
**Related:** reference counting, Object Manager (kernel objects), use-after-free
**Plain:** Commands that tell Windows 'I'm using this item' and 'I'm done with it', so it is only removed when nobody needs it.
**Simple:** Like signing a library book in and out: the book is only shelved away when no one still has it.

### PAGED_CODE and #pragma alloc_text
**Meaning:** Driver conventions for pageable code: alloc_text places functions in a pageable section, and the PAGED_CODE macro asserts in debug builds that the function runs at an IRQL low enough for paging.
**Usage:** "The DPC called a PAGED_CODE function, which is why the checked build asserted."
**Related:** IRQL (Interrupt Request Level), paged pool vs nonpaged pool, Driver Verifier
**Plain:** Markers in driver code saying 'this part may be swapped out of memory' plus a check that it is only run when that is safe.
**Simple:** Like storing rarely used tools in the shed, with a reminder never to need them while you're up on the roof.

### pending IRP (STATUS_PENDING, IoMarkIrpPending)
**Meaning:** An I/O request a driver accepts but completes later: it calls IoMarkIrpPending, returns STATUS_PENDING, and calls IoCompleteRequest when the work finishes. This allows asynchronous I/O without blocking the caller.
**Usage:** "If you return STATUS_PENDING, you must have called IoMarkIrpPending first, or the I/O manager gets confused."
**Related:** IoCallDriver / IoCompleteRequest, IRP cancellation (cancel routine, cancel-safe queue), asynchronous I/O
**Plain:** A request a driver accepts now but finishes later, telling the caller 'in progress' instead of making it wait.
**Simple:** Like a dry cleaner giving you a ticket: your shirt isn't ready yet, but you don't have to stand at the counter.

### pnputil / devcon
**Meaning:** Command-line tools for managing Windows drivers and devices: pnputil, built into Windows, adds, deletes and lists driver packages and devices; devcon is an older WDK sample tool for similar device operations.
**Usage:** "Script the install with pnputil /add-driver /install so the lab machines stay identical."
**Related:** DriverStore, Device Manager (devmgmt.msc), INF file
**Plain:** Text commands for installing, removing and listing drivers and devices on Windows, handy for automation.
**Simple:** Like using a written checklist for a technician instead of clicking through every room by hand.

### port / miniport driver model (Storport, NDIS miniport)
**Meaning:** A Windows driver design where a Microsoft-supplied port driver implements the shared logic for a device class and a vendor miniport driver handles only the hardware-specific parts through a defined interface.
**Usage:** "We only write the Storport miniport; queueing and power are handled by the port driver."
**Related:** class driver, NDIS (Network Driver Interface Specification), Driver Stack
**Plain:** A way to build drivers where Microsoft supplies the common part and each hardware maker only adds the bit specific to their device.
**Simple:** Like a franchise: headquarters supplies the kitchen system and menu, each shop just adds its local staff.

### ProbeForRead / ProbeForWrite
**Meaning:** Windows kernel routines that check a user-mode buffer lies in user address space and is properly aligned, raising an exception if not. They must be called inside a try/except block before touching user pointers.
**Usage:** "Wrap the copy in __try and call ProbeForRead first, or a bad pointer from user mode crashes the box."
**Related:** IOCTL transfer types (METHOD_BUFFERED, METHOD_IN_DIRECT, METHOD_OUT_DIRECT, METHOD_NEITHER), input validation, Zw vs Nt routines
**Plain:** Checks a Windows driver runs to make sure an address given by a normal program really belongs to that program before using it.
**Simple:** Like a bank teller checking an account number belongs to the customer before handing out money.

### PsCreateSystemThread (kernel system thread)
**Meaning:** A Windows kernel routine that creates a thread running in kernel mode, typically in the system process, for background work in a driver. The driver must make it exit and wait for it before unloading.
**Usage:** "The worker from PsCreateSystemThread is still running at unload, which is why we bugcheck."
**Related:** kernel thread, work item, Driver Unload
**Plain:** A command that starts a background worker inside the Windows core for a driver. The driver must stop it before it is removed.
**Simple:** Like hiring a night watchman for a building: you must send them home before locking up for good.

### SAL annotations (source-code annotation language)
**Meaning:** Microsoft macros such as _In_, _Out_ and _IRQL_requires_ added to function declarations to describe buffer sizes, nullability and driver rules, so static analysis tools can find bugs at compile time.
**Usage:** "Add _IRQL_requires_max_(PASSIVE_LEVEL) so Code Analysis flags anyone calling it from a DPC."
**Related:** static analysis, Static Driver Verifier (SDV) / CodeQL for drivers, IRQL (Interrupt Request Level)
**Plain:** Labels added to code that describe how each function should be used, so checking tools can spot mistakes before the program runs.
**Simple:** Like labels on a cable saying 'input' and 'max 5 volts', so mistakes are caught before plugging in.

### SSDT (System Service Descriptor Table)
**Meaning:** The Windows kernel table that maps system call numbers to the kernel routines that handle them. On 64-bit Windows, Kernel Patch Protection detects changes to it and crashes the system.
**Usage:** "Old rootkits hooked the SSDT; PatchGuard bugchecks if anyone tries that now."
**Related:** SSDT hook, system call, Kernel Patch Protection (PatchGuard)
**Plain:** A list inside Windows that says which internal routine handles each request a program makes to the system core.
**Simple:** Like a phone switchboard list: extension 42 always rings the payroll office.

### Static Driver Verifier (SDV) and CodeQL for drivers
**Meaning:** Static analysis for Windows drivers. SDV checked driver code against rules for kernel interfaces, but Microsoft has retired it and left it out of the driver kit since Windows 11 24H2. CodeQL with Microsoft's driver queries has taken its place and supplies the results needed for certification.
**Usage:** "SDV isn't in the new driver kit any more, so run the CodeQL suite before you submit."
**Related:** SAL annotations (source-code annotation language), Driver Verifier, static analysis
**Plain:** Tools that read a driver's code without running it and point out likely bugs. Microsoft dropped the older one and now relies on the newer one.
**Simple:** Like a building inspector checking blueprints for safety issues before construction starts.

### upper and lower filter drivers (filter position)
**Meaning:** Filter drivers placed in a device stack either above the function driver, seeing requests before it, or below it, between the function driver and the bus driver. Their position decides which requests and data they can observe or change.
**Usage:** "Make it an upper filter on the keyboard class so we see the key data after the function driver parses it."
**Related:** Filter Driver, Driver Stack, class driver
**Plain:** Extra drivers placed either before or after a device's main driver, so they can watch or adjust requests at that point.
**Simple:** Like a proofreader who reads a letter either before or after the main editor, seeing a different version.

### VBS (virtualization-based security)
**Meaning:** A Windows feature that uses the hypervisor to create an isolated memory region and trust level, protecting security functions such as code integrity checks and credential secrets from a compromised normal kernel.
**Usage:** "With VBS and HVCI on, the driver can't allocate executable nonpaged pool any more."
**Related:** Secure Kernel (VTL1, Virtual Trust Level 1), HVCI (hypervisor-protected code integrity), hypervisor
**Plain:** A Windows protection that uses the computer's virtualization features to wall off sensitive parts, so even a hacked core can't touch them.
**Simple:** Like keeping the safe in a separate locked annex, so a burglar inside the house still can't reach it.

### HID minidriver (virtual HID device)
**Meaning:** A driver that connects a device's own transport to the Windows HID class driver, or creates a software-only HID device, so it appears to the system as a keyboard, mouse, game controller or other human interface device.
**Usage:** "Expose the touch panel through a HID minidriver and the OS gestures just work."
**Related:** class driver, HID (human interface device), VHF (Virtual HID Framework)
**Plain:** A small driver that makes a device, real or virtual, look like a standard keyboard, mouse or controller to Windows.
**Simple:** Like an adapter that lets any oddly shaped plug fit a standard wall socket.

### WDFDEVICE / WDFQUEUE / WDFREQUEST
**Meaning:** The core KMDF object handles: WDFDEVICE represents a device, WDFQUEUE an I/O queue that delivers requests, and WDFREQUEST a single I/O request wrapping an IRP.
**Usage:** "Complete the WDFREQUEST with WdfRequestComplete, never by touching the underlying IRP."
**Related:** KMDF, KMDF I/O queue (sequential, parallel, manual dispatch), KMDF object hierarchy and context space
**Plain:** The main building blocks of a modern Windows driver: one for the device, one for the waiting line of requests, and one for each request.
**Simple:** Like a shop, its checkout line, and each customer's shopping basket.

### WPP software tracing / TraceLogging
**Meaning:** Windows tracing frameworks built on ETW: WPP adds preprocessor-generated, low-overhead trace calls whose format strings live outside the binary, and TraceLogging emits self-describing events that need no separate manifest.
**Usage:** "Enable the WPP provider with tracelog and decode it with the PDB to see what happened before the hang."
**Related:** ETW (Event Tracing for Windows), DbgPrint / KdPrint, logging
**Plain:** Built-in ways for Windows drivers to record detailed, fast diary entries about what they are doing, readable later by developers.
**Simple:** Like a flight recorder that logs every step with almost no extra effort, ready to replay after a problem.

### Zw vs Nt routines
**Meaning:** Two variants of Windows system service routines: Nt calls trust the previous mode and validate parameters as coming from user mode, while Zw calls set the previous mode to kernel. Drivers normally call Zw versions.
**Usage:** "Call ZwOpenFile here; NtOpenFile would check our kernel buffer as if it came from user mode."
**Related:** system call, SSDT (System Service Descriptor Table), ProbeForRead / ProbeForWrite
**Plain:** Two names for the same Windows system services. One version trusts the caller is the system itself, the other double-checks as if a normal program called.
**Simple:** Like a staff door and a public entrance to the same office: staff skip the security check, visitors don't.

### remove lock (IO_REMOVE_LOCK)
**Meaning:** A WDM counter that delays device removal until all outstanding I/O has finished. A driver acquires it before working on a request and releases it afterwards. Without it, a request can touch a device object that is already gone.
**Usage:** "The crash on unplug happens because the ioctl path never takes the remove lock."
**Related:** Surprise Removal, Rundown Protection, IRP, Device Object
**Plain:** A check that lets a device driver shut down only after every running task is finished.
**Simple:** The last person out locks the door, but only after everyone has signed out.

### EPROCESS and ETHREAD (KPROCESS, KTHREAD)
**Meaning:** The internal Windows kernel structures that represent a process and a thread, with their IDs, tokens, lists and scheduling state. They are opaque and their layout changes between builds, so drivers should use documented functions instead of fixed offsets.
**Usage:** "The driver hardcodes an EPROCESS offset, that's why it crashes after every feature update."
**Related:** Task Structure, KPCR and KPRCB, PEB, TEB
**Plain:** Windows' own record cards for every running program and each of its threads.
**Simple:** A hospital's patient file: the staff work from it, and the form changes with each new edition.

### KPCR and KPRCB (Kernel Processor Control Region)
**Meaning:** Per-processor data blocks in the Windows kernel that hold things like the current thread, the DPC queue and processor state. On x64 the kernel reaches them through the GS register, and debuggers show them with !pcr and !prcb.
**Usage:** "Look at the KPRCB of the stuck core to see which DPC it is running."
**Related:** EPROCESS and ETHREAD, swapgs, DPC, Per-CPU Variable
**Plain:** A private notebook Windows keeps for each processor core, with what that core is doing right now.
**Simple:** Each cook's own order slip at their station.

### PreviousMode (ExGetPreviousMode)
**Meaning:** A per-thread value that tells a Windows kernel routine whether the current request came from user mode or kernel mode. System services check user pointers and access rights only for user-mode callers, so wrong assumptions about it lead to privilege bugs.
**Usage:** "Calling the Zw version sets the previous mode to kernel, so the parameter checks are skipped."
**Related:** Zw vs Nt routines, ProbeForRead / ProbeForWrite, EPROCESS and ETHREAD
**Plain:** A note on each request saying whether it came from an ordinary program or from the operating system itself.
**Simple:** A wristband that tells staff whether you are a guest to check or a colleague.

### KeBugCheckEx (deliberate system crash)
**Meaning:** The kernel routine that stops Windows with a blue screen, a stop code and four parameters. Drivers should call it only when continuing would corrupt data. For most errors, failing the request is right.
**Usage:** "Don't call KeBugCheckEx for a missing device, just return an error status."
**Related:** Bugcheck Code, Bugcheck Parameters, BSOD, BUG_ON / WARN_ON
**Plain:** The function that halts Windows on purpose when carrying on would cause worse damage.
**Simple:** Pulling the emergency brake on a train.

### driver package isolation (run from driver store, DIRID 13)
**Meaning:** The Windows rule that a driver package keeps to its own places: files run from the driver store, settings live under device or service registry keys, and state goes to system-provided locations. In the INF, DIRID 13 points files to the driver store.
**Usage:** "The INF still copies to System32, so change the destination to DIRID 13 for package isolation."
**Related:** DriverStore, INF, Windows Drivers principles
**Plain:** A driver keeps all its files and settings in its own folder, so updates and removal stay clean.
**Simple:** A camper who keeps everything in their own tent instead of leaving gear all over the site.

### Inflight Trace Recorder (IFR, KMDF log)
**Meaning:** A small circular log that KMDF and UMDF keep in memory for each driver, recording recent framework events and errors. It is stored in crash dumps, and the WinDbg command !wdfkd.wdflogdump shows it.
**Usage:** "Dump the IFR first, it usually says which WDF call failed."
**Related:** WPP software tracing / TraceLogging, KMDF, WinDbg, Ring Buffer
**Plain:** A built-in black box that keeps the last events of a driver, so you can read them after a crash.
**Simple:** A dashcam that always keeps only the last few minutes.

### windows-drivers-rs (Rust drivers on Windows)
**Meaning:** Microsoft's open source Rust crates for building WDM, KMDF and UMDF drivers, including bindings to the driver kit and build tooling. Much code still needs unsafe blocks, because safe wrappers for the frameworks are still being developed.
**Usage:** "We prototyped the filter with windows-drivers-rs, but half of it is still unsafe calls into WDF."
**Related:** Rust for Linux, KMDF, WDK, UMDF
**Plain:** Microsoft's toolkit for writing Windows drivers in the language Rust, which prevents many memory mistakes.
**Simple:** New power tools with better guards, though some of the guards have not been fitted yet.

### Windows handle table (kernel handle, OBJ_KERNEL_HANDLE)
**Meaning:** The per-process table that maps handle values to kernel objects and the access rights granted when they were opened. A driver that opens a handle without OBJ_KERNEL_HANDLE may put it into a user process, where the program can use or close it.
**Usage:** "Set OBJ_KERNEL_HANDLE, otherwise the handle ends up in the caller's handle table."
**Related:** Object Manager, ObReferenceObject / ObDereferenceObject, EPROCESS and ETHREAD, ObRegisterCallbacks
**Plain:** Each program has a numbered list of the things it has opened and what it may do with them.
**Simple:** Cloakroom tickets: the number is useless elsewhere, but here it gets you your coat.
