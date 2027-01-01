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

### backup
**Meaning:** A separate copy of data, kept so it can be restored after deletion, corruption, hardware failure or attack. It should live apart from the original, go back far enough in time and be tested by restoring.
**Usage:** "Take a backup before the upgrade, and check it actually finished."
**Related:** restore (backup restore), retention (backup retention), snapshot, 3-2-1 rule
**Plain:** An extra copy of your files kept somewhere else, in case the originals are lost.
**Simple:** Photos of your important documents stored at a relative's house, safe if yours floods.

### full, incremental and differential backup
**Meaning:** A full backup copies all selected data. An incremental copies changes since the last backup of any kind, a differential changes since the last full one. Incrementals are small but restore through a chain; differentials grow but need only two pieces.
**Usage:** "Weekly full and nightly incrementals, or the job never fits the window."
**Related:** synthetic full backup, backup window, restore (backup restore), changed block tracking (CBT)
**Plain:** You can copy everything each time, or only what changed, either since yesterday or since the last complete copy.
**Simple:** Rewriting the whole notebook, noting just today's changes, or noting everything changed since Sunday.

### restore (backup restore)
**Meaning:** Bringing data or a whole system back from a backup. It is the part that shows whether backups are any good, since missing files, lost encryption keys or slow transfer often appear only then.
**Usage:** "The backups were green for a year, and the first restore failed."
**Related:** recovery test (restore drill), backup verification, RTO, point-in-time recovery
**Plain:** Getting your lost data back from the spare copy.
**Simple:** Pulling the winter clothes out of storage, and only then finding out whether the box stayed dry.

### backup window
**Meaning:** The time span in which backup jobs are allowed to run, chosen so they don't slow down normal work. When data grows and jobs no longer fit, teams use incrementals, snapshots or faster paths.
**Usage:** "The full backup now runs into business hours, we've outgrown the window."
**Related:** full, incremental and differential backup, synthetic full backup, snapshot
**Plain:** The hours set aside for copying data, usually at night.
**Simple:** The office cleaners work between closing and opening; if the office grows, the night gets too short.

### backup verification
**Meaning:** Checking that backup data is complete and readable, through checksums, catalog checks, alerts on failed or suspiciously small jobs and trial restores. A job reporting success alone doesn't prove the data can be used.
**Usage:** "Verification flagged that last night's dump was only a few kilobytes."
**Related:** recovery test (restore drill), checksum (data checksum), restore (backup restore), bit rot (silent data corruption)
**Plain:** Making sure the spare copy is really there and not damaged.
**Simple:** Checking that the flashlight in the drawer still lights before the power goes out.

### synthetic full backup
**Meaning:** A new full backup that the backup system assembles from an earlier full one and later incrementals already in its storage, without reading everything from the source again. It shortens the backup window and restore chains.
**Usage:** "We run synthetic fulls on Saturdays, so the file server isn't hammered."
**Related:** full, incremental and differential backup, backup window, deduplication
**Plain:** The backup server builds a fresh complete copy from pieces it already has.
**Simple:** Updating a photo album by combining last month's album with the new pictures, without reprinting from every camera.

### application-consistent backup
**Meaning:** A backup taken after the application has flushed its data and paused or coordinated writes, for example through database backup modes or Windows VSS. A restore then yields a clean state without crash recovery surprises.
**Usage:** "Install the guest agent so the VM snapshot is application-consistent."
**Related:** crash-consistent copy, VSS, snapshot, guest agent
**Plain:** The program is asked to finish and tidy up its data before the copy is taken.
**Simple:** Asking everyone to hold still before the group photo, so nobody is caught mid-step.

### crash-consistent copy
**Meaning:** A copy that captures the disks at one instant, as they would look after a sudden power cut. Data in memory is missing, so journaling file systems and databases must run their recovery when started from it.
**Usage:** "The snapshot is only crash-consistent, the database will replay its log on boot."
**Related:** application-consistent backup, write-ahead log, journaling file system, snapshot
**Plain:** A copy of the data as if someone had pulled the plug at that moment. Programs then have to tidy up when they start.
**Simple:** A photo of a desk mid-task: everything is there as it lay, including the half-written letter.

### retention (backup retention)
**Meaning:** The rules for how long backup copies are kept before deletion, often several daily, weekly and monthly generations. Long enough retention lets you go back to before a problem was noticed; storage cost and data protection law set limits.
**Usage:** "The corruption started two months ago and our retention is thirty days."
**Related:** backup, GFS rotation, immutable backup, cold storage (archive)
**Plain:** How long old copies are saved before they are thrown away.
**Simple:** Keeping bank statements for some years and then shredding them.

### air gap
**Meaning:** A backup copy that has no network connection to the production systems, such as a tape taken out of the library or a disk disconnected after writing. Attackers or faulty scripts can't reach it over the network.
**Usage:** "Ransomware encrypted the backup server too, only the air-gapped tapes survived."
**Related:** immutable backup, ransomware recovery, tape backup, 3-2-1 rule
**Plain:** A copy that is physically unplugged, so nothing on the network can damage it.
**Simple:** Money in a safe at another house can't be taken by someone who breaks into your online account.

### ransomware recovery
**Meaning:** Bringing operations back after attackers encrypted systems: isolate affected machines, find when the intrusion started, rebuild from clean images and restore from backups the attackers couldn't alter, then change credentials and close the way in.
**Usage:** "Don't restore into the same network until we know how they got in."
**Related:** immutable backup, air gap, disaster recovery plan (DR), incident response
**Plain:** Getting systems back after criminals locked the files and demanded money, using clean spare copies.
**Simple:** After a break-in you change the locks before carrying your replacement belongings back inside.

### deduplication
**Meaning:** Storing identical blocks or chunks of data only once and keeping references to them. It saves much space for backups and similar virtual machines, costs memory or CPU, and makes many files depend on one stored block.
**Usage:** "With dedup, fifty near-identical VMs take barely more space than one."
**Related:** compression (storage compression), checksum (data checksum), backup, data scrubbing (scrub)
**Plain:** If the same piece of data appears many times, the system keeps one copy and points to it.
**Simple:** An office keeps one copy of the handbook on a shared shelf, not one in every drawer.

### compression (storage compression)
**Meaning:** Encoding data in fewer bytes on disk without losing information, done by the file system, storage array or backup software. Text and logs shrink well, while already compressed or encrypted data barely changes.
**Usage:** "Turn on lz4 on that dataset, it's nearly free and the logs shrink a lot."
**Related:** deduplication, ZFS dataset, thin provisioning, lz4
**Plain:** Packing data more tightly so it takes less room, with nothing lost when it is unpacked.
**Simple:** Rolling clothes in a suitcase fits more in, but a suitcase already packed tight gains nothing.

### block device
**Meaning:** A device that reads and writes data in fixed-size blocks at any position, such as a disk, SSD, partition or virtual volume. On Linux it appears under /dev and usually gets a file system before files are stored on it.
**Usage:** "The new volume shows up as a block device, but it still needs formatting."
**Related:** mount point, partition, virtual disk, LVM
**Plain:** Storage that the computer sees as a long row of numbered boxes, such as a hard disk.
**Simple:** An empty wall of numbered lockers: you need a list of who owns which before it is useful.

### block size (4K sector, sector alignment)
**Meaning:** The unit in which disks and file systems read and write. Many drives use 4 KB physical sectors, some still presenting 512 bytes. Misaligned partitions or a poorly matched block size cause extra operations and slow writes.
**Usage:** "The pool was created for 512-byte sectors on 4K drives, that's why writes crawl."
**Related:** write amplification, ashift, block device, sequential and random I/O
**Plain:** Disks work in fixed-size portions. If the software's portions don't line up with the disk's, it does double work.
**Simple:** A tile laid across two marks on a grid means cutting into both squares instead of filling one.

### sequential and random I/O
**Meaning:** Sequential input and output reads or writes neighboring data in order; random I/O jumps to scattered positions. Hard disks are far slower at random access, SSDs much less so, so benchmarks and sizing must state which pattern they mean.
**Usage:** "The disk does great on sequential reads, but our database is all random I/O."
**Related:** IOPS, throughput, queue depth, fio (disk benchmark)
**Plain:** I/O means input and output. Reading data in one continuous stretch is much faster than fetching bits from all over.
**Simple:** Reading a book page by page versus looking up one sentence each in a hundred different books.

### queue depth
**Meaning:** The number of read and write requests outstanding at a storage device or path at one time. Devices such as NVMe SSDs reach high IOPS only with many in flight, while a long queue on a busy disk means rising latency.
**Usage:** "The benchmark used a queue depth of 32, our app does one write at a time."
**Related:** IOPS, latency, fio (disk benchmark), saturated resource (saturation)
**Plain:** How many requests are waiting for the disk at once.
**Simple:** The number of people in line at a counter: a few keep the clerk busy, many mean a long wait.

### fio (disk benchmark)
**Meaning:** A command-line tool that generates configurable I/O load, setting block size, read and write mix, random or sequential access, queue depth and duration, and reports IOPS, bandwidth and latency. Writing to a raw device destroys its data.
**Usage:** "Run fio with 4K random writes on a test file, not on the raw disk."
**Related:** sequential and random I/O, queue depth, IOPS, latency
**Plain:** A program that puts a disk to work in a controlled way to measure how fast it really is.
**Simple:** A test track for storage: you choose the kind of driving and read off the speed.

### hard disk drive platter (spindle, RPM, seek time)
**Meaning:** Hard disks store data magnetically on spinning platters read by a moving head. Rotation speed in RPM and the time to move the head, seek time, limit random access, though large drives remain cheap for bulk and sequential data.
**Usage:** "These are 7200 RPM spindles, don't expect many random IOPS."
**Related:** sequential and random I/O, IOPS, CMR and SMR drives, NAND flash
**Plain:** An old-style disk has spinning plates and a moving arm. The arm has to travel to the data, which takes time. RPM means revolutions per minute.
**Simple:** A record player: the needle must move to the right groove and wait for the song to come round.

### CMR and SMR drives
**Meaning:** Two ways hard disks record tracks. CMR writes tracks side by side. SMR overlaps them like shingles to gain capacity, so rewrites may move neighboring data. Some SMR drives become very slow under sustained writes, including RAID or ZFS rebuilds.
**Usage:** "Check that the NAS disks are CMR before you order, SMR can wreck a resilver."
**Related:** degraded array, ZFS pool and vdev, write amplification, RAID
**Plain:** Two kinds of hard disk. SMR, shingled magnetic recording, fits more data but can be much slower when writing a lot.
**Simple:** Overlapping roof tiles save space, but replacing one means lifting its neighbors too.

### SATA and SAS
**Meaning:** Two common interfaces for server and desktop storage. SATA is cheap and common in PCs. SAS, used in servers and storage shelves, offers dual paths, better expansion and stronger error handling. A SAS controller can usually run SATA drives, not the reverse.
**Usage:** "The backplane is SAS, so our SATA disks fit, but not the other way round."
**Related:** NVMe, RAID controller, HBA, backplane
**Plain:** Two kinds of connection for plugging in disks. SAS is the sturdier one made for servers.
**Simple:** A household plug and an industrial one: both deliver power, one is built for heavier, nonstop use.

### M.2 slot
**Meaning:** A small connector on mainboards for compact cards, most often SSDs. A slot may carry SATA, PCIe with NVMe or both, and supports certain card lengths, so a physically fitting drive isn't guaranteed to work.
**Usage:** "That M.2 slot is SATA only, your NVMe drive won't show up."
**Related:** NVMe, SATA and SAS, PCIe, SSD
**Plain:** A small socket on the computer's main board where a stick-shaped drive plugs in without cables.
**Simple:** Like two phone chargers with similar plugs: fitting in doesn't mean they speak the same language.

### NAND flash
**Meaning:** The non-volatile memory inside SSDs. It is written in pages but erased in larger blocks, and each cell survives a limited number of erase cycles. Storing more bits per cell lowers cost and also endurance and write speed.
**Usage:** "It's QLC NAND, fine for reads, not for a write-heavy database."
**Related:** wear leveling, write amplification, SSD overprovisioning (spare area), TBW
**Plain:** The type of memory chip in solid-state drives. It keeps data without power but wears out slowly with rewriting.
**Simple:** A form with pencil fields: each erasing wears the paper a little, and you must clear a whole section at once.

### write amplification
**Meaning:** The effect that an SSD writes more data to flash than the host sent, because it must move still-valid pages before erasing a block. Small random writes and a nearly full drive raise it, costing speed and lifetime.
**Usage:** "The drive is 95 percent full, write amplification is killing it."
**Related:** NAND flash, SSD overprovisioning (spare area), TRIM, wear leveling
**Plain:** To save a little data, the drive sometimes has to rewrite much more behind the scenes.
**Simple:** To change one book on a packed shelf, you first have to take several others down and put them back.

### wear leveling
**Meaning:** The technique by which an SSD controller spreads writes across all flash blocks, including those holding rarely changed data, so no block wears out long before the others. It works better when spare space is available.
**Usage:** "Wear leveling handles hot files, you don't need to move the log partition around."
**Related:** NAND flash, SSD overprovisioning (spare area), write amplification, TBW
**Plain:** The drive takes turns writing to different places, so no spot wears out early.
**Simple:** Rotating car tires so that all four wear down at about the same rate.

### SSD overprovisioning (spare area)
**Meaning:** Flash capacity that the user can't address, reserved for the SSD controller to replace bad blocks and reorganize data. Leaving part of a drive unpartitioned adds to it, which helps sustained write speed and endurance.
**Usage:** "Leave ten percent unpartitioned so the drive has more spare area."
**Related:** write amplification, wear leveling, TRIM, NAND flash
**Plain:** Hidden extra space that the drive uses to stay fast and last longer.
**Simple:** A sliding puzzle needs one empty square, and with a few more, moving pieces gets much easier.

### RAID
**Meaning:** Combining several disks into one logical unit for availability, speed or capacity. Common levels mirror data, stripe it or add parity. Most levels survive one or more disk failures, but RAID 0 survives none.
**Usage:** "It's RAID 10, so we lose half the capacity and get good random writes."
**Related:** parity, degraded array, RAID controller, hot spare
**Plain:** Several disks working together as one, often so that the system keeps running if one of them breaks.
**Simple:** Several people carrying one load: arranged well, one can drop out and the others still hold it.

### RAID is not a backup
**Meaning:** A common warning. Redundant disks keep a system running through drive failure, but deletion, corruption, ransomware or a fire affect the array as a whole, at once. A separate copy with history is still needed.
**Usage:** "The mirror faithfully deleted the folder on both disks, RAID is not a backup."
**Related:** RAID, backup, snapshot, 3-2-1 rule
**Plain:** Having two disks doing the same thing protects against a broken disk, not against deleting the wrong file.
**Simple:** A mirror shows your haircut gone too: it copies every change, mistakes included.

### RAID controller
**Meaning:** A hardware card or chip that presents a group of disks to the operating system as logical drives and handles parity and rebuilds. Its write cache needs battery or flash protection. File systems such as ZFS prefer direct disk access instead.
**Usage:** "Put the controller in HBA mode before you build the ZFS pool."
**Related:** RAID, HBA, write-back cache, ZFS pool and vdev
**Plain:** The part of a server that manages several disks and makes them look like one.
**Simple:** A warehouse manager who decides which shelf each item goes on, while you only see one counter.

### degraded array
**Meaning:** A RAID or similar group that has lost a member but still serves data from copies or parity. It is often slower and has less or no protection left, so the disk should be replaced and the rebuild watched promptly.
**Usage:** "The array has been degraded for three weeks and nobody saw the email."
**Related:** RAID, hot spare, unrecoverable read error (URE), parity
**Plain:** One disk in the group has failed. Everything still works, but another failure could lose the data.
**Simple:** Driving on with the spare wheel already in use: fine for now, but there's no second spare.

### unrecoverable read error (URE)
**Meaning:** A sector a drive can no longer read even after retries and error correction. During a rebuild with no remaining redundancy it can lose data or abort the process, one reason for double parity on large disks and regular scrubs.
**Usage:** "The rebuild hit a URE on another disk, and we had only single parity."
**Related:** degraded array, data scrubbing (scrub), parity, RAID
**Plain:** One small spot on a disk that can't be read anymore. It matters most when no other copy exists.
**Simple:** One smudged page in your only remaining copy of a recipe book.

### parity
**Meaning:** Redundant data calculated from the data blocks, in the simplest case with XOR, so that a missing block can be rebuilt from the rest. RAID 5 tolerates one lost disk and RAID 6 two, at the cost of extra work on writes.
**Usage:** "Small random writes hurt here because every one updates parity too."
**Related:** RAID, erasure coding, degraded array, write penalty
**Plain:** A kind of check value stored alongside data, which lets the system work out what was on a broken disk.
**Simple:** If you know three numbers add up to 20 and one is smudged, the other two reveal it.

### erasure coding
**Meaning:** Splitting data into k pieces and adding m calculated ones, spread across disks or nodes, so the original can be rebuilt from enough of them. It needs less space than full replicas but more CPU and network, especially during repair.
**Usage:** "With 4+2 erasure coding we survive two lost nodes at 1.5 times the space."
**Related:** parity, replication factor, object storage, rebalancing
**Plain:** Data is cut into pieces with a few extra ones, so some pieces can be lost and everything still recovered.
**Simple:** Tear a map into overlapping parts for six friends, arranged so that any four can rebuild it.

### bit rot (silent data corruption)
**Meaning:** Stored data changing without any error being reported, through aging media, firmware bugs or faulty memory or cables. Checksums detect it, and redundancy lets the system repair it; without checks, bad data can spread into backups.
**Usage:** "ZFS found a checksum error and fixed it from the mirror, that was bit rot."
**Related:** checksum (data checksum), data scrubbing (scrub), ZFS pool and vdev, ECC memory
**Plain:** Saved data gets damaged over time without anyone noticing.
**Simple:** An old photo in a box slowly fading, unseen until the day you take it out.

### checksum (data checksum)
**Meaning:** A short value calculated from a block of data and stored or compared with it. When the data read back gives a different value, it has changed. Storage systems use this to catch corruption and then repair from a good copy.
**Usage:** "The checksum doesn't match, read the block from the other replica."
**Related:** bit rot (silent data corruption), data scrubbing (scrub), hash, parity
**Plain:** A number worked out from the data. If the number no longer matches, something in the data changed.
**Simple:** You note that the jar holds 250 coins; counting 249 later tells you something is off.

### data scrubbing (scrub)
**Meaning:** A scheduled pass that reads all stored data and redundancy, verifies checksums or parity and repairs bad pieces from good ones. It finds hidden errors while a healthy copy still exists, at the cost of I/O load.
**Usage:** "Schedule a monthly scrub and alert on any repaired errors."
**Related:** bit rot (silent data corruption), checksum (data checksum), unrecoverable read error (URE), ZFS pool and vdev
**Plain:** The system regularly reads everything it stored to find damage early and fix it.
**Simple:** Checking every jar in the pantry once a month, before one has quietly spoiled for a year.

### ZFS pool and vdev
**Meaning:** A ZFS pool is the storage built from one or more vdevs, each a single disk, mirror or RAIDZ group. Data is spread across vdevs, and redundancy lives inside each one, so losing a whole vdev loses the pool.
**Usage:** "Don't add a single disk to the pool, that vdev would have no redundancy."
**Related:** ZFS dataset, RAIDZ, data scrubbing (scrub), storage pool
**Plain:** In ZFS, a file system and disk manager, small groups of disks are joined into one big store. Each group protects itself.
**Simple:** A chain of linked boats: each needs its own spare planks, because one sinking drags all down.

### ZFS dataset
**Meaning:** A file system or volume inside a ZFS pool with its own properties, such as compression, quota, record size and mount point. Datasets share the pool's free space and can be snapshotted and replicated separately.
**Usage:** "Give the database its own dataset so we can set the record size."
**Related:** ZFS pool and vdev, zfs send and receive, snapshot, mount point
**Plain:** A separate compartment in a ZFS storage pool that has its own settings but shares the total space.
**Simple:** Folders in one filing cabinet, each with its own rules, all using the same drawer space.

### zfs send and receive
**Meaning:** Commands that turn a ZFS snapshot into a data stream and recreate it on another pool or machine, often over SSH. An incremental send transfers only changes between two snapshots, which makes replication and off-site backup efficient.
**Usage:** "Send the incremental to the backup box every hour."
**Related:** ZFS dataset, snapshot, SSH, ZFS pool and vdev
**Plain:** A way to copy a saved point-in-time state of your data to another computer, later sending only what changed.
**Simple:** First you ship the whole book, and from then on only the pages that were rewritten.

### journaling file system
**Meaning:** A file system that records intended changes in a log before applying them, so after a crash it replays or discards unfinished work instead of scanning everything. Many journal only metadata by default, so recent file contents can still be lost.
**Usage:** "ext4 replayed its journal and the server came back in seconds."
**Related:** ext4, XFS, crash-consistent copy, fsck
**Plain:** The system first jots down what it is about to do, so after a sudden shutdown it can tidy up quickly.
**Simple:** A to-do note on the desk: after an interruption you see which step was left half done.

### mount point
**Meaning:** The directory where a file system or network share is attached into the Linux directory tree. If a mount is missing, writes go into the empty directory on the parent disk, which can fill it unnoticed.
**Usage:** "The disk didn't mount, so the backups filled up the root partition."
**Related:** fstab, block device, NFS export (root_squash), mount
**Plain:** The folder through which you reach the contents of a disk or shared drive.
**Simple:** A doorway: once the extra room is built behind it, stepping through takes you there.

### NFS export (root_squash)
**Meaning:** A directory an NFS server offers to clients, listed with which hosts may access it and how. The option root_squash maps a client's root user to an unprivileged account, so root on a client doesn't get root rights on the share.
**Usage:** "Root can't write to the share because of root_squash, fix the ownership instead."
**Related:** mount point, stale file handle, Samba, file permissions
**Plain:** A folder one computer shares with others over the network, with rules about who may do what.
**Simple:** A guest is the boss in their own house, but in yours gets only visitor rights.

### stale file handle
**Meaning:** An NFS error, ESTALE, meaning the client holds a reference to a file or directory the server no longer recognizes, for example after it was deleted or the export was recreated or moved. Reopening or remounting usually clears it.
**Usage:** "We swapped the directory on the server and every client got stale file handle."
**Related:** NFS export (root_squash), mount point, inode
**Plain:** The computer is still pointing at a shared file that is no longer where it was.
**Simple:** A cloakroom ticket for a coat rack that has since been cleared out and rebuilt.

### Samba
**Meaning:** Open-source software that implements the SMB protocol on Linux and other Unix-like systems, so Windows and other clients can use their shared folders and printers. It can also join Active Directory or act as a domain controller.
**Usage:** "Share that directory with Samba so the Windows laptops can map it as a drive."
**Related:** SMB, Active Directory, NFS export (root_squash), file permissions
**Plain:** A program that lets a Linux computer share files so that Windows computers see them like any network folder.
**Simple:** An interpreter who lets two offices with different languages use the same filing room.

### NTFS, exFAT and FAT32 (Windows filesystems)
**Meaning:** NTFS is the standard Windows file system, with permissions and journaling. FAT32 is old and widely readable but limits files to just under 4 GB. exFAT removes that limit and suits removable drives, without NTFS permissions or journaling.
**Usage:** "Format the stick as exFAT, FAT32 won't take that ISO."
**Related:** journaling file system, ext4, mount point, partition
**Plain:** Different ways of organizing files on a disk or stick. Which one you pick affects file size limits and which devices can read it.
**Simple:** Like filing systems: a simple one everybody understands, and a richer one with locked drawers.

### storage tiering (hot, warm, cold)
**Meaning:** Placing data on faster or cheaper storage according to how often it is used: hot on SSD, warm on large disks, cold in archive classes or tape. Policies move it by age, and retrieval from cold tiers costs time and sometimes money.
**Usage:** "Move logs older than a month to the cold tier."
**Related:** cold storage (archive), lifecycle policy, object storage, metrics retention (Prometheus retention)
**Plain:** Data used often is kept on quick, expensive storage, and old data on slow, cheap storage.
**Simple:** Daily shoes by the door, boots in the closet, childhood things in the attic.

### storage pool
**Meaning:** The combined capacity of several disks or devices from which volumes or file systems are allocated as needed. Pools make growing easy, but thin provisioned volumes can together promise more than exists, so free space must be monitored.
**Usage:** "The pool is 90 percent full even though every volume looks half empty."
**Related:** thin provisioning, ZFS pool and vdev, LVM, RAID
**Plain:** Many disks added together into one big supply of space that can be handed out in pieces.
**Simple:** A shared water tank that feeds several taps: easy to draw from, and everyone suffers when it runs dry.

### WWN and zoning (SAN zoning)
**Meaning:** In Fibre Channel storage networks each port has a World Wide Name as its identifier. Zoning on the switches decides which initiators and targets can see each other, and LUN masking on the array limits which volumes a host gets.
**Usage:** "The new host sees no disks because its WWN isn't in the zone yet."
**Related:** Fibre Channel, SAN, LUN, multipath
**Plain:** Every storage connection has a unique number, and rules based on it decide which server may reach which storage.
**Simple:** A guest list at the door: your ID number has to be on it before you get into that room.

### TrueNAS and Synology (NAS systems)
**Meaning:** Two popular ways to get network attached storage. TrueNAS is storage software built around ZFS, for own or vendor hardware. Synology sells appliances with its DSM operating system. Both offer shares, snapshots and replication through a web interface.
**Usage:** "The office backups go to a Synology, the home lab runs TrueNAS."
**Related:** NAS, ZFS pool and vdev, Samba, RAID
**Plain:** NAS means network attached storage: a box of disks on your network that everyone can save files to. These are two well-known kinds.
**Simple:** A shared cupboard for the whole household's files, reachable from every room.

### MinIO
**Meaning:** A self-hosted object storage server with an S3-compatible API, used for backups, artifacts and application data on your own hardware. Its open-source repository has been archived and is no longer maintained, and the company now focuses on a commercial product, so existing installations need a plan for security fixes or a move.
**Usage:** "Our backups still go to MinIO, we need a maintained S3-compatible replacement."
**Related:** object storage, S3 API, erasure coding, bucket
**Plain:** Software that gives you your own online-style file storage on your own servers, used the same way as Amazon's S3.
**Simple:** Your own parcel locker wall: every item goes in with a label and comes out by that label.

### replication factor
**Meaning:** The number of copies of each piece of data a cluster keeps on different nodes. A factor of three survives losing one or two copies depending on write quorum rules, and triples the raw space needed.
**Usage:** "Replication factor is three, so 10 TB of data needs 30 TB of disk."
**Related:** erasure coding, quorum, failure domain (fault domain), rebalancing
**Plain:** How many copies of the same data are kept on different machines.
**Simple:** Making three copies of an important key and giving them to three different people.

### rebalancing
**Meaning:** Moving data or workloads across disks or nodes after some are added, removed or unevenly filled, so load and space even out again. It uses network and disk capacity, so systems often throttle it.
**Usage:** "We added two nodes and rebalancing slowed everything for an evening."
**Related:** replication factor, consistent hashing, sharding, headroom
**Plain:** After the machines change, the system shifts data around so each one carries a fair share.
**Simple:** When a new colleague joins, some files move from the overloaded desks to theirs.

### cold storage (archive)
**Meaning:** Low-cost storage for data that is rarely read but must be kept, such as tape, offline disks or cloud archive classes. Retrieval may take hours and carry fees and minimum storage periods.
**Usage:** "Archive it in cold storage, but remember a restore takes hours."
**Related:** storage tiering (hot, warm, cold), retention (backup retention), tape backup, lifecycle policy
**Plain:** A cheap, slow place for things you must keep but hardly ever look at.
**Simple:** A rented storage unit across town: fine for old boxes, annoying if you need one today.

### data loss
**Meaning:** Data that can no longer be recovered because of hardware failure, deletion, corruption, attack or a gap between backups. The recovery point objective states how much loss in time the business can accept.
**Usage:** "We restored from midnight, so there's nine hours of data loss."
**Related:** RPO, backup, point-in-time recovery, replication
**Plain:** Information that is gone for good.
**Simple:** A notebook dropped in a river: whatever you never copied elsewhere is gone.

### file recovery (undelete, ddrescue)
**Meaning:** Attempts to get data back without a usable backup. Undelete tools search for files whose space isn't overwritten yet; ddrescue copies a failing disk to an image, skipping bad areas and retrying later. Stop writing to the source immediately.
**Usage:** "Don't boot from that disk, image it with ddrescue first."
**Related:** disk image, dd, unrecoverable read error (URE), backup
**Plain:** Trying to rescue lost files from a disk. It doesn't always work, especially if new data was written since.
**Simple:** Fishing a letter out of the trash works until someone pours coffee over it.

### dd
**Meaning:** A Unix command that copies raw data between files and devices block by block, used to write images to USB sticks or copy whole disks. It asks no questions, so a wrong output device is overwritten at once.
**Usage:** "Check the device name twice before running dd."
**Related:** disk image, block device, ISO image (installation ISO), file recovery (undelete, ddrescue)
**Plain:** A small command that copies a disk byte for byte. Typed wrongly, it can wipe the wrong disk.
**Simple:** A powerful photocopier that prints straight over whatever paper you feed it, without asking.

### disk image
**Meaning:** A file containing the contents of a disk or partition, including file systems and often boot data, in raw or formats such as qcow2 or VMDK. It is used to deploy systems, run virtual machines and preserve a disk.
**Usage:** "Take a disk image before you repartition the old server."
**Related:** virtual disk, cloud image (qcow2 cloud image), dd, ISO image (installation ISO)
**Plain:** A whole disk packed into one file, which can be copied and put back.
**Simple:** A mold of a sculpture: from it you can make the same thing again, every detail included.
