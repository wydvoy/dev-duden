# Virtualization

### Hypervisor Type 1 (bare-metal)
**Meaning:** A hypervisor that runs directly on the host hardware without an underlying operating system. It has direct access to CPU, memory and I/O devices.
**Usage:** "ESXi and KVM are type-1 hypervisors; they manage the hardware directly."
**Related:** type 2, bare-metal, VM escape, virtualization layer

### Hypervisor Type 2 (hosted)
**Meaning:** A hypervisor that runs as an application on top of a host operating system. The OS mediates hardware access for the guests.
**Usage:** "VirtualBox runs as a type-2 hypervisor on top of Windows or Linux."
**Related:** type 1, hosted, VMware Workstation, guest OS

### VM vs Container
**Meaning:** A virtual machine virtualizes the entire hardware stack and runs its own kernel, while a container shares the host kernel and isolates user-space only.
**Usage:** "A VM needs its own OS boot; a container starts in seconds because the kernel is shared."
**Related:** hypervisor, kernel, isolation, overhead

### VM Escape
**Meaning:** A security vulnerability that lets a guest VM break out of the virtualization boundary and execute code on the host.
**Usage:** "The CVE was a VM escape via a paravirtualized device driver."
**Related:** hypervisor, privilege escalation, sandbox, host compromise

### Virtio
**Meaning:** A virtual I/O device standard that provides efficient paravirtualized device drivers for guests, reducing the overhead of emulated hardware.
**Usage:** "We use virtio-net and virtio-scsi so the guest network and disk perform close to native."
**Related:** paravirtualization, virtio-blk, virtio-net, QEMU

### Virtio-blk
**Meaning:** The virtio block device driver, presenting virtual disks to the guest that the host backs with physical storage.
**Usage:** "Attaching the database volume via virtio-blk gives us trim and discard support."
**Related:** virtio, block device, disk passthrough, QEMU

### Virtio-net
**Meaning:** The virtio network device driver, giving the guest a virtual Ethernet adapter that the host services through a software bridge or SR-IOV.
**Usage:** "The VM's throughput jumps when we switch from e1000 to virtio-net."
**Related:** virtio, network interface, bridge, SR-IOV

### VM Snapshot
**Meaning:** A point-in-time copy of a VM's state (memory, device settings) that can be restored later. Can be crash-consistent or guest-quiesced.
**Usage:** "We snapshot before the upgrade, then revert if the new version fails its health checks."
**Related:** checkpoint, state save, disk snapshot, restore

### Nested Virtualization
**Meaning:** Running a hypervisor inside a VM, so the inner hypervisor can create its own guests. Requires host and guest support for EPT/NPT.
**Usage:** "The CI lab runs nested KVM so each build agent gets its own isolated environment."
**Related:** EPT, NPT, hypervisor, inner guest

### GPU Passthrough
**Meaning:** Assigning a physical GPU device directly to a VM so it can access the hardware without the hypervisor's intermediate driver translation.
**Usage:** "GPU passthrough lets the rendering VM see the full device rather than a virtual slice."
**Related:** vGPU, vDPA, IOMMU, device assignment

### vGPU (virtual GPU)
**Meaning:** A time-shared or partitioned physical GPU presented to multiple VMs, managed by the driver on the host.
**Usage:** "We enable vGPU so four design VMs share the single physical card."
**Related:** GPU passthrough, CUDA, GRID license, IOMMU

### IOMMU (Input-Output Memory Management Unit)
**Meaning:** Hardware that isolates DMA between devices and system memory, essential for safe device passthrough and preventing DMA attacks.
**Usage:** "Without IOMMU-enabled VT-d we cannot pass through the NIC safely."
**Related:** device isolation, VT-d, AMD-Vi, DMA protection

### Full Virtualization
**Meaning:** Virtualizing hardware so unmodified guest OSes can run without changes; the hypervisor traps privileged instructions.
**Usage:** "Windows Server runs under full virtualization because we cannot install a paravirtualized kernel."
**Related:** para-virtualization, trap, binary translation, hardware assist

### Para-virtualization
**Meaning:** Guest OS modifications that cooperate with the hypervisor by calling hypercalls instead of trapping instructions.
**Usage:** "Linux guests use para-virtualization for better I/O throughput; Windows does not."
**Related:** hypervisor, hypercall, virtio, full virtualization

### Hardware Virtual Machine (KVM)
**Meaning:** The Linux kernel's built-in type-1 hypervisor module that turns the kernel into a hypervisor using Intel VT-x or AMD-V.
**Usage:** "KVM + QEMU gives us a complete type-1 hypervisor on standard x86 hardware."
**Related:** kernel module, QEMU, /dev/kvm, type 1

### QEMU
**Meaning:** A generic and open-source machine emulator and virtualizer that can run guests with or without KVM acceleration.
**Usage:** "QEMU provides the machine model; KVM provides the CPU acceleration."
**Related:** KVM, machine emulator, accelerator, libvirt

### libvirt
**Meaning:** A management and monitoring toolkit for virtualization, providing a C API and the virsh CLI to create, start and manage VMs and networks.
**Usage:** "We use virsh to define the VM's XML and let libvirt start it with the right network."
**Related:** XML domain, virsh, network bridge, storage pool

### VM Resource Overcommit
**Meaning:** Advertising more virtual CPUs or memory than the host physically has, relying on workloads not using their full allocation simultaneously.
**Usage:** "Overcommitting memory 4x works because most apps idle, but the OOM killer will fire if they all peak."
**Related:** ballooning, swap, page sharing, transparent page sharing

### Memory Ballooning
**Meaning:** A technique where the hypervisor inflates a guest-backed memory driver to reclaim physical memory from the VM.
**Usage:** "The balloon driver inflated and the host reclaimed 2 GB without killing the VM."
**Related:** overcommit, swap, driver, kernel

### Snapshots vs Backups
**Meaning:** A snapshot is a quick copy of the disk or state at a moment; a backup is a durable copy usually stored off-host for disaster recovery. Snapshots can be lost if the host crashes.
**Usage:** "The snapshot was on the same host; after the disk failure we restored from the off-host backup instead."
**Related:** backup, disaster recovery, point-in-time copy, durability

### vMotion / Live Migration
**Meaning:** Moving a running VM from one host to another with no downtime, shared storage and identical CPU architectures.
**Usage:** "vMotion shifted the workload to the new host while the app kept serving requests."
**Related:** vSphere, shared storage, vSAN, migration

### Live Migration (Storage-Live)
**Meaning:** Moving a VM's disk image while it runs, requiring a storage layer that supports concurrent read/write from multiple hosts.
**Usage:** "We used storage live migration to rebalance capacity without downtime."
**Related:** vMotion, shared storage, Ceph, NFS

### Checkpoint / Saved State
**Meaning:** Serializing a VM's memory and registers to disk, then restoring it later exactly where it left off. Used for backup and migration.
**Usage:** "The checkpoint saved the web tier's state so we could restart it on a different node."
**Related:** snapshot, migration, resume, hypervisor

### Hypervisor Escape
**Meaning:** Synonym for VM escape, emphasizing the hypervisor as the target of the breakout.
**Usage:** "The researcher demonstrated a hypervisor escape via a malformed PCI config space."
**Related:** VM escape, CVE, privilege escalation, host compromise

### Container vs VM Density
**Meaning:** On the same hardware, you can run many more containers than VMs because containers share the host kernel and have less overhead.
**Usage:** "A single host runs 500 containers but only 12 VMs before the CPU saturates."
**Related:** overhead, kernel, isolation, packing

### Hypercall
**Meaning:** A guest-initiated call into the hypervisor, used in para-virtualized drivers such as virtio.
**Usage:** "The network driver issues a virtio net virtqueue hypercall to send packets."
**Related:** virtio, hypervisor, para-virtualization, hypervisor interface

### SPICE (Simple Protocol for Independent Computing Environments)
**Meaning:** A remote display protocol for virtual desktops, carrying mouse, keyboard and video data between guest and client.
**Usage:** "The admin uses SPICE to connect to the VM console when SSH is not available."
**Related:** QEMU, RDP, VNC, remote display

### VM Template / Gold Image
**Meaning:** A pre-built, approved VM image used as the starting point for new deployments, often with OS, agents and configs already included.
**Usage:** "The golden VM template has the monitoring agent pre-installed and licensed."
**Related:** VM image, base image, AMI, clone

### Guest Additions / Tools
**Meaning:** Proprietary or open drivers installed inside a VM to improve performance, enable clipboard copy and provide time synchronization.
**Usage:** "Guest Additions fix the screen resolution and enable seamless windows."
**Related:** QEMU, virtio, performance, clipboard

### PXE Boot
**Meaning:** Network bootstrapping of a VM or bare-metal host using a DHCP/TFTP server to load a kernel and initramfs over the network.
**Usage:** "We PXE-boot every new node so the installer runs without a local disk."
**Related:** DHCP, TFTP, iPXE, kernel

### UEFI vs BIOS in VMs
**Meaning:** The firmware interface the guest uses to boot; UEFI is modern, supports larger disks and secure boot, while BIOS is legacy.
**Usage:** "The VM refuses to boot from a disk larger than 2 TB unless we enable UEFI."
**Related:** firmware, secure boot, GPT, MBR

### OVF / OVA
**Meaning:** Open Virtualization Format (OVF) is an open standard for packaging and distributing VMs; OVA is the compressed tar archive of an OVF package.
**Usage:** "We ship the appliance as an OVA so the hypervisor imports it in one step."
**Related:** OVF, package, hypervisor, appliance
