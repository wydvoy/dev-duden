# Backup & Recovery

Keeping a database restorable: backup shapes, log shipping, point-in-time recovery and the drills that prove any of it works.

---

### backup
**Meaning:** A copy of database state taken independently of replicas, from which the database can be rebuilt after loss or corruption.
**Usage:** "The nightly backup is encrypted and shipped off-site before anyone calls it done."
**Related:** snapshot, point-in-time recovery, restore drill
**Plain:** A separate copy of a database's contents, kept apart from its live copies. If data is lost or damaged, the database can be rebuilt from it.
**Simple:** You copy every phone photo to a separate drive, so a dropped phone doesn't lose them.

### physical backup
**Meaning:** A copy of the database's data files and configuration as bytes, restorable by placing them back and replaying logs.
**Usage:** "A physical backup restores in minutes but only onto a matching engine version."
**Related:** logical backup, base backup, WAL archiving
**Plain:** The database's actual files and settings are copied byte for byte. Restoring means putting the files back and replaying the change records made since.
**Simple:** You photocopy every page of a notebook exactly, so you can rebuild the notebook page for page.

### logical backup (logical dump)
**Meaning:** A backup expressed as logical statements or records (SQL, COPY files) rather than raw pages, portable across versions and layouts.
**Usage:** "The logical backup is slower but it survives the engine upgrade."
**Related:** physical backup, dump, schema migration
**Plain:** A backup saved as instructions and records that recreate the data, rather than raw file contents. It works across different database versions and layouts.
**Simple:** Instead of photographing a Lego model, you write the building steps, so it can be rebuilt with a newer set.

### dump (export)
**Meaning:** The file produced by a logical backup: ordered statements or data files that recreate the database.
**Usage:** "The dump includes the schema first, then the data in dependency order."
**Related:** logical backup, restore
**Plain:** The file a logical backup produces: an ordered list of instructions or data files that rebuild the database from scratch.
**Simple:** A list of every song and playlist from your music app, saved so another app can rebuild your library.

### base backup (full backup)
**Meaning:** A complete physical copy from which later incremental or log-based recovery can start.
**Usage:** "Take a base backup weekly and archive WAL between them."
**Related:** physical backup, incremental backup, WAL archiving
**Plain:** A complete copy of the database's files. Later partial backups or replayed change records start from it.
**Simple:** Once a week you copy the whole photo album; each day after, you only add that day's new photos.

### incremental backup
**Meaning:** A backup containing only changes since the previous backup, chained with the earlier ones to reconstruct a full copy.
**Usage:** "Incremental backups keep nightly windows short on the big cluster."
**Related:** base backup, differential backup, snapshot
**Plain:** A backup holding only what changed since the previous backup of any kind. To rebuild everything, the full backup and each later piece are combined in order.
**Simple:** Monday you save all your files; each later day you save only what changed since yesterday's save.

### differential backup
**Meaning:** A backup containing all changes since the last full backup, larger than incremental but needing only two pieces to restore.
**Usage:** "A differential backup makes the restore simple at the cost of bigger dailies."
**Related:** incremental backup, base backup
**Plain:** A backup holding everything that changed since the last full backup. It grows each day, but restoring needs only the full backup plus the latest one.
**Simple:** Sunday you copy the whole album; every day after, you copy all photos added since Sunday.

### snapshot (storage snapshot)
**Meaning:** A point-in-time copy-on-write image of a volume, giving a fast consistent base for backups or clones.
**Usage:** "Freeze the filesystem, snapshot the volume, then release."
**Related:** backup, clone, copy-on-write
**Plain:** An instant picture of a whole disk at one moment. Only data changed afterwards needs extra space, so it is a quick, consistent starting point for backups or copies.
**Simple:** You freeze a game's save state at one moment; later changes don't touch that frozen moment.

### continuous archiving (WAL archiving)
**Meaning:** Shipping completed WAL segments to durable storage continuously, so any base backup can be replayed forward to a chosen moment.
**Usage:** "Continuous archiving is what makes point-in-time recovery possible."
**Related:** WAL, point-in-time recovery, base backup
**Plain:** As the database finishes each file of its change log (the record of every change), the file is copied to safe storage. Any full backup can then be replayed forward to a chosen moment.
**Simple:** Every finished page of your diary is photocopied and stored in a safe, one page after another.

### archived WAL segment
**Meaning:** One WAL file copied to archive storage, immutable and replayable in order after a base backup.
**Usage:** "A missing archived WAL segment ends recovery at that point."
**Related:** WAL archiving, recovery target, timeline
**Plain:** One finished file of the database's change log, copied to safe storage and never changed. After a full backup, these files are replayed in order.
**Simple:** One numbered page of a diary, stored in a safe; to rebuild the story, you read the pages in order.

### point-in-time recovery (PITR, time travel recovery)
**Meaning:** Restoring a base backup and replaying WAL up to an exact moment, such as just before a bad deploy.
**Usage:** "Point-in-time recovery to 14:02 undid the migration and kept the morning's orders."
**Related:** WAL archiving, recovery target, restore
**Plain:** A full backup is restored, then the recorded changes are replayed up to an exact moment, such as just before a bad update.
**Simple:** You rewind a recorded game to one second before your character fell off the cliff.

### recovery target
**Meaning:** The stop point for replay: a timestamp, transaction id or WAL position chosen during PITR.
**Usage:** "Set the recovery target to the last good commit before the drop."
**Related:** point-in-time recovery, timeline
**Plain:** The exact point where replaying changes stops during a time-based restore: a time, a specific change number or a log position.
**Simple:** You rewind a video and choose to stop at exactly 2:14, just before the mistake.

### recovery target action (promote / pause / shutdown)
**Meaning:** What the engine does when replay reaches the target: opens for writes, waits for further direction, or stops.
**Usage:** "Pause at the target so we can inspect the salvaged rows first."
**Related:** recovery target, promotion
**Plain:** What the database does once replay reaches the chosen stop point: start accepting changes, wait for further instructions, or shut down.
**Simple:** A paused video reaches your chosen spot: it either keeps playing, freezes for you to look, or turns off.

### timeline
**Meaning:** A branch identifier in WAL history; recovery and promotion start a new timeline so replay never mixes divergent histories.
**Usage:** "The rebuilt cluster continued on a new timeline after promotion."
**Related:** WAL, promotion, split-brain
**Plain:** A label for one branch of the database's change history. After a restore or switch-over, a new branch starts, so changes from different histories never mix.
**Simple:** After loading an old game save, the game starts a new save slot so the two storylines don't mix.

### restore drill (recovery test)
**Meaning:** A scheduled rehearsal that restores a backup onto isolated infrastructure and verifies the result, proving backups work before they are needed.
**Usage:** "The quarterly restore drill found the archive credentials had expired."
**Related:** backup verification, RTO, RPO
**Plain:** A planned practice run where a backup is restored onto separate machines and checked. It proves the backups actually work before a real emergency.
**Simple:** A school fire drill: everyone practises leaving the building, so the exits are known to work.

### backup verification
**Meaning:** Checks that a backup is readable and complete: checksums, test restores, row-count and application sanity queries.
**Usage:** "Backup verification runs a smoke query against every restored copy."
**Related:** restore drill, checksum, corruption detection
**Plain:** Checks that a backup can be read and is complete, for example by comparing fingerprints of the data, doing test restores, counting rows and running simple queries.
**Simple:** After copying your photos, you open a few from the backup drive to make sure they actually show up.

### RPO (recovery point objective)
**Meaning:** The maximum data loss, measured as time before the incident, that an organisation accepts; it dictates backup and WAL frequency.
**Usage:** "An RPO of five minutes means WAL ships at least that often."
**Related:** RTO, point-in-time recovery, backup
**Plain:** The most data, measured in time before a failure, an organisation is willing to lose. It decides how often backups and change logs must be saved.
**Simple:** Your game autosaves every five minutes, so a crash loses at most five minutes of progress.

### RTO (recovery time objective)
**Meaning:** The maximum acceptable downtime to restore service, dictating automation, standby readiness and restore speed.
**Usage:** "The RTO of fifteen minutes rules out manual log shipping."
**Related:** RPO, restore drill, failover
**Plain:** The longest an organisation accepts a service being down while it is restored. It decides how much must be automated and how fast restores must run.
**Simple:** A shop decides its card reader must be working again within fifteen minutes of breaking.

### cold backup (offline backup)
**Meaning:** A backup taken while the database is stopped or fully quiesced, giving a simple consistent file copy.
**Usage:** "Cold backups are simple and rare now that downtime is rationed."
**Related:** hot backup, physical backup
**Plain:** A backup taken while the database is stopped or completely still, so plain file copying gives a consistent copy.
**Simple:** You close the shop, count everything on the shelves, then reopen.

### hot backup (online backup)
**Meaning:** A backup taken while the database keeps serving reads (and usually writes), using snapshots and WAL to capture a consistent point.
**Usage:** "A hot backup at noon lost zero morning transactions."
**Related:** cold backup, snapshot, WAL archiving
**Plain:** A backup taken while the database keeps running and usually still accepts changes. Instant disk pictures and the change log are used to capture one consistent moment.
**Simple:** You count stock while the shop stays open, noting every sale made during the count.

### corruption detection (silent data corruption)
**Meaning:** Mechanisms (page checksums, scrubbing, verification reads) that find bit-level damage before it propagates into backups.
**Usage:** "Corruption detection flagged the page before the replica copied it."
**Related:** checksum, scrub, backup verification
**Plain:** Checks such as stored fingerprints on each block of data and regular re-reads find tiny damage to stored data before it spreads into backups.
**Simple:** Each page of a notebook has a page total written at the bottom; a mismatch shows a smudged number.

### scrub (data scrubbing)
**Meaning:** Periodically reading stored data and verifying checksums against them, repairing from parity or a replica when they disagree.
**Usage:** "Weekly scrubbing caught the bad sector while the copy was still good."
**Related:** corruption detection, checksum
**Plain:** Stored data is read regularly and compared with its saved fingerprints. When they disagree, the damaged part is repaired from a spare copy.
**Simple:** A librarian checks every book each week and replaces torn pages from a second copy.

### retention policy for backups
**Meaning:** Rules for how many backups and archives to keep and for how long, balancing recovery needs against cost and compliance.
**Usage:** "The backup retention policy keeps dailies for a month and monthlies for a year."
**Related:** data retention, archiving, backup
**Plain:** Rules for how many backups to keep and for how long, balancing what recovery needs against storage cost and legal rules.
**Simple:** Your phone keeps daily backups for a month and one backup per month for a year.

### disaster recovery (DR)
**Meaning:** The plan and machinery for restoring service after losing a whole site or region, beyond single-node failure.
**Usage:** "Disaster recovery drills rehearse the region loss, not just a disk loss."
**Related:** failover, RTO, RPO
**Plain:** The plan and setup for bringing a service back after losing a whole location or region, not just one machine.
**Simple:** A bakery's oven building burns down, so it switches to its second kitchen across town.

### air-gapped backup
**Meaning:** A backup physically or logically disconnected from production networks, immune to ransomware spreading from live systems.
**Usage:** "An air-gapped backup is the copy we trust during an incident."
**Related:** backup, immutability, disaster recovery
**Plain:** A backup kept disconnected from the live systems' networks, physically or by setup. Malicious software spreading through those systems can't reach it.
**Simple:** A copy of your photos on a drive kept unplugged in a drawer, away from your computer.

### immutable backup
**Meaning:** A backup that cannot be modified or deleted until its retention expires, even by privileged accounts.
**Usage:** "Immutable backups with a 30-day lock defeated the ransomware playbook."
**Related:** air-gapped backup, retention policy for backups
**Plain:** A backup that nobody, not even an administrator, can change or delete until its set keeping period ends.
**Simple:** A time-locked safe: once closed, it won't open for anyone until the timer runs out.

### restore (recovery)
**Meaning:** Rebuilding a working database from a backup, including replaying logs to the desired point and verifying the result.
**Usage:** "The restore to staging took forty minutes, mostly WAL replay."
**Related:** point-in-time recovery, backup verification
**Plain:** A working database is rebuilt from a backup, the saved changes are replayed up to the wanted point, and the result is checked.
**Simple:** After your phone breaks, you load your backup onto a new phone and check your contacts are there.

### PITR eligibility / gap in WAL archive
**Meaning:** A break in the archived WAL chain after which point-in-time recovery can proceed only from a newer base backup.
**Usage:** "One missing segment created a gap in the WAL archive and capped our PITR window."
**Related:** archived WAL segment, WAL archiving, base backup
**Plain:** A missing piece in the saved chain of change logs. Rewinding to a chosen moment can't cross that gap; it only works from a full backup taken after it.
**Simple:** A diary is missing page 40, so you can only rebuild the story from a later full copy.

### backup encryption
**Meaning:** Encrypting backup data at rest (and in transit) so a leaked copy does not leak the database.
**Usage:** "Backup encryption uses keys held outside the backup account."
**Related:** backup, data classification
**Plain:** Backup data is scrambled with a secret key when stored, and usually while being sent too. A leaked copy then doesn't reveal the database's contents.
**Simple:** Your backup drive is locked with a code, so a thief who takes it sees only scrambled files.

### 3-2-1 backup rule
**Meaning:** A guideline of three copies, on two different media, with one off-site, so no single failure loses every copy.
**Usage:** "We mostly follow the 3-2-1 backup rule, except copies two and three share a cloud."
**Related:** backup, disaster recovery, retention policy for backups
**Plain:** A guideline: keep three copies of data, on two different kinds of storage, with one copy in another location. Then no single failure destroys every copy.
**Simple:** Your photos live on your phone, a laptop, and a drive at your parents' house.

### warm standby (standby database)
**Meaning:** A second database server that is kept up to date from the primary, but has to be promoted before it takes over. It sits between a cold standby, which is rebuilt from backups, and a hot standby, which already answers read queries.
**Usage:** "A warm standby cuts the restore to minutes without paying for a full replica pair."
**Related:** disaster recovery, failover, RTO, hot standby
**Plain:** A spare database that is kept up to date and only needs to be switched on as the main one. That is faster than rebuilding from a backup.
**Simple:** A spare car sits in the garage with a full tank, ready to drive once you put the key in.

### backup window
**Meaning:** The time allocated for backups to run without degrading production, which shapes backup method and frequency.
**Usage:** "The backup window shrank to one hour, so we moved to log-based incrementals."
**Related:** hot backup, incremental backup, base backup
**Plain:** The time set aside for backups to run without slowing down normal use. Its length shapes which backup method is used and how often.
**Simple:** A shop counts its stock only between closing at night and opening in the morning.

### backup catalog (backup metadata)
**Meaning:** The index recording what backups exist, where they live, their chains and retention dates.
**Usage:** "The backup catalog knew the chain, the restore tool just followed it."
**Related:** base backup, incremental backup, retention policy for backups
**Plain:** A record of which backups exist, where they are stored, which ones depend on each other and when they expire.
**Simple:** A notebook listing every backup drive, which shelf it's on, and when it can be thrown away.

### snapshot consistency (crash-consistent vs application-consistent)
**Meaning:** Whether a volume snapshot captures a filesystem that merely survived a crash, or one the application flushed cleanly.
**Usage:** "Crash-consistent snapshots replay the WAL, application-consistent ones need almost none."
**Related:** snapshot, WAL, hot backup
**Plain:** Whether an instant disk picture looks like a machine that just lost power, or like one whose program first saved all its work properly. The first needs replaying changes to repair.
**Simple:** A photo of a desk mid-work with half-written notes, versus a photo taken after everything was neatly filed.

### clone (database clone)
**Meaning:** A disposable copy of a database created from a snapshot or backup for testing, rehearsals or migrations.
**Usage:** "Spin the clone up for the migration rehearsal, then delete it Thursday."
**Related:** snapshot, restore drill, shadow table
**Plain:** A throwaway copy of a database made from a disk picture or backup, used for testing, practice runs or moving data.
**Simple:** You copy a game save to try a risky move, then delete the copy afterwards.

### cross-region backup copy
**Meaning:** Automatically copying backups or snapshots to a second geographic region, so data can be restored if the primary region fails. It is a core disaster recovery control, separate from live replication.
**Usage:** "Enable cross-region backup copy; a regional outage should not take the backups with it."
**Related:** cross-region replication, Off-site / Offline Backup, Backup Strategies (3-2-1)
**Plain:** Sending copies of backups to a data center far away, so a disaster in one place cannot destroy both.
**Simple:** Keeping copies of family photos at a relative's house in another city.

### flashback query (AS OF query, time-travel query)
**Meaning:** A query that reads data as it was at an earlier time or version, using retained undo data or versioned storage, for example with AS OF TIMESTAMP. It recovers from mistakes without a full restore.
**Usage:** "Use a flashback query AS OF ten minutes ago to recover the rows the bad update overwrote."
**Related:** point-in-time recovery (PITR, time travel recovery), MVCC (multi-version concurrency control), undo log
**Plain:** Asking the database to show the data as it looked at a past moment, without restoring the whole thing from backup.
**Simple:** Opening a document's version history to read what a paragraph said this morning.

### pg_basebackup / Percona XtraBackup
**Meaning:** Physical backup tools that copy a running database's data files: pg_basebackup for PostgreSQL via the replication protocol, and XtraBackup for MySQL/InnoDB with hot, non-blocking copies. They are used for full backups and seeding replicas.
**Usage:** "Seed the new replica with pg_basebackup instead of a logical dump; it is much faster."
**Related:** physical backup, base backup (full backup), hot backup (online backup)
**Plain:** Tools that copy a database's actual storage files while it keeps running, for quick full backups or cloning.
**Simple:** Photocopying every page of a ledger while the accountant keeps writing in it.

### pg_dump / mysqldump
**Meaning:** Standard command-line tools that export a PostgreSQL or MySQL database as SQL statements or an archive file. They produce portable logical backups and are slower than physical backups for large data.
**Usage:** "Take a pg_dump of just the billing schema before running the migration."
**Related:** logical backup (logical dump), physical backup, Seed data
**Plain:** Basic tools that save a database's contents as a file of instructions that can recreate it on another server.
**Simple:** Writing out the whole recipe book by hand so anyone can rebuild it in another kitchen.

### pgBackRest / WAL-G
**Meaning:** Backup tools for PostgreSQL that combine full and incremental physical backups with continuous WAL archiving to object storage, enabling point-in-time recovery, compression, encryption and parallel restore.
**Usage:** "pgBackRest pushes WAL to S3 every minute, so we can restore to any point in the last two weeks."
**Related:** continuous archiving (WAL archiving), point-in-time recovery (PITR, time travel recovery), incremental backup
**Plain:** Tools that regularly back up a PostgreSQL database and keep a running log of changes, so it can be restored to almost any moment.
**Simple:** A full photo of your desk each night plus a video of every change during the day.
