# Migration & Governance

Changing schemas safely while the system runs, and the retention, classification and lifecycle rules around the data itself.

---

### schema migration
**Meaning:** A versioned, ordered change to database structure (tables, columns, indexes, constraints) applied by tooling instead of by hand.
**Usage:** "Every schema migration is reviewed like code and run forwards only."
**Related:** expand/contract, DDL, migration version

### migration version (schema version)
**Meaning:** A monotonically increasing number stamped on the database recording which migrations have been applied.
**Usage:** "The migration version in the database says we are two behind the code."
**Related:** schema migration, expand/contract

### expand/contract (parallel change)
**Meaning:** A migration pattern that first adds the new shape alongside the old (expand), migrates readers and writers, then removes the old shape (contract).
**Usage:** "Use expand/contract so old and new code both run during the deploy."
**Related:** schema migration, backfill, dual write

### backward-compatible migration
**Meaning:** A migration whose schema keeps working with the previous application version, enabling rolling deploys.
**Usage:** "Keep the migration backward-compatible until every node runs the new code."
**Related:** expand/contract, rolling deploy

### dual write (dual-write migration)
**Meaning:** Writing new data to both old and new structures during a migration, then switching reads and retiring the old path.
**Usage:** "Dual write the column for a week, then backfill the history."
**Related:** expand/contract, backfill, shadow write

### backfill
**Meaning:** Filling a newly added column or table with values derived from existing data, usually in throttled batches.
**Usage:** "Backfill tenant_id in batches of a thousand between writes."
**Related:** dual write, expand/contract, chunking

### chunking (batched migration)
**Meaning:** Splitting large-table changes into small transactions by key range, limiting lock time and load.
**Usage:** "Chunking by id range kept the backfill inside its budget."
**Related:** backfill, lock contention, throttle

### online schema change (online DDL)
**Meaning:** Altering a table structure without blocking writes for the duration, by building the new shape in shadow and swapping.
**Usage:** "Online schema change tools rebuild the index without a maintenance window."
**Related:** gh-ost style cutover, shadow table, DDL

### shadow table (ghost table)
**Meaning:** A temporary copy of a table receiving the schema change and replayed writes, swapped in atomically at cutover.
**Usage:** "The shadow table caught up on the binlog, then cutover took a second."
**Related:** online schema change, dual write, cutover

### cutover (schema cutover)
**Meaning:** The brief moment a migration switches traffic from the old structure to the new one.
**Usage:** "Cutover is a rename and a view swap, under a second."
**Related:** shadow table, expand/contract

### rollback migration (down migration)
**Meaning:** The inverse script undoing a migration, usually possible only while the new shape has not accumulated irreplaceable data.
**Usage:** "Test the rollback migration in staging before anyone trusts it."
**Related:** schema migration, forward-only migration

### forward-only migration
**Meaning:** A discipline of never scripted-undoing applied changes, fixing problems with new migrations instead.
**Usage:** "Our forward-only migration rule means mistakes become fixup migrations."
**Related:** rollback migration, schema migration

### zero-downtime migration
**Meaning:** A migration completed without rejecting service, achieved with expand/contract, online DDL and batched backfills.
**Usage:** "Zero-downtime migration is the release requirement for the orders table."
**Related:** expand/contract, online schema change, backfill

### data retention (retention period)
**Meaning:** The rules for how long each class of data is kept before deletion or archival, driven by law, cost and usefulness.
**Usage:** "The data retention policy drops raw events after ninety days."
**Related:** archiving, TTL, data classification

### data retention policy
**Meaning:** The documented schedule stating per data class what is kept, where, for how long and by what mechanism.
**Usage:** "Enforce the data retention policy with partition drops, not delete jobs."
**Related:** data retention, partition pruning, legal hold

### archiving (cold archiving)
**Meaning:** Moving aged data out of hot storage into cheaper, slower storage while keeping it retrievable.
**Usage:** "Archiving last year's invoices to object storage cut the table by half."
**Related:** data retention, tiered storage, restore

### tiered storage (storage tiers)
**Meaning:** Splitting data across hot, warm and cold tiers by age and access frequency, trading latency against cost.
**Usage:** "Tiered storage puts last month on SSD and last year in object storage."
**Related:** archiving, hot data, cold data

### hot data / cold data
**Meaning:** Data in active use versus rarely touched data, the axis along which tiers and retention are decided.
**Usage:** "Cold data still needs a restore path for audits."
**Related:** tiered storage, archiving

### data classification (data sensitivity tier)
**Meaning:** Labelling data by sensitivity (public, internal, confidential, restricted) which then drives encryption, access and retention rules.
**Usage:** "Data classification put payment tokens in the restricted tier."
**Related:** PII, encryption, access control

### PII (personally identifiable information)
**Meaning:** Data identifying a real person, such as names, emails and government ids, carrying strict handling obligations.
**Usage:** "Classify every PII column before it enters a new table."
**Related:** data classification, anonymisation, retention

### anonymisation (de-identification)
**Meaning:** Transforming personal data so individuals can no longer be identified, by removal, masking or aggregation.
**Usage:** "Anonymisation makes the analytics export safe to share."
**Related:** PII, pseudonymisation, data retention

### pseudonymisation
**Meaning:** Replacing identifying fields with tokens while keeping a reversible mapping held separately and securely.
**Usage:** "Pseudonymisation lets support link accounts without storing raw emails in logs."
**Related:** anonymisation, PII, tokenisation

### tokenisation
**Meaning:** Substituting a sensitive value with a non-sensitive token, with the real value vaulted elsewhere.
**Usage:** "Tokenisation keeps card numbers out of the order database entirely."
**Related:** pseudonymisation, data classification, vault

### legal hold (litigation hold)
**Meaning:** A suspension of deletion for data relevant to litigation or investigation, overriding normal retention.
**Usage:** "A legal hold froze those partitions, retention jobs skip them."
**Related:** data retention policy, archiving

### right to erasure (right to be forgotten)
**Meaning:** The obligation, in regimes such as GDPR, to delete a person's personal data on request, including from backups over time.
**Usage:** "The right to erasure runs through the replicas, caches and archives."
**Related:** PII, data retention, anonymisation

### data lineage
**Meaning:** The recorded provenance of data: where it came from, which jobs transformed it and where it flowed next.
**Usage:** "Data lineage showed the bad report inherited the wrong source table."
**Related:** data classification, audit log, ETL

### audit log (audit trail)
**Meaning:** An append-only record of who changed what and when, used for compliance and incident reconstruction.
**Usage:** "The audit log is stored separately so app writes cannot rewrite it."
**Related:** data lineage, retention, access control

### archival format (open archival format)
**Meaning:** A durable, documented file format for long-term retention, chosen so data outlives the producing system.
**Usage:** "Archive in an open archival format, not the engine's native dump."
**Related:** archiving, logical backup, tiered storage

### schema registry (schema governance)
**Meaning:** A governed catalogue of schemas and versions, most used with event streams, that validates producers and consumers against compatibility rules.
**Usage:** "The schema registry rejected the incompatible event version."
**Related:** schema migration, compatibility check, data contract

### compatibility check (backward/forward compatibility)
**Meaning:** Verifying a schema change can be read by older consumers (backward) or newer ones by older readers (forward).
**Usage:** "Run the compatibility check in CI before the migration merges."
**Related:** schema registry, expand/contract

### data contract
**Meaning:** An explicit agreement between producers and consumers of a dataset: schema, semantics, quality and change process.
**Usage:** "The data contract says the amount column is in minor units, always."
**Related:** schema registry, data lineage

### partitioning for retention (drop partition retention)
**Meaning:** Using time partitions so retention is a metadata drop of whole partitions rather than row deletes.
**Usage:** "Partitioning for retention turned a month of deletes into one DROP PARTITION."
**Related:** range partitioning, data retention policy

### purge (hard delete, retention purge)
**Meaning:** Physically removing expired data, as opposed to marking it deleted, so storage and obligations actually end.
**Usage:** "The nightly purge removes tombstones past the grace period."
**Related:** tombstone, data retention, soft delete

### soft delete
**Meaning:** Marking a row deleted with a flag or timestamp instead of removing it, enabling undo and audit at the cost of filtered queries everywhere.
**Usage:** "Soft delete keeps the restore window open but every query needs the filter."
**Related:** purge, tombstone, deleted_at

### migration rehearsal (dry run)
**Meaning:** Running a migration end-to-end against a copy of production-shaped data before the real run.
**Usage:** "A migration rehearsal on the snapshot caught the lock we would have taken."
**Related:** restore drill, shadow table, cutover
