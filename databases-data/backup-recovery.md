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

### backup schedule
**Meaning:** The plan for when database backups run, such as a weekly full backup, daily differential or incremental ones and frequent log backups. The intervals decide how much data can be lost and how long a restore takes.
**Usage:** "With only a nightly backup schedule we could lose a whole day of orders."
**Related:** full backup, incremental backup, recovery point objective (RPO), retention policy for backups
**Plain:** A timetable for making safety copies of the data. The longer the gaps, the more new work you could lose.
**Simple:** Saving a game only every two hours means a crash can cost you almost two hours of progress.

### backup chain
**Meaning:** A full backup together with the later differential, incremental or log backups that depend on it. Recovering to a given point needs every required link in order, so one missing or damaged file can make everything after it unusable.
**Usage:** "Someone took an extra full backup and deleted it, now our differential chain is broken."
**Related:** full backup, incremental backup, transaction log backup, point-in-time recovery
**Plain:** A first complete copy plus the later small copies that build on it. All the needed pieces must be there to get the data back.
**Simple:** A TV series where each episode continues the last. Lose episode three and the rest no longer follows.

### log shipping
**Meaning:** Regularly copying a database's transaction log files to another server and replaying them there. It keeps a warm standby or a delayed copy that lags behind by however long the shipping and replay take.
**Usage:** "Log shipping runs every five minutes, so the standby is at most a few minutes behind."
**Related:** write-ahead log (WAL), standby server, replication, point-in-time recovery
**Plain:** The database keeps a diary of all changes. Sending that diary to a second machine lets it repeat them and stay nearly up to date.
**Simple:** A friend copies your chess game from the moves you text them every few minutes.

### restore time
**Meaning:** How long it really takes to rebuild a working database from backups, including fetching files, loading data, replaying logs and rebuilding indexes. It is often far longer than taking the backup, so it should be measured in practice.
**Usage:** "The backup takes ten minutes but the restore took four hours in the drill."
**Related:** recovery time objective (RTO), restore test, parallel dump and restore, backup chain
**Plain:** The waiting time between "we lost the data" and "everything works again".
**Simple:** Packing a house into boxes is quick next to unpacking it all and putting every shelf back in order.

### partial restore (table-level restore)
**Meaning:** Bringing back only selected objects, such as one table, from a backup. Logical dumps often allow this directly, while physical backups usually require restoring to a separate server first and copying the needed data over.
**Usage:** "Only the price table got mangled, do a table-level restore instead of rolling everything back."
**Related:** logical backup, physical backup, restore to a different server, pg_restore and psql import
**Plain:** Recovering just the one thing that broke, without turning the whole database back in time.
**Simple:** You lost one photo, so you copy that photo from your backup drive and leave the rest of your computer alone.

### restore to a different server
**Meaning:** Recovering a backup onto a separate machine or instance, leaving production running. Teams use it to compare or extract lost rows, investigate damage and prove that backups work.
**Usage:** "Restore yesterday's backup to a scratch instance and diff the customer table."
**Related:** restore test, point-in-time recovery, partial restore (table-level restore), production database
**Plain:** Rebuilding an old copy next to the live system, so you can look at it without touching what users are using.
**Simple:** Laying an old draft on a second desk to compare, instead of overwriting the page you're working on.

### accidental deletion (dropped table recovery)
**Meaning:** Getting data back after a mistaken DROP, DELETE or TRUNCATE. Replicas usually repeat the mistake, so recovery typically means a point-in-time restore to just before the command on a separate server and copying the data back.
**Usage:** "Note the exact time the table was dropped, we'll restore to one second before it."
**Related:** point-in-time recovery, replica is not a backup, restore to a different server, soft delete
**Plain:** Someone removed data by mistake, and it has to be fetched from an earlier state of the database.
**Simple:** You threw out the wrong folder, so you take it from yesterday's photocopy of the cabinet.

### replica is not a backup
**Meaning:** A reminder that a replica mirrors the primary database, including wrong deletes, bad updates and often logical corruption, within moments. It protects against a failed server, while backups with history protect against mistakes and damage.
**Usage:** "We have two replicas, sure, but they dropped the table too. A replica is not a backup."
**Related:** replication, point-in-time recovery, accidental deletion (dropped table recovery), high availability
**Plain:** A live second copy changes along with the original, so a mistake appears in both. A backup keeps the older state.
**Simple:** A mirror shows your bad haircut instantly. Only an old photo shows how you looked before.

### backup monitoring (missed backup alert)
**Meaning:** Automatically checking that backups run and look plausible, and alerting when one fails, doesn't start or is unusually small or old. Alerting on the absence of success also catches a scheduler that silently stopped.
**Usage:** "The job had been disabled for weeks and nobody noticed, add a missed backup alert."
**Related:** backup schedule, restore test, alerting, dead man's switch
**Plain:** Something that warns you when a safety copy didn't happen or looks wrong.
**Simple:** A smoke detector for your backups: silence should mean all is well, not that the battery died.

### off-site backup
**Meaning:** A copy of the database backup kept in a different place from the server, such as another region or provider account. It survives fire, site outages or a compromised account that would destroy local copies along with the data.
**Usage:** "The backups sit on the same disk as the database, we need an off-site copy."
**Related:** 3-2-1 backup rule, ransomware recovery, object storage, disaster recovery
**Plain:** A safety copy stored somewhere else, so one disaster can't take both the data and the copy.
**Simple:** Leaving a spare house key with a friend across town rather than under your own doormat.

### backup compression
**Meaning:** Shrinking backup files while or after they are written to save storage and transfer time. It costs processor time on the machine doing it, and already compressed or encrypted data shrinks very little.
**Usage:** "Switch to a faster compression level, the backup is eating CPU during business hours."
**Related:** compression, dump formats (plain SQL, custom, directory), restore time, backup encryption
**Plain:** Squeezing the safety copy so it takes less space. The computer has to work harder to do it.
**Simple:** Vacuum bags let more clothes fit in the suitcase, but packing and unpacking them takes extra effort.

### dump formats (plain SQL, custom, directory)
**Meaning:** The output choices of logical dump tools, notably PostgreSQL's pg_dump. Plain SQL is a readable script, custom is a compressed archive that allows selective and parallel restore, and directory writes one file per table and also allows parallel dumping.
**Usage:** "Dump it in directory format so we can use several jobs both ways."
**Related:** logical backup, pg_restore and psql import, parallel dump and restore, backup compression
**Plain:** Different ways to package an exported database. Some are readable text, others make it easier to restore quickly or only in part.
**Simple:** Moving by writing one long inventory letter, packing one labeled trunk, or packing a separate box for each room.

### pg_restore and psql import
**Meaning:** The two ways to load PostgreSQL dumps. Plain SQL dumps are run with psql, while custom, directory and tar archives need pg_restore, which can list contents, pick objects and, for custom and directory archives, load in parallel.
**Usage:** "pg_restore complains because that's a plain SQL file, feed it to psql."
**Related:** dump formats (plain SQL, custom, directory), logical backup, parallel dump and restore, version mismatch on restore
**Plain:** Two tools for loading a saved PostgreSQL database back in. Which one you need depends on how it was saved.
**Simple:** A text recipe you just read out step by step, but a sealed meal kit needs opening with its own tool.

### mysqldump single-transaction
**Meaning:** The --single-transaction option of mysqldump reads all InnoDB tables from one consistent snapshot, so the application can keep writing during the export. It doesn't protect non-transactional tables, and schema changes during the dump can break it.
**Usage:** "Add --single-transaction or the nightly dump will block the checkout."
**Related:** logical backup, InnoDB, isolation level, table lock
**Plain:** A setting that exports a MySQL database as it looked at one moment, while people keep using it.
**Simple:** A group photo freezes one instant. People can keep moving afterwards without blurring the picture you took.

### parallel dump and restore
**Meaning:** Using several workers to export or import different tables at the same time, which can shorten large jobs considerably. The gain is limited by disk, processor and connections, and one huge table may still dominate the run.
**Usage:** "Run the restore with eight jobs, single-threaded it won't finish before morning."
**Related:** dump formats (plain SQL, custom, directory), restore time, logical backup, bulk load
**Plain:** Several helpers copy different parts of the database at once, so the job finishes sooner.
**Simple:** Four friends unload a moving van faster than one, until the only thing left is a single piano.

### restore order (foreign keys during import)
**Meaning:** The sequence used when loading a dump so references don't fail. Dump tools typically create tables, load the data and only then add indexes and foreign keys, which also loads faster than checking and indexing row by row.
**Usage:** "The import fails on foreign keys because you loaded order items before orders."
**Related:** foreign key, index, bulk load, pg_restore and psql import
**Plain:** Data has to be put back in a sensible order, with the rules that connect it switched on afterwards.
**Simple:** Build all the shelves and fill them first, then label which book refers to which.

### globals and roles missing from dump
**Meaning:** A PostgreSQL dump of one database doesn't contain cluster-wide objects such as roles and tablespaces, so a restore on a fresh server can fail on missing owners or grants. They are exported separately with pg_dumpall --globals-only.
**Usage:** "The restore is full of role does not exist errors, we never dumped the globals."
**Related:** role does not exist, logical backup, restore to a different server, permissions
**Plain:** Exporting one database leaves out the user accounts, because they belong to the whole server. They need their own copy.
**Simple:** You moved your desk drawers to the new office, but the staff ID badges were managed by the building.

### version mismatch on restore
**Meaning:** A restore failure caused by incompatible versions, such as an older pg_restore that can't read a newer archive or a dump using features the target server lacks. Using the dump tool of the target version and upgrading forward avoids most problems.
**Usage:** "Unsupported version in file header, your local pg_restore is older than the server's pg_dump."
**Related:** pg_restore and psql import, major version upgrade, logical backup, restore test
**Plain:** The tool or database you are restoring with is too old to understand the saved file.
**Simple:** An old music player can't open a file saved in a newer format, although the songs are all in there.

### RMAN
**Meaning:** Recovery Manager, Oracle Database's built-in tool for backing up, restoring and recovering databases. It handles full and incremental backups, archived redo logs, block corruption checks and a catalog of which backups exist.
**Usage:** "RMAN restored the datafile and rolled it forward with the archived logs."
**Related:** physical backup, incremental backup, redo log, point-in-time recovery
**Plain:** Oracle's own program for making safety copies of its database and bringing it back after a problem.
**Simple:** A librarian for backups who knows which copy is on which shelf and which ones you need to rebuild yesterday.

### SQL Server recovery model (full, simple)
**Meaning:** A per-database setting in SQL Server that controls log handling. Full keeps log records until they are backed up and allows point-in-time restore. Simple reuses log space automatically and only recovers to a backup. A bulk-logged model sits between.
**Usage:** "The log file keeps growing because it's in full recovery and nobody takes log backups."
**Related:** transaction log backup, point-in-time recovery, backup chain, differential backup
**Plain:** A choice between keeping a detailed change history for precise recovery or saving space and going back only to the last copy.
**Simple:** Keeping every receipt lets you retrace any moment. Keeping only monthly statements saves drawer space but loses the details.

### Barman
**Meaning:** Short for Backup and Recovery Manager, an open-source tool that manages physical backups of PostgreSQL servers from a central machine. It collects base backups and WAL files, applies retention rules and supports point-in-time recovery.
**Usage:** "Barman says WAL archiving stopped an hour ago, check the connection to the primary."
**Related:** write-ahead log (WAL), physical backup, point-in-time recovery, retention policy for backups
**Plain:** A program that looks after the safety copies of one or more PostgreSQL databases from one place.
**Simple:** A caretaker with a separate storeroom who collects copies from every office and throws out expired ones.

### SQLite backup (Online Backup API, VACUUM INTO)
**Meaning:** Safe ways to copy a SQLite database that may be in use. The Online Backup API copies pages into another database, and VACUUM INTO writes a compact new file. Plainly copying the file during writes, or without its WAL file, can give a broken copy.
**Usage:** "Don't cp the live database, use VACUUM INTO and upload the result."
**Related:** SQLite, write-ahead log (WAL), database disk image is malformed, continuous SQLite replication (Litestream)
**Plain:** Proper methods for copying a small database file while a program is still using it.
**Simple:** Photocopying a page while someone is writing on it gives half a sentence. These methods wait for a clean page.

### continuous SQLite replication (Litestream)
**Meaning:** Streaming a SQLite database's changes to another location, typically object storage, as they happen. Litestream does this as a separate process reading the write-ahead log, allowing restore to a recent state, but it is disaster recovery and not automatic failover.
**Usage:** "The app runs on one box with Litestream shipping the WAL to a bucket."
**Related:** SQLite, write-ahead log (WAL), object storage, recovery point objective (RPO)
**Plain:** A helper that keeps sending new changes of a small database to safe online storage, so little is lost if the machine dies.
**Simple:** Your phone uploading each new photo within moments, instead of backing up once a week.

### automated snapshots in managed databases
**Meaning:** Copies a database provider takes on a schedule and keeps for a limited retention window, often with logs for point-in-time recovery. They may disappear when the instance is deleted, so important data often gets separate, longer-lived copies too.
**Usage:** "Automated snapshots only go back seven days on this plan, take a manual one before the migration."
**Related:** snapshot, managed database (DBaaS), point-in-time recovery, retention policy for backups
**Plain:** The hosting company makes safety copies for you automatically, but only keeps them for a while.
**Simple:** A security camera that records by itself and overwrites footage after a week. Save anything you need longer.

### ransomware recovery
**Meaning:** Rebuilding a database after attackers encrypted or destroyed it, using backups they couldn't alter, such as immutable or offline copies. Teams restore into a clean environment, rotate credentials and check that the chosen copy predates the intrusion.
**Usage:** "The backup bucket has object lock, so ransomware recovery is possible even if an admin key leaks."
**Related:** immutable backup, off-site backup, restore test, disaster recovery
**Plain:** Getting your data back after criminals lock it up, from copies they had no way to change.
**Simple:** Burglars trashed the office, but copies in a time-locked vault stayed untouched, so you rebuild from those in a clean room.

### runbook (recovery runbook)
**Meaning:** A written, tested procedure for restoring a database after loss or damage, listing where backups are, which commands to run, who decides and how to verify the result. It should be usable by someone under pressure who didn't write it.
**Usage:** "Follow the recovery runbook step by step and note every place where it's out of date."
**Related:** restore test, disaster recovery, recovery time objective (RTO), point-in-time recovery
**Plain:** A step-by-step instruction sheet for getting the database back when something goes badly wrong.
**Simple:** The evacuation card on a plane: written calmly beforehand so nobody has to invent the steps in a panic.

### data corruption
**Meaning:** Stored data that is damaged or inconsistent, such as unreadable pages, indexes that disagree with their tables or records pointing to nothing. Causes include faulty hardware, software bugs and unsafe file copies, and it can go unnoticed into backups.
**Usage:** "The checksum errors point to corruption, stop writes and find the last good backup."
**Related:** checksum, amcheck (index corruption check), REPAIR and DBCC CHECKDB, restore test
**Plain:** Some of the saved information has become garbled or no longer fits together.
**Simple:** A water-damaged notebook: some pages are unreadable and the table of contents points to pages that make no sense.

### REPAIR and DBCC CHECKDB
**Meaning:** DBCC CHECKDB is SQL Server's command for checking the logical and physical integrity of a database. Its repair options, above all REPAIR_ALLOW_DATA_LOSS, can delete damaged data to restore consistency, so restoring from a good backup is preferred.
**Usage:** "Run CHECKDB first, and don't touch REPAIR_ALLOW_DATA_LOSS while we still have a clean backup."
**Related:** data corruption, checksum, SQL Server Management Studio (SSMS), restore test
**Plain:** A health check for a SQL Server database. Its repair mode may fix things by throwing damaged parts away.
**Simple:** A dentist checks every tooth. Pulling the bad one ends the problem, but the tooth is gone.

### amcheck (index corruption check)
**Meaning:** A PostgreSQL extension with functions that verify the internal consistency of B-tree indexes and, in newer versions, table data. It reports problems without repairing them, and a damaged index can usually be rebuilt with REINDEX.
**Usage:** "Run amcheck on the replica after the OS upgrade, collation changes can break index order."
**Related:** data corruption, B-tree, REINDEX, collation
**Plain:** A checking tool that tests whether a PostgreSQL database's lookup structures are still in order.
**Simple:** Flipping through a dictionary to confirm the words are still alphabetical. It tells you what's misplaced but doesn't rearrange anything.
