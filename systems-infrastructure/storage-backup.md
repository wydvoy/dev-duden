# Storage and Backup

### RAID 0 (striping)
**Meaning:** Data is split across multiple disks with no redundancy. Performance improves for reads and writes, but a single disk failure destroys all data.
**Usage:** "RAID 0 gives the fastest stripe set but we do not use it for anything that cannot be rebuilt."
**Related:** RAID 1, RAID 5, RAID 6, striping, data loss

### RAID 1 (mirroring)
**Meaning:** Data is duplicated across two or more disks. Any one disk can fail without data loss.
**Usage:** "The OS lives on a mirrored pair so a single drive failure does not interrupt service."
**Related:** RAID 0, mirroring, redundancy, disk survival

### RAID 5 (distributed parity)
**Meaning:** Data and parity are striped across at least three disks. The array can survive a single disk failure; rebuild I/O is heavy.
**Usage:** "We use RAID 5 for bulk storage where capacity and single-fault tolerance matter."
**Related:** RAID 6, parity, stripe, rebuild

### RAID 6 (dual parity)
**Meaning:** Similar to RAID 5 but with two independent parity blocks, allowing survival of two simultaneous disk failures.
**Usage:** "RAID 6 gives us double-fault protection for the archive tier."
**Related:** RAID 5, parity, fault tolerance, capacity penalty

### RAID 10 (1+0)
**Meaning:** A stripe of mirrors: at least four disks, striped sets of mirrored pairs. Survives any single disk failure per mirror group.
**Usage:** "The database uses RAID 10 so we lose no IOPS and tolerate multiple drives."
**Related:** RAID 0+1, mirroring, striping, fault tolerance

### LVM (Logical Volume Manager)
**Meaning:** A layer that sits between physical disks and the filesystem, allowing resizing, striping and volume groups.
**Usage:** "We create a volume group from the physical disks and then logical volumes for each service."
**Related:** physical volume, volume group, logical volume, resize2fs

### Physical Volume (PV)
**Meaning:** A physical disk or partition initialized for LVM use. One PV can belong to one volume group.
**Usage:** "We initialize the new SSD as a physical volume and add it to the existing volume group."
**Related:** volume group, logical volume, pvcreate, disk

### Volume Group (VG)
**Meaning:** A pool of storage formed from one or more physical volumes that LVM can allocate from.
**Usage:** "The volume group spans three servers so we can grow logical volumes across them."
**Related:** physical volume, logical volume, vgcreate, extents

### Logical Volume (LV)
**Meaning:** A virtual slice of a volume group that behaves like a regular disk and can be resized on the fly.
**Usage:** "We lvresize the logical volume when the filesystem runs out of space."
**Related:** volume group, extents, resize, filesystem

### ZFS features (copy-on-write, snapshots, RAID-Z)
**Meaning:** A combined filesystem and volume manager that uses copy-on-write, supports snapshots and built-in RAID-Z redundancy.
**Usage:** "ZFS snapshots let us roll back the application state in seconds."
**Related:** btrfs, copy-on-write, snapshot, pool

### Btrfs features (subvolumes, defragmentation, scrub)
**Meaning:** A copy-on-write filesystem that supports subvolumes, online defrag and integrated checksumming with scrub.
**Usage:** "Btrfs send/receive replicates the snapshot to the remote pool."
**Related:** ZFS, filesystem, scrub, subvolume

### SAN (Storage Area Network)
**Meaning:** A dedicated network providing block-level storage access, typically using Fibre Channel or iSCSI.
**Usage:** "The database LUN is presented from the SAN over FC and formatted as ext4."
**Related:** NAS, block storage, iSCSI, fabric

### NAS (Network Attached Storage)
**Meaning:** File-level storage served over a network protocol (NFS, SMB) to multiple clients concurrently.
**Usage:** "The home directory is NFS-mounted from the NAS head across all nodes."
**Related:** SAN, file storage, NFS, mount target

### Replication (synchronous vs asynchronous)
**Meaning:** Synchronous replication writes to primary and secondary at the same time; asynchronous replicates after a lag, often crossing zones.
**Usage:** "Synchronous replication across zones is too slow, so we use asynchronous for DR."
**Related:** primary-secondary, lag, data loss, RPO

### Snapshot (storage snapshot)
**Meaning:** A point-in-time copy of a filesystem or volume, typically copy-on-write or bitmap-based, used for rollback or cloning.
**Usage:** "We take a snapshot before the schema migration so we can revert quickly if needed."
**Related:** backup, point-in-time copy, copy-on-write, restore

### Backup Strategies (3-2-1)
**Meaning:** Keep 3 copies of data, on 2 different media, with 1 copy off-site. The baseline for resilient data protection.
**Usage:** "Our backup policy follows 3-2-1: three copies, two media, one off-site."
**Related:** 3-2-1, off-site, RPO, RTO, immutability

### RPO (Recovery Point Objective)
**Meaning:** The maximum acceptable amount of data loss, measured in time. An RPO of 1 hour means we can lose at most 1 hour of data.
**Usage:** "The RPO is 15 minutes, so we replicate the database every quarter hour."
**Related:** RTO, data loss, backup frequency, tolerance

### RTO (Recovery Time Objective)
**Meaning:** The maximum acceptable time to restore services after a failure. An RTO of 2 hours means the system must be back online within 120 minutes.
**Usage:** "The RTO is 1 hour, so the DR runbook must restore from backup in under 60 minutes."
**Related:** RPO, downtime, service level, disaster recovery

### Immutability (WORM, legal hold)
**Meaning:** Data that cannot be modified or deleted for a fixed or indefinite period, protecting against ransomware and tampering.
**Usage:** "The compliance bucket has object lock enabled so no one can delete the logs."
**Related:** WORM, write-once-read-many, ransomware protection, retention

### Off-site / Offline Backup
**Meaning:** A backup copy stored in a different geographic location or on media that is physically disconnected.
**Usage:** "The weekly tape backup is taken off-site so a datacenter fire does not lose everything."
**Related:** RPO, geographic redundancy, disaster recovery, cloud tier

### WORM (Write Once Read Many)
**Meaning:** A storage device or mode that allows writing once but prevents any subsequent modification or erasure.
**Usage:** "We enable WORM on the archival volume so the records cannot be altered."
**Related:** immutability, legal hold, write-once, regulation
