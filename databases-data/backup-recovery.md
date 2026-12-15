# Backup & Recovery

Keeping a database restorable: backup shapes, log shipping, point-in-time recovery and the drills that prove any of it works.

---

### backup
**Meaning:** A copy of database state taken independently of replicas, from which the database can be rebuilt after loss or corruption.
**Usage:** "The nightly backup is encrypted and shipped off-site before anyone calls it done."
**Related:** snapshot, point-in-time recovery, restore drill

### physical backup
**Meaning:** A copy of the database's data files and configuration as bytes, restorable by placing them back and replaying logs.
**Usage:** "A physical backup restores in minutes but only onto a matching engine version."
**Related:** logical backup, base backup, WAL archiving

### logical backup (logical dump)
**Meaning:** A backup expressed as logical statements or records (SQL, COPY files) rather than raw pages, portable across versions and layouts.
**Usage:** "The logical backup is slower but it survives the engine upgrade."
**Related:** physical backup, dump, schema migration

### dump (export)
**Meaning:** The file produced by a logical backup: ordered statements or data files that recreate the database.
**Usage:** "The dump includes the schema first, then the data in dependency order."
**Related:** logical backup, restore

### base backup (full backup)
**Meaning:** A complete physical copy from which later incremental or log-based recovery can start.
**Usage:** "Take a base backup weekly and archive WAL between them."
**Related:** physical backup, incremental backup, WAL archiving

### incremental backup
**Meaning:** A backup containing only changes since the previous backup, chained with the earlier ones to reconstruct a full copy.
**Usage:** "Incremental backups keep nightly windows short on the big cluster."
**Related:** base backup, differential backup, snapshot

### differential backup
**Meaning:** A backup containing all changes since the last full backup, larger than incremental but needing only two pieces to restore.
**Usage:** "A differential backup makes the restore simple at the cost of bigger dailies."
**Related:** incremental backup, base backup

### snapshot (storage snapshot)
**Meaning:** A point-in-time copy-on-write image of a volume, giving a fast consistent base for backups or clones.
**Usage:** "Freeze the filesystem, snapshot the volume, then release."
**Related:** backup, clone, copy-on-write

### continuous archiving (WAL archiving)
**Meaning:** Shipping completed WAL segments to durable storage continuously, so any base backup can be replayed forward to a chosen moment.
**Usage:** "Continuous archiving is what makes point-in-time recovery possible."
**Related:** WAL, point-in-time recovery, base backup

### archived WAL segment
**Meaning:** One WAL file copied to archive storage, immutable and replayable in order after a base backup.
**Usage:** "A missing archived WAL segment ends recovery at that point."
**Related:** WAL archiving, recovery target, timeline

### point-in-time recovery (PITR, time travel recovery)
**Meaning:** Restoring a base backup and replaying WAL up to an exact moment, such as just before a bad deploy.
**Usage:** "Point-in-time recovery to 14:02 undid the migration and kept the morning's orders."
**Related:** WAL archiving, recovery target, restore

### recovery target
**Meaning:** The stop point for replay: a timestamp, transaction id or WAL position chosen during PITR.
**Usage:** "Set the recovery target to the last good commit before the drop."
**Related:** point-in-time recovery, timeline

### recovery target action (promote / pause / shutdown)
**Meaning:** What the engine does when replay reaches the target: opens for writes, waits for further direction, or stops.
**Usage:** "Pause at the target so we can inspect the salvaged rows first."
**Related:** recovery target, promotion

### timeline
**Meaning:** A branch identifier in WAL history; recovery and promotion start a new timeline so replay never mixes divergent histories.
**Usage:** "The rebuilt cluster continued on a new timeline after promotion."
**Related:** WAL, promotion, split-brain

### restore drill (recovery test)
**Meaning:** A scheduled rehearsal that restores a backup onto isolated infrastructure and verifies the result, proving backups work before they are needed.
**Usage:** "The quarterly restore drill found the archive credentials had expired."
**Related:** backup verification, RTO, RPO

### backup verification
**Meaning:** Checks that a backup is readable and complete: checksums, test restores, row-count and application sanity queries.
**Usage:** "Backup verification runs a smoke query against every restored copy."
**Related:** restore drill, checksum, corruption detection

### RPO (recovery point objective)
**Meaning:** The maximum data loss, measured as time before the incident, that an organisation accepts; it dictates backup and WAL frequency.
**Usage:** "An RPO of five minutes means WAL ships at least that often."
**Related:** RTO, point-in-time recovery, backup

### RTO (recovery time objective)
**Meaning:** The maximum acceptable downtime to restore service, dictating automation, standby readiness and restore speed.
**Usage:** "The RTO of fifteen minutes rules out manual log shipping."
**Related:** RPO, restore drill, failover

### cold backup (offline backup)
**Meaning:** A backup taken while the database is stopped or fully quiesced, giving a simple consistent file copy.
**Usage:** "Cold backups are simple and rare now that downtime is rationed."
**Related:** hot backup, physical backup

### hot backup (online backup)
**Meaning:** A backup taken while the database keeps serving reads (and usually writes), using snapshots and WAL to capture a consistent point.
**Usage:** "A hot backup at noon lost zero morning transactions."
**Related:** cold backup, snapshot, WAL archiving

### corruption detection (silent data corruption)
**Meaning:** Mechanisms (page checksums, scrubbing, verification reads) that find bit-level damage before it propagates into backups.
**Usage:** "Corruption detection flagged the page before the replica copied it."
**Related:** checksum, scrub, backup verification

### scrub (data scrubbing)
**Meaning:** Periodically reading stored data and verifying checksums against them, repairing from parity or a replica when they disagree.
**Usage:** "Weekly scrubbing caught the bad sector while the copy was still good."
**Related:** corruption detection, checksum

### retention policy for backups
**Meaning:** Rules for how many backups and archives to keep and for how long, balancing recovery needs against cost and compliance.
**Usage:** "The backup retention policy keeps dailies for a month and monthlies for a year."
**Related:** data retention, archiving, backup

### disaster recovery (DR)
**Meaning:** The plan and machinery for restoring service after losing a whole site or region, beyond single-node failure.
**Usage:** "Disaster recovery drills rehearse the region loss, not just a disk loss."
**Related:** failover, RTO, RPO

### air-gapped backup
**Meaning:** A backup physically or logically disconnected from production networks, immune to ransomware spreading from live systems.
**Usage:** "An air-gapped backup is the copy we trust during an incident."
**Related:** backup, immutability, disaster recovery

### immutable backup
**Meaning:** A backup that cannot be modified or deleted until its retention expires, even by privileged accounts.
**Usage:** "Immutable backups with a 30-day lock defeated the ransomware playbook."
**Related:** air-gapped backup, retention policy for backups

### restore (recovery)
**Meaning:** Rebuilding a working database from a backup, including replaying logs to the desired point and verifying the result.
**Usage:** "The restore to staging took forty minutes, mostly WAL replay."
**Related:** point-in-time recovery, backup verification

### PITR eligibility / gap in WAL archive
**Meaning:** A break in the archived WAL chain after which point-in-time recovery can proceed only from a newer base backup.
**Usage:** "One missing segment created a gap in the WAL archive and capped our PITR window."
**Related:** archived WAL segment, WAL archiving, base backup

### backup encryption
**Meaning:** Encrypting backup data at rest (and in transit) so a leaked copy does not leak the database.
**Usage:** "Backup encryption uses keys held outside the backup account."
**Related:** backup, data classification

### 3-2-1 backup rule
**Meaning:** A guideline of three copies, on two different media, with one off-site, so no single failure loses every copy.
**Usage:** "We mostly follow the 3-2-1 backup rule, except copies two and three share a cloud."
**Related:** backup, disaster recovery, retention policy for backups

### warm standby / dial tone recovery sketch omitted in practice
**Meaning:** A recovery posture between cold (rebuild from backups) and hot (continuously replicated): a prepared standby upgraded on demand.
**Usage:** "A warm standby cuts the restore to minutes without paying for a full replica pair."
**Related:** disaster recovery, failover, RTO

### backup window
**Meaning:** The time allocated for backups to run without degrading production, which shapes backup method and frequency.
**Usage:** "The backup window shrank to one hour, so we moved to log-based incrementals."
**Related:** hot backup, incremental backup, base backup

### backup catalog (backup metadata)
**Meaning:** The index recording what backups exist, where they live, their chains and retention dates.
**Usage:** "The backup catalog knew the chain, the restore tool just followed it."
**Related:** base backup, incremental backup, retention policy for backups

### snapshot consistency (crash-consistent vs application-consistent)
**Meaning:** Whether a volume snapshot captures a filesystem that merely survived a crash, or one the application flushed cleanly.
**Usage:** "Crash-consistent snapshots replay the WAL, application-consistent ones need almost none."
**Related:** snapshot, WAL, hot backup

### clone (database clone)
**Meaning:** A disposable copy of a database created from a snapshot or backup for testing, rehearsals or migrations.
**Usage:** "Spin the clone up for the migration rehearsal, then delete it Thursday."
**Related:** snapshot, restore drill, shadow table
