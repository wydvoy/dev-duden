# Virtualization

### Hypervisor Type 1 (bare-metal)
**Meaning:** A hypervisor that runs directly on the host hardware without an underlying operating system. It has direct access to CPU, memory and I/O devices.
**Usage:** "ESXi and KVM are type-1 hypervisors; they manage the hardware directly."
**Related:** type 2, bare-metal, VM escape, virtualization layer
**Plain:** A program that runs straight on the computer's hardware with no regular operating system under it. It splits the machine into several separate virtual computers.
**Simple:** A landlord owns the whole building and divides it into apartments directly, with no middle manager in between.

### Hypervisor Type 2 (hosted)
**Meaning:** A hypervisor that runs as an application on top of a host operating system. The OS mediates hardware access for the guests.
**Usage:** "VirtualBox runs as a type-2 hypervisor on top of Windows or Linux."
**Related:** type 1, hosted, VMware Workstation, guest OS
**Plain:** A program that runs as an ordinary app on top of an operating system and creates virtual computers inside it. The operating system handles hardware access for them.
**Simple:** On your laptop you open an app, and a whole second computer appears inside a window, running its own programs.

### VM vs Container
**Meaning:** A virtual machine virtualizes the entire hardware stack and runs its own kernel, while a container shares the host kernel and isolates user-space only.
**Usage:** "A VM needs its own OS boot; a container starts in seconds because the kernel is shared."
**Related:** hypervisor, kernel, isolation, overhead
**Plain:** A virtual machine imitates a whole computer and runs its own operating system core. A container shares the main computer's core and only keeps the apps separated.
**Simple:** A virtual machine is a separate house with its own kitchen. A container is a room in a shared house using one kitchen.

### VM Escape
**Meaning:** A security vulnerability that lets a guest VM break out of the virtualization boundary and execute code on the host.
**Usage:** "The CVE was a VM escape via a paravirtualized device driver."
**Related:** hypervisor, privilege escalation, sandbox, host compromise
**Plain:** A security flaw that lets a program inside a virtual computer break out and run code on the real machine hosting it.
**Simple:** A game inside a sandbox app suddenly opens files on your actual laptop that it should never have seen.

### Virtio
**Meaning:** A virtual I/O device standard that provides efficient paravirtualized device drivers for guests, reducing the overhead of emulated hardware.
**Usage:** "We use virtio-net and virtio-scsi so the guest network and disk perform close to native."
**Related:** paravirtualization, virtio-blk, virtio-net, QEMU
**Plain:** A standard set of virtual devices that let a virtual computer talk to its host directly, instead of pretending to be real hardware, so disk and network work faster.
**Simple:** Instead of mailing letters through a fake post office, two roommates simply hand notes across the table.

### Virtio-blk
**Meaning:** The virtio block device driver, presenting virtual disks to the guest that the host backs with physical storage.
**Usage:** "Attaching the database volume via virtio-blk gives us trim and discard support."
**Related:** virtio, block device, disk passthrough, QEMU
**Plain:** The virtio disk driver. It gives a virtual computer a disk that is really stored on the host's physical drives.
**Simple:** A virtual computer saves a file to its disk, and the file actually lands on a real drive in the host machine.

### Virtio-net
**Meaning:** The virtio network device driver, giving the guest a virtual Ethernet adapter that the host services through a software bridge or SR-IOV.
**Usage:** "The VM's throughput jumps when we switch from e1000 to virtio-net."
**Related:** virtio, network interface, bridge, SR-IOV
**Plain:** The virtio network driver. It gives a virtual computer a network card, and the host passes its traffic onward to the real network.
**Simple:** A virtual computer loads a web page, and the host machine quietly carries the page through its own real network cable.

### VM Snapshot
**Meaning:** A point-in-time copy of a VM's state (memory, device settings) that can be restored later. Can be crash-consistent or guest-quiesced.
**Usage:** "We snapshot before the upgrade, then revert if the new version fails its health checks."
**Related:** checkpoint, state save, disk snapshot, restore
**Plain:** A saved copy of a virtual computer's state at one moment, such as its settings and possibly memory, that can be restored later.
**Simple:** Before updating a virtual computer, you save its state. The update breaks things, so you jump back to the saved moment.

### Nested Virtualization
**Meaning:** Running a hypervisor inside a VM, so the inner hypervisor can create its own guests. Requires host and guest support for EPT/NPT.
**Usage:** "The CI lab runs nested KVM so each build agent gets its own isolated environment."
**Related:** EPT, NPT, hypervisor, inner guest
**Plain:** Running a virtual-machine program inside a virtual computer, so that virtual computer can create its own virtual computers. The hardware and both layers must support it.
**Simple:** A computer inside a computer starts its own little computer, like a dollhouse with a tiny dollhouse inside it.

### GPU Passthrough
**Meaning:** Assigning a physical GPU device directly to a VM so it can access the hardware without the hypervisor's intermediate driver translation.
**Usage:** "GPU passthrough lets the rendering VM see the full device rather than a virtual slice."
**Related:** vGPU, vDPA, IOMMU, device assignment
**Plain:** A real graphics card is handed directly to one virtual computer, so it uses the card itself instead of going through a translating layer.
**Simple:** A video-editing virtual computer gets the whole graphics card to itself, rendering scenes as if the card sat in its own box.

### vGPU (virtual GPU)
**Meaning:** A time-shared or partitioned physical GPU presented to multiple VMs, managed by the driver on the host.
**Usage:** "We enable vGPU so four design VMs share the single physical card."
**Related:** GPU passthrough, CUDA, GRID license, IOMMU
**Plain:** One physical graphics card is shared among several virtual computers, either by taking turns or by splitting it, with the host managing the sharing.
**Simple:** Four designers each see their own graphics card, but all four are quietly sharing one card in the server.

### IOMMU (Input-Output Memory Management Unit)
**Meaning:** Hardware that isolates DMA between devices and system memory, essential for safe device passthrough and preventing DMA attacks.
**Usage:** "Without IOMMU-enabled VT-d we cannot pass through the NIC safely."
**Related:** device isolation, VT-d, AMD-Vi, DMA protection
**Plain:** A hardware part that controls which memory each device can reach on its own. It keeps devices fenced in, which makes handing them to virtual computers safe.
**Simple:** A hotel key card opens only your room, so a guest given a room can't wander into anyone else's.

### Full Virtualization
**Meaning:** Virtualizing hardware so unmodified guest OSes can run without changes; the hypervisor traps privileged instructions.
**Usage:** "Windows Server runs under full virtualization because we cannot install a paravirtualized kernel."
**Related:** para-virtualization, trap, binary translation, hardware assist
**Plain:** The virtual-machine program fully imitates the hardware, so an unchanged operating system can run inside. When the guest tries a sensitive operation, the virtual-machine program catches it and handles it.
**Simple:** You install a normal, unmodified copy of an operating system in a virtual computer, and it runs as if on real hardware.

### Para-virtualization
**Meaning:** Guest OS modifications that cooperate with the hypervisor by calling hypercalls instead of trapping instructions.
**Usage:** "Linux guests use para-virtualization for better I/O throughput; Windows does not."
**Related:** hypervisor, hypercall, virtio, full virtualization
**Plain:** The operating system inside a virtual computer is modified to cooperate with the host. It asks the host directly for help instead of attempting operations the host must catch.
**Simple:** A guest knows they're in a hotel and calls the front desk for towels, instead of searching the building for a laundry room.

### Hardware Virtual Machine (KVM)
**Meaning:** The Linux kernel's built-in type-1 hypervisor module that turns the kernel into a hypervisor using Intel VT-x or AMD-V.
**Usage:** "KVM + QEMU gives us a complete type-1 hypervisor on standard x86 hardware."
**Related:** kernel module, QEMU, /dev/kvm, type 1
**Plain:** KVM is a part of the Linux core that turns Linux itself into a virtual-machine host, using special processor features built for running virtual computers.
**Simple:** A Linux server flips on a built-in feature and can suddenly run several separate virtual computers on its processor.

### QEMU
**Meaning:** A generic and open-source machine emulator and virtualizer that can run guests with or without KVM acceleration.
**Usage:** "QEMU provides the machine model; KVM provides the CPU acceleration."
**Related:** KVM, machine emulator, accelerator, libvirt
**Plain:** A free program that imitates a whole computer so other systems can run inside it. It can work alone or use KVM to run much faster.
**Simple:** On a regular laptop, you start a program that boots an entirely different computer, and it appears in a window.

### libvirt
**Meaning:** A management and monitoring toolkit for virtualization, providing a C API and the virsh CLI to create, start and manage VMs and networks.
**Usage:** "We use virsh to define the VM's XML and let libvirt start it with the right network."
**Related:** XML domain, virsh, network bridge, storage pool
**Plain:** A toolkit for creating, starting, watching and managing virtual computers and their networks, through a programming interface and a command-line tool.
**Simple:** From one control panel, you click to create, start and stop several virtual computers without touching each one separately.

### VM Resource Overcommit
**Meaning:** Advertising more virtual CPUs or memory than the host physically has, relying on workloads not using their full allocation simultaneously.
**Usage:** "Overcommitting memory 4x works because most apps idle, but the OOM killer will fire if they all peak."
**Related:** ballooning, swap, page sharing, transparent page sharing
**Plain:** A host promises its virtual computers more processor or memory than it really has, betting they won't all use their full share at once.
**Simple:** A gym sells 500 memberships for 100 machines, because most members never show up at the same time. On New Year's, lines form.

### Memory Ballooning
**Meaning:** A technique where the hypervisor inflates a guest-backed memory driver to reclaim physical memory from the VM.
**Usage:** "The balloon driver inflated and the host reclaimed 2 GB without killing the VM."
**Related:** overcommit, swap, driver, kernel
**Plain:** The host reclaims memory from a running virtual computer by inflating a helper inside it. The helper grabs memory the guest isn't using and hands it back to the host.
**Simple:** A balloon inflates inside a crowded closet, pushing unused stuff aside, so the space it holds can be lent to the closet next door.

### Snapshots vs Backups
**Meaning:** A snapshot is a quick copy of the disk or state at a moment; a backup is a durable copy usually stored off-host for disaster recovery. Snapshots can be lost if the host crashes.
**Usage:** "The snapshot was on the same host; after the disk failure we restored from the off-host backup instead."
**Related:** backup, disaster recovery, point-in-time copy, durability
**Plain:** A snapshot is a quick copy at one moment, often kept on the same machine. A backup is a lasting copy stored elsewhere, so it survives if that machine dies.
**Simple:** A photo of your notes saved on the same phone dies with the phone. A copy emailed to a friend survives.

### vMotion / Live Migration
**Meaning:** Moving a running VM from one host to another with no downtime, shared storage and identical CPU architectures.
**Usage:** "vMotion shifted the workload to the new host while the app kept serving requests."
**Related:** vSphere, shared storage, vSAN, migration
**Plain:** A running virtual computer is moved from one host machine to another without stopping it. This usually needs shared storage and matching processor types.
**Simple:** A train passenger keeps typing on a laptop while the carriage gets shifted onto another track, never noticing the move.

### Live Migration (Storage-Live)
**Meaning:** Moving a VM's disk image while it runs, requiring a storage layer that supports concurrent read/write from multiple hosts.
**Usage:** "We used storage live migration to rebalance capacity without downtime."
**Related:** vMotion, shared storage, Ceph, NFS
**Plain:** A running virtual computer's disk is moved to different storage while it keeps working. The storage setup must let both locations be read and written during the move.
**Simple:** Movers carry your books to a new shelf one by one while you keep reading and reaching for them.

### Checkpoint / Saved State
**Meaning:** Serializing a VM's memory and registers to disk, then restoring it later exactly where it left off. Used for backup and migration.
**Usage:** "The checkpoint saved the web tier's state so we could restart it on a different node."
**Related:** snapshot, migration, resume, hypervisor
**Plain:** A virtual computer's memory and processor state are written to disk, then later loaded back so it continues exactly where it stopped. Used for backups and moving.
**Simple:** You pause a game, save everything to a card, and later, on another console, it resumes mid-jump exactly where you stopped.

### Hypervisor Escape
**Meaning:** Synonym for VM escape, emphasizing the hypervisor as the target of the breakout.
**Usage:** "The researcher demonstrated a hypervisor escape via a malformed PCI config space."
**Related:** VM escape, CVE, privilege escalation, host compromise
**Plain:** Another name for breaking out of a virtual computer, stressing that the program running the virtual computers is the thing being broken through.
**Simple:** A guest inside a locked hotel room breaks the building's own walls to reach the manager's office.

### Container vs VM Density
**Meaning:** On the same hardware, you can run many more containers than VMs because containers share the host kernel and have less overhead.
**Usage:** "A single host runs 500 containers but only 12 VMs before the CPU saturates."
**Related:** overhead, kernel, isolation, packing
**Plain:** Containers share the main computer's operating system core and carry less extra weight than virtual machines, so far more of them fit on the same hardware.
**Simple:** One server fits a handful of separate houses, or many more rooms in one big shared house with one kitchen.

### Hypercall
**Meaning:** A guest-initiated call into the hypervisor, used in para-virtualized drivers such as virtio.
**Usage:** "The network driver issues a virtio net virtqueue hypercall to send packets."
**Related:** virtio, hypervisor, para-virtualization, hypervisor interface
**Plain:** A request that the operating system inside a virtual computer sends straight to the program hosting it, used by cooperative drivers like virtio.
**Simple:** A guest dials the front desk directly from their room phone to ask for something, rather than leaving the hotel to find it.

### SPICE (Simple Protocol for Independent Computing Environments)
**Meaning:** A remote display protocol for virtual desktops, carrying mouse, keyboard and video data between guest and client.
**Usage:** "The admin uses SPICE to connect to the VM console when SSH is not available."
**Related:** QEMU, RDP, VNC, remote display
**Plain:** A way to see and control a virtual computer's screen from far away. It carries mouse, keyboard and picture between the virtual computer and your viewer.
**Simple:** From home, you move your mouse and watch a virtual desktop in a window respond as if it were on your desk.

### VM Template / Gold Image
**Meaning:** A pre-built, approved VM image used as the starting point for new deployments, often with OS, agents and configs already included.
**Usage:** "The golden VM template has the monitoring agent pre-installed and licensed."
**Related:** VM image, base image, AMI, clone
**Plain:** An approved, ready-made virtual computer image used as the starting point for new ones, often with the operating system, tools and settings already installed.
**Simple:** A bakery keeps a perfect cake mold. Every new cake comes out with the same shape and decorations already in place.

### Guest Additions / Tools
**Meaning:** Proprietary or open drivers installed inside a VM to improve performance, enable clipboard copy and provide time synchronization.
**Usage:** "Guest Additions fix the screen resolution and enable seamless windows."
**Related:** QEMU, virtio, performance, clipboard
**Plain:** These tools run inside a virtual machine, a computer simulated on another computer. They help the two systems share features such as a clipboard or keep their clocks in sync.
**Simple:** You enable the shared clipboard, copy a sentence inside the virtual machine and paste it into a document on your main computer.

### PXE Boot
**Meaning:** Network bootstrapping of a VM or bare-metal host using a DHCP/TFTP server to load a kernel and initramfs over the network.
**Usage:** "We PXE-boot every new node so the installer runs without a local disk."
**Related:** DHCP, TFTP, iPXE, kernel
**Plain:** A computer starts up by downloading its startup files from a server over the network, instead of reading them from its own disk.
**Simple:** A new office computer with no disk switches on and pulls everything it needs to start from a server down the hall.

### UEFI vs BIOS in VMs
**Meaning:** The firmware interface the guest uses to boot; UEFI is modern, supports larger disks and secure boot, while BIOS is legacy.
**Usage:** "The VM refuses to boot from a disk larger than 2 TB unless we enable UEFI."
**Related:** firmware, secure boot, GPT, MBR
**Plain:** The built-in startup program a virtual computer uses to boot. UEFI is the newer kind, supporting larger disks and secure startup checks; BIOS is the older kind.
**Simple:** A virtual computer can't start from its huge new disk until you switch its startup setting from the old style to the new one.

### OVF / OVA
**Meaning:** Open Virtualization Format (OVF) is an open standard for packaging and distributing VMs; OVA is the compressed tar archive of an OVF package.
**Usage:** "We ship the appliance as an OVA so the hypervisor imports it in one step."
**Related:** OVF, package, hypervisor, appliance
**Plain:** OVF is an open standard for packaging a virtual computer so it can be shared. OVA is that package bundled into one file.
**Simple:** You download one file, double-click it, and a complete, ready-to-run virtual computer appears in your app.

### guest OS and host OS
**Meaning:** In virtualisation, the host OS runs on the physical machine and provides or controls the hypervisor, while a guest OS runs inside a virtual machine on top of it. Guests are isolated from the host and from each other.
**Usage:** "The guest OS sees four vCPUs, but the host is oversubscribed so they're slower than they look."
**Related:** virtual machine (VM), Hypervisor Type 1 (bare-metal), Guest Additions / Tools
**Plain:** When one computer runs another pretend computer inside it, the real computer's system is the host and the system inside the pretend computer is the guest.
**Simple:** A homeowner (host) rents out a room to a lodger (guest) who lives there but has their own locked space.

### virtual machine (VM)
**Meaning:** A software-defined computer with its own virtual CPU, memory, disks and network, running a full guest operating system on a hypervisor, usually with hardware virtualisation support. Many isolated VMs can share one physical server.
**Usage:** "Spin up a VM with the old OS version to reproduce the customer's bug."
**Related:** guest OS and host OS, Hypervisor Type 1 (bare-metal), container, snapshot
**Plain:** A pretend computer created by software that runs inside a real computer. It behaves like a separate machine with its own operating system.
**Simple:** Like a flat inside an apartment building: separate front door and rooms, but sharing the same building.
