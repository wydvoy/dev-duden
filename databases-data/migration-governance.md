# Migration & Governance

Changing schemas safely while the system runs, and the retention, classification and lifecycle rules around the data itself.

---

### schema migration
**Meaning:** A versioned, ordered change to database structure (tables, columns, indexes, constraints) applied by tooling instead of by hand.
**Usage:** "Every schema migration is reviewed like code and run forwards only."
**Related:** expand/contract, DDL, migration version
**Plain:** A schema migration is a numbered, ordered change to a database's layout, such as adding a table or column. A tool applies it, not a person typing changes by hand.
**Simple:** A house renovation follows numbered plans: step 3 adds a window, step 4 a door. The builders follow them in order.

### migration version (schema version)
**Meaning:** A monotonically increasing number stamped on the database recording which migrations have been applied.
**Usage:** "The migration version in the database says we are two behind the code."
**Related:** schema migration, expand/contract
**Plain:** A number stored in the database that goes up with each applied change to its layout, showing exactly which changes have been made so far.
**Simple:** A recipe card has a tick next to steps 1 to 5. Anyone glancing at it knows step 6 is next.

### expand/contract (parallel change)
**Meaning:** A migration pattern that first adds the new shape alongside the old (expand), migrates readers and writers, then removes the old shape (contract).
**Usage:** "Use expand/contract so old and new code both run during the deploy."
**Related:** schema migration, backfill, dual write
**Plain:** A way to change data layout safely: first add the new layout beside the old one, move all reading and writing to the new one, then remove the old one.
**Simple:** Moving house: you get the new keys while keeping the old flat, move furniture over, and only then hand back the old keys.

### backward-compatible migration
**Meaning:** A migration whose schema keeps working with the previous application version, enabling rolling deploys.
**Usage:** "Keep the migration backward-compatible until every node runs the new code."
**Related:** expand/contract, rolling deploy
**Plain:** A database layout change that still works with the previous version of the app. Old and new app versions can run side by side while the update rolls out.
**Simple:** A new phone charger that still fits old phones: the family can switch phones one by one without anyone losing power.

### dual write (dual-write migration)
**Meaning:** Writing new data to both old and new structures during a migration, then switching reads and retiring the old path.
**Usage:** "Dual write the column for a week, then backfill the history."
**Related:** expand/contract, backfill, shadow write
**Plain:** During a migration, the app saves each new piece of data to both the old and new storage. Later, reading switches to the new storage and the old one is retired.
**Simple:** Switching diaries, you write each day's entry in both the old and new one, then eventually only read and write the new one.

### backfill
**Meaning:** Filling a newly added column or table with values derived from existing data, usually in throttled batches.
**Usage:** "Backfill tenant_id in batches of a thousand between writes."
**Related:** dual write, expand/contract, chunking
**Plain:** After adding a new column or table, existing records are filled in with values worked out from data already there, usually a small batch at a time.
**Simple:** A class adds a "birthday month" column to its register, then fills in each existing student's month from their birth certificates.

### chunking (batched migration)
**Meaning:** Splitting large-table changes into small transactions by key range, limiting lock time and load.
**Usage:** "Chunking by id range kept the backfill inside its budget."
**Related:** backfill, lock contention, throttle
**Plain:** A big change to a large table is split into many small steps over ranges of rows, so each step locks only a little and the database stays responsive.
**Simple:** Instead of repainting the whole fence in one weekend, you paint ten boards each evening, so the garden stays usable.

### online schema change (online DDL)
**Meaning:** Altering a table structure without blocking writes for the duration, by building the new shape in shadow and swapping.
**Usage:** "Online schema change tools rebuild the index without a maintenance window."
**Related:** gh-ost style cutover, shadow table, DDL
**Plain:** Changing a table's layout while the app keeps writing to it. The new layout is built in a hidden copy and then swapped in.
**Simple:** A shop rebuilds its shelving in the back room while still selling from the old shelves, then swaps them overnight.

### shadow table (ghost table)
**Meaning:** A temporary copy of a table receiving the schema change and replayed writes, swapped in atomically at cutover.
**Usage:** "The shadow table caught up on the binlog, then cutover took a second."
**Related:** online schema change, dual write, cutover
**Plain:** A temporary hidden copy of a table gets the layout change and replays recent writes. When it has caught up, it replaces the original in one instant switch.
**Simple:** A stage crew builds the next scene behind the curtain while the play goes on, then spins the stage around in one move.

### cutover (schema cutover)
**Meaning:** The brief moment a migration switches traffic from the old structure to the new one.
**Usage:** "Cutover is a rename and a view swap, under a second."
**Related:** shadow table, expand/contract
**Plain:** The short moment when a migration switches all traffic from the old data layout to the new one.
**Simple:** Opening day of a new bridge: at one chosen minute, the barriers swing and all cars start using the new bridge.

### rollback migration (down migration)
**Meaning:** The inverse script undoing a migration, usually possible only while the new shape has not accumulated irreplaceable data.
**Usage:** "Test the rollback migration in staging before anyone trusts it."
**Related:** schema migration, forward-only migration
**Plain:** A script that reverses a migration. It usually only works if the new layout hasn't yet collected data that would be lost by undoing it.
**Simple:** Pulling down a new shelf is easy while it's empty. Once full of new books, taking it down means those books have nowhere to go.

### forward-only migration
**Meaning:** A discipline of never scripted-undoing applied changes, fixing problems with new migrations instead.
**Usage:** "Our forward-only migration rule means mistakes become fixup migrations."
**Related:** rollback migration, schema migration
**Plain:** A team rule: never undo a database change that has already run. Any mistake is fixed by writing another new change on top.
**Simple:** Writing in pen in a logbook: you never erase a mistake, you add a new line correcting it.

### zero-downtime migration
**Meaning:** A migration completed without rejecting service, achieved with expand/contract, online DDL and batched backfills.
**Usage:** "Zero-downtime migration is the release requirement for the orders table."
**Related:** expand/contract, online schema change, backfill
**Plain:** A database migration finished while the app keeps serving users the whole time, done by adding the new layout first, changing tables live and filling data in batches.
**Simple:** A café renovates its counter while staying open, serving coffee from a side table until the new counter is ready.

### data retention (retention period)
**Meaning:** The rules for how long each class of data is kept before deletion or archival, driven by law, cost and usefulness.
**Usage:** "The data retention policy drops raw events after ninety days."
**Related:** archiving, TTL, data classification
**Plain:** Rules saying how long each kind of data is kept before being deleted or archived, based on law, cost and how useful it still is.
**Simple:** A household keeps tax papers for years but throws out grocery receipts after a month.

### data retention policy
**Meaning:** The documented schedule stating per data class what is kept, where, for how long and by what mechanism.
**Usage:** "Enforce the data retention policy with partition drops, not delete jobs."
**Related:** data retention, partition pruning, legal hold
**Plain:** The written schedule that states, for each kind of data, what is kept, where, for how long and how it gets removed.
**Simple:** A school's filing guide says: report cards stay in the office for ten years, permission slips get shredded after the trip.

### archiving (cold archiving)
**Meaning:** Moving aged data out of hot storage into cheaper, slower storage while keeping it retrievable.
**Usage:** "Archiving last year's invoices to object storage cut the table by half."
**Related:** data retention, tiered storage, restore
**Plain:** Old data is moved out of fast, costly storage into cheaper, slower storage, where it can still be fetched if needed.
**Simple:** Last year's winter coats go into labelled boxes in the attic: out of the hallway, but still there when snow comes.

### tiered storage (storage tiers)
**Meaning:** Splitting data across hot, warm and cold tiers by age and access frequency, trading latency against cost.
**Usage:** "Tiered storage puts last month on SSD and last year in object storage."
**Related:** archiving, hot data, cold data
**Plain:** Data is split across fast, medium and slow storage depending on its age and how often it is used, trading speed for lower cost.
**Simple:** Today's clothes on the chair, this season's in the wardrobe, last winter's in a box in the attic.

### hot data / cold data
**Meaning:** Data in active use versus rarely touched data, the axis along which tiers and retention are decided.
**Usage:** "Cold data still needs a restore path for audits."
**Related:** tiered storage, archiving
**Plain:** Hot data is in active, frequent use; cold data is rarely touched. This split decides where data is stored and how long it is kept.
**Simple:** Your toothbrush stays by the sink every day; your passport sits in a drawer, used once a year.

### data classification (data sensitivity tier)
**Meaning:** Labelling data by sensitivity (public, internal, confidential, restricted) which then drives encryption, access and retention rules.
**Usage:** "Data classification put payment tokens in the restricted tier."
**Related:** PII, encryption, access control
**Plain:** Labelling data by how sensitive it is, such as public, internal, confidential or restricted. The label decides how it must be locked, who can see it and how long it stays.
**Simple:** Office folders get colour stickers: green anyone can read, red goes into the locked cabinet for managers only.

### PII (personally identifiable information)
**Meaning:** Data identifying a real person, such as names, emails and government ids, carrying strict handling obligations.
**Usage:** "Classify every PII column before it enters a new table."
**Related:** data classification, anonymisation, retention
**Plain:** Personally identifiable information (PII) is any data that points to a real person, such as a name, email or ID number. It must be handled under strict rules.
**Simple:** A lost wallet with an ID card, a home address and a phone number: everything inside says exactly who the owner is.

### anonymisation (de-identification)
**Meaning:** Transforming personal data so individuals can no longer be identified, by removal, masking or aggregation.
**Usage:** "Anonymisation makes the analytics export safe to share."
**Related:** PII, pseudonymisation, data retention
**Plain:** Personal data is changed, by removing, hiding or grouping details, so nobody can be identified from it anymore.
**Simple:** A teacher shares the class's test scores as "five got an A, eight got a B", with no names attached.

### pseudonymisation
**Meaning:** Replacing identifying fields with tokens while keeping a reversible mapping held separately and securely.
**Usage:** "Pseudonymisation lets support link accounts without storing raw emails in logs."
**Related:** anonymisation, PII, tokenisation
**Plain:** Identifying details are replaced with stand-in codes. A separate, securely kept list can turn the codes back into the real details when needed.
**Simple:** A raffle uses ticket numbers instead of names; only the organiser's locked notebook shows which number belongs to whom.

### tokenisation
**Meaning:** Substituting a sensitive value with a non-sensitive token, with the real value vaulted elsewhere.
**Usage:** "Tokenisation keeps card numbers out of the order database entirely."
**Related:** pseudonymisation, data classification, vault
**Plain:** A sensitive value, like a card number, is swapped for a harmless stand-in code. The real value is locked away in a separate, protected place.
**Simple:** A coat check gives you a numbered ticket; the ticket is worthless to a thief, and your coat stays in the guarded room.

### legal hold (litigation hold)
**Meaning:** A suspension of deletion for data relevant to litigation or investigation, overriding normal retention.
**Usage:** "A legal hold froze those partitions, retention jobs skip them."
**Related:** data retention policy, archiving
**Plain:** When data might matter for a lawsuit or investigation, its deletion is paused, overriding the normal rules about how long it is kept.
**Simple:** The recycling truck is told to skip one house's bins because the police need to look at the papers inside.

### right to erasure (right to be forgotten)
**Meaning:** The obligation, in regimes such as GDPR, to delete a person's personal data on request, including from backups over time.
**Usage:** "The right to erasure runs through the replicas, caches and archives."
**Related:** PII, data retention, anonymisation
**Plain:** Under laws such as GDPR, a person can ask for their personal data to be deleted, and the organisation must remove it, eventually even from backups.
**Simple:** You ask a gym to forget you, so they tear up your membership card, delete your photo and remove you from the mailing list.

### data lineage
**Meaning:** The recorded provenance of data: where it came from, which jobs transformed it and where it flowed next.
**Usage:** "Data lineage showed the bad report inherited the wrong source table."
**Related:** data classification, audit log, ETL
**Plain:** A record of where data came from, which processing steps changed it and where it went next.
**Simple:** A carton of eggs labelled with the farm, the packing station and the shop, so a bad egg can be traced back.

### audit log (audit trail)
**Meaning:** An append-only record of who changed what and when, used for compliance and incident reconstruction.
**Usage:** "The audit log is stored separately so app writes cannot rewrite it."
**Related:** data lineage, retention, access control
**Plain:** A record that can only be added to, never edited, listing who changed what and when. It is used to prove rules were followed and to piece together what happened.
**Simple:** A building's sign-in book: each visitor writes their name and time, and nobody tears pages out.

### archival format (open archival format)
**Meaning:** A durable, documented file format for long-term retention, chosen so data outlives the producing system.
**Usage:** "Archive in an open archival format, not the engine's native dump."
**Related:** archiving, logical backup, tiered storage
**Plain:** A well-documented file format chosen for keeping data for many years, so it can still be read after the software that made it is gone.
**Simple:** Saving family recipes as plain printed pages instead of in an old phone app nobody will be able to open later.

### schema registry (schema governance)
**Meaning:** A governed catalogue of schemas and versions, most used with event streams, that validates producers and consumers against compatibility rules.
**Usage:** "The schema registry rejected the incompatible event version."
**Related:** schema migration, compatibility check, data contract
**Plain:** A managed catalogue of data layouts and their versions. It checks that programs sending and receiving messages use layouts that still fit together.
**Simple:** A post office only accepts parcels in approved box sizes, so every delivery van and mailbox can still handle them.

### compatibility check (backward/forward compatibility)
**Meaning:** Verifying a schema change can be read by older consumers (backward) or newer ones by older readers (forward).
**Usage:** "Run the compatibility check in CI before the migration merges."
**Related:** schema registry, expand/contract
**Plain:** Checking whether a changed data layout still works with programs already running: older programs reading the new data, or newer programs reading the old data.
**Simple:** Before printing a new board-game rule book, you check that old game boxes still work with it, and new boxes with the old rules.

### data contract
**Meaning:** An explicit agreement between producers and consumers of a dataset: schema, semantics, quality and change process.
**Usage:** "The data contract says the amount column is in minor units, always."
**Related:** schema registry, data lineage
**Plain:** A clear agreement between whoever produces a dataset and whoever uses it, covering its layout, the meaning of each field, quality and how changes will be announced.
**Simple:** A bakery and café agree: croissants arrive by seven, always butter, always a dozen per box, and recipe changes get a week's notice.

### partitioning for retention (drop partition retention)
**Meaning:** Using time partitions so retention is a metadata drop of whole partitions rather than row deletes.
**Usage:** "Partitioning for retention turned a month of deletes into one DROP PARTITION."
**Related:** range partitioning, data retention policy
**Plain:** Data is stored in separate chunks by time period, such as one per month. Deleting old data then means dropping a whole chunk at once instead of removing rows one by one.
**Simple:** Keeping receipts in one envelope per month: to clear out January, you bin the whole envelope rather than sorting single slips.

### purge (hard delete, retention purge)
**Meaning:** Physically removing expired data, as opposed to marking it deleted, so storage and obligations actually end.
**Usage:** "The nightly purge removes tombstones past the grace period."
**Related:** tombstone, data retention, soft delete
**Plain:** Expired data is actually erased from storage, not just marked as deleted, so the space is freed and the duty to keep it ends.
**Simple:** Emptying the recycle bin on your computer, so the old files are truly gone instead of just moved aside.

### soft delete
**Meaning:** Marking a row deleted with a flag or timestamp instead of removing it, enabling undo and audit at the cost of filtered queries everywhere.
**Usage:** "Soft delete keeps the restore window open but every query needs the filter."
**Related:** purge, tombstone, deleted_at
**Plain:** A row is marked as deleted with a flag or timestamp instead of being removed. It can be restored and checked later, but every search must remember to skip flagged rows.
**Simple:** Moving an email to the trash folder: it vanishes from your inbox, yet you can still pull it back out.

### migration rehearsal (dry run)
**Meaning:** Running a migration end-to-end against a copy of production-shaped data before the real run.
**Usage:** "A migration rehearsal on the snapshot caught the lock we would have taken."
**Related:** restore drill, shadow table, cutover
**Plain:** The whole migration is run from start to finish on a copy of data shaped like the real thing, to catch problems before the real run.
**Simple:** A wedding rehearsal: everyone walks through the full ceremony the day before, so surprises turn up while nothing is at stake.

### schema migration tool (Flyway, Liquibase, Alembic)
**Meaning:** A tool that applies versioned database schema changes in order and records which versions have run in a history table, so every environment can be brought to the same schema reproducibly. Examples include Flyway, Liquibase, Alembic and framework-built-in migrators.
**Usage:** "Don't alter the table by hand in prod; add a Flyway migration so staging gets it too."
**Related:** backward-compatible migration, schema, expand-contract migration
**Plain:** A tool that applies changes to a database's structure step by step, in a fixed order, and remembers which steps are already done.
**Simple:** Like numbered renovation instructions: each house gets the same steps in order, and a checklist shows which are finished.

### Avro (Apache Avro)
**Meaning:** A compact binary serialization format where data is written with a JSON-defined schema, and readers resolve differences between writer and reader schemas. It is common in Kafka pipelines with a schema registry.
**Usage:** "Add the field with a default so the Avro schema stays backward compatible for old consumers."
**Related:** Schema registry, Schema evolution, protobuf (Protocol Buffers)
**Plain:** A compact way to save and send records along with a description of their fields, so systems can read data even as the format changes.
**Simple:** Every shipping box carries a packing list, so the receiver knows what's inside even if box layouts change.

### column-level encryption
**Meaning:** Encrypting specific sensitive columns, such as national ID or card numbers, separately from the rest of the row, often in the application with keys held outside the database. Even database admins and backups see only ciphertext.
**Usage:** "Encrypt the SSN column at the app layer so a leaked backup shows only ciphertext."
**Related:** Encryption at rest, Column-level security (column masking), Envelope encryption
**Plain:** Scrambling just the most sensitive fields in a database table, so they stay unreadable even to people who can see the rest.
**Simple:** Locking only the drawer with passports while the rest of the filing cabinet stays open.

### data migration (system-to-system migration)
**Meaning:** Moving data from one storage system, schema or platform to another, including extraction, transformation, validation and cutover, often with a period of dual writes or backfill. Done badly, it causes data loss and long outages.
**Usage:** "Run the data migration in batches with row-count checks, then switch reads to the new store."
**Related:** Backfill, Dual writes, ETL (extract, transform, load)
**Plain:** Moving data from an old system to a new one and checking that nothing got lost or changed on the way.
**Simple:** Moving house: packing, labeling, unpacking and checking nothing broke or went missing.

### database refactoring
**Meaning:** Making small, behavior-preserving changes to a live database schema, such as renaming a column or splitting a table, in steps with transition periods so applications keep working throughout.
**Usage:** "Do it as a database refactoring: add the new column, dual-write, backfill, then drop the old one."
**Related:** expand/contract (parallel change), online schema change (online DDL), Schema migration
**Plain:** Improving a database's structure in small, safe steps while apps keep using it.
**Simple:** Renovating a shop one aisle at a time so customers can still shop during the work.

### gh-ost / pt-online-schema-change
**Meaning:** Tools for changing large MySQL tables without long locks by copying rows into a shadow table with the new schema, keeping it in sync via binlog (gh-ost) or triggers (pt-osc), then swapping tables.
**Usage:** "ALTER on that table locks for an hour, so run it through gh-ost with throttling on replica lag."
**Related:** online schema change (online DDL), Schema migration, Replication lag
**Plain:** Tools that change the structure of a big MySQL table by building an updated copy in the background, then switching over, so the app stays online.
**Simple:** Building a new bridge beside the old one, then switching traffic over in seconds.

### concurrent index build (CREATE INDEX CONCURRENTLY)
**Meaning:** Building an index without blocking writes to the table, as in PostgreSQL's CREATE INDEX CONCURRENTLY, at the cost of a slower build that cannot run inside a transaction and may leave an invalid index if it fails.
**Usage:** "Use CREATE INDEX CONCURRENTLY in the migration, or every insert to orders blocks until it finishes."
**Related:** Index, online schema change (online DDL), Lock contention
**Plain:** Adding a speed-up index to a busy database table without stopping people from writing to it while it is built.
**Simple:** Painting lane markings while traffic still flows, one lane at a time, instead of closing the road.

### OLAP cube (data cube)
**Meaning:** A multidimensional structure that pre-aggregates measures, such as revenue, across dimensions like time, product and region, enabling fast slice, dice, drill-down and roll-up queries for analytics.
**Usage:** "The finance report reads from the OLAP cube, so new columns need a cube rebuild."
**Related:** Dimension table (dim table), Data modeling (dimensional modeling), Data warehouse
**Plain:** A pre-calculated summary of business numbers arranged by categories like month, product and region, so reports load instantly.
**Simple:** A spreadsheet that already totals sales by every month, store and product, so any combination is instant.

### ORM migrations (migration files)
**Meaning:** Versioned schema change scripts generated or managed by an ORM or framework, such as Django makemigrations or Rails migrations, applied in order and tracked in a table so each environment's schema matches the code.
**Usage:** "Run makemigrations and commit the file; the deploy applies pending ORM migrations before the app starts."
**Related:** Schema migration, ORM (object-relational mapping), Schema diff
**Plain:** Small change files that a coding framework creates for each database change, so every copy of the database gets updated the same way, in order.
**Simple:** Numbered renovation instructions so every branch office gets the same changes, in the same order.

### schema diff
**Meaning:** Comparing two database schemas, such as the desired one and the live database, to list differences and often generate the migration SQL that turns one into the other. Used in declarative migration tools and drift checks.
**Usage:** "The schema diff shows an extra index in prod that is not in any migration."
**Related:** Schema drift (source drift), Schema migration, ORM migrations
**Plain:** Comparing the structure of two databases to see what is different and what needs changing.
**Simple:** Laying two floor plans on top of each other to spot the walls that were moved.

### seed data (database seeding)
**Meaning:** Initial or sample data loaded into a database by a script, such as reference tables, an admin account or realistic test records, so a fresh environment is usable and tests are repeatable.
**Usage:** "Run the seed script after migrating so the local app has demo users and products."
**Related:** test fixture, ORM migrations, Staging environment
**Plain:** Starter data loaded into a new database so it is ready to use or test right away.
**Simple:** A new board game comes with the pieces already set up for the first game.

### NOT VALID constraint (VALIDATE CONSTRAINT)
**Meaning:** A PostgreSQL technique for large tables: the constraint is first added without checking existing rows, which needs only a short lock, and then checked with VALIDATE CONSTRAINT while the table stays in use.
**Usage:** "Add the foreign key as NOT VALID in this release and validate it tonight."
**Related:** online schema change, check constraint, foreign key, metadata lock
**Plain:** New entries follow the rule at once, old ones are checked later in peace.
**Simple:** A club checks new members at the door today and goes through the old files next week.

### pg_cron and pg_partman (in-database maintenance)
**Meaning:** Two PostgreSQL extensions. pg_cron runs scheduled SQL inside the database, and pg_partman creates and drops partitions automatically. Together they often handle retention, but failed jobs need monitoring or nobody notices.
**Usage:** "The insert failed because pg_partman had stopped creating new partitions."
**Related:** partitioning for retention, database extension, range partitioning
**Plain:** Helpers that carry out regular tidying jobs inside the database.
**Simple:** A robot vacuum on a timer: great, until it is stuck under the sofa unnoticed.

### maintenance window (planned downtime)
**Meaning:** An agreed period, usually at low traffic, reserved for database work that may interrupt service or slow it down, such as major upgrades or blocking schema changes. It is announced in advance and comes with a rollback plan.
**Usage:** "The major version upgrade goes into Sunday's maintenance window, writes will be off for a short while."
**Related:** read-only mode, cutover, rollback plan, zero-downtime migration
**Plain:** A time set aside and announced beforehand when the database may be unavailable for repairs or upgrades.
**Simple:** A road is resurfaced at night, with signs put up days earlier.

### breaking schema change
**Meaning:** A change to database structure that makes existing code fail or misbehave, such as dropping a column still being read, renaming a table or tightening a constraint. It is usually split into backward compatible steps deployed one after another.
**Usage:** "Renaming that column is a breaking schema change while the old app version is still running."
**Related:** expand and contract, backward compatibility, migration, zero-downtime migration
**Plain:** A change to how data is organized that stops programs from working because they still expect the old layout.
**Simple:** Someone relabels all the kitchen jars overnight, and the morning cook puts salt in the coffee or finds nothing at all.

### adding a column with a default
**Meaning:** Adding a field that existing rows should fill with a preset value. Current PostgreSQL and MySQL can often do it by changing only metadata, but older versions, or volatile defaults such as a random value, rewrite the whole table and can block it.
**Usage:** "Adding a column with a default is instant on our version, unless the default is a function like gen_random_uuid()."
**Related:** ALTER TABLE, table rewrite, table lock, instant DDL
**Plain:** Adding a new field that starts out with a standard value. Depending on the database, this takes a moment or a long time.
**Simple:** Saying all old forms count as ticked No takes one sentence. Writing a unique number on each form means handling every sheet.

### renaming a column safely
**Meaning:** Changing a column's name without breaking running code: add the new column, write to both, copy old values over, move reads to the new one, then remove the old one. A direct rename is quick but instantly breaks code using the old name.
**Usage:** "Don't rename it in one go, add full_name, backfill it and drop name two releases later."
**Related:** expand and contract, backfill, dual write, breaking schema change
**Plain:** The new name is introduced alongside the old one, and the old one is removed only when nothing uses it anymore.
**Simple:** A shop that moves keeps the old address forwarding mail until every customer knows the new one.

### dropping a column safely
**Meaning:** Removing a column only after no code reads or writes it: deploy code that ignores it, confirm nothing else such as reports or views depends on it, then drop it in a later migration. The stored values are gone for good without a backup.
**Usage:** "The ORM still selects every mapped field, so remove it from the model before dropping the column."
**Related:** breaking schema change, backward compatibility, backup, view
**Plain:** First make sure no program uses a field anymore, and only then delete it.
**Simple:** Before tearing out an old light switch, you check for a few weeks that nothing is still wired to it.

### changing a column type
**Meaning:** Altering what kind of value a column holds, such as INT to BIGINT. Many such changes rewrite the table and its indexes while blocking access, so large tables often need a new column, a backfill and a switch instead.
**Usage:** "Changing a column type on the events table would lock it for ages, let's do it with a second column."
**Related:** ALTER TABLE, table rewrite, backfill, table lock
**Plain:** Changing what sort of data a field stores can force the database to redo every row, which takes time on big tables.
**Simple:** Switching a whole card file to bigger cards means copying every card, and nobody can use the box meanwhile.

### adding NOT NULL to a large table
**Meaning:** Requiring a value in an existing column means every row must be checked, which can hold a strong lock. In PostgreSQL you can first add a CHECK constraint as NOT VALID, validate it separately, then set NOT NULL without another full scan.
**Usage:** "Backfill the nulls first, then validate the check constraint before adding NOT NULL to a large table."
**Related:** NOT VALID constraint, backfill, table lock, CHECK constraint
**Plain:** Making a field required on a huge table needs care, because checking all old rows at once can block everyone.
**Simple:** Rather than closing the shop to inspect every label, first require labels on new goods, then check the old shelves while open.

### instant DDL (ALGORITHM=INSTANT)
**Meaning:** A MySQL way of altering a table by updating only its metadata, without copying or rebuilding the rows. Writing ALGORITHM=INSTANT makes the statement fail if the change can't be done that way. Only certain changes, such as many column additions, qualify.
**Usage:** "Specify ALGORITHM=INSTANT, so it errors out instead of quietly rebuilding a huge table."
**Related:** online DDL, ALTER TABLE, metadata lock, table rewrite
**Plain:** DDL means commands that change table structure. Instant ones only update the table's description, so size hardly matters.
**Simple:** Adding a heading to a form's instructions takes seconds, no matter how many filled forms are already in the drawer.

### migration lock (migration already running)
**Meaning:** A marker or database lock that migration tools take so only one process changes the schema at a time, for example when several app instances deploy together. A crashed run can leave a table-based lock behind that must be cleared after checking.
**Usage:** "Deploy is stuck on migration already running, check nothing is really running before you clear the lock."
**Related:** migration, advisory lock, failed migration, migration in CI/CD
**Plain:** A sign that says someone is already changing the database structure, so others must wait.
**Simple:** A fitting room curtain that is drawn. If the person left and forgot to open it, check before walking in.

### failed migration (dirty migration state)
**Meaning:** A schema change that stopped partway, leaving the database partly altered or the tool's history marked as dirty. It must be inspected, repaired or completed by hand and then recorded correctly before further migrations can run.
**Usage:** "The tool says the state is dirty, see which statements actually ran before forcing the version."
**Related:** transactional DDL, rollback, migration history table, migration lock
**Plain:** A database change broke off in the middle, and someone has to tidy up before anything else can be changed.
**Simple:** A half-painted room with the job marked unfinished: look at which walls are done before anyone continues.

### migration drift (schema drift)
**Meaning:** A difference between the real database schema and what the recorded migrations say it should be, often caused by manual fixes in production. It makes later migrations fail or behave differently between environments, and schema comparison tools can detect it.
**Usage:** "Someone added an index by hand in production, that's why the migration says it already exists."
**Related:** migration, declarative schema, database as code, checksum mismatch in migrations
**Plain:** The actual database no longer matches the written history of its changes.
**Simple:** The floor plan shows one door, but someone later cut a second one and never updated the drawing.

### checksum mismatch in migrations
**Meaning:** An error raised when a migration file that was already applied now differs from the version recorded in the history table. Tools compare checksums to catch this. The usual fix is to restore the file and put the change in a new migration.
**Usage:** "You edited V3 after it ran on staging, now we get a checksum mismatch. Make it a new file."
**Related:** migration, migration history table, migration drift, version control
**Plain:** The tool noticed that an old change script was altered after it had already been used.
**Simple:** A signed receipt that someone later scribbled on no longer matches the copy in the drawer.

### squashing migrations (baseline migration)
**Meaning:** Replacing a long chain of migration files with one file that creates the current schema, so new databases set up faster. Existing databases are marked as already at that point instead of running it again.
**Usage:** "Let's squash the old migrations into a baseline, setting up a test database takes forever."
**Related:** migration, schema.sql, migration history table, database seeding
**Plain:** Many small historic change scripts are combined into one that builds the present layout directly.
**Simple:** Instead of following years of renovation notes step by step, a new builder gets one drawing of the house as it stands.

### idempotent migration (IF NOT EXISTS)
**Meaning:** A migration written so that running it again causes no error and no extra change, for example by using CREATE TABLE IF NOT EXISTS. Such a guard only checks that the object exists, not that it has the intended definition.
**Usage:** "Make it idempotent, because the script may be rerun after a timeout."
**Related:** migration, upsert, failed migration, migration drift
**Plain:** A change script that is harmless to run twice.
**Simple:** Pressing an elevator call button again doesn't call a second elevator.

### migration in CI/CD
**Meaning:** Running schema changes as an automated part of the delivery pipeline: testing them against a fresh or copied database, then applying them before or after the new code ships. CI/CD means continuous integration and continuous delivery.
**Usage:** "The pipeline runs the migration as its own step, and the deploy stops if it fails."
**Related:** deployment pipeline, migration lock, staging environment, backward compatibility
**Plain:** Database changes are tested and applied automatically when a new version of the program is released.
**Simple:** An assembly line that reshapes the shelf before placing the new box on it, and halts if the shelf work fails.

### declarative schema (Atlas, desired state)
**Meaning:** Managing structure by writing what the schema should look like and letting a tool such as Atlas compare it with the current database and plan the changes. Generated plans still need review, because a rename can look like a drop plus an add.
**Usage:** "Edit the schema file and let Atlas diff it, but read the plan before applying."
**Related:** migration, database as code, migration drift, schema.sql
**Plain:** You describe the layout you want, and a tool works out the steps to get there.
**Simple:** Give a navigation app the destination and it plots the turns, though you still glance at the route first.

### schema.sql (schema dump file)
**Meaning:** A file holding the SQL that creates the whole current structure: tables, indexes, constraints and often views or functions, usually without data. It is used to set up new databases and to review what the structure looks like today.
**Usage:** "Commit the updated schema.sql with your migration so reviewers can see the final table definition."
**Related:** schema dump, pg_dump, migration, squashing migrations
**Plain:** One text file that describes how the database is laid out right now.
**Simple:** A current blueprint of a house: enough to build the same rooms again, without the furniture.

### data migration vs schema migration
**Meaning:** A schema migration changes structure, such as adding a column. A data migration changes or moves stored values, such as splitting a name field for every row. Large data migrations are often run separately in batches to avoid long locks.
**Usage:** "Ship the new column in the schema migration and do the data migration as a background job."
**Related:** backfill, migration, batch processing, expand and contract
**Plain:** One kind of change rearranges the containers, the other changes what's inside them.
**Simple:** Buying a new shelf is the structure change. Moving every book onto it is the data change, and it takes far longer.

### lift and shift
**Meaning:** Moving a database to new infrastructure, often the cloud, with as few changes as possible to its product, schema and queries. It is the quicker route, but keeps existing design problems and may not use managed features.
**Usage:** "For now it's lift and shift onto a cloud server, we'll look at a managed service next year."
**Related:** homogeneous vs heterogeneous migration, replatforming, cutover, managed database
**Plain:** Moving the database as it is to a new home, without redesigning it.
**Simple:** Moving house by boxing everything up and setting it out the same way, clutter included.

### homogeneous vs heterogeneous migration
**Meaning:** A homogeneous migration moves data between the same database product, so native tools and replication usually work. A heterogeneous one changes products, such as Oracle to PostgreSQL, and needs schema, type and query conversion plus more testing.
**Usage:** "This is heterogeneous, so budget time for rewriting the stored procedures."
**Related:** schema conversion, logical replication, AWS DMS, lift and shift
**Plain:** Moving to the same kind of database is fairly direct. Moving to a different kind means translating things along the way.
**Simple:** Moving a recipe book to a new shelf is easy. Moving it into another language means rewriting and tasting again.

### AWS DMS (Database Migration Service)
**Meaning:** An Amazon Web Services service that copies data from a source database to a target and can keep applying changes until cutover. It supports same-product and cross-product moves, but does not carry over every schema object by default.
**Usage:** "DMS has finished the full load and is now replicating changes, check the indexes and sequences before cutover."
**Related:** change data capture, cutover, homogeneous vs heterogeneous migration, row count comparison
**Plain:** A cloud service that moves a database's contents elsewhere while the old one can stay in use.
**Simple:** Movers carry over the furniture while you still live there, then keep bringing whatever you buy until moving day.

### pgloader
**Meaning:** An open-source tool that loads data into PostgreSQL from files such as CSV and from other databases such as MySQL or SQLite. It can create tables, convert types and set aside rejected rows while the load continues.
**Usage:** "Run pgloader against the old MySQL database and check the reject files afterwards."
**Related:** COPY, CSV import, homogeneous vs heterogeneous migration, staging table
**Plain:** A program that moves data from other places into a PostgreSQL database and translates it on the way.
**Simple:** A translator who rewrites a pile of forms into a new format and puts the unreadable ones in a separate tray.

### shadow reads (dark reads)
**Meaning:** Sending real read requests to both the old and the new database during a migration, returning only the old answer to users and logging differences. It tests correctness and load on the new system before switching over.
**Usage:** "Turn on shadow reads for a week and look at the mismatches before we flip over."
**Related:** dual write, cutover, row count comparison, load testing
**Plain:** The new database quietly answers the same questions as the old one, and the answers are compared without users noticing.
**Simple:** A trainee does each calculation alongside the experienced clerk, but only the clerk's result goes to the customer.

### test fixture
**Meaning:** A small, known set of rows loaded into a database before tests, so each test starts from predictable data. Fixtures are often kept in files next to the test code and must be updated when the schema changes.
**Usage:** "The test fails because the fixture has no user with an expired subscription."
**Related:** database seeding, factory vs fixture, test database isolation, Testcontainers
**Plain:** Prepared sample data that tests can rely on being there.
**Simple:** A chess puzzle starts with the pieces set in exact positions, so everyone solves the same problem.

### staging environment
**Meaning:** A setup resembling production, with its own database of similar version, settings and data size, used to rehearse migrations and releases. Timings and query plans are only trustworthy if the data volume is close to the real one.
**Usage:** "The migration took two seconds on staging, but staging has a tiny orders table."
**Related:** production data in test environments, data anonymizer, load testing, migration in CI/CD
**Plain:** A practice copy of the live system where changes are tried out first.
**Simple:** A dress rehearsal on a stage like the real one shows problems before the audience arrives.

### production data in test environments
**Meaning:** Copying live database contents to development or testing gives realistic volume and odd cases, but spreads personal and secret data to less protected places. Values should be masked or removed first, and access and retention limited.
**Usage:** "Don't restore the raw production data into the test environment, run it through anonymization first."
**Related:** data anonymizer, data masking, synthetic data, staging environment
**Plain:** Using real customer data for testing is realistic but risky, so private details have to be taken out first.
**Simple:** A training class can practice on real patient files only after the names and addresses are blacked out.

### data anonymizer for dumps (Greenmask, anonymization script)
**Meaning:** A tool or script, such as Greenmask, that replaces or removes personal values while a database is exported or restored, so developers get a safer copy. It should keep keys consistent between tables, and new sensitive columns must be added to its rules.
**Usage:** "Add the new phone column to the anonymizer config, or it ends up readable in every dev dump."
**Related:** logical backup, data masking, referential integrity, production data in test environments
**Plain:** A program that swaps private details for fake ones when copying a database for developers.
**Simple:** Photocopying a guest list while a stamp replaces every real name with a made-up one, the same one each time.

### factory vs fixture
**Meaning:** A factory is code that creates test records on demand, filling defaults and letting a test override what matters. A fixture is a fixed set of data, often in files. Factories keep tests explicit, while fixtures load quickly and stay identical.
**Usage:** "Use a factory here, the test only cares that the order is unpaid."
**Related:** test fixture, database seeding, test database isolation, synthetic data
**Plain:** One approach builds fresh test data whenever asked, the other uses the same prepared data every time.
**Simple:** A sandwich made to order with your changes, compared with a ready-made tray that is always the same.

### Testcontainers
**Meaning:** A library that starts throwaway databases and other services in containers from test code and removes them afterwards. Tests run against the real database engine instead of an in-memory substitute, at the price of needing a container runtime and some startup time.
**Usage:** "We switched from SQLite to Testcontainers so the tests hit the same PostgreSQL version as production."
**Related:** test database isolation, test fixture, integration test, Docker
**Plain:** A helper that starts a temporary real database just for testing and throws it away afterwards.
**Simple:** A pop-up practice kitchen with real ovens that is set up for the class and cleared out when it ends.

### test database isolation (rollback after test)
**Meaning:** Keeping tests from seeing each other's data, often by running each one in a transaction that is rolled back at the end. Code that commits on its own or uses another connection needs a different method, such as truncating tables or separate databases.
**Usage:** "The tests pass alone and fail together, something commits and escapes the rollback after test."
**Related:** transaction, ROLLBACK, test fixture, Testcontainers
**Plain:** Every test cleans up after itself, so one test can't confuse the next.
**Simple:** Writing on a whiteboard in marker that gets wiped after each round, so every player starts with a blank board.

### database as code
**Meaning:** Keeping schema, migrations, roles, permissions and database settings as files in version control, reviewed and applied by automated pipelines. Changes become traceable and repeatable, and manual edits on a server show up as drift.
**Usage:** "That grant isn't in the repo, with database as code it has to go through a pull request."
**Related:** migration, declarative schema, migration drift, infrastructure as code
**Plain:** The database's setup is written in files, so changes are reviewed and recorded like program code.
**Simple:** A written recipe that is updated and signed off, instead of cooks changing things from memory.

### slowly changing dimension (SCD)
**Meaning:** A technique for descriptive records that change now and then, such as a customer's region. Type 1 overwrites the old value. Type 2 adds a new row with validity dates, so past facts still join to the description that applied then.
**Usage:** "Use type 2 on the customer table, last year's sales must stay in the old region."
**Related:** dimension table, fact table, data warehouse, temporal table
**Plain:** A way to decide whether to replace old details or keep their history when something about a person or product changes.
**Simple:** Either erase the old address in your notebook, or cross it out, add the new one and note the date.

### ETL
**Meaning:** Extract, transform, load: pulling data from operational databases and other sources, cleaning and reshaping it, then loading it into a reporting store. Jobs must handle late, changed and repeated records without duplicating results.
**Usage:** "The nightly ETL copies yesterday's orders into the warehouse, so today's numbers aren't there yet."
**Related:** data warehouse, staging table, change data capture, ELT
**Plain:** A process that collects data from several places, tidies it and puts it where reports can use it.
**Simple:** Fruit is picked from several farms, washed and sorted, then stocked where shoppers can choose it.

### staging table
**Meaning:** A temporary or intermediate table where incoming data is loaded as it arrives, then checked, cleaned and merged into the real tables. Bad rows can be found without polluting production data, and the table is emptied afterwards.
**Usage:** "Load the file into a staging table first, then upsert only the valid rows."
**Related:** ETL, CSV import, upsert, data quality check
**Plain:** A waiting area where new data is inspected before it joins the real records.
**Simple:** Parcels land on a receiving bench to be checked before anything goes onto the shelves.

### data warehouse
**Meaning:** A database built for analysis that gathers history from many operational systems, usually with columnar storage and models such as star schemas. Running heavy reports there keeps them from slowing down the application's own database.
**Usage:** "Don't run that yearly revenue query on production, it belongs in the data warehouse."
**Related:** OLAP, ETL, star schema, columnar storage
**Plain:** A separate store that collects company data over time so people can run big reports on it.
**Simple:** The shop keeps its busy counter for sales and a back office with years of ledgers for studying trends.

### data modeling
**Meaning:** Deciding which things a database records, how they are identified and related, and which rules they must obey, based on real needs and queries. The result is tables, keys and constraints, or documents and partitions in a NoSQL store.
**Usage:** "Let's do some data modeling first: can one order ship to two addresses?"
**Related:** entity-relationship diagram, normalization, primary key, access pattern
**Plain:** Planning how information is organized before storing it.
**Simple:** Before filling a new wardrobe, you decide which drawer holds what and how things that belong together are found.

### data ownership (table owner)
**Meaning:** Naming the team or service responsible for a table's structure, quality and access, so changes have someone who approves them. It differs from the database's table owner role, which is a technical permission to alter or drop the object.
**Usage:** "Ask the billing team before touching invoices, they have data ownership of that table."
**Related:** service account, database as code, data quality check, role
**Plain:** Every set of data has someone clearly in charge of keeping it correct and deciding about changes.
**Simple:** Each shared garden bed has a named gardener, and you ask them before digging anything up.

### data quality check
**Meaning:** A query or rule run regularly or during a load to find missing, duplicated, out-of-range or inconsistent values. Failures raise an alert or stop a pipeline. Rules that must never be broken are better enforced as constraints.
**Usage:** "Add a data quality check for orders without a customer, we found three last week."
**Related:** data integrity, constraint, orphaned row, ETL
**Plain:** An automatic test that looks for wrong or missing information in the stored data.
**Simple:** A teacher skims the register for blank names, doubled entries and a pupil listed as 200 years old.

### JSON Schema
**Meaning:** A standard vocabulary for describing the shape of JSON data: required fields, types and allowed values. In databases it validates stored documents or JSON columns, for example through MongoDB's schema validation, which supports a subset of it.
**Usage:** "Add a JSON Schema validator on the collection so nobody inserts a price as text."
**Related:** schema validation, document database, JSON column, check constraint
**Plain:** A written description of what a piece of structured data must look like, used to reject entries that don't fit.
**Simple:** A form template that says the birth date box takes a date and the name box may not be empty.

### Protobuf
**Meaning:** Protocol Buffers, a compact binary format in which fields are defined in a schema file and identified by number. Stored in a database column it saves space, but the database usually can't query inside it, and field numbers must never be reused.
**Usage:** "The payload column is Protobuf, so you need the schema file to read it."
**Related:** serialization, BYTEA and VARBINARY, schema evolution, Avro
**Plain:** A space-saving way to pack structured data that is readable only with its matching description.
**Simple:** A form filled in with numbered boxes instead of labels is short, but you need the key to know what box 4 means.

### CSV import (bulk load file)
**Meaning:** Loading rows from a comma-separated text file with a bulk command such as COPY or LOAD DATA, far faster than single inserts. Trouble usually comes from encoding, delimiters, quoting, line endings, empty versus NULL and date formats.
**Usage:** "The CSV import broke on a name with a comma in it, the field wasn't quoted."
**Related:** COPY, LOAD DATA, staging table, character encoding
**Plain:** CSV means comma-separated values, a plain text table. Importing one fills the database in one go, if the file is tidy.
**Simple:** Pouring a sorted box of cards into a cabinet is quick, until one card has its lines run together.

### row count comparison (data validation)
**Meaning:** Checking after a copy or migration that source and target hold the same number of rows, table by table. It is a quick first test, but equal counts don't prove equal values, so checksums or sampled row comparisons follow.
**Usage:** "Row counts match, now compare checksums, because a truncated column wouldn't show up in the count."
**Related:** checksum, cutover, AWS DMS, shadow reads
**Plain:** Counting the records on both sides of a move to see that nothing was lost, then looking closer.
**Simple:** After moving, you count the boxes first. The right number doesn't prove nothing inside is broken.
