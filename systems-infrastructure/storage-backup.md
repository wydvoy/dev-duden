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
