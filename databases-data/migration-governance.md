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
