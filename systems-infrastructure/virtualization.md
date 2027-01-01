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

### SLAT (EPT, NPT)
**Meaning:** Second Level Address Translation: a CPU feature, called EPT on Intel and NPT/RVI on AMD, that translates guest physical addresses to host physical addresses in hardware, removing the need for slow shadow page tables in the hypervisor.
**Usage:** "Without EPT the hypervisor falls back to shadow paging and memory-heavy guests crawl."
**Related:** hardware-assisted virtualization, page table, hypervisor, MMU
**Plain:** A processor feature that lets virtual computers find their memory quickly, without the host software translating every address by hand.
**Simple:** Like a building directory that maps flat numbers directly to floors, instead of asking the caretaker each time.

### hardware-assisted virtualization (Intel VT-x, AMD-V)
**Meaning:** CPU extensions that add a special execution mode for guest operating systems, letting a hypervisor run unmodified guests efficiently and trap sensitive instructions in hardware instead of using binary translation. Most modern hypervisors require them.
**Usage:** "KVM won't start VMs until you enable VT-x in the BIOS."
**Related:** hypervisor, SLAT, KVM, paravirtualization
**Plain:** Built-in processor features that make it much faster and easier to run virtual computers on one machine.
**Simple:** Like a building with ready-made partition walls, so splitting it into flats is quick instead of building walls yourself.

### Hyper-V
**Meaning:** Microsoft's type-1 hypervisor, built into Windows Server and Windows Pro editions, that runs Windows and Linux virtual machines. It also underpins features like WSL2 and Windows sandboxing.
**Usage:** "WSL2 runs inside a lightweight Hyper-V VM, which is why VirtualBox used to conflict with it."
**Related:** Hypervisor Type 1 (bare-metal), virtual machine, VMware ESXi, WSL
**Plain:** Software built into Windows that lets one computer run several separate virtual computers.
**Simple:** Like a big house that comes with built-in partitions, letting you rent out several separate rooms.

### system containers (LXC)
**Meaning:** Containers that run a full Linux user space with its own init system and multiple services, behaving like a lightweight VM while sharing the host kernel. LXC and Incus/LXD are common implementations, unlike single-process application containers such as Docker.
**Usage:** "Spin up an LXC container with systemd in it; it's cheaper than a full VM for this test box."
**Related:** container, VM vs Container, namespaces, Proxmox VE
**Plain:** Containers that act like a whole small computer with many programs, while still sharing the main system's core to stay light.
**Simple:** Like a fully furnished studio inside a shared building, using the building's plumbing but feeling like a separate home.

### microVM (Firecracker)
**Meaning:** A minimal virtual machine with a stripped-down device model that boots in milliseconds and uses little memory, giving VM-level isolation with near-container speed. Firecracker, built on KVM, is used for serverless functions and sandboxes.
**Usage:** "Each function invocation runs in its own Firecracker microVM, so tenants never share a kernel."
**Related:** serverless, KVM, sandboxed container runtime, unikernel
**Plain:** A tiny, very fast-starting virtual computer that keeps programs strongly separated while using few resources.
**Simple:** Like a pop-up tent instead of a house: it goes up in seconds but still gives you private walls.

### Proxmox VE (Proxmox Virtual Environment)
**Meaning:** An open-source virtualization platform based on Debian that manages KVM virtual machines and LXC containers through a web UI, with clustering, live migration, backups and storage integrations such as Ceph and ZFS.
**Usage:** "The homelab runs on a three-node Proxmox cluster with Ceph for shared storage."
**Related:** KVM, system containers (LXC), Ceph, hypervisor
**Plain:** Free software you install on servers to create and manage many virtual computers and containers from a web page.
**Simple:** Like a property manager's app for renting out rooms across several buildings from one screen.

### thin vs thick provisioned disk (qcow2, VMDK)
**Meaning:** Virtual disk images, such as qcow2 for KVM or VMDK for VMware, can be thin (grow as the guest writes) or thick (all space allocated up front). Thin saves space but risks running out on overcommitted storage; thick guarantees space and avoids growth overhead.
**Usage:** "Convert the VMDK to qcow2 and keep it thin so the template only takes 4 GB."
**Related:** thin provisioning, virtual machine, snapshot, block storage
**Plain:** A virtual computer's disk can either grow as it fills up or reserve its full size from the start.
**Simple:** Like an expandable suitcase versus a hard case that always takes the same space in the boot.

### Vagrant
**Meaning:** A command-line tool for creating reproducible development environments from a Vagrantfile that describes a base box, provider (VirtualBox, VMware, Hyper-V, libvirt) and provisioning scripts. It is now often replaced by containers or dev containers.
**Usage:** "Run vagrant up and you get the same Ubuntu VM with the database preinstalled as everyone else."
**Related:** VirtualBox, dev container, infrastructure as code, provisioning
**Plain:** A tool that builds an identical virtual computer for every developer to work in, from a short recipe file.
**Simple:** Like a flat-pack furniture kit with instructions, so everyone ends up with an identical bookshelf.

### VDI (virtual desktop infrastructure)
**Meaning:** Hosting user desktops as virtual machines on central servers and delivering them over the network through remote display protocols, so users work from thin clients or any device while data stays in the data centre.
**Usage:** "Contractors get a VDI session, so no source code ever lands on their laptops."
**Related:** virtual machine, remote desktop, thin client, hypervisor
**Plain:** Running people's work computers as virtual computers in a data centre, which they use remotely from any device.
**Simple:** Like streaming a TV channel: the show lives at the station and your screen only displays it.

### virtual NIC (vNIC)
**Meaning:** A software network interface presented to a virtual machine or container, either emulated (such as e1000) or paravirtualized (such as virtio-net or vmxnet3), and connected to a virtual switch or bridge on the host.
**Usage:** "Switch the guest's vNIC from e1000 to virtio and throughput doubles."
**Related:** virtual switch, paravirtualization, network interface, bridge
**Plain:** A pretend network card that a virtual computer uses to connect to the network, handled by software on the host.
**Simple:** Like a phone extension that works like a real line but is routed through the office switchboard.

### virtual switch (vSwitch)
**Meaning:** A software switch inside a hypervisor host that connects virtual NICs of VMs to each other and to physical network adapters, with features such as VLAN tagging and port policies. Examples include Linux bridge, Open vSwitch and VMware vSwitch.
**Usage:** "Put the database VMs on a separate port group on the vSwitch, tagged with VLAN 30."
**Related:** virtual NIC, VLAN, Open vSwitch, bridge
**Plain:** Software inside a host machine that connects its virtual computers to each other and to the real network.
**Simple:** Like a building's internal mail room that passes notes between flats and to the outside post.

### VirtualBox (Oracle VM VirtualBox)
**Meaning:** A free, cross-platform type-2 hypervisor that runs on Windows, macOS, Linux and Solaris hosts and runs guest operating systems in windows on the desktop. It is common for development, testing and learning.
**Usage:** "Spin up a Linux guest in VirtualBox to test the installer before you touch the real server."
**Related:** Hypervisor Type 2 (hosted), Vagrant, virtual machine, snapshot
**Plain:** A free app that lets you run another operating system in a window on your own computer.
**Simple:** Like having a second computer inside a window on your laptop, which you can reset any time.

### VM sprawl
**Meaning:** Uncontrolled growth in the number of virtual machines, often forgotten test or orphaned VMs, that waste compute, storage and licences and create unpatched security risks. Tagging, ownership, expiry policies and automation help contain it.
**Usage:** "Half the cluster is VM sprawl; nobody knows who owns those test boxes from two years ago."
**Related:** virtual machine, cloud cost, asset inventory, tagging
**Plain:** When too many forgotten virtual computers pile up, wasting money and becoming security risks because nobody looks after them.
**Simple:** Like a fridge full of old leftovers no one claims, taking up space and slowly going bad.

### VMware ESXi and vSphere
**Meaning:** ESXi is VMware's type-1 hypervisor installed directly on servers; vSphere is the wider platform that combines ESXi hosts with vCenter management for clusters, live migration (vMotion), high availability and distributed switching.
**Usage:** "vMotion the VM to another ESXi host before we patch this one."
**Related:** Hypervisor Type 1 (bare-metal), live migration, virtual switch, Proxmox VE
**Plain:** Widely used business software for running many virtual computers on servers and managing them all centrally.
**Simple:** Like a fleet manager controlling many delivery vans, moving loads between them without stopping deliveries.

### Xen (Xen Project hypervisor)
**Meaning:** An open-source type-1 hypervisor that runs a privileged control domain (dom0) alongside guest domains, supporting both paravirtualized and hardware-assisted guests. It powered early public clouds and is still used in some security-focused systems.
**Usage:** "The older instances ran on Xen; the newer ones moved to a KVM-based hypervisor."
**Related:** hypervisor, paravirtualization, KVM, Hypervisor Type 1 (bare-metal)
**Plain:** Free software that runs directly on a server and splits it into several separate virtual computers.
**Simple:** Like a landlord's office in one flat that manages all the other flats in the building.

### sandboxed container runtime (gVisor, Kata Containers)
**Meaning:** A container runtime that adds an extra isolation layer between containers and the host kernel: gVisor intercepts system calls in a user-space kernel, while Kata Containers runs each pod in a lightweight VM. Both trade some performance for stronger security.
**Usage:** "Untrusted customer code runs with the gVisor runtime class so a kernel exploit can't reach the node."
**Related:** container runtime, microVM (Firecracker), container escape, sandbox
**Plain:** A way of running containers with an extra protective wall so that harmful code inside cannot reach the main machine.
**Simple:** Like putting a visitor in a glass room inside the shop, so they can browse but can't touch the safe.

### unikernel
**Meaning:** A single-purpose machine image that compiles an application together with only the operating system libraries it needs into one address space, running directly on a hypervisor. It boots fast and has a small attack surface but is harder to debug.
**Usage:** "The unikernel image is a few megabytes and boots in under 50 milliseconds."
**Related:** microVM (Firecracker), hypervisor, library OS, container
**Plain:** A program packaged with just the bare minimum of operating system it needs, so it runs as a tiny, fast, single-purpose virtual computer.
**Simple:** Like a food truck carrying only what one dish needs, instead of a full restaurant kitchen.

### confidential VM (AMD SEV-SNP, Intel TDX)
**Meaning:** A virtual machine whose memory is encrypted by the processor, so that the hypervisor and cloud operator cannot read it. Remote attestation proves to the owner that it really runs in this mode. It does not protect against flaws in the guest itself.
**Usage:** "Release the key only after the confidential VM has passed attestation."
**Related:** Confidential computing, TEE, Hypervisor Type 1, KMS
**Plain:** A rented virtual computer whose working memory even the landlord cannot look into.
**Simple:** A hotel room whose safe not even the manager can open.

### virtiofs (shared folder for VMs)
**Meaning:** A file system that lets a virtual machine use a directory of its host with near-local behaviour and speed, built for virtualisation and not on a network protocol. Container tools on macOS use it to share source folders with their Linux VM.
**Usage:** "File watching got much faster after we switched the dev VM's shared folder to virtiofs."
**Related:** Virtio, Bind mount, NFS, QEMU
**Plain:** The computer and the virtual computer inside it use the same folder.
**Simple:** A drawer that opens from both the kitchen and the dining room.

### QEMU guest agent
**Meaning:** A small service inside a virtual machine through which the host can ask for its addresses, shut it down cleanly or freeze its file systems for a consistent snapshot. Without it, a snapshot looks like the state after a power cut.
**Usage:** "Install the guest agent, otherwise the backup snapshots are only crash-consistent."
**Related:** Guest Additions / Tools, VM Snapshot, Proxmox VE, libvirt
**Plain:** A helper inside the virtual computer that carries out polite requests from outside.
**Simple:** An interpreter inside the submarine who can say "hold still, we are taking a photo".

### CPU ready time (CPU ready, RDY)
**Meaning:** The time a virtual machine was ready to run but had to wait for a physical core. High values mean the host is overcommitted, and the guest itself only notices unexplained slowness. Giving the machine more virtual CPUs often makes it worse.
**Usage:** "The VM looks idle inside, but CPU ready is at 15 percent on the host."
**Related:** VM Resource Overcommit, steal time, VMware ESXi and vSphere, rightsizing
**Plain:** How long a virtual computer has to queue until a real processor is free for it.
**Simple:** Standing dressed at the edge of the pool because every lane is occupied.

### hyperconverged infrastructure (HCI)
**Meaning:** A design where each server supplies both computing power and storage, and software pools the local disks of all nodes into shared storage. It avoids a separate SAN and grows node by node, but ties both kinds of growth together.
**Usage:** "With HCI we add a node when storage runs low, even though we don't need more CPU."
**Related:** SAN, Ceph, Proxmox VE, VMware ESXi and vSphere
**Plain:** Every server brings computing power and storage, and software makes one large system from them.
**Simple:** A potluck where each guest brings a chair and a dish, so capacity grows with every arrival.

### OpenStack
**Meaning:** An open-source platform for running your own infrastructure cloud, with services for virtual machines, networks, storage and identity. It is used by telecoms, research and hosting companies, and it takes an experienced team to operate.
**Usage:** "We need self-service VMs for sixty teams on our own hardware, that's OpenStack territory."
**Related:** IaaS / PaaS / SaaS, Ceph, Hardware Virtual Machine, multi-cloud and hybrid cloud
**Plain:** Software for building your own rental service for virtual computers.
**Simple:** A kit for opening your own car rental firm, not just renting one car.

### Incus (LXD fork)
**Meaning:** A community-led manager for system containers and virtual machines, forked from LXD in 2023 after Canonical took LXD under its own control. It offers images, profiles, storage pools, clustering and one command line for both kinds of instance.
**Usage:** "Spin up an Incus container for the test, it behaves like a full machine but starts in a second."
**Related:** system containers, virtual machine, Proxmox VE, LXC
**Plain:** One tool manages both lightweight and full virtual computers.
**Simple:** A campsite office renting out both tents and cabins at the same desk.

### P2V and V2V migration (physical to virtual, virt-v2v)
**Meaning:** Converting a physical server into a virtual machine, or moving a VM from one hypervisor to another. Disk drivers and network names are the usual pitfalls: without the right storage driver in place, the copied system does not boot.
**Usage:** "Install the virtio drivers before the V2V run, or Windows will blue-screen on the new host."
**Related:** virtual machine, Virtio, OVF / OVA, lift and shift
**Plain:** A computer is transferred as it is into a virtual one, or from one virtual environment to another.
**Simple:** Transplanting a tree with all its roots: it survives only if the new soil fits.

### virtualization
**Meaning:** Running several isolated virtual computers on one physical machine, each with its own operating system, through a hypervisor. It improves hardware use and makes systems easy to create, copy and move, at some overhead and with a shared failure point.
**Usage:** "We virtualized the old boxes and got six servers onto one."
**Related:** hypervisor (VMM, virtual machine monitor), virtual machine, containerization, VM host (virtualization host)
**Plain:** One real computer acts as several separate ones, each running its own system.
**Simple:** A house split into apartments: one building, separate front doors, and each household lives its own way.

### hypervisor (VMM, virtual machine monitor)
**Meaning:** Software that creates and runs virtual machines and shares CPU, memory and devices among them. Type 1 runs directly on the hardware, such as ESXi or Xen; type 2 runs as a program on an operating system. KVM turns Linux itself into one.
**Usage:** "Patching the hypervisor means moving the VMs off that host first."
**Related:** virtual machine, KVM, VM host (virtualization host), virtualization
**Plain:** The program that lets one computer run several virtual computers and divides its power among them.
**Simple:** A landlord who splits the water and power of one building among the tenants.

### VM host (virtualization host)
**Meaning:** The physical server that runs a hypervisor and supplies CPU, memory, storage and network to its guest machines. Overcommitting it lets guests compete, and its failure or maintenance affects all of them at once.
**Usage:** "That host is out of RAM, move a couple of guests to another one."
**Related:** hypervisor (VMM, virtual machine monitor), guest OS, overcommit, VM cluster (Proxmox cluster, vSphere HA)
**Plain:** The real machine on which the virtual machines live.
**Simple:** The ship that carries all the passengers: if it stops, everyone on board stops too.

### VM cluster (Proxmox cluster, vSphere HA)
**Meaning:** Several virtualization hosts managed together. With shared or replicated storage and high availability enabled, guests from a failed host are restarted on others. That is a reboot, not uninterrupted service, and spare capacity is required.
**Usage:** "The host died and vSphere HA had the guests back up in a few minutes."
**Related:** shared storage for VMs, fencing (STONITH), quorum, live migration
**Plain:** A team of servers running virtual machines. If one server fails, its virtual machines are started again on another.
**Simple:** When a shop branch floods, its staff reopen at another branch, after a short break.

### DRS (Distributed Resource Scheduler)
**Meaning:** A VMware vSphere cluster feature that chooses where virtual machines start and recommends or performs live migrations to balance CPU and memory demand across hosts. Affinity rules can keep certain guests together or apart.
**Usage:** "DRS moved the database VM because that host was getting hot."
**Related:** vCenter, live migration, anti-affinity, VM cluster (Proxmox cluster, vSphere HA)
**Plain:** An automatic helper that shifts virtual machines between servers so none is overloaded.
**Simple:** A restaurant host who seats new guests, and sometimes moves some, so no waiter is swamped.

### vCenter
**Meaning:** VMware's central management server for vSphere. It manages ESXi hosts and their virtual machines from one place and enables cluster features such as migration and load balancing. Running guests keep working if vCenter is down, but management is limited.
**Usage:** "vCenter is unreachable, log in to the ESXi host directly."
**Related:** ESXi, DRS (Distributed Resource Scheduler), VM cluster (Proxmox cluster, vSphere HA), live migration
**Plain:** The control center for managing many VMware servers and their virtual machines together.
**Simple:** A building's front desk with all the room keys: if it closes, people stay in their rooms.

### virsh
**Meaning:** The command-line client of libvirt, used to define, start, stop, inspect and migrate virtual machines and manage their networks and storage. virsh shutdown asks the guest to power off, while virsh destroy cuts it off at once without deleting it.
**Usage:** "Run virsh list --all, the VM is probably just shut off."
**Related:** libvirt, virt-manager, KVM, QEMU
**Plain:** A text command for controlling virtual machines on Linux. Its "destroy" means pulling the plug, not deleting.
**Simple:** A TV remote with typed buttons: one politely turns the set off, another yanks the cord.

### virt-manager
**Meaning:** A graphical desktop application for managing virtual machines through libvirt, mainly KVM guests. It offers a creation wizard, hardware settings, performance graphs and a console, and can connect to remote hosts over SSH.
**Usage:** "Open virt-manager over SSH to the lab box and attach the ISO."
**Related:** libvirt, virsh, KVM, VM console (noVNC)
**Plain:** A program with windows and buttons for creating and running virtual machines on Linux.
**Simple:** The dashboard version of the typed commands: click the machine, press start, watch its screen.

### VMware Workstation and Fusion
**Meaning:** Desktop virtualization programs, Workstation for Windows and Linux, Fusion for macOS, that run guest systems in windows on your own computer. They are popular for testing and labs and offer snapshots and several network modes.
**Usage:** "Test the installer in a Workstation VM and snapshot it first."
**Related:** hypervisor (VMM, virtual machine monitor), VirtualBox, Parallels Desktop and UTM, virtual network modes (NAT, bridged, host-only)
**Plain:** Programs that run a second computer inside a window on your PC or Mac.
**Simple:** A picture-in-picture TV, except the small picture is a whole other computer.

### Parallels Desktop and UTM
**Meaning:** Two ways to run other operating systems on a Mac. Parallels Desktop is commercial and focused on smooth Windows use. UTM is free and open source, built on QEMU, and can also emulate other processor types, much more slowly.
**Usage:** "On Apple silicon I run the ARM build of Windows in Parallels."
**Related:** emulation, QEMU, VMware Workstation and Fusion, ARM64
**Plain:** Apps that let a Mac run Windows or Linux in a window.
**Simple:** A guest room in your Mac where a visitor with different habits can live.

### Multipass
**Meaning:** A tool from Canonical that launches Ubuntu virtual machines on Linux, Windows or macOS with a single command, using the system's virtualization. It accepts cloud-init files, which makes it handy for quick, reproducible test servers.
**Usage:** "Spin up a Multipass VM and try the script there."
**Related:** cloud-init, cloud image (qcow2 cloud image), Lima, virtualization
**Plain:** A simple command that gives you a fresh Ubuntu computer inside your own computer in moments.
**Simple:** A pop-up tent: up in a minute, used for the weekend, folded away afterwards.

### Nutanix AHV
**Meaning:** The KVM-based hypervisor built into Nutanix's hyperconverged platform, where servers combine compute and distributed storage. It is managed through Prism and is a common alternative considered when moving away from VMware.
**Usage:** "We're piloting AHV to see how the migration from ESXi goes."
**Related:** hyperconverged infrastructure, KVM, XCP-ng, VMware licensing change (VMware exit)
**Plain:** The software in a commercial system that runs virtual machines and storage together on the same servers.
**Simple:** A kitchen bought as one fitted set, with stove and cupboards designed to work together.

### XCP-ng
**Meaning:** An open-source virtualization platform based on the Xen hypervisor, which began as a fork of Citrix XenServer. Hosts form pools and are commonly managed with Xen Orchestra, which also handles backups. Commercial support is available.
**Usage:** "The small sites run XCP-ng with Xen Orchestra for backups."
**Related:** Xen, Proxmox VE, hypervisor (VMM, virtual machine monitor), VM cluster (Proxmox cluster, vSphere HA)
**Plain:** Free software that turns a server into a host for many virtual machines.
**Simple:** A freely available foundation for building apartments inside a server, with paid caretakers if you want them.

### VT-x is disabled in the BIOS
**Meaning:** An error meaning the processor supports hardware virtualization but the firmware has it switched off, so virtual machines fail to start or run slowly. Enable Intel VT-x, or SVM on AMD systems, in the BIOS or UEFI setup and restart.
**Usage:** "New laptop, and VirtualBox says VT-x is disabled, check the UEFI settings."
**Related:** UEFI, VT-x, AMD-V, /dev/kvm permission denied
**Plain:** A setting the computer needs for running virtual machines is turned off. It is changed in the start-up setup screen.
**Simple:** The appliance is fine, but the wall socket's switch is off.

### /dev/kvm permission denied
**Meaning:** A Linux error when a user or program can't open the KVM device, so hardware accelerated virtual machines or Android emulators won't start. Usually the user must join the kvm group and log in again; containers need the device passed in.
**Usage:** "Add yourself to the kvm group and log out and in, that fixes the permission denied."
**Related:** KVM, user group, QEMU, VT-x is disabled in the BIOS
**Plain:** Your user account isn't allowed to use the feature that makes virtual machines fast.
**Simple:** The workshop exists, but your badge doesn't open its door yet.

### emulation
**Meaning:** Imitating another processor or hardware in software, so programs built for it run on a different machine. Unlike virtualization it translates or interprets instructions, which is flexible but much slower, for example running x86 containers on an ARM server.
**Usage:** "The build takes an hour because it's emulating ARM with QEMU."
**Related:** QEMU, virtualization, cross-compilation, ARM64
**Plain:** Software pretends to be a different kind of computer. It works, but more slowly.
**Simple:** Reading a foreign book by looking up every word, compared with reading your own language.

### ISO image (installation ISO)
**Meaning:** A file holding the contents of an optical disc, the usual way operating system installers are shipped. In virtualization it is attached to a guest's virtual drive to boot and install, then detached afterwards.
**Usage:** "Eject the ISO, or the VM boots the installer again."
**Related:** virtual disk, boot order, cloud image (qcow2 cloud image), dd
**Plain:** A single file that is a copy of an installation disc, used to set up a new system.
**Simple:** A DVD that exists only as a file, which you slide into a pretend drive.

### virtual disk
**Meaning:** A file or storage volume that a virtual machine sees as a physical drive, in formats such as qcow2, VMDK, VHDX or raw. Thin ones grow as data is written, so the host can run out of space before guests do.
**Usage:** "Growing the virtual disk isn't enough, the partition inside needs resizing too."
**Related:** thin provisioning, disk image, snapshot chain (snapshot consolidation), block device
**Plain:** A file on the real machine that the virtual machine treats as its own hard drive.
**Simple:** A box inside a warehouse that its renter treats as a whole room.

### linked clone and full clone
**Meaning:** A full clone is an independent copy of a virtual machine with its own complete disks. A linked clone shares a read-only base and stores only its changes, so it is quick and small but breaks if the base is lost.
**Usage:** "Use linked clones for the training lab, full clones for anything we keep."
**Related:** VM template, virtual disk, snapshot chain (snapshot consolidation), thin provisioning
**Plain:** You can copy a virtual machine completely, or make a light copy that still leans on the original.
**Simple:** Photocopying the whole textbook versus keeping your own notes on sticky tabs in the shared one.

### snapshot chain (snapshot consolidation)
**Meaning:** Each virtual machine snapshot adds a new delta file that depends on the ones before. Long or old chains slow reads, eat storage and raise the risk of corruption, so snapshots are deleted or consolidated, which merges the changes.
**Usage:** "That VM has a six-month-old snapshot, consolidate it before the datastore fills."
**Related:** snapshot, virtual disk, linked clone and full clone, datastore
**Plain:** Saved states of a virtual machine stack on top of each other, and a tall stack gets slow and fragile. Merging them tidies it up.
**Simple:** A document with layers of sticky corrections: to read it you check every layer, until someone retypes it.

### virtual network modes (NAT, bridged, host-only)
**Meaning:** With NAT a guest reaches outside through the host's address and isn't directly reachable. Bridged puts it on the physical network as its own machine. Host-only lets it talk to the host and other guests on that network, with no outside access.
**Usage:** "Switch the adapter to bridged, then the other PCs can reach the VM."
**Related:** NAT, network bridge, port forwarding, virtual switch
**Plain:** Three ways to connect a virtual computer: hidden behind the real one, as an equal on your network, or cut off from the outside.
**Simple:** A roommate who shares your mailbox, gets their own mailbox, or only passes notes inside the home.

### Open vSwitch
**Meaning:** An open-source software switch that connects virtual machines and containers, with VLANs, tunnels such as VXLAN, traffic mirroring and control through OpenFlow. It is used where a plain Linux bridge isn't flexible enough.
**Usage:** "Check the VLAN tag on the Open vSwitch port for that VM."
**Related:** network bridge, VLAN, VXLAN, software-defined networking
**Plain:** A network switch made of software that connects virtual computers and can be controlled by programs.
**Simple:** A switchboard inside the server whose wiring can be changed by typing instead of moving cables.

### SR-IOV
**Meaning:** A PCI Express feature that lets one device, typically a network card, present several virtual functions that can be assigned directly to guests. It cuts hypervisor overhead and latency but needs hardware support and can limit live migration.
**Usage:** "Give the packet-processing VM an SR-IOV virtual function."
**Related:** PCI passthrough (VFIO), IOMMU, virtio, overhead
**Plain:** One network card acts like several, so each virtual machine can use a slice of it almost directly.
**Simple:** One building entrance split into several private doors, so tenants skip the shared reception.

### PCI passthrough (VFIO)
**Meaning:** Handing a physical PCI device, such as a graphics card or storage controller, directly to one guest. Linux uses VFIO with the IOMMU to keep it isolated. Devices in the same IOMMU group usually have to move together.
**Usage:** "The GPU shares an IOMMU group with the USB controller, so passthrough is messy."
**Related:** IOMMU, SR-IOV, USB passthrough, hypervisor (VMM, virtual machine monitor)
**Plain:** A virtual machine gets a real piece of hardware all to itself, for near full speed.
**Simple:** Instead of sharing the office printer, one person takes it into their own room.

### USB passthrough
**Meaning:** Attaching a USB device plugged into the host to a specific guest, so the guest uses it with its own driver, for example a license dongle or serial adapter. It ties the guest to that host and complicates migration.
**Usage:** "The license dongle is passed through, so that VM can't move to another host."
**Related:** PCI passthrough (VFIO), virtual machine, live migration, VM host (virtualization host)
**Plain:** A USB stick or gadget plugged into the real computer is handed over to the virtual one.
**Simple:** Passing a parcel that arrived at reception straight to one particular tenant.

### CPU type passthrough (host-passthrough)
**Meaning:** A virtual machine setting that shows the guest the host's real processor model and features instead of a generic virtual CPU. It gives the best performance and features such as nested virtualization, but migration to different hardware may fail.
**Usage:** "Don't use host-passthrough in a mixed cluster, live migration will break."
**Related:** live migration, nested virtualization, KVM, QEMU
**Plain:** The virtual machine gets to see exactly which processor it runs on and can use all its abilities.
**Simple:** A recipe tuned to your own oven bakes best, but may fail in a friend's different one.

### virtual NUMA (vNUMA)
**Meaning:** Presenting a large virtual machine with a topology of CPU and memory nodes that matches the host's NUMA layout. The guest OS and databases can then keep threads near their memory, avoiding slower access across sockets.
**Usage:** "The 64-core database VM needs vNUMA, or it keeps reaching across sockets."
**Related:** NUMA, CPU pinning, VM host (virtualization host), memory locality
**Plain:** A big virtual machine is told which memory sits close to which processors, so it can work faster.
**Simple:** Telling a new cook which pantry is next to which stove saves walking across the kitchen.

### paravirtual drivers on Windows (virtio-win)
**Meaning:** The driver package that lets Windows guests on KVM use virtio disks, network cards and other virtual devices. Windows doesn't include them, so the installer may show no disk until the storage driver is loaded.
**Usage:** "The Windows setup sees no drive, load the virtio-win storage driver."
**Related:** virtio, KVM, guest agent, virtual disk
**Plain:** Extra drivers Windows needs inside a virtual machine to use its virtual disk and network quickly.
**Simple:** A visitor needs the right adapter before their plug works in your sockets.

### guest time drift
**Meaning:** A virtual machine's clock falling behind or jumping, especially after being paused, restored or migrated, or on a busy host. It breaks logs, certificates and authentication, so guests should sync with NTP or a guest tool, without both fighting.
**Usage:** "Logins fail because the resumed VM thinks it's still yesterday."
**Related:** NTP, paravirtualized clock, guest agent, live migration
**Plain:** The clock inside a virtual computer shows the wrong time, which can confuse other systems.
**Simple:** Waking from a nap and assuming no time has passed, then arriving hours late.

### VM console (noVNC)
**Meaning:** Access to a guest's screen, keyboard and mouse through the hypervisor, independent of the guest's network. noVNC is a browser-based VNC client used by several platforms. It helps when SSH is broken, during installation or at boot.
**Usage:** "I locked myself out with a firewall rule, fixing it through the console."
**Related:** VNC, serial console, virt-manager, out-of-band management
**Plain:** A window showing the virtual computer's screen, even when it has no network.
**Simple:** Walking up to the machine with a monitor and keyboard, except you do it from your browser.

### nested page fault (VM exit)
**Meaning:** A VM exit is a switch from guest to hypervisor when the guest does something that needs handling. A nested page fault is one such case, where the mapping from guest to host memory is missing. Frequent exits add overhead.
**Usage:** "perf shows a flood of VM exits, something in that guest is trapping constantly."
**Related:** hypervisor (VMM, virtual machine monitor), EPT, huge pages, overhead
**Plain:** Sometimes the virtual machine must pause so the software running it can step in. Doing this very often slows things down.
**Simple:** A child cooking who must fetch a parent for every locked cupboard: each interruption costs time.

### shared storage for VMs
**Meaning:** Storage that all hosts in a cluster can reach, such as a SAN, NFS share or distributed system, holding the virtual disks. It lets guests migrate by moving only memory state and restart elsewhere after a host failure. It must itself be redundant.
**Usage:** "Without shared storage, a migration has to copy the whole disk too."
**Related:** live migration, SAN, Ceph, VM cluster (Proxmox cluster, vSphere HA)
**Plain:** All servers use the same pool of disks, so a virtual machine can move between them quickly.
**Simple:** Colleagues can swap desks easily when all the files live in one cabinet everyone can open.

### fencing (STONITH)
**Meaning:** Making sure a suspect node can no longer touch shared data before its guests or services are started elsewhere, by powering it off or cutting its storage access. STONITH stands for "shoot the other node in the head".
**Usage:** "Without fencing, both hosts might run the same VM and wreck its disk."
**Related:** split brain, quorum, VM cluster (Proxmox cluster, vSphere HA), out-of-band management
**Plain:** Before a backup server takes over, the silent one is switched off for certain, so the two can't both write.
**Simple:** Before giving a hotel guest's room to someone else, you deactivate the old key card.

### VM backup (Proxmox Backup Server, Veeam image backup)
**Meaning:** Backing up whole virtual machines at the disk image level from the hypervisor, often from a temporary snapshot and then only changed blocks. Tools such as Proxmox Backup Server or Veeam can restore a full guest or single files.
**Usage:** "Image backups run nightly, but the database also gets its own dumps."
**Related:** changed block tracking (CBT), application-consistent backup, deduplication, snapshot
**Plain:** Saving a complete copy of a virtual computer, then only the parts that changed, so it can be brought back whole.
**Simple:** Keeping a complete model of your room, updated each night with just the things you moved.

### changed block tracking (CBT)
**Meaning:** A hypervisor feature that records which blocks of a virtual disk changed since a given point, so backup software copies only those instead of scanning the whole disk. If tracking is reset, the next run has to read everything.
**Usage:** "CBT got reset after the crash, so tonight's backup reads the full disk."
**Related:** VM backup (Proxmox Backup Server, Veeam image backup), full, incremental and differential backup, snapshot, virtual disk
**Plain:** The system keeps a list of which parts of a disk changed, so a backup only has to copy those.
**Simple:** Ticking the rooms you used, so the cleaner knows which ones to visit.

### Windows Sandbox and disposable VM
**Meaning:** A throwaway environment for trying untrusted files or installers. Windows Sandbox, part of some Windows editions, starts a clean desktop and discards it when closed. A disposable VM does the same from a snapshot. Network and shared folders should be restricted.
**Usage:** "Open that installer in Windows Sandbox first."
**Related:** isolation, snapshot, virtual machine, virtual network modes (NAT, bridged, host-only)
**Plain:** A temporary computer inside your computer, where you can try something risky and then throw it all away.
**Simple:** Opening a suspicious package on a sheet outdoors that you bundle up and discard afterwards.

### Lima
**Meaning:** An open-source tool that runs Linux virtual machines, mainly on macOS, with automatic file sharing and port forwarding. It is often used to provide containerd or Docker on a Mac, and tools such as Colima build on it.
**Usage:** "Containers on my Mac run in a Lima VM through Colima."
**Related:** containerd, Multipass, virtualization, Colima
**Plain:** A tool that gives a Mac a small Linux computer inside it, mostly so that containers can run.
**Simple:** A Linux workshop set up in your Mac's spare room, with a hatch for passing files through.

### cloud image (qcow2 cloud image)
**Meaning:** A small prebuilt disk with an installed operating system, meant to be copied and booted rather than installed. cloud-init applies hostname, users, SSH keys and packages on first boot. Many distributions publish them, often in qcow2 format.
**Usage:** "Import the qcow2 cloud image and pass the SSH key through cloud-init."
**Related:** cloud-init, VM template, virtual disk, ISO image (installation ISO)
**Plain:** A ready-installed system you just copy and start, which then sets itself up with your details.
**Simple:** A furnished apartment: you skip building furniture and only put your name on the door.

### VMware licensing change (VMware exit)
**Meaning:** After Broadcom acquired VMware, it moved to subscription licensing and larger product bundles, which raised costs for many customers. The resulting projects to move workloads to other hypervisors or the cloud are often called a VMware exit.
**Usage:** "The renewal quote is why the VMware exit is on this year's roadmap."
**Related:** XCP-ng, Nutanix AHV, Proxmox VE, V2V migration
**Plain:** The company now owning VMware changed how it is sold, and many customers started looking for other options.
**Simple:** Your landlord switches to a pricier package deal, so you start viewing other apartments.
