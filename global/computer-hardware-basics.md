# Computer hardware basics

The parts of a computer and the words around them.

### computer hardware
**Meaning:** The physical parts of a computer system, such as processor, memory, storage, mainboard, graphics card, power supply and input and output devices. Software is the instructions that run on them, and hardware limits how fast and how much it can do.
**Usage:** "Rule out a hardware fault with a memory test before you blame the code."
**Related:** CPU (central processing unit, processor), RAM (random-access memory, main memory), motherboard, firmware
**Plain:** The parts of a computer you can touch.
**Simple:** The piano is the hardware and the sheet music is the software.

### CPU (central processing unit, processor)
**Meaning:** The chip that executes program instructions: arithmetic, logic, memory access and decisions. Modern processors have several cores, and their speed depends on design and cache as much as clock rate.
**Usage:** "The CPU is pegged at full load, so profile it before you buy a bigger server."
**Related:** CPU core (multi-core), CPU cache (L1, L2, L3), instruction set (ISA), GPU (graphics processing unit)
**Plain:** The main chip that does the actual work of running programs. CPU stands for central processing unit.
**Simple:** The cook who follows the recipe step by step, very, very fast.

### CPU core (multi-core)
**Meaning:** An independent processing unit within a processor that can run its own stream of instructions. A multi-core chip runs several at once, but a program only benefits if its work is split across threads or processes.
**Usage:** "We have eight cores and this script only uses one."
**Related:** multithreading (threading), parallelism (parallel computing), CPU (central processing unit, processor)
**Plain:** Each core is like a small processor of its own, so several jobs can run at the same moment.
**Simple:** A checkout area with four open tills can serve four people at once, if the shoppers actually split up.

### clock speed (GHz)
**Meaning:** The rate of the clock signal that paces a processor, measured in cycles per second, where one gigahertz is a billion. Work done per cycle differs between chips, so clock speed alone doesn't compare their performance.
**Usage:** "The older chip has more GHz but still loses the benchmark."
**Related:** CPU (central processing unit, processor), CPU cache (L1, L2, L3), thermal throttling
**Plain:** How many tiny beats per second the processor works to. GHz, or gigahertz, means billions per second.
**Simple:** A faster drumbeat makes rowers stroke more often, but how far the boat goes also depends on how hard each stroke is.

### GPU (graphics processing unit)
**Meaning:** A processor with very many simple execution units that apply similar calculations to lots of data at once. It renders graphics and also runs machine learning and scientific work. It suits highly parallel tasks, not branchy step-by-step logic.
**Usage:** "Training on the CPU would take weeks, rent a GPU."
**Related:** graphics card memory (VRAM), parallelism (parallel computing), CPU (central processing unit, processor), shader
**Plain:** A chip that does a huge number of similar sums at the same time, first used for drawing pictures. GPU stands for graphics processing unit.
**Simple:** A whole class each coloring one square of a big picture at once, instead of one artist doing all of it.

### RAM (random-access memory, main memory)
**Meaning:** The fast working memory that holds running programs and the data they are using. Its contents are lost when power goes off. When it runs short, the system slows down by swapping to disk or stops processes.
**Usage:** "The build gets killed on the small runner because it runs out of RAM."
**Related:** swap space (swap file), virtual memory, CPU cache (L1, L2, L3), SSD and HDD (storage drive)
**Plain:** The computer's short-term memory for whatever is open right now. RAM stands for random-access memory.
**Simple:** Your desk surface: things are quick to grab there, and it gets cleared when you switch off for the night.

### SSD and HDD (storage drive)
**Meaning:** Drives that keep data without power. A solid-state drive uses flash memory and is much faster, especially for scattered reads and writes. A hard disk drive uses spinning platters and usually costs less per gigabyte.
**Usage:** "Moving the database from HDD to SSD fixed the slow queries more than any index did."
**Related:** RAM (random-access memory, main memory), file system, swap space (swap file)
**Plain:** Where files stay saved when the computer is off. SSD means solid-state drive, HDD means hard disk drive.
**Simple:** A filing cabinet rather than the desk: slower to reach into, but everything is still there tomorrow.

### CPU cache (L1, L2, L3)
**Meaning:** Small, very fast memory on the processor that keeps recently used and nearby data, so it needn't be fetched from RAM each time. L1 is smallest and fastest, L3 larger and usually shared by cores. Code that reads memory in order benefits most.
**Usage:** "Looping over the array column by column wrecks the cache, go row by row."
**Related:** RAM (random-access memory, main memory), cache miss, data locality, CPU register
**Plain:** Little stores of very quick memory inside the processor for things it will likely need again. L1, L2 and L3 are the levels.
**Simple:** Spices you use daily stand beside the stove, others in a cupboard, and the bulk supply is down in the cellar.

### CPU register
**Meaning:** A tiny storage slot inside a processor core that instructions read and write directly, faster than any cache. There are only a limited number, holding values such as operands, addresses and the current instruction position. Compilers decide which variables get them.
**Usage:** "In the debugger the variable is optimized away, its value only lives in a register."
**Related:** CPU cache (L1, L2, L3), instruction set (ISA), assembly language, context switch
**Plain:** The few spots right inside the processor that hold the numbers it is working on this very moment.
**Simple:** What you hold in your hands while cooking, as opposed to what's lying on the counter.

### motherboard
**Meaning:** The main circuit board of a computer, holding or connecting the processor, memory, storage and expansion cards, and carrying data and power between them. It determines which processors, how much memory and which ports are possible.
**Usage:** "That RAM won't fit, the motherboard only takes the previous memory generation."
**Related:** CPU (central processing unit, processor), BIOS and UEFI, RAM (random-access memory, main memory)
**Plain:** The big board inside a computer that all the other parts plug into.
**Simple:** A city's street network: the buildings do the work, and the roads let them reach each other.

### firmware
**Meaning:** Software stored in a device's nonvolatile memory that controls its hardware and starts it, in anything from routers to keyboards to drives. It can often be updated, and a failed or untrustworthy update can leave a device unusable or compromised.
**Usage:** "Check the router's firmware version, the bug may already be fixed."
**Related:** driver (device driver), BIOS and UEFI, embedded system, booting (reboot, boot process)
**Plain:** The built-in software that makes a gadget work, living inside the device itself.
**Simple:** The program inside a microwave that knows what the buttons do. It's there the moment you plug it in.

### BIOS and UEFI
**Meaning:** Firmware on a PC's mainboard that initializes hardware at power-on and hands over to the operating system's boot loader. UEFI is the modern replacement for the legacy BIOS and adds features such as Secure Boot, though people still often say BIOS.
**Usage:** "Virtualization is switched off in the BIOS, turn it on before installing the VM software."
**Related:** firmware, booting (reboot, boot process), Secure Boot, motherboard
**Plain:** The very first program that runs when a PC is switched on, before Windows or Linux starts.
**Simple:** The stagehand who switches on the lights and checks the props before the actors come on.

### booting (reboot, boot process)
**Meaning:** Starting a computer until it is ready: firmware checks hardware, a boot loader loads the operating system kernel, and the system then starts drivers and services. A reboot runs this again and clears the state held in memory.
**Usage:** "The server is stuck in a boot loop after that kernel update."
**Related:** BIOS and UEFI, kernel (operating system kernel), driver (device driver), boot loader
**Plain:** Everything a computer does between pressing the power button and being usable. Rebooting is doing it again.
**Simple:** Opening a café: lights on, machines heated, staff in place, and only then the door is unlocked.

### driver (device driver)
**Meaning:** Software that lets the operating system operate a particular device, such as a graphics card, printer or network adapter, through a standard interface. Many drivers run with high privileges, so a faulty one can crash the whole system.
**Usage:** "The blue screens started right after the graphics driver update, roll it back."
**Related:** kernel (operating system kernel), firmware, kernel mode vs user mode
**Plain:** A small program that teaches the computer how to talk to one piece of equipment.
**Simple:** An interpreter between you and a printer that speaks its own language.

### kernel (operating system kernel)
**Meaning:** The core of an operating system, running with full privileges. It manages processes, memory, files and devices, and decides which code gets the processor. Applications reach its services through system calls.
**Usage:** "The kernel killed our process because the machine ran out of memory."
**Related:** system call (syscall), kernel mode vs user mode, driver (device driver), scheduler (task scheduling)
**Plain:** The central part of the operating system that is in charge of the hardware and shares it among programs.
**Simple:** An air traffic controller: planes don't pick runways themselves, they ask and get a turn.

### 32-bit vs 64-bit
**Meaning:** Refers mainly to the width of a processor's registers and memory addresses. 32-bit addresses can name about 4 gigabytes of memory, 64-bit ones vastly more. A 64-bit system often runs 32-bit programs, but not the other way round.
**Usage:** "It crashes past a few gigabytes because we still ship a 32-bit build."
**Related:** memory address, x86 and ARM (CPU architecture), integer overflow
**Plain:** How long the numbers are that a computer uses to find things in memory. Longer numbers allow much more memory.
**Simple:** Short house numbers run out in a huge city. Add more digits and every house can have its own.

### x86 and ARM (CPU architecture)
**Meaning:** Two major processor families with different instruction sets. x86 dominates desktops and many servers, ARM dominates phones and is common in laptops and cloud servers. Native programs and container images have to be built for the right one or run through emulation.
**Usage:** "The image works on the server but not on my ARM laptop, we only built it for x86."
**Related:** instruction set (ISA), emulator, cross-compilation, 32-bit vs 64-bit
**Plain:** Two kinds of processors that speak different machine languages, so a program made for one doesn't directly run on the other.
**Simple:** A cookbook in German is no use to a cook who only reads Japanese until someone translates it.

### instruction set (ISA)
**Meaning:** The defined set of operations a processor understands, with their encoding, registers and memory behavior. It is the contract between software and hardware, so chips that implement the same instruction set can run the same machine code.
**Usage:** "That build uses vector instructions the old server's ISA extensions don't include, so it dies on startup."
**Related:** x86 and ARM (CPU architecture), machine code, compiler, RISC-V
**Plain:** The list of basic commands a type of processor can carry out. ISA stands for instruction set architecture.
**Simple:** The tricks a trained dog knows. You can combine them, but you can't ask for one it never learned.

### endianness (big-endian, little-endian)
**Meaning:** The order in which the bytes of a multibyte number are stored or sent. Little-endian puts the least significant byte first, as x86 does, big-endian the most significant, as network byte order does. Mixing them up produces wildly wrong values.
**Usage:** "The length field reads as millions because the file is big-endian and we read it little-endian."
**Related:** byte, binary format, network byte order, serialization
**Plain:** Whether a computer writes the big end or the small end of a number first.
**Simple:** One country writes dates day first, another year first. Read with the wrong habit, the same digits mean something else.

### virtual memory
**Meaning:** A technique where each process sees its own private address space that the hardware and operating system map to physical memory in pages. It isolates programs and lets rarely used pages live on disk.
**Usage:** "The process shows huge virtual memory but only a small part is actually resident."
**Related:** swap space (swap file), memory address, page fault, RAM (random-access memory, main memory)
**Plain:** Each program is given its own pretend stretch of memory, and the system quietly maps it onto the real one.
**Simple:** Two theaters both sell a "seat 1", yet nobody collides, because each number is only valid inside its own theater and points to a different real chair.

### swap space (swap file)
**Meaning:** Disk space the operating system uses to hold memory pages that don't fit in RAM or haven't been used lately. It helps avoid running out of memory, but disk is far slower, so heavy swapping makes a machine crawl.
**Usage:** "The server isn't short of CPU, it's swapping constantly."
**Related:** virtual memory, RAM (random-access memory, main memory), SSD and HDD (storage drive)
**Plain:** Room on the drive that the computer borrows when its working memory is full.
**Simple:** When the desk is full, some papers go into a box on the floor. Fetching them again takes much longer.

### memory address
**Meaning:** A number identifying a location in memory, usually a byte. Programs use addresses through variables, references and pointers. In modern systems these are virtual addresses that are translated to physical ones.
**Usage:** "The crash is a read from address zero, so something is null."
**Related:** pointer, virtual memory, 32-bit vs 64-bit, segmentation fault
**Plain:** The number that says exactly where in memory a piece of data sits.
**Simple:** A house number on a very long street, so the mail carrier goes straight to the right door.

### file system
**Meaning:** The structure an operating system uses to organize data on storage into files and directories, tracking names, locations, sizes, times and permissions. Examples include NTFS, APFS and ext4, which differ in features and in rules such as case sensitivity.
**Usage:** "The import fails on Linux because its file system treats Logo.png and logo.png as different files."
**Related:** SSD and HDD (storage drive), file permissions (read, write, execute), symbolic link (symlink, shortcut), path
**Plain:** The system that keeps track of which files and folders exist and where their contents are on the drive.
**Simple:** The index of a big archive: you ask by name, and it knows which boxes on which shelves hold the pages.

### filename extension (.txt, .png)
**Meaning:** The part of a file name after the last dot that hints at its format and decides which program opens it. Renaming it doesn't convert the contents, so software that accepts uploads should check the actual data too.
**Usage:** "Don't trust the extension, that .png upload is really something else."
**Related:** file system, MIME type, magic number
**Plain:** The ending like .txt or .png that tells you what kind of file it probably is.
**Simple:** A label on a jar. Writing "jam" on a jar of mustard doesn't change what's inside.

### file permissions (read, write, execute)
**Meaning:** Rules stating who may read, change or run a file. Unix-like systems set these for the owner, the group and everyone else, and on a directory execute means the right to enter it. Windows uses more detailed access control lists.
**Usage:** "The script won't start because it's missing the execute permission."
**Related:** file system, chmod, least privilege, access control list
**Plain:** Settings that say who is allowed to open, edit or run a file.
**Simple:** A shared notice board behind glass: everyone can read it, but only the person with the key can change what's pinned.

### symbolic link (symlink, shortcut)
**Meaning:** A special file that holds the path to another file or folder, which most programs follow automatically. If the target moves or is deleted, the link breaks. Windows .lnk shortcuts look similar but are ordinary files that mainly the desktop shell follows.
**Usage:** "Point the current symlink at the new release folder and the switch is instant."
**Related:** file system, path, hard link
**Plain:** A signpost file that leads to another file, so it can be reached from two places without copying it.
**Simple:** A note on an old desk saying "I've moved to room 12". If room 12 is emptied, the note leads nowhere.

### Linux
**Meaning:** An open-source, Unix-like operating system kernel, and by extension the systems built around it. It runs most servers and cloud machines, is the basis of Android and is used in many embedded devices.
**Usage:** "Test it on Linux too, that's what production runs."
**Related:** Linux distribution (Ubuntu, Debian, Fedora), kernel (operating system kernel), macOS, Windows and Linux, shell
**Plain:** A free operating system that anyone may inspect and change, used on most of the computers behind websites.
**Simple:** An engine design published for all to use, which ends up in trucks, boats and lawnmowers alike.

### Linux distribution (Ubuntu, Debian, Fedora)
**Meaning:** A complete operating system made from the Linux kernel plus system tools, a package manager, default software and an update policy. Distributions differ mainly in package formats, release rhythm and how long versions are supported.
**Usage:** "On Debian you install it with apt, on Fedora with dnf."
**Related:** Linux, package manager, kernel (operating system kernel)
**Plain:** A ready-to-use version of Linux bundled with programs and a way to install more. Ubuntu, Debian and Fedora are well-known ones.
**Simple:** The same car engine sold in different models, each with its own interior and service plan.

### macOS, Windows and Linux
**Meaning:** The three desktop operating systems developers most often target. They differ in file paths, line endings, case sensitivity, shells, packaging and system APIs, so cross-platform software has to be tested on each one it claims to support.
**Usage:** "The path is built with backslashes, so it breaks on macOS and Linux."
**Related:** Linux distribution (Ubuntu, Debian, Fedora), cross-platform, file system, shell
**Plain:** The three main systems that run desktop and laptop computers. A program that works on one may need changes for the others.
**Simple:** Driving on the left or right: the car does the same job, but what fits one country's roads needs adjusting for another's.

### virtual machine (VM)
**Meaning:** A software-based computer with virtual processor, memory, disk and network that runs its own operating system on a physical host. It can be created, copied and deleted like a file. Language runtimes such as the Java Virtual Machine use the term differently.
**Usage:** "Spin up a VM to try the installer on a clean Windows."
**Related:** hypervisor, container vs virtual machine, emulator, bare metal
**Plain:** A computer that exists only as software, running inside a real one.
**Simple:** A second desktop in a window on your laptop that you can break and reset without harming your real one.

### hypervisor
**Meaning:** Software that creates and runs virtual machines, sharing the physical processor, memory and devices among them while keeping them isolated. Some run directly on the hardware, others as an application on top of a normal operating system.
**Usage:** "Patch the hypervisor first, every VM on that host depends on it."
**Related:** virtual machine (VM), bare metal, container vs virtual machine, hardware virtualization
**Plain:** The manager that lets one real computer act as several separate ones.
**Simple:** A landlord who splits one building into flats, hands out space and water, and keeps neighbors out of each other's rooms.

### emulator
**Meaning:** Software that imitates another device's hardware so programs built for it run elsewhere, often by translating its instructions. It is used for testing mobile apps and for running old or foreign software, usually slower than native execution.
**Usage:** "It works in the emulator, but test the camera on a real phone."
**Related:** virtual machine (VM), instruction set (ISA), x86 and ARM (CPU architecture), simulator
**Plain:** A program that pretends to be a different machine, such as a phone or an old game console, on your computer.
**Simple:** An old game cartridge's program runs on your laptop, which plays the part of the console so well that the game never notices.

### embedded system
**Meaning:** A computer built into a larger device to do a dedicated job, as in washing machines, cars or medical equipment. It usually has tight limits on memory, power and cost, and often must react on time and run for years unattended.
**Usage:** "It's an embedded system with very little RAM, that library won't fit."
**Related:** microcontroller (Arduino, ESP32), firmware, Internet of Things (IoT), real-time system
**Plain:** A small computer hidden inside a machine that runs that machine.
**Simple:** The little brain in a washing machine that fills, heats, spins and beeps, and never does anything else.

### Internet of Things (IoT)
**Meaning:** Physical devices with sensors or controls that are connected to a network to send data and receive commands, such as thermostats, meters and cameras. Updating them and securing default passwords are lasting challenges.
**Usage:** "These IoT sensors report over MQTT, and we need a way to update them remotely."
**Related:** embedded system, microcontroller (Arduino, ESP32), MQTT, edge computing
**Plain:** Everyday things connected to the internet so they can report and be controlled. IoT stands for Internet of Things.
**Simple:** A plant pot that notices dry soil and sends your phone a message.

### microcontroller (Arduino, ESP32)
**Meaning:** A single chip combining a processor, memory and input and output pins, made to control hardware directly, usually without a full operating system. Arduino is a popular board platform for beginners, ESP32 a chip family with built-in wireless networking.
**Usage:** "An ESP32 can read the sensor and send it over Wi-Fi, no need for a whole computer."
**Related:** embedded system, firmware, GPIO, Raspberry Pi
**Plain:** A tiny, cheap computer on one chip that reads sensors and switches things on and off.
**Simple:** It checks a button or thermometer and turns on a light or motor, over and over, from the moment it gets power.

### Raspberry Pi
**Meaning:** A family of small, low-cost single-board computers that usually run Linux, with ports and pins for connecting electronics. People use them for learning, home servers and prototypes. The Pico models are microcontroller boards instead.
**Usage:** "We run the office status display on a Raspberry Pi behind the screen."
**Related:** Linux, microcontroller (Arduino, ESP32), GPIO
**Plain:** A cheap, very small computer about as big as a bank card, popular for learning and home projects.
**Simple:** Plug in a screen, keyboard and memory card, and this little board works as a simple desktop computer.

### mainframe
**Meaning:** A large, highly reliable computer built to process enormous numbers of transactions with redundancy and strong input and output capacity. Banks, insurers and airlines still run core systems on them, often with long-lived code such as COBOL.
**Usage:** "The account balance still comes from the mainframe, we just put an API in front of it."
**Related:** supercomputer, high availability (HA), COBOL, batch processing
**Plain:** A big, very dependable computer that handles huge amounts of everyday business, such as card payments.
**Simple:** A supercomputer is built to solve one gigantic problem. A mainframe is built to handle millions of small transactions without stopping.

### supercomputer
**Meaning:** A machine, today typically many thousands of processors and accelerators linked by a very fast network, built for huge calculations such as weather forecasting and physics simulation. Programs must be split to run in parallel to benefit.
**Usage:** "The climate model needs a supercomputer, a single server would take years."
**Related:** parallelism (parallel computing), GPU (graphics processing unit), cluster (node), mainframe
**Plain:** An extremely powerful computer made of many connected machines that work on one enormous calculation together.
**Simple:** Thousands of people each solving one patch of a giant puzzle and passing edge pieces to their neighbors.

### data center
**Meaning:** A building or hall housing many servers, storage and network equipment, with redundant power, cooling, connectivity and physical security. Cloud regions are made of data centers, often grouped into separate zones so one failure doesn't take out everything.
**Usage:** "A power cut in one data center shouldn't matter, we run in two zones."
**Related:** infrastructure, on-premises (on-prem, self-hosted), availability zone, high availability (HA)
**Plain:** A large building filled with computers that keep websites and online services running.
**Simple:** A warehouse where the shelves hold computers, with its own backup power and very strong air conditioning.

### quantum computing (qubit)
**Meaning:** Computing with quantum effects such as superposition, entanglement and interference. Its unit, the qubit, can be in a combination of 0 and 1 until measured. It promises speedups for particular problems such as factoring and simulating molecules, not for everyday software.
**Usage:** "Quantum computers won't speed up our web app, but they are why we're planning post-quantum encryption."
**Related:** post-quantum cryptography, Shor's algorithm, supercomputer
**Plain:** A very different kind of computer that uses the odd rules of tiny particles to tackle certain hard problems. A qubit is its basic unit.
**Simple:** Like waves in a pond, wrong answers can cancel each other and right ones add up. That only works for specially shaped problems.

### thermal throttling
**Meaning:** A processor or graphics chip automatically lowering its speed when it gets too hot, to avoid damage. It causes performance that starts well and drops under sustained load, often through dust, poor airflow or thin device cases.
**Usage:** "The benchmark falls off after five minutes, that's thermal throttling, not a memory leak."
**Related:** clock speed (GHz), CPU (central processing unit, processor), GPU (graphics processing unit)
**Plain:** A chip deliberately slowing itself down because it's overheating.
**Simple:** A runner on a hot day drops to a jog to keep from collapsing.

### graphics card memory (VRAM)
**Meaning:** Memory dedicated to a graphics processor, holding textures, frame buffers and, for AI work, model weights and intermediate data. Its size often decides which models or settings run at all, and spilling into system memory is much slower.
**Usage:** "The model doesn't fit in VRAM, try a quantized version or a smaller batch."
**Related:** GPU (graphics processing unit), quantization (model quantization), RAM (random-access memory, main memory)
**Plain:** The graphics chip's own working memory. VRAM stands for video random-access memory.
**Simple:** The painter's own side table: whatever fits on it is within reach, and the rest must be fetched from across the room.

### semiconductor (chip, integrated circuit)
**Meaning:** A semiconductor is a material, mostly silicon, whose conductivity can be controlled. An integrated circuit, or chip, packs many transistors made from it onto one small piece, forming processors, memory and sensors. Chip factories are costly and slow to build.
**Usage:** "We're redesigning the board around a different chip, because the old one won't be in stock for months."
**Related:** CPU (central processing unit, processor), transistor, microcontroller (Arduino, ESP32), motherboard
**Plain:** The tiny slab of silicon with microscopic electric switches that makes computers work.
**Simple:** A whole city of light switches shrunk onto something the size of a fingernail.

### kernel mode vs user mode
**Meaning:** Two privilege levels enforced by the processor. Kernel mode may access all memory and hardware, user mode is restricted and must ask the kernel through system calls. The separation means an ordinary program's crash doesn't normally take down the system.
**Usage:** "A bug in user mode crashes one app, the same bug in kernel mode crashes the machine."
**Related:** kernel (operating system kernel), system call (syscall), driver (device driver)
**Plain:** The operating system's core is allowed to do anything, while normal programs are kept on a short leash.
**Simple:** Bank customers stay in the lobby and ask at the counter. Only staff walk into the vault.

### system call (syscall)
**Meaning:** The controlled way a program asks the kernel for a service it may not perform itself, such as opening a file, sending data or creating a process. Each call switches into kernel mode, which costs more than an ordinary function call.
**Usage:** "Trace the syscalls and you'll see which file it fails to open."
**Related:** kernel (operating system kernel), kernel mode vs user mode, strace
**Plain:** A program's official request to the operating system to do something for it.
**Simple:** Filling in a request slip at an archive, where a staff member fetches the file because you may not go in.
