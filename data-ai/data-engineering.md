# Data Engineering

### ETL (extract, transform, load)
**Meaning:** A pipeline pattern that extracts data from sources, transforms it, then loads it into a target store. Transformations happen before landing, classic in warehouse-centric designs.
**Usage:** "The nightly ETL job reconciles billing records before they hit the warehouse."
**Related:** ELT, Data pipeline, Staging

### ELT (extract, load, transform)
**Meaning:** A pipeline pattern that loads raw data into the warehouse first and transforms it there with SQL. It fits cloud warehouses with cheap storage and powerful query engines.
**Usage:** "With ELT we land raw events as-is and model them in SQL downstream."
**Related:** ETL, dbt, Data warehouse

### Data pipeline
**Meaning:** An automated sequence of steps that moves and processes data from source to destination. Pipelines are defined, scheduled, monitored and retried like any production code.
**Usage:** "Add alerting to the data pipeline: silent failures poison every dashboard."
**Related:** ETL, Orchestration, Batch processing

### Batch processing
**Meaning:** Processing accumulated data in scheduled runs rather than one record at a time. It is efficient for large volumes and tolerant of latency.
**Usage:** "Batch processing is fine here; nobody needs the report in real time."
**Related:** Streaming, Micro-batch, Scheduled job

### Streaming (stream processing)
**Meaning:** Processing records continuously as they arrive, with results available seconds later. It suits events, fraud checks and live metrics.
**Usage:** "Streaming fraud checks run every event; the nightly batch is just reconciliation."
**Related:** Batch processing, Event streaming, Exactly-once

### Micro-batch
**Meaning:** Streaming processed in small time-sliced batches, a middle ground between batch and row-by-row streaming. Spark Structured Streaming is the classic example.
**Usage:** "Micro-batch every 10 seconds keeps latency sane and throughput high."
**Related:** Streaming, Batch processing, Delta Lake

### Event streaming (event log)
**Meaning:** An append-only sequence of immutable events, typically managed by a durable log like Kafka. Consumers read the log at their own pace with offsets.
**Usage:** "Publish order events to the stream and let billing consume at its own speed."
**Related:** Kafka, Event sourcing, Exactly-once

### Kafka (event streaming platform)
**Meaning:** A distributed log-based streaming platform where topics hold ordered, retained records. It decouples producers from consumers and anchors event-driven architectures.
**Usage:** "Every service publishes to Kafka; dashboards and billing subscribe independently."
**Related:** Event streaming, Topic, Partition (streaming)

### Topic (stream partition)
**Meaning:** A named, ordered log within a streaming system, split into partitions for parallelism. Ordering is guaranteed within a partition, not across a topic.
**Usage:** "Partition the topic by customer id so one customer's events stay ordered."
**Related:** Kafka, Partitioning, Consumer group

### Consumer group
**Meaning:** A set of consumers sharing the work of reading a topic, each partition handled by one member. It gives parallel consumption with per-partition ordering.
**Usage:** "Add consumers to the group until lag stops growing."
**Related:** Topic, Offset, Exactly-once

### Offset (stream offset)
**Meaning:** A consumer's position in a partition's log, marking the next record to read. Committing offsets is how progress survives restarts.
**Usage:** "The offset is stuck: the consumer keeps crashing on one poison record."
**Related:** Consumer group, Exactly-once, Checkpoint

### Exactly-once processing
**Meaning:** A guarantee that each record affects results exactly once despite failures and retries. It usually requires idempotent sinks and transactional commits.
**Usage:** "Exactly-once semantics matter because a double-counted payment is not a rounding error."
**Related:** Offset, Idempotency, At-least-once

### At-least-once delivery
**Meaning:** A delivery guarantee where records may be delivered more than once but never lost. Consumers must deduplicate to stay correct.
**Usage:** "We assume at-least-once and dedupe on the event id downstream."
**Related:** Exactly-once, Idempotency, Deduplication

### Data lake
**Meaning:** Central storage for raw data in files on cheap object storage, in whatever format it arrived. Flexibility is the point; structure is imposed on read.
**Usage:** "Land everything raw in the data lake and model on top of it."
**Related:** Data warehouse, Lakehouse, Object storage

### Data warehouse
**Meaning:** A query-optimized relational store built for analytics, with curated tables and schemas. It serves reporting and BI rather than transactional workloads.
**Usage:** "The data warehouse holds the modeled marts the analysts actually query."
**Related:** Data lake, Lakehouse, OLAP

### Lakehouse
**Meaning:** An architecture that brings warehouse-style transactions and schemas to lake storage via open table formats. It aims to end the lake-versus-warehouse split.
**Usage:** "Our lakehouse on Delta lets BI and ML read the same tables."
**Related:** Data lake, Data warehouse, Delta Lake

### Parquet
**Meaning:** A columnar file format optimized for analytics scans over object storage. It compresses well and skips unread columns and row groups.
**Usage:** "Store history as partitioned Parquet: queries read a tenth of the bytes."
**Related:** Columnar storage, Partitioning, Delta Lake

### Columnar storage
**Meaning:** Storing data column by column instead of row by row, so analytic queries touching few columns read little data. It is the layout behind Parquet and modern warehouses.
**Usage:** "Columnar storage is why a 2 TB scan takes seconds."
**Related:** Parquet, Row store, Compression

### Delta Lake
**Meaning:** An open table format adding ACID transactions, schema enforcement and time travel on top of Parquet in a lake. Built around a transaction log of commits.
**Usage:** "Delta Lake's time travel saved us after a bad backfill overwrote history."
**Related:** Iceberg, Parquet, Time travel

### Iceberg (Apache Iceberg)
**Meaning:** An open table format for huge analytic tables with hidden partitioning, schema evolution and snapshot isolation. It is the lakehouse standard alongside Delta.
**Usage:** "Iceberg's hidden partitioning means nobody hand-tunes partition columns anymore."
**Related:** Delta Lake, Hudi, Table format

### Hudi (Apache Hudi)
**Meaning:** An open table format focused on upserts and incremental ingestion into lakes. It suits CDC-style workloads where records change often.
**Usage:** "Hudi upserts keep the CDC table current without nightly rebuilds."
**Related:** Iceberg, Delta Lake, Change data capture

### Table format (open table format)
**Meaning:** A metadata layer over data files that adds transactions, versioning and schema evolution to lakes. Delta, Iceberg and Hudi are the three major ones.
**Usage:** "Pick a table format before the lake grows teeth: retrofitting is misery."
**Related:** Delta Lake, Iceberg, ACID

### Time travel (snapshot query)
**Meaning:** Querying a table as it existed at an earlier commit or timestamp. It enables debugging, reproducibility and point-in-time joins.
**Usage:** "Time travel to yesterday's snapshot to see what the bad job changed."
**Related:** Delta Lake, Iceberg, Versioning

### Partitioning (data partitioning, partition pruning)
**Meaning:** Splitting a table's files by a column value, such as date or region, so queries skip irrelevant files. Pruning is where the performance comes from.
**Usage:** "Partition by event date and every query prunes 99% of the files."
**Related:** Parquet, Hidden partitioning, Clustering

### Hidden partitioning
**Meaning:** Partitioning managed by the table format from a declared column, without exposing partition columns in queries. Iceberg popularized it.
**Usage:** "Hidden partitioning let us fix a bad layout without rewriting queries."
**Related:** Partitioning, Iceberg, Table format

### Clustering (sort order / Z-order)
**Meaning:** Physically co-locating related rows within files so scans touch fewer blocks. Z-ordering and liquid clustering adapt the layout as data changes.
**Usage:** "Cluster by customer id and the point lookups got 20x faster."
**Related:** Partitioning, Parquet, Liquid clustering

### Liquid clustering
**Meaning:** Automatic, evolving clustering in Delta Lake that rebalances data layout as queries and volumes change. It replaces manual partition key decisions.
**Usage:** "Liquid clustering fixed our hot partition without a table rewrite."
**Related:** Clustering, Partitioning, Delta Lake

### Schema evolution
**Meaning:** Changing a table's schema (adding, renaming or retyping columns) while old data remains readable. Table formats and warehouses handle it very differently.
**Usage:** "Schema evolution is where Iceberg earns its keep over raw Parquet."
**Related:** Iceberg, Delta Lake, Schema registry

### Schema registry
**Meaning:** A governed store of schemas with compatibility rules for producers and consumers. It prevents silent breakage when event shapes change.
**Usage:** "Register the new event version in the schema registry before deploying."
**Related:** Schema evolution, Backward compatibility, Kafka

### Backward compatibility (schema)
**Meaning:** The property that new consumers can read old data, or new data can be read by old consumers, depending on direction. Compatibility modes are enforced at registration.
**Usage:** "Adding an optional field is backward compatible; renaming the field is not."
**Related:** Schema registry, Schema evolution, Contract testing

### Data contract
**Meaning:** An explicit agreement between producers and consumers on schema, semantics, freshness and quality. It makes pipelines fail loudly instead of silently wrong.
**Usage:** "Put the output schema in a data contract so downstream can test against it."
**Related:** Schema registry, Data quality, Consumer-driven contract

### Data modeling (dimensional modeling)
**Meaning:** Structuring analytical data into shapes for querying, classically facts and dimensions in a star schema. It decides how analysts will actually use the data.
**Usage:** "Model it as a fact table with date and customer dimensions."
**Related:** Star schema, Fact table, Dimension table

### Star schema
**Meaning:** A dimensional model with a central fact table surrounded by dimension tables. It is the default warehouse shape for BI tools.
**Usage:** "The star schema keeps the BI queries short and the joins shallow."
**Related:** Fact table, Dimension table, Data modeling

### Fact table
**Meaning:** The table of measured events or transactions: one row per event, with numeric measures. It is the large, query-heavy center of a star schema.
**Usage:** "One row per order line in the fact table, nothing pre-aggregated."
**Related:** Dimension table, Star schema, Grain

### Dimension table (dim table)
**Meaning:** A table describing entities around facts, such as customers, products or dates. Dimensions carry the descriptive attributes analysts filter and group by.
**Usage:** "Join the customer dimension to get region and segment on every fact."
**Related:** Fact table, SCD, Star schema

### Grain (fact grain)
**Meaning:** What one row in a fact table represents, such as one order line or one day per store. Stating the grain prevents double-counting.
**Usage:** "Write the grain at the top: one row per SKU per day."
**Related:** Fact table, Aggregation, Double counting

### Slowly changing dimension (SCD)
**Meaning:** A dimension handling attribute changes over time, in types such as overwrite (Type 1), history rows (Type 2) or mixed. Type 2 rows carry validity intervals.
**Usage:** "SCD Type 2 on customer tier so historical reports use the tier at the time."
**Related:** Dimension table, Historical data, Effective dating

### Effective dating (valid-from / valid-to)
**Meaning:** Storing when a record version was valid, so queries can pick the version in force at an event's time. It is the mechanics behind SCD Type 2.
**Usage:** "Join on effective dating, not on today's attributes."
**Related:** SCD, Time travel, Point-in-time join

### Point-in-time join (as-of join)
**Meaning:** Joining a fact to the dimension version that was current at the fact's timestamp. It prevents leakage and lookahead bias in training data.
**Usage:** "Use a point-in-time join or tomorrow's attributes leak into today's features."
**Related:** Effective dating, Feature store, Data leakage

### Data lineage
**Meaning:** The recorded path of data from source through transformations to consumption, at table and column level. It enables impact analysis and debugging.
**Usage:** "Lineage showed this dashboard column traces back to a deprecated source."
**Related:** Provenance, Column lineage, Impact analysis

### Column lineage
**Meaning:** Lineage at the level of individual columns: which source columns produced this output column and through what expressions. It pinpoints where a wrong number was born.
**Usage:** "Column lineage says revenue double-counts refunds at step three."
**Related:** Data lineage, Provenance, Debugging

### Orchestration (workflow orchestration)
**Meaning:** Scheduling, dependency management and retry handling across pipeline tasks. The orchestrator owns when things run and what happens on failure.
**Usage:** "Orchestration handles the DAG; the tasks themselves stay dumb SQL."
**Related:** Airflow, Dagster, DAG

### Airflow
**Meaning:** A widely used Python-based workflow scheduler organizing tasks as a DAG with sensors, retries and backfills. It is the incumbent general-purpose orchestrator.
**Usage:** "Airflow runs the nightly DAG; the sensor waits for the upstream file."
**Related:** Orchestration, DAG, Dagster

### Dagster
**Meaning:** An orchestration framework built around software-defined assets with built-in lineage and data-quality checks. It treats datasets, not tasks, as the unit of work.
**Usage:** "Dagster's asset graph replaced our Airflow spaghetti."
**Related:** Orchestration, Asset, Data lineage

### DAG (directed acyclic graph)
**Meaning:** The dependency graph of tasks in a scheduled workflow, with no cycles. It defines execution order and parallelism.
**Usage:** "The DAG has 40 tasks; the critical path is the warehouse load."
**Related:** Airflow, Orchestration, Task

### Task (pipeline task)
**Meaning:** One unit of work in a DAG, such as one SQL execution or one sensor check. Tasks should be idempotent and independently retryable.
**Usage:** "Make every task idempotent so a retry never double-writes."
**Related:** DAG, Idempotency, Retry

### Sensor (wait-for)
**Meaning:** An orchestrator task that polls until an external condition holds, such as a file landing or a table updating. It replaces fixed sleeps.
**Usage:** "A sensor waits for the vendor file instead of a 2 a.m. cron guess."
**Related:** Airflow, Orchestration, Event-driven

### Backfill
**Meaning:** Re-running pipelines over historical periods to fill or repair past data. Backfills must be safe to run in slices without corrupting current data.
**Usage:** "Backfill January in four weekly slices and compare totals before merging."
**Related:** Idempotency, Pipeline, Replay

### dbt (data build tool)
**Meaning:** A transformation framework that turns SQL models with dependencies, tests and docs into warehouse tables. It is the standard ELT modeling layer.
**Usage:** "dbt models the raw events into the marts; tests run on every build."
**Related:** ELT, Data modeling, SQL

### Ref (dbt ref)
**Meaning:** In dbt, a function's declaration that one model depends on another, so the DAG builds itself. Using ref instead of raw table names keeps lineage and environments correct.
**Usage:** "Never hardcode table names: use ref so dev and prod resolve correctly."
**Related:** dbt, DAG, Lineage

### Data quality (DQ)
**Meaning:** Fitness of data for its use, measured by checks on freshness, completeness, uniqueness, validity and consistency. Quality is a property of a dataset in context.
**Usage:** "Data quality checks gate the publish step: no green checks, no table."
**Related:** Data contract, Anomaly detection, Great Expectations

### Great Expectations (data validation framework)
**Meaning:** A Python framework for expressing data expectations as declarative checks and generating validation reports. It is the common open-source DQ toolkit.
**Usage:** "Encode the Great Expectations suite so bad loads fail before publishing."
**Related:** Data quality, Data contract, Expectations

### Expectation (data check)
**Meaning:** A single declarative assertion about data, such as column not null or values in a set. Suites of expectations are the executable data contract.
**Usage:** "Add an expectation that revenue is never negative."
**Related:** Great Expectations, Data quality, Test

### Anomaly detection (data anomalies)
**Meaning:** Statistical or rule-based detection of unexpected values, volumes or distributions in pipeline outputs. It catches silent upstream changes early.
**Usage:** "Volume anomaly detection paged us before the dashboard did."
**Related:** Data quality, Drift monitoring, Alerting

### Freshness SLA (data SLA)
**Meaning:** A committed deadline for data availability, such as 'landed by 07:00 daily.' Pipelines alert against it like any SLO.
**Usage:** "The freshness SLA is 7 a.m.; the job has missed twice this week."
**Related:** SLA, Orchestration, Alerting

### Data freshness (staleness)
**Meaning:** How old the newest data in a dataset is. Stale data presented as current is a correctness bug, not a delay.
**Usage:** "Check freshness in the header: the table is three days stale."
**Related:** Freshness SLA, Cache invalidation, ETL

### Labeling (annotation)
**Meaning:** Human assignment of ground-truth labels to examples for training and evaluation. Label quality procedures decide whether the dataset is usable.
**Usage:** "Labeling guidelines matter more than the labeling tool."
**Related:** Annotation guideline, Inter-rater agreement, Ground truth

### Annotation guideline (labeling guideline)
**Meaning:** The written instructions defining each label, edge cases and examples for annotators. Ambiguity here becomes label noise there.
**Usage:** "The annotation guideline grew examples for every disagreement class."
**Related:** Labeling, Label noise, Adjudication

### Adjudication (label adjudication)
**Meaning:** Resolving disagreements between annotators with a tie-breaking rule or senior reviewer. It produces the final label for contested examples.
**Usage:** "Route disagreements to adjudication instead of taking the first label."
**Related:** Annotation guideline, Inter-rater agreement, Ground truth

### Active learning
**Meaning:** Iteratively selecting the examples a model is most uncertain about for human labeling. It maximizes label value per dollar spent.
**Usage:** "Active learning picked the 2k examples that moved the classifier most."
**Related:** Labeling, Uncertainty estimation, Human-in-the-loop

### Weak supervision (programmatic labeling)
**Meaning:** Generating noisy labels from heuristics, rules or existing signals instead of hand labeling everything. Label functions vote and a model denoises them.
**Usage:** "Weak supervision labeled a million rows from five keyword heuristics."
**Related:** Labeling, Label noise, Snorkel-style functions

### Label function
**Meaning:** A heuristic labeling rule in weak supervision that votes on examples it can handle and abstains otherwise. Their agreement structure trains the denoising model.
**Usage:** "Each label function covers a slice; abstentions shrink as we add functions."
**Related:** Weak supervision, Labeling, Data programming

### Ground truth (gold labels)
**Meaning:** The best available correct labels, usually expert-produced or adjudicated, used for evaluation. It is treated as truth even when it contains human error.
**Usage:** "Score against expert ground truth, not last quarter's model output."
**Related:** Labeling, Golden set, Adjudication

### Change data capture (CDC)
**Meaning:** Detecting row-level changes in a source system and streaming them downstream, instead of re-reading whole tables. It keeps replicas and lakes current cheaply.
**Usage:** "CDC from the orders database replaces the nightly full reload."
**Related:** Debezium, Incremental load, Hudi

### Debezium
**Meaning:** An open-source CDC connector that reads database transaction logs and publishes change events. It is the common engine behind CDC pipelines.
**Usage:** "Debezium streams WAL changes into Kafka tables in near real time."
**Related:** CDC, Kafka, Event streaming

### Full refresh (full reload)
**Meaning:** Rebuilding a target dataset from scratch by reading the complete source. Simple and correct, but expensive at scale: the fallback when incremental logic is doubtful.
**Usage:** "Fall back to a full refresh when the incremental job's logic cannot be trusted."
**Related:** Incremental load, Backfill, CDC

### Incremental load (delta load)
**Meaning:** Loading only rows changed since the last run, keyed by an updated-at timestamp or CDC event. It is the efficient default for large tables.
**Usage:** "Incremental load by updated_at cut the nightly job from hours to minutes."
**Related:** Full refresh, CDC, Watermark (ingestion)

### Watermark: ingestion (high-water mark)
**Meaning:** The last processed timestamp or key used to slice the next incremental load. A watermark that jumps ahead silently skips late data.
**Usage:** "The watermark advanced past late-arriving rows; rerun with a lag buffer."
**Related:** Incremental load, Late data, Exactly-once

### Late-arriving data
**Meaning:** Records that arrive after their event time has supposedly been processed, common in streaming and mobile uploads. Pipelines must handle restatements.
**Usage:** "Late-arriving data restates yesterday's totals by 0.4%."
**Related:** Watermark, Event time, Restatement

### Event time vs processing time
**Meaning:** Event time is when something happened; processing time is when the system saw it. Correct streaming aggregates on event time with watermarks.
**Usage:** "Aggregate by event time, or late phones will rewrite history daily."
**Related:** Late-arriving data, Watermark, Streaming

### Data ingestion (landing)
**Meaning:** The step that brings raw data from sources into storage, ideally unchanged and complete. Ingestion correctness underwrites everything downstream.
**Usage:** "Land first, ask questions later: ingestion stores the raw payloads."
**Related:** ETL, ELT, Staging

### Staging area (staging table)
**Meaning:** A temporary landing zone where raw or lightly cleaned data sits before modeling. It isolates messy source shapes from published tables.
**Usage:** "Clean in staging, publish only tested tables to prod schemas."
**Related:** Ingestion, ELT, Data modeling

### Raw table (bronze layer)
**Meaning:** The minimally processed copy of source data in a lakehouse, kept append-only and untouched. Medallion architectures call it bronze.
**Usage:** "Bronze keeps the payload verbatim; silver does the cleaning."
**Related:** Medallion architecture, Silver layer, Gold layer

### Medallion architecture (bronze/silver/gold)
**Meaning:** A lakehouse layering pattern: bronze raw, silver cleaned and joined, gold aggregated for consumption. Each layer has stricter quality and schema guarantees.
**Usage:** "Medallion architecture keeps raw garbage quarantined in bronze."
**Related:** Raw table, Gold layer, Delta Lake

### Silver layer
**Meaning:** The cleaned, deduplicated, schema-enforced middle layer of a medallion architecture. It is where source quirks get fixed once.
**Usage:** "Fix types and dedupe in silver so gold stays simple."
**Related:** Medallion architecture, Bronze layer, Data quality

### Gold layer
**Meaning:** The consumption-ready aggregated layer of a medallion architecture, shaped for BI and ML features. It is the only layer most users touch.
**Usage:** "Gold tables are what the dashboard reads: nothing raw escapes bronze."
**Related:** Medallion architecture, Silver layer, Data mart

### Data mart
**Meaning:** A subject-specific slice of the warehouse serving one team or function, such as finance or growth. Gold tables and marts overlap heavily in practice.
**Usage:** "Finance reads its own mart; nobody queries raw silver directly."
**Related:** Gold layer, Data warehouse, Star schema

### Reverse ETL
**Meaning:** Syncing warehouse data back out to operational tools: CRMs, ad platforms, product features. It closes the loop between analytics and action.
**Usage:** "Reverse ETL pushes the churn-risk segment to the CRM every morning."
**Related:** ELT, Activation, Data warehouse

### Data activation
**Meaning:** Using modeled data operationally: sending audiences, personalizing, triggering workflows. Reverse ETL is the plumbing; activation is the purpose.
**Usage:** "Data activation is where the warehouse earns its keep in revenue terms."
**Related:** Reverse ETL, Personalization, Segmentation

### Feature pipeline (training data pipeline)
**Meaning:** The pipeline that builds point-in-time-correct features for training and serving. It must apply the same logic offline and online.
**Usage:** "The feature pipeline uses point-in-time joins or training accuracy lies."
**Related:** Feature store, Point-in-time join, Training/serving skew

### Training/serving skew
**Meaning:** A mismatch between how features are computed in training and at serving time, degrading live performance versus offline metrics. Feature stores exist to kill it.
**Usage:** "Training/serving skew again: the offline job used end-of-day values."
**Related:** Feature store, Feature pipeline, Data leakage

### Object storage (blob storage, data lake storage)
**Meaning:** Cheap, durable, flat storage for files accessed over HTTP, the substrate of modern lakes. Lifecycle rules move old data to colder tiers automatically.
**Usage:** "Object storage holds 4 PB of Parquet at a fraction of block-storage cost."
**Related:** Data lake, Lifecycle policy, Cold storage

### Lifecycle policy (storage tiering)
**Meaning:** Rules that automatically move data between hot, warm and archive tiers by age or access. It controls lake storage bills without manual janitor work.
**Usage:** "The lifecycle policy archives raw payloads after 400 days."
**Related:** Object storage, Retention, Cost optimization

### Data retention (see also privacy): pipeline schedules
**Meaning:** How long pipeline outputs and intermediates are kept, balanced against cost, audit and replay needs. Retention decisions are made per layer, not globally.
**Usage:** "Keep bronze for a year for replay; silver and gold follow the SLA."
**Related:** Lifecycle policy, Medallion architecture, Retention (privacy)

### Compaction (file compaction, binpacking)
**Meaning:** Merging many small files into fewer larger ones to restore scan performance in lakes. Uncompacted small files are the classic lake slowdown.
**Usage:** "Compaction runs hourly: the streaming writes made ten thousand tiny files."
**Related:** Parquet, Delta Lake, Small-file problem

### Small-file problem
**Meaning:** Performance collapse when a lake accumulates millions of tiny files, overwhelming metadata and compute. Compaction and batch writes are the cures.
**Usage:** "The small-file problem turned a one-second query into a four-minute one."
**Related:** Compaction, Object storage, Batch processing

### VACUUM (Delta/Iceberg cleanup)
**Meaning:** Deleting files no longer referenced by any live snapshot, reclaiming storage after overwrites and deletes. Running it too early breaks time travel.
**Usage:** "Vacuum with a 7-day retention so yesterday's snapshot still works."
**Related:** Delta Lake, Time travel, Retention

### Data difference (row-level diff, set comparison)
**Meaning:** Comparing two datasets row by row to quantify what changed between runs or versions. It is the basic trust check after any pipeline change.
**Usage:** "Diff the outputs row-level before promoting the new model version."
**Related:** Data quality, Regression test, Reconciliation

### Reconciliation (totals reconciliation)
**Meaning:** Checking that pipeline outputs tie out to independent source totals. It is the accountant's check that catches silent loss or duplication.
**Usage:** "Reconcile order counts against the source daily; alert on any gap."
**Related:** Data quality, Anomaly detection, Idempotency

### Lineage-aware impact analysis
**Meaning:** Using lineage to find every downstream consumer affected by a proposed schema or source change. It replaces 'hope we broke nothing' with a list.
**Usage:** "Impact analysis says six dashboards read that column: warn them first."
**Related:** Data lineage, Data contract, Change management

### Pipeline testing (data tests)
**Meaning:** Automated assertions on pipeline outputs: schemas, row counts, uniqueness, referential integrity. They run after each load, failing the publish step.
**Usage:** "Pipeline tests block the publish when the order ids stop being unique."
**Related:** Data quality, dbt tests, CI

### dbt test
**Meaning:** A built-in dbt assertion on a model, such as unique, not_null or accepted_values. Failures stop deployment of the models downstream.
**Usage:** "dbt tests caught the duplicated primary keys before anyone queried it."
**Related:** dbt, Pipeline testing, Data quality

### Referential integrity (data)
**Meaning:** The guarantee that foreign keys point at existing dimension rows. Violations mean joins silently drop facts.
**Usage:** "Send fact rows with orphan keys to quarantine, not to prod."
**Related:** Dimension table, Fact table, Data quality

### Quarantine (bad-data quarantine)
**Meaning:** Isolating failed records into a holding table for inspection instead of blocking or silently dropping them. It makes failures visible and fixable.
**Usage:** "Send malformed rows to quarantine and alert on its growth rate."
**Related:** Data quality, Dead letter queue, Staging

### Dead letter queue (DLQ)
**Meaning:** A holding queue for messages that repeatedly fail processing, pulled out of the main flow. It prevents one poison record from halting a consumer.
**Usage:** "The poison message sat in the DLQ while the stream kept flowing."
**Related:** Quarantine, Kafka, Exactly-once

### Schema drift (source drift)
**Meaning:** Upstream sources changing shape (new columns, renamed fields, new event types) without notice. Drift handling is what separates pipelines from scripts.
**Usage:** "Schema drift broke the loader at 3 a.m.; land raw first, evolve later."
**Related:** Schema evolution, Data contract, Robustness

### Source system (upstream system)
**Meaning:** The application or feed a pipeline reads from: a transactional database, a vendor API, a sensor. Its change discipline sets your pipeline's fragility.
**Usage:** "The source system shipped a new enum value; downstream broke loudly, as designed."
**Related:** Data ingestion, CDC, Data contract

### Operational data store (ODS, landing zone)
**Meaning:** (For pipelines) The first managed landing area for ingested data, cleaned enough to query but not yet modeled. It is the staging concept at platform scale.
**Usage:** "Land in the ODS with source keys intact; model from there."
**Related:** Staging, Data lake, Ingestion

### Data platform (lakehouse platform)
**Meaning:** The shared infrastructure (storage, compute, catalogs, orchestration, governance) that all data products build on. It is the paved road for data work.
**Usage:** "The data platform team owns the catalog and the compaction jobs."
**Related:** Lakehouse, Catalog, Governance

### Data catalog
**Meaning:** A searchable inventory of datasets with owners, schemas, lineage and quality status: the map of the data estate. Discoverability and trust live here.
**Usage:** "If it is not in the catalog, nobody will find it or trust it."
**Related:** Data platform, Metadata, Lineage

### Unity Catalog / catalog-service (central metadata service)
**Meaning:** A centralized governance and discovery layer recording tables, columns, lineage and access policies across engines. It is where 'who can read what' is actually enforced.
**Usage:** "Register the tables in the catalog service so policies apply uniformly."
**Related:** Data catalog, Governance, Access control

### Compute separation (storage/compute disaggregation)
**Meaning:** Storing data in object storage while compute clusters scale independently. It is the architectural bet behind modern lakes and cloud warehouses.
**Usage:** "Storage/compute separation let us park cheap storage and burst compute at month-end."
**Related:** Object storage, Data warehouse, Lakehouse

### Query engine (analytics engine)
**Meaning:** The distributed SQL executor that reads lake/warehouse files: engines differ in pruning, caching and cost. The same table can cost 10x on different engines.
**Usage:** "Pick the query engine by the scan cost, not the logo."
**Related:** Parquet, Partitioning, Warehouse

### Cost per query (query cost telemetry)
**Meaning:** Tracking compute spend per query or pipeline run, attributed to teams. Without it, warehouse bills grow by mystery.
**Usage:** "Tag every query with owner so cost per query shows up in the review."
**Related:** FinOps, Partitioning, Object storage

### Data observability
**Meaning:** Monitoring freshness, volume, schema and quality signals across pipelines with alerting. It is the SRE discipline applied to data.
**Usage:** "Data observability paged on the volume drop before any human noticed."
**Related:** Anomaly detection, Freshness SLA, Data lineage

### Data incident (pipeline incident)
**Meaning:** A production data failure: stale, wrong or missing data breaking consumers. Postmortems and regression tests are its required paperwork.
**Usage:** "The data incident postmortem added three checks to the suite."
**Related:** Data observability, Regression test, Incident management
