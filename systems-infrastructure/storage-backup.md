# Storage and Backup

### RAID 0 (striping)
**Meaning:** Data is split across multiple disks with no redundancy. Performance improves for reads and writes, but a single disk failure destroys all data.
**Usage:** "RAID 0 gives the fastest stripe set but we do not use it for anything that cannot be rebuilt."
**Related:** RAID 1, RAID 5, RAID 6, striping
**Plain:** Data is split across several disks so reading and writing happen in parallel and go faster. There are no extra copies, so if any single disk fails, all the data is lost.
**Simple:** A story is torn into pages shared among three friends. Reading together is quick, but if one friend loses theirs, the story is ruined.

### RAID 1 (mirroring)
**Meaning:** Data is duplicated across two or more disks. Any one disk can fail without data loss.
**Usage:** "The OS lives on a mirrored pair so a single drive failure does not interrupt service."
**Related:** RAID 0, mirroring, redundancy, disk survival
**Plain:** The same data is written to two or more disks at once, so each holds a full copy. Any one disk can fail without losing data.
**Simple:** You write your homework twice, in two notebooks. Spill juice on one, and the other still has everything.

### RAID 5 (distributed parity)
**Meaning:** Data and parity are striped across at least three disks. The array can survive a single disk failure; rebuild I/O is heavy.
**Usage:** "We use RAID 5 for bulk storage where capacity and single-fault tolerance matter."
**Related:** RAID 6, parity, stripe, rebuild
**Plain:** Data is spread across three or more disks along with extra check information (parity) that can rebuild missing pieces. One disk can fail safely, but rebuilding it puts heavy load on the others.
**Simple:** Three friends each hold part of a recipe plus a clue. If one friend leaves, the other two can work out the missing part, slowly.

### RAID 6 (dual parity)
**Meaning:** Similar to RAID 5 but with two independent parity blocks, allowing survival of two simultaneous disk failures.
**Usage:** "RAID 6 gives us double-fault protection for the archive tier."
**Related:** RAID 5, parity, fault tolerance, capacity penalty
**Plain:** Like spreading data over several disks with rebuild information, but with two separate sets of that information, so two disks can fail at the same time without losing data.
**Simple:** A puzzle comes with two separate answer keys. Even if two pieces go missing, you can still work out the picture.

### RAID 10 (1+0)
**Meaning:** A stripe of mirrors: at least four disks, striped sets of mirrored pairs. Survives any single disk failure per mirror group.
**Usage:** "The database uses RAID 10 so we lose no IOPS and tolerate multiple drives."
**Related:** RAID 0+1, mirroring, striping, fault tolerance
**Plain:** Disks are paired so each pair holds identical copies, and data is then split across the pairs for speed. It needs at least four disks and survives one failure in each pair.
**Simple:** Two teams each copy half a book twice. Losing one copy per team is fine; the whole book is still there.

### LVM (Logical Volume Manager)
**Meaning:** A layer that sits between physical disks and the filesystem, allowing resizing, striping and volume groups.
**Usage:** "We create a volume group from the physical disks and then logical volumes for each service."
**Related:** physical volume, volume group, logical volume, resize2fs
**Plain:** A layer between real disks and the file storage on top, letting you combine disks into a pool and carve out resizable chunks from it.
**Simple:** You pour juice from several bottles into one big pitcher, then fill glasses of any size, topping them up later.

### Physical Volume (PV)
**Meaning:** A physical disk or partition initialized for LVM use. One PV can belong to one volume group.
**Usage:** "We initialize the new SSD as a physical volume and add it to the existing volume group."
**Related:** volume group, logical volume, pvcreate, disk
**Plain:** A real disk, or part of one, prepared to be used by Linux's volume manager. Each one can belong to only one storage pool.
**Simple:** A brick marked and ready to be added to one wall. Once it's in that wall, it can't be in another.

### Volume Group (VG)
**Meaning:** A pool of storage formed from one or more physical volumes that LVM can allocate from.
**Usage:** "The volume group spans three servers so we can grow logical volumes across them."
**Related:** physical volume, logical volume, vgcreate, extents
**Plain:** A pool of storage made by combining one or more prepared disks, from which Linux's volume manager hands out space.
**Simple:** Several kids pour their marbles into one big jar, and anyone can scoop out what they need.

### Logical Volume (LV)
**Meaning:** A virtual slice of a volume group that behaves like a regular disk and can be resized on the fly.
**Usage:** "We lvresize the logical volume when the filesystem runs out of space."
**Related:** volume group, extents, resize, filesystem
**Plain:** A slice taken from a storage pool that the system treats like a normal disk, and that can be made bigger or smaller while in use.
**Simple:** From one big cake, you cut a slice for a guest, and can add more to their plate without starting over.

### ZFS features (copy-on-write, snapshots, RAID-Z)
**Meaning:** A combined filesystem and volume manager that uses copy-on-write, supports snapshots and built-in RAID-Z redundancy.
**Usage:** "ZFS snapshots let us roll back the application state in seconds."
**Related:** btrfs, copy-on-write, snapshot, pool
**Plain:** ZFS is a storage system that both manages disks and stores files. It writes changes to new places instead of overwriting, can save instant snapshots, and has built-in protection against disk failure.
**Simple:** You never erase in your sketchbook; you draw changes on a fresh page. Flip back anytime to see any earlier version.

### Btrfs features (subvolumes, defragmentation, scrub)
**Meaning:** A copy-on-write filesystem that supports subvolumes, online defrag and integrated checksumming with scrub.
**Usage:** "Btrfs send/receive replicates the snapshot to the remote pool."
**Related:** ZFS, filesystem, scrub, subvolume
**Plain:** Btrfs is a Linux file storage system that writes changes to new places instead of overwriting. It can split into separate sections, tidy scattered files while running, and check stored data for damage.
**Simple:** A library with separate rooms, staff who reshelve scattered books during opening hours, and a checker who inspects each book for missing pages.

### SAN (Storage Area Network)
**Meaning:** A dedicated network providing block-level storage access, typically using Fibre Channel or iSCSI.
**Usage:** "The database LUN is presented from the SAN over FC and formatted as ext4."
**Related:** NAS, block storage, iSCSI, fabric
**Plain:** A separate network that gives servers access to shared disk storage at a low level, as if those disks were plugged straight into each server.
**Simple:** Several houses share one huge basement storage room through private tunnels, and each house treats it like its own cellar.

### NAS (Network Attached Storage)
**Meaning:** File-level storage served over a network protocol (NFS, SMB) to multiple clients concurrently.
**Usage:** "The home directory is NFS-mounted from the NAS head across all nodes."
**Related:** SAN, file storage, NFS, mount target
**Plain:** A storage box on a network holds shared files. Several computers can open and save files on it at the same time, as if it were their own folder.
**Simple:** A family keeps photos on one box by the router. Mom's laptop and Dad's phone both open the same album folder.

### Replication (synchronous vs asynchronous)
**Meaning:** Synchronous replication writes to primary and secondary at the same time; asynchronous replicates after a lag, often crossing zones.
**Usage:** "Synchronous replication across zones is too slow, so we use asynchronous for DR."
**Related:** primary-secondary, lag, data loss, RPO
**Plain:** Replication keeps a second copy of data. With synchronous, every save goes to both copies before it counts as done; with asynchronous, the second copy catches up a little later.
**Simple:** Synchronous: you and a friend both write each note before moving on. Asynchronous: you write first, and your friend copies your notebook later.

### Snapshot (storage snapshot)
**Meaning:** A point-in-time copy of a filesystem or volume, typically copy-on-write or bitmap-based, used for rollback or cloning.
**Usage:** "We take a snapshot before the schema migration so we can revert quickly if needed."
**Related:** backup, point-in-time copy, copy-on-write, restore
**Plain:** A snapshot captures how a disk or folder looked at one exact moment. Later you can roll back to that moment or start a copy from it.
**Simple:** Before repainting a mural, you snap a photo. If the new colors look wrong, you repaint it exactly like the photo.

### Backup Strategies (3-2-1)
**Meaning:** Keep 3 copies of data, on 2 different media, with 1 copy off-site. The baseline for resilient data protection.
**Usage:** "Our backup policy follows 3-2-1: three copies, two media, one off-site."
**Related:** 3-2-1, RPO, RTO, immutability
**Plain:** A rule for keeping data safe: have three copies, on two different kinds of storage, with one copy kept somewhere else entirely.
**Simple:** Your wedding photos live on your laptop, on a USB stick, and in an online account far from your house.

### RPO (Recovery Point Objective)
**Meaning:** The maximum acceptable amount of data loss, measured in time. An RPO of 1 hour means we can lose at most 1 hour of data.
**Usage:** "The RPO is 15 minutes, so we replicate the database every quarter hour."
**Related:** RTO, data loss, backup frequency, tolerance
**Plain:** A goal that sets how much recent work you can afford to lose after a failure, counted in time. A one-hour goal means losing at most the last hour.
**Simple:** A game autosaves every ten minutes. If it crashes, you lose at most ten minutes of progress.

### RTO (Recovery Time Objective)
**Meaning:** The maximum acceptable time to restore services after a failure. An RTO of 2 hours means the system must be back online within 120 minutes.
**Usage:** "The RTO is 1 hour, so the DR runbook must restore from backup in under 60 minutes."
**Related:** RPO, downtime, service level, disaster recovery
**Plain:** A goal that sets how long a service may stay down after a failure before it must be working again.
**Simple:** A café promises that if the espresso machine breaks, a spare will be brewing coffee within one hour.

### Immutability (WORM, legal hold)
**Meaning:** Data that cannot be modified or deleted for a fixed or indefinite period, protecting against ransomware and tampering.
**Usage:** "The compliance bucket has object lock enabled so no one can delete the logs."
**Related:** WORM, write-once-read-many, ransomware protection, retention
**Plain:** Data is locked so nobody can change or delete it for a set time, or until the lock is lifted. This protects it from tampering and from harmful software that scrambles files.
**Simple:** Receipts go into a glass case that is sealed for seven years. Everyone can read them, but nobody can tear one up.

### Off-site / Offline Backup
**Meaning:** A backup copy stored in a different geographic location or on media that is physically disconnected.
**Usage:** "The weekly tape backup is taken off-site so a datacenter fire does not lose everything."
**Related:** RPO, geographic redundancy, disaster recovery, cloud tier
**Plain:** A backup copy kept in another place or on storage that is unplugged. A disaster or attack at the main site cannot reach it.
**Simple:** You keep a copy of family photos on a drive at Grandma's house. A flood at home leaves that copy dry.

### WORM (Write Once Read Many)
**Meaning:** A storage device or mode that allows writing once but prevents any subsequent modification or erasure.
**Usage:** "We enable WORM on the archival volume so the records cannot be altered."
**Related:** immutability, legal hold, write-once, regulation
**Plain:** Storage that lets data be written one time only. After that it can be read again and again but never changed or erased.
**Simple:** Writing in permanent marker on a museum label: visitors can read it forever, but nobody can rub it out.

### file system (filesystem)
**Meaning:** The layer of an operating system that organises data on a storage device into files and directories, tracking names, sizes, permissions and where the data blocks live. Examples are ext4, XFS, NTFS and APFS.
**Usage:** "Format the volume with XFS; ext4 struggled with millions of small files."
**Related:** inode, File System Superblock, mount, journaling
**Plain:** The system a computer uses to organise stored data into named files and folders, and to remember where each piece is kept on the disk.
**Simple:** Like a library's catalogue and shelf system that tells you which shelf holds each book.

### NFS (Network File System)
**Meaning:** A protocol, common on Unix and Linux, that lets a machine mount a directory exported by a remote server and use it like a local file system over the network.
**Usage:** "The build agents share the artifact cache over an NFS mount."
**Related:** SMB (Server Message Block, CIFS), file system (filesystem), mount, Shared file storage (EFS, NFS service)
**Plain:** A way for computers to use folders stored on another computer over the network, as if those folders were on their own disk. Network File System is mainly used on Linux and Unix.
**Simple:** Like a shared filing cabinet in the hallway that every office can open as if it were their own drawer.

### SMB (Server Message Block, CIFS)
**Meaning:** The network file and printer sharing protocol native to Windows, also implemented on Linux by Samba. CIFS is the name of an old SMB1 dialect; modern systems use SMB 2 or 3, which add signing and encryption.
**Usage:** "Disable SMB1 on the file server and require SMB 3 encryption."
**Related:** NFS (Network File System), file system (filesystem), lateral movement via SMB
**Plain:** The standard way Windows computers share folders and printers with each other over a network. CIFS is an older name for an early version of it.
**Simple:** Like the shared drive at the office: you open a folder that actually lives on another machine down the hall.

### SSD vs HDD (solid-state drive, hard disk drive)
**Meaning:** The two main kinds of persistent storage: an HDD stores data on spinning magnetic platters read by a moving head, while an SSD uses flash memory with no moving parts. SSDs give far lower latency and higher random I/O; HDDs are cheaper per terabyte.
**Usage:** "Put the database on NVMe SSDs; keep the HDDs for cold backups."
**Related:** IOPS, NVMe, latency, storage tier
**Plain:** Two kinds of computer storage. Hard disks spin and use a moving arm, so they are slower; solid-state drives use memory chips, so they are faster but cost more.
**Simple:** A record player has to move the needle to the song; a phone playlist jumps to any song instantly.

### backup rotation (grandfather-father-son, GFS)
**Meaning:** A retention scheme that keeps backups at several intervals, for example daily (son), weekly (father) and monthly (grandfather), reusing or deleting older copies. It balances storage cost against how far back you can restore.
**Usage:** "With GFS we keep seven dailies, four weeklies and twelve monthlies."
**Related:** backup retention, snapshot, RPO, incremental backup
**Plain:** A plan for which backup copies to keep and for how long, such as recent daily ones plus fewer older weekly and monthly ones.
**Simple:** Like keeping this week's receipts, one per week for the month, and one per month for the year.

### backup tools (restic, Borg, Veeam)
**Meaning:** Software that creates, schedules and restores backups. Open-source tools like restic and Borg do deduplicated, encrypted, incremental backups to local or cloud storage; enterprise suites like Veeam add VM-level backup and central management.
**Usage:** "restic dedupes the snapshots, so nightly backups only upload the chunks that changed."
**Related:** deduplication, incremental backup, snapshot, backup rotation
**Plain:** Programs that make safe copies of your data, store only what changed since last time, lock them with encryption, and help you restore them.
**Simple:** Like a photo album that only adds new pictures each night and keeps it locked.

### block vs file vs object storage
**Meaning:** Three storage access models: block storage exposes raw volumes a server formats with a file system; file storage shares a hierarchical file system over the network (NFS, SMB); object storage stores whole objects with metadata in flat buckets accessed by HTTP API.
**Usage:** "Use block storage for the database, a file share for the legacy app, and object storage for user uploads."
**Related:** Block storage (network disk), Object storage, NAS, SAN
**Plain:** Three ways to store data: as a raw disk for one computer, as shared folders, or as items in a huge online warehouse fetched by name.
**Simple:** Like an empty room you furnish yourself, a shared filing cabinet, or a coat check where you get items back by ticket.

### Ceph
**Meaning:** An open-source distributed storage system that provides object (RADOS Gateway, S3-compatible), block (RBD) and file (CephFS) storage from one cluster of commodity servers. It replicates or erasure-codes data across nodes and self-heals when disks fail.
**Usage:** "Our OpenStack volumes live on Ceph RBD, so losing one storage node doesn't lose data."
**Related:** distributed file system, erasure coding, Object storage, replication
**Plain:** Free software that joins many ordinary servers into one big, self-repairing storage pool that can hold files, disks and objects.
**Simple:** Like a library that keeps copies of every book in several branches, so one branch flooding loses nothing.

### disk encryption (LUKS, dm-crypt)
**Meaning:** Encrypting a whole disk or partition at the block level so data at rest is unreadable without a key. On Linux, dm-crypt does the encryption in the kernel and LUKS defines the on-disk header and key slots for passphrases.
**Usage:** "All laptops need LUKS full-disk encryption, so a stolen device doesn't leak customer data."
**Related:** encryption at rest, key management, TPM, block device
**Plain:** Scrambling everything on a disk so that only someone with the right password or key can read it.
**Simple:** Like a diary that's written in secret code, so a thief who takes it just sees gibberish.

### disk quota
**Meaning:** A file system limit on how much space or how many files (inodes) a user, group or project may use. Soft limits allow a grace period; hard limits reject further writes.
**Usage:** "The build failed because the CI user hit its disk quota on the shared volume."
**Related:** file system, inode, storage, resource limits
**Plain:** A cap on how much storage space each person or group is allowed to use on a shared disk.
**Simple:** Like each tenant getting one storage locker in the basement, and no more.

### distributed file system (HDFS, GlusterFS)
**Meaning:** A file system whose data and metadata are spread across many networked machines but presented as one namespace. Examples include HDFS for big data, GlusterFS and CephFS; they add capacity by adding nodes and replicate data for fault tolerance.
**Usage:** "The Spark jobs read their input straight from HDFS, so the data stays close to the compute."
**Related:** Ceph, NFS, replication, data locality
**Plain:** A way of storing files across many computers that looks like one big shared drive to the people and programs using it.
**Simple:** Like a set of shelves spread over many rooms, with one catalogue telling you where each book is.

### Fibre Channel (FC)
**Meaning:** A high-speed network technology and protocol stack dedicated to storage area networks, carrying block storage traffic (SCSI or NVMe) between servers and storage arrays over FC switches with low latency and lossless delivery.
**Usage:** "The database hosts connect to the array over Fibre Channel, not the regular Ethernet network."
**Related:** SAN, iSCSI, HBA, block storage
**Plain:** A special high-speed network used only to connect servers to large storage systems in data centres.
**Simple:** Like a private express road built only for delivery trucks between the warehouse and the shops.

### fsck (file system check)
**Meaning:** A Unix utility that checks a file system for inconsistencies, such as orphaned inodes or wrong block counts, and repairs them. It usually runs on an unmounted file system, for example after an unclean shutdown.
**Usage:** "The volume wouldn't mount after the power cut, so we ran fsck from the rescue shell."
**Related:** file system, journaling file system, inode, data corruption
**Plain:** A tool that inspects a disk's filing system for damage, usually after a crash, and fixes what it can.
**Simple:** Like a librarian checking the catalogue against the shelves after a storm and fixing mismatched entries.

### hot spare (RAID rebuild)
**Meaning:** An idle disk installed in a RAID array that the controller automatically uses to replace a failed disk. The rebuild then reconstructs the missing data onto it from mirror copies or parity, which takes time and stresses the remaining disks.
**Usage:** "A disk died overnight, but the hot spare kicked in and the rebuild finished by morning."
**Related:** RAID, parity, degraded mode, redundancy
**Plain:** A spare disk kept in a storage system so it can automatically replace a broken one and get a copy of the lost data.
**Simple:** Like a substitute player on the bench who runs on the moment a teammate is injured.

### iSCSI (Internet Small Computer Systems Interface)
**Meaning:** A protocol that carries SCSI block storage commands over TCP/IP, so servers (initiators) can use remote disks (targets) on a storage array as if they were local, over ordinary Ethernet.
**Usage:** "Mount the iSCSI LUN on the new host and it shows up as /dev/sdb."
**Related:** Fibre Channel, SAN, LUN, block storage
**Plain:** A way for a computer to use a disk in another machine over a normal network, as if it were plugged in directly.
**Simple:** Like streaming a film from a shop's shelf over the internet but watching it like it's in your own player.

### NVMe (Non-Volatile Memory Express)
**Meaning:** A storage protocol and interface designed for flash SSDs attached over PCIe, with many deep parallel command queues and low overhead, giving far lower latency and higher throughput than SATA or SAS. NVMe over Fabrics extends it across networks.
**Usage:** "Moving the database to local NVMe dropped p99 write latency from milliseconds to microseconds."
**Related:** SSD, PCIe, IOPS, TRIM
**Plain:** A modern, very fast way for a computer to talk to its solid-state storage, built for speed rather than old spinning disks.
**Simple:** Like replacing a single-lane road to the warehouse with a multi-lane motorway.

### rsync
**Meaning:** A file copying and synchronization tool that transfers only the differences between source and destination using a rolling checksum algorithm, locally or over SSH. It preserves permissions and timestamps and is widely used for backups and mirroring.
**Usage:** "rsync the assets to the new server first, then a second run only copies what changed."
**Related:** delta sync, SSH, incremental backup, mirroring
**Plain:** A tool that copies files between places and, on later runs, sends only the parts that changed, saving time.
**Simple:** Like updating a friend's copy of a book by mailing only the corrected pages, not the whole book.

### software RAID vs hardware RAID (mdadm)
**Meaning:** Software RAID is implemented by the operating system, such as Linux mdadm or ZFS, using the host CPU; hardware RAID uses a dedicated controller with its own processor and often a battery-backed cache, hiding the disks from the OS.
**Usage:** "We use mdadm software RAID so a dead controller doesn't strand the array."
**Related:** RAID, hot spare, battery-backed write cache, ZFS
**Plain:** Two ways to combine several disks for safety or speed: letting the computer's own system manage them, or using a special add-on card.
**Simple:** Like organizing your bookshelves yourself versus hiring a librarian with their own catalogue system.

### tape backup (LTO)
**Meaning:** Backing up to magnetic tape cartridges, today mostly the LTO (Linear Tape-Open) format, which offers very low cost per terabyte, long shelf life and offline storage that ransomware cannot reach, at the cost of slow sequential access.
**Usage:** "Monthly backups go to LTO tape and get shipped offsite as our air-gapped copy."
**Related:** air gap, backup rotation, archive, cold storage
**Plain:** Saving backup copies onto cassette-like tapes that are cheap, last for years, and can be stored offline away from hackers.
**Simple:** Like keeping a printed copy of important papers in a bank vault, slow to fetch but safe.

### thin provisioning
**Meaning:** Allocating storage capacity to volumes logically up front but consuming physical space only as data is actually written. It improves utilization but allows overcommitment, so pools must be monitored to avoid running out of space.
**Usage:** "The volumes are thin provisioned, so 10 TB is promised but only 3 TB is actually used."
**Related:** overcommitment, storage pool, TRIM, thin vs thick provisioned disk
**Plain:** Promising storage space to users but only setting it aside when they actually fill it, so the total promised can exceed what really exists.
**Simple:** Like a gym selling more memberships than it has machines, betting not everyone comes at once.

### TRIM (discard)
**Meaning:** A command, such as ATA TRIM or NVMe Deallocate, by which the operating system tells an SSD or thin-provisioned volume that certain blocks no longer hold data. This helps garbage collection, keeps write performance up and lets thin storage reclaim space.
**Usage:** "Enable periodic fstrim so the SSDs and the thin pool get freed blocks back."
**Related:** SSD, thin provisioning, NVMe, file system
**Plain:** A signal the computer sends to a solid-state drive saying which spaces are now empty, so the drive can tidy up and stay fast.
**Simple:** Like telling the cleaner which hotel rooms have checked out, so they can prepare them early.

### battery-backed write cache (BBU, BBWC)
**Meaning:** Memory cache on a RAID or storage controller that acknowledges writes before they reach the disks, protected by a battery or flash backup so unwritten data survives a power loss. It greatly speeds writes safely.
**Usage:** "The controller switched to write-through because the BBU failed its learn cycle, so writes got slow."
**Related:** write-back cache, hardware RAID, fsync, durability
**Plain:** A small fast memory on a disk controller that holds data briefly before saving it, with a battery so nothing is lost if power fails.
**Simple:** Like a waiter jotting orders on a notepad before entering them, with the notepad kept even in a blackout.

### S.M.A.R.T. (disk health monitoring, smartctl)
**Meaning:** Self-monitoring data that drives report, such as reallocated sectors, wear and temperature, read with tools like smartctl. Rising error counts justify replacing a disk early, but many drives fail without any warning.
**Usage:** "SMART shows reallocated sectors climbing, so swap the disk before the array has to rebuild."
**Related:** SSD vs HDD, hot spare, bit rot, SSD endurance
**Plain:** Disks keep a diary of their own health. It often, but not always, warns before they fail.
**Simple:** A car's warning light: worth obeying, though some breakdowns come without it.

### SSD endurance (TBW, DWPD, SLC, TLC, QLC)
**Meaning:** How much data can be written to an SSD before its flash cells wear out, given as terabytes written or drive writes per day. More bits per cell, as in QLC, are cheaper but slower to write and wear out sooner.
**Usage:** "Don't put the write-ahead log on QLC, we'd burn through its endurance in a year."
**Related:** SSD vs HDD, write amplification, TRIM, S.M.A.R.T.
**Plain:** Memory chips tolerate only a limited amount of writing. Cheaper ones wear out faster.
**Simple:** A pencil eraser: every correction uses up a little of it.

### multipath I/O (MPIO, dm-multipath)
**Meaning:** Reaching the same storage volume over several cables, adapters and switches, so that one failure does not cut access and load can be spread. Without multipath software the system sees each path as a separate disk.
**Usage:** "The LUN shows up four times because multipath isn't configured on this host."
**Related:** SAN, LUN, device mapper, Fibre Channel
**Plain:** Several independent routes lead to the same storage. If one breaks, the others carry on.
**Simple:** A village with two bridges, so one closed bridge does not cut it off.

### LUN (logical unit number)
**Meaning:** The identifier of a storage volume that a SAN presents to servers, and in everyday use the volume itself. The server sees it as a local disk. Mounting one LUN on two servers without a cluster file system corrupts the data.
**Usage:** "Ask the storage team for a 2 TB LUN and have it mapped to both cluster nodes."
**Related:** SAN, iSCSI, Fibre Channel, Logical Volume
**Plain:** A slice of a large central storage system that a server treats like its own disk.
**Simple:** A numbered locker in a central depot that you use as if it stood in your office.

### JBOD (just a bunch of disks, HBA mode)
**Meaning:** Disks presented to the system individually, without a RAID controller combining them. ZFS and Ceph prefer it, since they need to see each drive directly. On its own, JBOD provides no redundancy.
**Usage:** "Switch the controller to HBA mode, ZFS wants a JBOD and not a RAID volume."
**Related:** software RAID vs hardware RAID, ZFS features, Ceph, RAID 0
**Plain:** Several disks simply stand side by side, and no device combines or protects them.
**Simple:** Musicians without a conductor, until some software steps up to the stand.

### RAID write hole
**Meaning:** A flaw in parity RAID where power loss between writing data and writing parity leaves the stripe inconsistent. The damage stays hidden until a disk fails and is rebuilt from wrong parity. A battery-backed cache, a journal or copy-on-write avoids it.
**Usage:** "No battery on that controller, so the RAID 5 has an open write hole."
**Related:** RAID 5, battery-backed write cache, ZFS features, Btrfs features
**Plain:** If the power fails at the wrong moment, the safety data no longer matches. You notice only when you need it.
**Simple:** The spare key was cut before the lock was changed, and you find out during a lockout.

### NVMe over Fabrics (NVMe-oF, NVMe/TCP)
**Meaning:** An extension that carries NVMe commands over a network such as TCP, RDMA or Fibre Channel, so that remote flash drives respond almost like local ones. The TCP variant runs on ordinary Ethernet. It is the modern alternative to iSCSI.
**Usage:** "Try NVMe over TCP before buying RDMA cards, the network we have may be enough."
**Related:** NVMe, iSCSI, RoCE, SAN
**Plain:** Very fast disks in another machine can be used over the network almost as if they were built in.
**Simple:** A pantry next door joined by a hatch instead of a trip to the shop.

### DRBD (Distributed Replicated Block Device)
**Meaning:** Linux software that mirrors a block device to another server over the network, like RAID 1 across two machines. Synchronous mode loses no confirmed write but waits for the peer. Two nodes both acting as primary cause split-brain.
**Usage:** "The two-node cluster keeps its volume in sync with DRBD, and a third machine provides quorum."
**Related:** Replication, RAID 1, split-brain, active-passive topology
**Plain:** Everything written to one computer's disk is written to a second computer at the same time.
**Simple:** A teacher writing on one blackboard while a partner copies every word next door.

### ZFS ARC, L2ARC and SLOG
**Meaning:** ZFS caching layers. ARC is the main read cache in memory, L2ARC extends it onto an SSD, and a SLOG is a fast separate device for the log of synchronous writes. A SLOG is no general write cache and does nothing for asynchronous writes.
**Usage:** "More RAM for the ARC will help more than an L2ARC on this box."
**Related:** ZFS features, Page cache, fsync, SSD endurance
**Plain:** Fast intermediate stores that let a file system answer frequent requests without using the slow disks.
**Simple:** Desk, side table and notepad: the closer the thing lies, the quicker you have it.

### sparse file (thin file)
**Meaning:** A file whose empty regions are recorded but not stored, so its apparent size exceeds the space used. Virtual disk images rely on it. Tools that ignore the holes write out every zero when copying.
**Usage:** "The image says 100 GB but uses 8, so copy it with a tool that keeps sparse files sparse."
**Related:** thin vs thick provisioned disk, thin provisioning, rsync, file system
**Plain:** A file claims to be huge, but the empty parts take up no room on the disk.
**Simple:** A book saying "pages 20 to 500 are blank" instead of printing them.

### reflink (copy-on-write file clone, cp --reflink)
**Meaning:** A copy that at first shares the data blocks of the original and stores only later changes separately. Even huge files are copied instantly on file systems such as Btrfs and XFS. It is no backup, because damage to a shared block hits both files.
**Usage:** "Clone the database directory with reflinks, the 400 GB copy takes a second."
**Related:** Copy-on-write, Btrfs features, ext4 and XFS, hard link
**Plain:** A copy that takes no extra space at first, because only the differences are saved.
**Simple:** Two readers sharing one book, each with their own transparent sheet for notes.

### rclone
**Meaning:** A command line tool that copies, syncs and mounts files on dozens of cloud storage services, much like rsync does between machines. The sync command makes the target match the source and therefore deletes extra files there.
**Usage:** "Run rclone sync with --dry-run first, it deletes whatever the source doesn't have."
**Related:** rsync, Object storage, backup tools, S3-compatible storage
**Plain:** A tool that copies files between your computer and many online storage services.
**Simple:** A courier who has the keys to every storage depot in town.

### continuous data protection (CDP)
**Meaning:** A backup method that records every change as it happens, so data can be restored to almost any moment instead of the last nightly run. It needs more storage and bandwidth and also records unwanted deletions, which you then rewind past.
**Usage:** "With CDP we went back to 14:07, one minute before the bad import."
**Related:** RPO, Automated backups / point-in-time recovery, Snapshot, Replication
**Plain:** Every change is recorded, so you can return to almost any moment.
**Simple:** A security camera recording nonstop instead of one photograph every night.
