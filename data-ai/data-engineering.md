# Data Engineering

### ETL (extract, transform, load)
**Meaning:** A pipeline pattern that extracts data from sources, transforms it, then loads it into a target store. Transformations happen before landing, classic in warehouse-centric designs.
**Usage:** "The nightly ETL job reconciles billing records before they hit the warehouse."
**Related:** ELT, Data pipeline, Staging
**Plain:** Data is pulled from its sources, cleaned and reshaped, and only then saved into the destination store. The reshaping happens before the data arrives, which is the classic setup for analysis databases.
**Simple:** You wash, peel and chop vegetables in the garden shed, then carry only the ready pieces into the kitchen.

### ELT (extract, load, transform)
**Meaning:** A pipeline pattern that loads raw data into the warehouse first and transforms it there with SQL. It fits cloud warehouses with cheap storage and powerful query engines.
**Usage:** "With ELT we land raw events as-is and model them in SQL downstream."
**Related:** ETL, dbt, Data warehouse
**Plain:** Raw data is copied into the analysis database first and reshaped there afterward using database queries. It fits cloud databases where storage is cheap and processing power is strong.
**Simple:** You dump the whole grocery bag on the kitchen counter, then wash and chop things there when a recipe needs them.

### Data pipeline
**Meaning:** An automated sequence of steps that moves and processes data from source to destination. Pipelines are defined, scheduled, monitored and retried like any production code.
**Usage:** "Add alerting to the data pipeline: silent failures poison every dashboard."
**Related:** ETL, Orchestration, Batch processing
**Plain:** An automatic series of steps that moves data from where it starts to where it's needed, processing it along the way. Pipelines are scheduled, watched and retried like any other important software.
**Simple:** A bottling plant: bottles roll in empty, get filled, capped and labeled, and come out packed in boxes without anyone carrying them.

### Batch processing
**Meaning:** Processing accumulated data in scheduled runs rather than one record at a time. It is efficient for large volumes and tolerant of latency.
**Usage:** "Batch processing is fine here; nobody needs the report in real time."
**Related:** Streaming, Micro-batch, Scheduled job
**Plain:** Data piles up and is handled all at once in scheduled runs, instead of one item at a time as it arrives. It is efficient for large amounts when results can wait.
**Simple:** You toss dirty clothes in a basket all week and run one big wash on Sunday.

### Streaming (stream processing)
**Meaning:** Processing records continuously as they arrive, with results available seconds later. It suits events, fraud checks and live metrics.
**Usage:** "Streaming fraud checks run every event; the nightly batch is just reconciliation."
**Related:** Batch processing, Event streaming, Exactly-once
**Plain:** Each record is handled continuously as it arrives, so results are ready seconds later. It suits live events, fraud checks and up-to-the-moment numbers.
**Simple:** Your bank app pings you the moment your card is used in another country, not at the end of the month.

### Micro-batch
**Meaning:** Streaming processed in small time-sliced batches, a middle ground between batch and row-by-row streaming. Spark Structured Streaming is the classic example.
**Usage:** "Micro-batch every 10 seconds keeps latency sane and throughput high."
**Related:** Streaming, Batch processing, Delta Lake
**Plain:** Incoming data is handled in tiny groups collected over short time slices, a middle ground between big scheduled runs and handling every record the instant it arrives.
**Simple:** A ferry leaves every few minutes with whoever is waiting, instead of once a day or once per passenger.

### Event streaming (event log)
**Meaning:** An append-only sequence of immutable events, typically managed by a durable log like Kafka. Consumers read the log at their own pace with offsets.
**Usage:** "Publish order events to the stream and let billing consume at its own speed."
**Related:** Kafka, Event sourcing, Exactly-once
**Plain:** Events are added to the end of a long-lasting list and never changed. Each reader keeps its own place (an offset) in the list and reads at its own pace.
**Simple:** A ship's logbook gets a new line for every event. Different crew members read it later, each keeping their own bookmark.

### Kafka (event streaming platform)
**Meaning:** A distributed log-based streaming platform where topics hold ordered, retained records. It decouples producers from consumers and anchors event-driven architectures.
**Usage:** "Every service publishes to Kafka; dashboards and billing subscribe independently."
**Related:** Event streaming, Topic, Partition (streaming)
**Plain:** A system spread over many machines that stores ordered, kept-for-a-while lists of records called topics. Senders and readers don't need to know about each other, which supports systems built around events.
**Simple:** A post office keeps mailbags per topic. Senders drop letters in; each subscriber collects from the bags they care about whenever they like.

### Topic (stream partition)
**Meaning:** A named, ordered log within a streaming system, split into partitions for parallelism. Ordering is guaranteed within a partition, not across a topic.
**Usage:** "Partition the topic by customer id so one customer's events stay ordered."
**Related:** Kafka, Partitioning, Consumer group
**Plain:** A named, ordered list of records in a streaming system, split into parts (partitions) so many readers can work at once. Order is kept within each part, but not across the whole topic.
**Simple:** A bank has several teller lines. People in each line are served in order, but the lines don't wait for each other.

### Consumer group
**Meaning:** A set of consumers sharing the work of reading a topic, each partition handled by one member. It gives parallel consumption with per-partition ordering.
**Usage:** "Add consumers to the group until lag stops growing."
**Related:** Topic, Offset, Exactly-once
**Plain:** A team of readers sharing the work of reading one topic, where each part (partition) of the topic is handled by exactly one member. This reads faster while keeping order within each part.
**Simple:** Four cashiers each take one checkout line. Every line is still served in order, and the store gets through customers faster.

### Offset (stream offset)
**Meaning:** A consumer's position in a partition's log, marking the next record to read. Committing offsets is how progress survives restarts.
**Usage:** "The offset is stuck: the consumer keeps crashing on one poison record."
**Related:** Consumer group, Exactly-once, Checkpoint
**Plain:** A reader's position in one part of a log, pointing to the next record to read. Saving this position is how a reader picks up where it left off after a restart.
**Simple:** A bookmark in a novel. Drop the book, and you open right back to the page you hadn't read yet.

### Exactly-once processing
**Meaning:** A guarantee that each record affects results exactly once despite failures and retries. It usually requires idempotent sinks and transactional commits.
**Usage:** "Exactly-once semantics matter because a double-counted payment is not a rounding error."
**Related:** Offset, Idempotency, At-least-once
**Plain:** A guarantee that each record changes the results exactly once, even if parts fail and work is retried. It usually needs destinations that ignore repeats and saves that happen all together or not at all.
**Simple:** Your coffee app charges you once for a latte, even though your phone lost signal and the order button sent twice.

### At-least-once delivery
**Meaning:** A delivery guarantee where records may be delivered more than once but never lost. Consumers must deduplicate to stay correct.
**Usage:** "We assume at-least-once and dedupe on the event id downstream."
**Related:** Exactly-once, Idempotency, Deduplication
**Plain:** A promise that every record arrives, though some may arrive more than once. The receiver must spot and drop the duplicates to keep results right.
**Simple:** A friend texts the party address twice to be sure you got it. You still only show up once.

### Data lake
**Meaning:** Central storage for raw data in files on cheap object storage, in whatever format it arrived. Flexibility is the point; structure is imposed on read.
**Usage:** "Land everything raw in the data lake and model on top of it."
**Related:** Data warehouse, Lakehouse, Object storage
**Plain:** One big, cheap storage place where raw data files are kept exactly as they arrived, in any format. Structure is applied only when someone reads the data.
**Simple:** A garage where you toss every box from the move unopened. You sort through a box only when you need something from it.

### Data warehouse
**Meaning:** A query-optimized relational store built for analytics, with curated tables and schemas. It serves reporting and BI rather than transactional workloads.
**Usage:** "The data warehouse holds the modeled marts the analysts actually query."
**Related:** Data lake, Lakehouse, OLAP
**Plain:** A database built for analysis, with carefully organized and cleaned tables. It serves reports and dashboards rather than handling everyday purchases or sign-ups.
**Simple:** A library with every book sorted by subject and labeled, so you can quickly find all the cookbooks from 2020.

### Lakehouse
**Meaning:** An architecture that brings warehouse-style transactions and schemas to lake storage via open table formats. It aims to end the lake-versus-warehouse split.
**Usage:** "Our lakehouse on Delta lets BI and ML read the same tables."
**Related:** Data lake, Data warehouse, Delta Lake
**Plain:** A lakehouse keeps large data files in shared storage. An open table format tells different tools how to read the columns and make a whole update visible at once.
**Simple:** Two apps read the same sales files. During an import, both can keep using the old table until the whole new batch is ready.

### Parquet
**Meaning:** A columnar file format optimized for analytics scans over object storage. It compresses well and skips unread columns and row groups.
**Usage:** "Store history as partitioned Parquet: queries read a tenth of the bytes."
**Related:** Columnar storage, Partitioning, Delta Lake
**Plain:** A file format that stores data column by column, built for fast analysis on cloud storage. It shrinks well and lets readers skip columns and chunks they don't need.
**Simple:** A spreadsheet where you can grab just the Price column, without flipping through every name and address.

### Columnar storage
**Meaning:** Storing data column by column instead of row by row, so analytic queries touching few columns read little data. It is the layout behind Parquet and modern warehouses.
**Usage:** "Columnar storage is why a 2 TB scan takes seconds."
**Related:** Parquet, Row store, Compression
**Plain:** Data is stored one column at a time instead of one row at a time. Questions that only need a few columns then read far less data.
**Simple:** To total everyone's ages, you read one list of ages instead of every person's full profile card.

### Delta Lake
**Meaning:** An open table format adding ACID transactions, schema enforcement and time travel on top of Parquet in a lake. Built around a transaction log of commits.
**Usage:** "Delta Lake's time travel saved us after a bad backfill overwrote history."
**Related:** Iceberg, Parquet, Time travel
**Plain:** An open table format that adds all-or-nothing saves, rules on column types and the ability to view past versions, on top of files in a data lake. It works by keeping a log of every change.
**Simple:** A shared photo album that remembers every edit, so after someone deletes half the photos, you restore yesterday's version.

### Iceberg (Apache Iceberg)
**Meaning:** An open table format for huge analytic tables with hidden partitioning, schema evolution and snapshot isolation. It is the lakehouse standard alongside Delta.
**Usage:** "Iceberg's hidden partitioning means nobody hand-tunes partition columns anymore."
**Related:** Delta Lake, Hudi, Table format
**Plain:** An open table format for huge analysis tables. It handles how files are split up behind the scenes, allows column changes, and lets each reader see a consistent snapshot while others write.
**Simple:** A giant library sorts books onto shelves by itself. You just ask for "books from May" without knowing which shelf holds them.

### Hudi (Apache Hudi)
**Meaning:** An open table format focused on upserts and incremental ingestion into lakes. It suits CDC-style workloads where records change often.
**Usage:** "Hudi upserts keep the CDC table current without nightly rebuilds."
**Related:** Iceberg, Delta Lake, Change data capture
**Plain:** An open table format focused on updating or adding records in a data lake and taking in new changes bit by bit. It suits data where records change often.
**Simple:** A contact list that just updates Sam's new phone number, instead of rewriting the whole address book every night.

### Table format (open table format)
**Meaning:** A metadata layer over data files that adds transactions, versioning and schema evolution to lakes. Delta, Iceberg and Hudi are the three major ones.
**Usage:** "Pick a table format before the lake grows teeth: retrofitting is misery."
**Related:** Delta Lake, Iceberg, ACID
**Plain:** A layer of bookkeeping over plain data files that adds all-or-nothing saves, version history and safe column changes to a data lake. Delta, Iceberg and Hudi are the three main ones.
**Simple:** Loose photos in a shoebox versus the same photos in an album with a table of contents and an edit history.

### Time travel (snapshot query)
**Meaning:** Querying a table as it existed at an earlier commit or timestamp. It enables debugging, reproducibility and point-in-time joins.
**Usage:** "Time travel to yesterday's snapshot to see what the bad job changed."
**Related:** Delta Lake, Iceberg, Versioning
**Plain:** Asking for a table exactly as it was at an earlier save or moment in time. It helps find what changed, repeat past results and match data to the right moment.
**Simple:** A document app lets you open last Tuesday's version to see what someone deleted.

### Partitioning (data partitioning, partition pruning)
**Meaning:** Splitting a table's files by a column value, such as date or region, so queries skip irrelevant files. Pruning is where the performance comes from.
**Usage:** "Partition by event date and every query prunes 99% of the files."
**Related:** Parquet, Hidden partitioning, Clustering
**Plain:** A table's files are split into groups by a column's value, such as date or region. Questions then skip groups that can't match, which is where the speed comes from.
**Simple:** Receipts filed in folders by month. Looking for a March receipt, you open only the March folder.

### Hidden partitioning
**Meaning:** Partitioning managed by the table format from a declared column, without exposing partition columns in queries. Iceberg popularized it.
**Usage:** "Hidden partitioning let us fix a bad layout without rewriting queries."
**Related:** Partitioning, Iceberg, Table format
**Plain:** The table format itself splits files by a chosen column, so people asking questions never have to mention the grouping. Iceberg made this popular.
**Simple:** A photo app files pictures by date behind the scenes. You search "beach," and it skips months you weren't near one, without asking.

### Clustering (sort order / Z-order)
**Meaning:** Physically co-locating related rows within files so scans touch fewer blocks. Z-ordering and liquid clustering adapt the layout as data changes.
**Usage:** "Cluster by customer id and the point lookups got 20x faster."
**Related:** Partitioning, Parquet, Liquid clustering
**Plain:** Rows that are often looked up together are physically stored near each other inside files, so reading touches fewer chunks. Some methods adjust this layout as data changes.
**Simple:** A grocery store shelves pasta next to pasta sauce, so you grab both from one aisle instead of walking the whole store.

### Liquid clustering
**Meaning:** Automatic, evolving clustering in Delta Lake that rebalances data layout as queries and volumes change. It replaces manual partition key decisions.
**Usage:** "Liquid clustering fixed our hot partition without a table rewrite."
**Related:** Clustering, Partitioning, Delta Lake
**Plain:** A Delta Lake feature that automatically rearranges how data is stored as the data and the questions asked of it change. It replaces deciding up front how to split files.
**Simple:** A closet that quietly moves your most-worn clothes to the front each season, without you reorganizing it.

### Schema evolution
**Meaning:** Changing a table's schema (adding, renaming or retyping columns) while old data remains readable. Table formats and warehouses handle it very differently.
**Usage:** "Schema evolution is where Iceberg earns its keep over raw Parquet."
**Related:** Iceberg, Delta Lake, Schema registry
**Plain:** Changing a table's structure, such as adding, renaming or changing the type of columns, while older data can still be read. Different tools handle this very differently.
**Simple:** A sign-up form adds a new "Birthday" field. Old sign-ups without birthdays still show up fine, with that box left blank.

### Schema registry
**Meaning:** A governed store of schemas with compatibility rules for producers and consumers. It prevents silent breakage when event shapes change.
**Usage:** "Register the new event version in the schema registry before deploying."
**Related:** Schema evolution, Backward compatibility, Kafka
**Plain:** A managed store of data shape definitions, with rules about which changes are allowed for senders and readers. It stops data from silently breaking when its shape changes.
**Simple:** A city office must approve any change to the shape of electrical plugs, so new appliances still fit old outlets.

### Backward compatibility (schema)
**Meaning:** The property that new consumers can read old data, or new data can be read by old consumers, depending on direction. Compatibility modes are enforced at registration.
**Usage:** "Adding an optional field is backward compatible; renaming the field is not."
**Related:** Schema registry, Schema evolution, Contract testing
**Plain:** Rules that keep old and new versions working together when a data shape changes: either new readers can read old data, or old readers can read new data, depending on direction. Allowed changes are checked when registered.
**Simple:** A new game console still plays your old discs.

### Data contract
**Meaning:** An explicit agreement between producers and consumers on schema, semantics, freshness and quality. It makes pipelines fail loudly instead of silently wrong.
**Usage:** "Put the output schema in a data contract so downstream can test against it."
**Related:** Schema registry, Data quality, Consumer-driven contract
**Plain:** A written agreement between the people sending data and those using it, covering its shape, meaning, how current it is and its quality. Breaks then cause loud failures instead of quietly wrong numbers.
**Simple:** A bakery promises the café twenty loaves by 7 a.m. If only ten come, the café knows right away instead of running short at noon.

### Data modeling (dimensional modeling)
**Meaning:** Structuring analytical data into shapes for querying, classically facts and dimensions in a star schema. It decides how analysts will actually use the data.
**Usage:** "Model it as a fact table with date and customer dimensions."
**Related:** Star schema, Fact table, Dimension table
**Plain:** Arranging data for analysis into shapes that are easy to question, classically a table of events surrounded by tables describing them. It decides how people will actually use the data.
**Simple:** Organizing your receipts as one list of purchases, plus separate cards for each store and each product you bought.

### Star schema
**Meaning:** A dimensional model with a central fact table surrounded by dimension tables. It is the default warehouse shape for BI tools.
**Usage:** "The star schema keeps the BI queries short and the joins shallow."
**Related:** Fact table, Dimension table, Data modeling
**Plain:** A layout with one central table of events surrounded by tables describing things like customers, products and dates. It is the usual shape for reporting tools.
**Simple:** A big wall of sales slips in the middle, with labeled drawers around it for stores, customers and dates.

### Fact table
**Meaning:** The table of measured events or transactions: one row per event, with numeric measures. It is the large, query-heavy center of a star schema.
**Usage:** "One row per order line in the fact table, nothing pre-aggregated."
**Related:** Dimension table, Star schema, Grain
**Plain:** The table of recorded events or purchases: one row per event, with numbers like quantity and price. It is the large, heavily searched center of a star-shaped layout.
**Simple:** A cash register roll listing every sale: item, quantity, price. Thousands of lines, one per sale.

### Dimension table (dim table)
**Meaning:** A table describing entities around facts, such as customers, products or dates. Dimensions carry the descriptive attributes analysts filter and group by.
**Usage:** "Join the customer dimension to get region and segment on every fact."
**Related:** Fact table, SCD, Star schema
**Plain:** A table describing the things around events, such as customers, products or dates. It holds the details people filter and group by, like region or color.
**Simple:** A card for each customer with their city and membership level, so you can count sales from Berlin members.

### Grain (fact grain)
**Meaning:** What one row in a fact table represents, such as one order line or one day per store. Stating the grain prevents double-counting.
**Usage:** "Write the grain at the top: one row per SKU per day."
**Related:** Fact table, Aggregation, Double counting
**Plain:** What exactly one row in an event table stands for, such as one item on one order, or one store's total for one day. Stating it clearly stops things from being counted twice.
**Simple:** A step counter that logs one row per day. If someone also adds hourly rows, your weekly total doubles.

### Slowly changing dimension (SCD)
**Meaning:** A dimension handling attribute changes over time, in types such as overwrite (Type 1), history rows (Type 2) or mixed. Type 2 rows carry validity intervals.
**Usage:** "SCD Type 2 on customer tier so historical reports use the tier at the time."
**Related:** Dimension table, Historical data, Effective dating
**Plain:** A descriptive table that handles details changing over time, either by overwriting the old value (Type 1) or adding a new row and keeping history (Type 2). Type 2 rows record when each version was valid.
**Simple:** Your gym records you went from Basic to Gold in June. Reports for May still show you as Basic.

### Effective dating (valid-from / valid-to)
**Meaning:** Storing when a record version was valid, so queries can pick the version in force at an event's time. It is the mechanics behind SCD Type 2.
**Usage:** "Join on effective dating, not on today's attributes."
**Related:** SCD, Time travel, Point-in-time join
**Plain:** Each version of a record stores the dates it was valid from and to. Queries can then pick the version that was true when an event happened.
**Simple:** A price tag log: coffee cost $3 until March, then $4. A February receipt is checked against the $3 price.

### Point-in-time join (as-of join)
**Meaning:** Joining a fact to the dimension version that was current at the fact's timestamp. It prevents leakage and lookahead bias in training data.
**Usage:** "Use a point-in-time join or tomorrow's attributes leak into today's features."
**Related:** Effective dating, Feature store, Data leakage
**Plain:** Matching each event with the version of descriptive details that was true at the event's time. This stops information from the future from sneaking into data used to train a model.
**Simple:** Your March purchase is matched with the Basic membership you had then, not the Gold level you earned in June.

### Data lineage
**Meaning:** The recorded path of data from source through transformations to consumption, at table and column level. It enables impact analysis and debugging.
**Usage:** "Lineage showed this dashboard column traces back to a deprecated source."
**Related:** Provenance, Column lineage, Impact analysis
**Plain:** A recorded map of where data came from, every step that changed it, and where it ends up, down to single columns. It shows what a change will affect and helps track down errors.
**Simple:** A package tracking page shows the warehouse, the truck and the local depot, so you see exactly where your box was damaged.

### Column lineage
**Meaning:** Lineage at the level of individual columns: which source columns produced this output column and through what expressions. It pinpoints where a wrong number was born.
**Usage:** "Column lineage says revenue double-counts refunds at step three."
**Related:** Data lineage, Provenance, Debugging
**Plain:** Tracking for a single output column which source columns produced it and what calculations were applied. It pinpoints where a wrong number first appeared.
**Simple:** A recipe's saltiness traced back: the sauce used the stock, and the stock used extra-salty cubes.

### Orchestration (workflow orchestration)
**Meaning:** Scheduling, dependency management and retry handling across pipeline tasks. The orchestrator owns when things run and what happens on failure.
**Usage:** "Orchestration handles the DAG; the tasks themselves stay dumb SQL."
**Related:** Airflow, Dagster, DAG
**Plain:** Running pipeline tasks on schedule, in the right order based on what each depends on, and retrying failures. The coordinator decides when each task runs and what happens if one fails.
**Simple:** A school bell schedule: lunch only after math ends, and if the gym is flooded, P.E. moves to the library.

### Airflow
**Meaning:** A widely used Python-based workflow scheduler organizing tasks as a DAG with sensors, retries and backfills. It is the incumbent general-purpose orchestrator.
**Usage:** "Airflow runs the nightly DAG; the sensor waits for the upstream file."
**Related:** Orchestration, DAG, Dagster
**Plain:** A widely used tool, written in Python, that schedules tasks arranged as a map of dependencies. It can wait for conditions, retry failures and rerun past dates.
**Simple:** A household chore chart where "dry dishes" can't start until "wash dishes" is checked off, and missed chores get redone.

### Dagster
**Meaning:** An orchestration framework built around software-defined assets with built-in lineage and data-quality checks. It treats datasets, not tasks, as the unit of work.
**Usage:** "Dagster's asset graph replaced our Airflow spaghetti."
**Related:** Orchestration, Asset, Data lineage
**Plain:** A tool for scheduling data work that is organized around the datasets being produced, rather than around the tasks. It tracks where data came from and checks its quality along the way.
**Simple:** A bakery plans around the cakes it needs on the shelf, then works out which baking steps to run to make them.

### DAG (directed acyclic graph)
**Meaning:** The dependency graph of tasks in a scheduled workflow, with no cycles. It defines execution order and parallelism.
**Usage:** "The DAG has 40 tasks; the critical path is the warehouse load."
**Related:** Airflow, Orchestration, Task
**Plain:** A map of tasks with arrows showing which must finish before others start, and no loops back. It decides the running order and which tasks can run at the same time.
**Simple:** Getting dressed: socks before shoes, shirt before jacket. Socks and shirt can happen at once, and nothing ever sends you back.

### Task (pipeline task)
**Meaning:** One unit of work in a DAG, such as one SQL execution or one sensor check. Tasks should be idempotent and independently retryable.
**Usage:** "Make every task idempotent so a retry never double-writes."
**Related:** DAG, Idempotency, Retry
**Plain:** One unit of work in a pipeline's map of steps, such as running one database query or one check. Each should be safe to repeat and able to retry on its own.
**Simple:** One card on a chore list: "Wash the dishes." If interrupted, you can just wash them again without breaking anything.

### Sensor (wait-for)
**Meaning:** An orchestrator task that polls until an external condition holds, such as a file landing or a table updating. It replaces fixed sleeps.
**Usage:** "A sensor waits for the vendor file instead of a 2 a.m. cron guess."
**Related:** Airflow, Orchestration, Event-driven
**Plain:** A pipeline task that keeps checking until something outside is ready, such as a file arriving or a table updating. It replaces waiting a fixed amount of time and hoping.
**Simple:** You keep peeking out the window until the pizza delivery car pulls up, instead of setting a 30-minute timer and guessing.

### Backfill
**Meaning:** Re-running pipelines over historical periods to fill or repair past data. Backfills must be safe to run in slices without corrupting current data.
**Usage:** "Backfill January in four weekly slices and compare totals before merging."
**Related:** Idempotency, Pipeline, Replay
**Plain:** Running pipelines again over past time periods to fill in missing or broken data. It must be safe to run in pieces without damaging today's data.
**Simple:** Your diary skipped two weeks, so you go back and write those days from photos, without touching this week's pages.

### dbt (data build tool)
**Meaning:** A transformation framework that turns SQL models with dependencies, tests and docs into warehouse tables. It is the standard ELT modeling layer.
**Usage:** "dbt models the raw events into the marts; tests run on every build."
**Related:** ELT, Data modeling, SQL
**Plain:** A tool that turns database queries, each saying which others it depends on, into finished tables, along with tests and documentation. It is the standard way to shape data after loading it.
**Simple:** A cookbook where each recipe lists which other recipes it needs first. Follow the book and every dish gets made in order.

### Ref (dbt ref)
**Meaning:** In dbt, a function's declaration that one model depends on another, so the DAG builds itself. Using ref instead of raw table names keeps lineage and environments correct.
**Usage:** "Never hardcode table names: use ref so dev and prod resolve correctly."
**Related:** dbt, DAG, Lineage
**Plain:** In dbt, writing ref with another model's name declares that this model depends on it, so the build order works itself out. Using it instead of typing table names keeps tracking and test-versus-live setups correct.
**Simple:** A recipe says "use the sauce from page 12" instead of naming a store-bought jar, so whoever cooks makes the sauce first.

### Data quality (DQ)
**Meaning:** Fitness of data for its use, measured by checks on freshness, completeness, uniqueness, validity and consistency. Quality is a property of a dataset in context.
**Usage:** "Data quality checks gate the publish step: no green checks, no table."
**Related:** Data contract, Anomaly detection, Great Expectations
**Plain:** How well data fits its purpose, measured by checks on whether it is recent, complete, free of duplicates, valid and consistent. The same data can be good enough for one use but not another.
**Simple:** A class list missing three students works for a pizza count but not for printing report cards.

### Great Expectations (data validation framework)
**Meaning:** A Python framework for expressing data expectations as declarative checks and generating validation reports. It is the common open-source DQ toolkit.
**Usage:** "Encode the Great Expectations suite so bad loads fail before publishing."
**Related:** Data quality, Data contract, Expectations
**Plain:** A Python tool where you write down what your data should look like as simple rules, then run them to produce a report on what passed or failed. It is a common free tool for checking data.
**Simple:** A packing checklist: passport, charger, socks. You tick through the suitcase and get a list of what's missing.

### Expectation (data check)
**Meaning:** A single declarative assertion about data, such as column not null or values in a set. Suites of expectations are the executable data contract.
**Usage:** "Add an expectation that revenue is never negative."
**Related:** Great Expectations, Data quality, Test
**Plain:** A single written rule about data, such as "this column is never empty" or "values must come from this list." Groups of these rules act as a runnable agreement about the data.
**Simple:** "Every pizza order must have an address." An order with a blank address gets flagged.

### Anomaly detection (data anomalies)
**Meaning:** Statistical or rule-based detection of unexpected values, volumes or distributions in pipeline outputs. It catches silent upstream changes early.
**Usage:** "Volume anomaly detection paged us before the dashboard did."
**Related:** Data quality, Drift monitoring, Alerting
**Plain:** Spotting unexpected values, amounts or patterns in a pipeline's output, using statistics or rules. It catches quiet changes in upstream sources early.
**Simple:** A shop usually sells about 100 coffees a day. One day the report says 3, and an alert goes off.

### Freshness SLA (data SLA)
**Meaning:** A committed deadline for data availability, such as 'landed by 07:00 daily.' Pipelines alert against it like any SLO.
**Usage:** "The freshness SLA is 7 a.m.; the job has missed twice this week."
**Related:** SLA, Orchestration, Alerting
**Plain:** A promised deadline for when data will be ready, such as arriving by 7 a.m. each day. Pipelines raise an alert when the deadline is missed.
**Simple:** The newspaper promises delivery by 7 a.m. At 7:05 with no paper, you call them.

### Data freshness (staleness)
**Meaning:** How old the newest data in a dataset is. Stale data presented as current is a correctness bug, not a delay.
**Usage:** "Check freshness in the header: the table is three days stale."
**Related:** Freshness SLA, Cache invalidation, ETL
**Plain:** How old the newest data in a dataset is. Showing old data as if it were current is a mistake in the answer, not just a delay.
**Simple:** A weather app shows "sunny" from yesterday's update while it's pouring outside.

### Labeling (annotation)
**Meaning:** Human assignment of ground-truth labels to examples for training and evaluation. Label quality procedures decide whether the dataset is usable.
**Usage:** "Labeling guidelines matter more than the labeling tool."
**Related:** Annotation guideline, Inter-rater agreement, Ground truth
**Plain:** People attach the correct answer to examples, such as "cat" on a photo, so they can be used to train and test models. How carefully this is done decides whether the data is usable.
**Simple:** Volunteers tag thousands of photos "cat" or "dog" so an app can learn to sort pets.

### Annotation guideline (labeling guideline)
**Meaning:** The written instructions defining each label, edge cases and examples for annotators. Ambiguity here becomes label noise there.
**Usage:** "The annotation guideline grew examples for every disagreement class."
**Related:** Labeling, Label noise, Adjudication
**Plain:** Written instructions defining each label, tricky cases and examples for the people doing the labeling. Anything left unclear in them turns into inconsistent labels.
**Simple:** A rule sheet says whether a fox counts as "dog." Without it, half the taggers say yes and half say no.

### Adjudication (label adjudication)
**Meaning:** Resolving disagreements between annotators with a tie-breaking rule or senior reviewer. It produces the final label for contested examples.
**Usage:** "Route disagreements to adjudication instead of taking the first label."
**Related:** Annotation guideline, Inter-rater agreement, Ground truth
**Plain:** Settling disagreements between labelers using a tie-break rule or a senior reviewer. The result is the final label for examples people disagreed on.
**Simple:** Two judges disagree on whether the ball was in, so the head referee watches the replay and makes the final call.

### Active learning
**Meaning:** Iteratively selecting the examples a model is most uncertain about for human labeling. It maximizes label value per dollar spent.
**Usage:** "Active learning picked the 2k examples that moved the classifier most."
**Related:** Labeling, Uncertainty estimation, Human-in-the-loop
**Plain:** Repeatedly picking the examples a model is least sure about and sending those to people for labeling. This gets the most value from each label paid for.
**Simple:** A student asks the teacher only about the quiz questions they're unsure of, skipping the ones they already know.

### Weak supervision (programmatic labeling)
**Meaning:** Generating noisy labels from heuristics, rules or existing signals instead of hand labeling everything. Label functions vote and a model denoises them.
**Usage:** "Weak supervision labeled a million rows from five keyword heuristics."
**Related:** Labeling, Label noise, Snorkel-style functions
**Plain:** Producing rough labels from simple rules, shortcuts or existing signals instead of labeling everything by hand. Several rules vote, and a model combines their votes to clean up the mistakes.
**Simple:** Sorting emails by rules like "contains 'free money'" or "unknown sender." Each rule guesses spam, and the votes decide.

### Label function
**Meaning:** A heuristic labeling rule in weak supervision that votes on examples it can handle and abstains otherwise. Their agreement structure trains the denoising model.
**Usage:** "Each label function covers a slice; abstentions shrink as we add functions."
**Related:** Weak supervision, Labeling, Data programming
**Plain:** One simple rule that guesses a label for the examples it understands and stays silent on the rest. How these rules agree and disagree is used to train a model that combines them.
**Simple:** A rule says "has a tail and barks: dog." For a photo of a fish, it says nothing.

### Ground truth (gold labels)
**Meaning:** The best available correct labels, usually expert-produced or adjudicated, used for evaluation. It is treated as truth even when it contains human error.
**Usage:** "Score against expert ground truth, not last quarter's model output."
**Related:** Labeling, Golden set, Adjudication
**Plain:** The best available correct labels, usually made by experts or settled after disagreements, used to check a model's answers. They are treated as correct even though people may have made mistakes.
**Simple:** The teacher's answer key for a quiz. Students are graded against it, even if the key has one typo.

### Change data capture (CDC)
**Meaning:** Detecting row-level changes in a source system and streaming them downstream, instead of re-reading whole tables. It keeps replicas and lakes current cheaply.
**Usage:** "CDC from the orders database replaces the nightly full reload."
**Related:** Debezium, Incremental load, Hudi
**Plain:** Noticing each row that is added, changed or removed in a source database and sending just those changes onward, instead of re-reading whole tables. It keeps copies up to date cheaply.
**Simple:** Instead of rereading a whole group chat, you only read the new messages since you last checked.

### Debezium
**Meaning:** An open-source CDC connector that reads database transaction logs and publishes change events. It is the common engine behind CDC pipelines.
**Usage:** "Debezium streams WAL changes into Kafka tables in near real time."
**Related:** CDC, Kafka, Event streaming
**Plain:** A free tool that reads a database's internal record of changes and publishes each change as an event. It is the common engine behind change-tracking pipelines.
**Simple:** A clerk reads the shop's sales ledger as it's written and calls out each new sale to the warehouse.

### Full refresh (full reload)
**Meaning:** Rebuilding a target dataset from scratch by reading the complete source. Simple and correct, but expensive at scale: the fallback when incremental logic is doubtful.
**Usage:** "Fall back to a full refresh when the incremental job's logic cannot be trusted."
**Related:** Incremental load, Backfill, CDC
**Plain:** Rebuilding a dataset from scratch by reading all of the source data again. It is simple and reliably correct but costly for large data, so it's the fallback when updating only changes is in doubt.
**Simple:** Instead of fixing a messy bookshelf, you pull every book off and shelve them all again from the start.

### Incremental load (delta load)
**Meaning:** Loading only rows changed since the last run, keyed by an updated-at timestamp or CDC event. It is the efficient default for large tables.
**Usage:** "Incremental load by updated_at cut the nightly job from hours to minutes."
**Related:** Full refresh, CDC, Watermark (ingestion)
**Plain:** Each run copies only the rows that changed since the last run, found by a last-changed time or a change record. Big tables avoid being copied whole every time.
**Simple:** Instead of rephotographing your whole photo album each night, you only scan the three new pictures added today.

### Watermark: ingestion (high-water mark)
**Meaning:** The last processed timestamp or key used to slice the next incremental load. A watermark that jumps ahead silently skips late data.
**Usage:** "The watermark advanced past late-arriving rows; rerun with a lag buffer."
**Related:** Incremental load, Late data, Exactly-once
**Plain:** A saved marker records the last time or row already loaded, so the next load starts after it. If the marker jumps too far, late rows get skipped without warning.
**Simple:** A bookmark marks where you stopped reading. Someone moves it two chapters ahead, and you never read the pages in between.

### Late-arriving data
**Meaning:** Records that arrive after their event time has supposedly been processed, common in streaming and mobile uploads. Pipelines must handle restatements.
**Usage:** "Late-arriving data restates yesterday's totals by 0.4%."
**Related:** Watermark, Event time, Restatement
**Plain:** Records that show up after the time they belong to has already been counted, such as phone uploads sent later. Earlier totals then have to be recalculated.
**Simple:** A friend's phone was offline at the party and uploads its photos next week. The party album count has to change.

### Event time vs processing time
**Meaning:** Event time is when something happened; processing time is when the system saw it. Correct streaming aggregates on event time with watermarks.
**Usage:** "Aggregate by event time, or late phones will rewrite history daily."
**Related:** Late-arriving data, Watermark, Streaming
**Plain:** Event time is when something really happened; processing time is when the system received it. Counting by event time, with a rule for how long to wait, keeps totals correct.
**Simple:** Your step counter syncs tomorrow. Yesterday's steps should land on yesterday's chart, not today's.

### Data ingestion (landing)
**Meaning:** The step that brings raw data from sources into storage, ideally unchanged and complete. Ingestion correctness underwrites everything downstream.
**Usage:** "Land first, ask questions later: ingestion stores the raw payloads."
**Related:** ETL, ELT, Staging
**Plain:** The step that brings raw data from its sources into storage, ideally complete and unchanged. Every later step depends on this copy being right.
**Simple:** You dump every grocery bag onto the counter exactly as bought, before sorting anything into cupboards.

### Staging area (staging table)
**Meaning:** A temporary landing zone where raw or lightly cleaned data sits before modeling. It isolates messy source shapes from published tables.
**Usage:** "Clean in staging, publish only tested tables to prod schemas."
**Related:** Ingestion, ELT, Data modeling
**Plain:** A temporary holding place where raw or lightly cleaned data waits before it is shaped for use. It keeps messy source data away from the tables people read.
**Simple:** Mail piles up in a tray by the door. You sort it there before anything goes into the neat folders.

### Raw table (bronze layer)
**Meaning:** The minimally processed copy of source data in a lakehouse, kept append-only and untouched. Medallion architectures call it bronze.
**Usage:** "Bronze keeps the payload verbatim; silver does the cleaning."
**Related:** Medallion architecture, Silver layer, Gold layer
**Plain:** The first copy of source data in storage, kept almost untouched, with new records only added, never changed. In the bronze/silver/gold layering it is called bronze.
**Simple:** You keep every receipt in a shoebox exactly as received, never writing on them or throwing any away.

### Medallion architecture (bronze/silver/gold)
**Meaning:** A lakehouse layering pattern: bronze raw, silver cleaned and joined, gold aggregated for consumption. Each layer has stricter quality and schema guarantees.
**Usage:** "Medallion architecture keeps raw garbage quarantined in bronze."
**Related:** Raw table, Gold layer, Delta Lake
**Plain:** A way of storing data in three layers: bronze holds raw copies, silver holds cleaned and combined data, gold holds summaries ready to use. Each layer enforces stricter quality rules.
**Simple:** Muddy potatoes go in the bin, washed ones on the counter, and finished fries on the plate.

### Silver layer
**Meaning:** The cleaned, deduplicated, schema-enforced middle layer of a medallion architecture. It is where source quirks get fixed once.
**Usage:** "Fix types and dedupe in silver so gold stays simple."
**Related:** Medallion architecture, Bronze layer, Data quality
**Plain:** The middle layer in the bronze/silver/gold setup, where data is cleaned, duplicates removed and a fixed shape (column names and types) enforced. Source quirks are fixed here once.
**Simple:** Sorting a box of mixed socks: remove duplicates, pair them, fold them the same way, so the drawer stays tidy.

### Gold layer
**Meaning:** The consumption-ready aggregated layer of a medallion architecture, shaped for BI and ML features. It is the only layer most users touch.
**Usage:** "Gold tables are what the dashboard reads: nothing raw escapes bronze."
**Related:** Medallion architecture, Silver layer, Data mart
**Plain:** The top layer in the bronze/silver/gold setup, holding summarized data shaped for reports, charts and prediction features. Most users only ever read this layer.
**Simple:** The restaurant kitchen is hidden; guests only see the finished plate set on their table.

### Data mart
**Meaning:** A subject-specific slice of the warehouse serving one team or function, such as finance or growth. Gold tables and marts overlap heavily in practice.
**Usage:** "Finance reads its own mart; nobody queries raw silver directly."
**Related:** Gold layer, Data warehouse, Star schema
**Plain:** A slice of the company's central data store set up for one team or topic, such as finance. In practice it overlaps heavily with gold-layer tables.
**Simple:** A big library has a small shelf just for the cooking club, holding only the books they use.

### Reverse ETL
**Meaning:** Syncing warehouse data back out to operational tools: CRMs, ad platforms, product features. It closes the loop between analytics and action.
**Usage:** "Reverse ETL pushes the churn-risk segment to the CRM every morning."
**Related:** ELT, Activation, Data warehouse
**Plain:** Copying data from the central analysis store back into everyday work tools, such as sales contact lists or ad platforms. Insights then turn into actions.
**Simple:** A coach studies game footage, then writes the plays onto each player's wristband for the next match.

### Data activation
**Meaning:** Using modeled data operationally: sending audiences, personalizing, triggering workflows. Reverse ETL is the plumbing; activation is the purpose.
**Usage:** "Data activation is where the warehouse earns its keep in revenue terms."
**Related:** Reverse ETL, Personalization, Segmentation
**Plain:** Using prepared data in daily operations: picking customer groups, personalizing pages or starting automatic tasks. Moving the data is the plumbing; this is the purpose.
**Simple:** A shop's list of birthday customers is used to send each one a discount coupon on their day.

### Feature pipeline (training data pipeline)
**Meaning:** The pipeline that builds point-in-time-correct features for training and serving. It must apply the same logic offline and online.
**Usage:** "The feature pipeline uses point-in-time joins or training accuracy lies."
**Related:** Feature store, Point-in-time join, Training/serving skew
**Plain:** The steps that build the input values a prediction program learns from and later uses, using only facts known at each moment. Training and live use must compute them the same way.
**Simple:** A weather quiz uses only clues known that morning, never the afternoon's actual weather, both in practice and in the real game.

### Training/serving skew
**Meaning:** A mismatch between how features are computed in training and at serving time, degrading live performance versus offline metrics. Feature stores exist to kill it.
**Usage:** "Training/serving skew again: the offline job used end-of-day values."
**Related:** Feature store, Feature pipeline, Data leakage
**Plain:** A mismatch between how input values are calculated during training and how they are calculated in live use. Results in live use then come out worse than in testing.
**Simple:** You practice free throws with a light ball, then the real game uses a heavy one, and you keep missing.

### Object storage (blob storage, data lake storage)
**Meaning:** Cheap, durable, flat storage for files accessed over HTTP, the substrate of modern lakes. Lifecycle rules move old data to colder tiers automatically.
**Usage:** "Object storage holds 4 PB of Parquet at a fraction of block-storage cost."
**Related:** Data lake, Lifecycle policy, Cold storage
**Plain:** Cheap, durable storage that keeps whole files in one flat space, reached over the web. Rules can move old files to cheaper, slower storage automatically.
**Simple:** Like an online photo drive: you drop files in, each gets a name, and you fetch them by that name anytime.

### Lifecycle policy (storage tiering)
**Meaning:** Rules that automatically move data between hot, warm and archive tiers by age or access. It controls lake storage bills without manual janitor work.
**Usage:** "The lifecycle policy archives raw payloads after 400 days."
**Related:** Object storage, Retention, Cost optimization
**Plain:** Rules that move stored data between fast, slower and archive storage based on its age or how often it is used. Storage bills stay down without manual cleanup.
**Simple:** Summer clothes move from the closet to the attic in autumn, automatically, every year.

### Compaction (file compaction, binpacking)
**Meaning:** Merging many small files into fewer larger ones to restore scan performance in lakes. Uncompacted small files are the classic lake slowdown.
**Usage:** "Compaction runs hourly: the streaming writes made ten thousand tiny files."
**Related:** Parquet, Delta Lake, Small-file problem
**Plain:** Merging many small files into fewer large ones so reading the data becomes fast again. Lots of tiny files is the usual cause of slow data lakes (big shared file stores).
**Simple:** You tape fifty loose sticky notes into one notebook, so finding a note takes seconds instead of shuffling the pile.

### Small-file problem
**Meaning:** Performance collapse when a lake accumulates millions of tiny files, overwhelming metadata and compute. Compaction and batch writes are the cures.
**Usage:** "The small-file problem turned a one-second query into a four-minute one."
**Related:** Compaction, Object storage, Batch processing
**Plain:** Reading data slows down badly when storage fills with huge numbers of tiny files, because tracking and opening each one costs time. Merging files and writing bigger batches fixes it.
**Simple:** Finding a recipe takes forever because it's split across a thousand torn scraps instead of one cookbook.

### VACUUM (Delta/Iceberg cleanup)
**Meaning:** Deleting files no longer referenced by any live snapshot, reclaiming storage after overwrites and deletes. Running it too early breaks time travel.
**Usage:** "Vacuum with a 7-day retention so yesterday's snapshot still works."
**Related:** Delta Lake, Time travel, Retention
**Plain:** A cleanup command that deletes files no longer used by any saved version of a table, freeing space. Run too early, it breaks the ability to view older versions.
**Simple:** You toss old drafts to clear the drawer, then realize you can't reread last week's version anymore.

### Data difference (row-level diff, set comparison)
**Meaning:** Comparing two datasets row by row to quantify what changed between runs or versions. It is the basic trust check after any pipeline change.
**Usage:** "Diff the outputs row-level before promoting the new model version."
**Related:** Data quality, Regression test, Reconciliation
**Plain:** Comparing two versions of a dataset row by row to count and list what was added, removed or changed. It is the basic check after changing a data process.
**Simple:** A spot-the-difference puzzle: two pictures side by side, circling every change between them.

### Reconciliation (totals reconciliation)
**Meaning:** Checking that pipeline outputs tie out to independent source totals. It is the accountant's check that catches silent loss or duplication.
**Usage:** "Reconcile order counts against the source daily; alert on any gap."
**Related:** Data quality, Anomaly detection, Idempotency
**Plain:** Checking that a data process's output totals match totals counted separately from the original source. Gaps reveal rows that were lost or duplicated.
**Simple:** At closing, the cash in the drawer is counted and compared with the register's sales total.

### Lineage-aware impact analysis
**Meaning:** Using lineage to find every downstream consumer affected by a proposed schema or source change. It replaces 'hope we broke nothing' with a list.
**Usage:** "Impact analysis says six dashboards read that column: warn them first."
**Related:** Data lineage, Data contract, Change management
**Plain:** Following the recorded path of where data flows to list every report or table affected by a planned change. Teams get a list instead of guessing.
**Simple:** Before closing a road, the city checks its map for every bus route that uses it.

### Pipeline testing (data tests)
**Meaning:** Automated assertions on pipeline outputs: schemas, row counts, uniqueness, referential integrity. They run after each load, failing the publish step.
**Usage:** "Pipeline tests block the publish when the order ids stop being unique."
**Related:** Data quality, dbt tests, CI
**Plain:** Automatic checks on a data process's output, such as correct columns, row counts, no duplicate ids and valid links. A failing check stops the results from being published.
**Simple:** A bakery weighs every loaf before it leaves; any loaf too light stops the delivery van.

### dbt test
**Meaning:** A built-in dbt assertion on a model, such as unique, not_null or accepted_values. Failures stop deployment of the models downstream.
**Usage:** "dbt tests caught the duplicated primary keys before anyone queried it."
**Related:** dbt, Pipeline testing, Data quality
**Plain:** A built-in check in the dbt tool (a program that builds data tables), such as unique, not empty, or allowed values. A failure stops the tables that depend on it from deploying.
**Simple:** A form refuses to submit if two students share the same student number, so the class list never goes out wrong.

### Referential integrity (data)
**Meaning:** The guarantee that foreign keys point at existing dimension rows. Violations mean joins silently drop facts.
**Usage:** "Send fact rows with orphan keys to quarantine, not to prod."
**Related:** Dimension table, Fact table, Data quality
**Plain:** A rule that every reference from one table points to a row that really exists in another table. Broken references make combined results quietly lose rows.
**Simple:** An order lists customer number 57, but there is no customer 57 in the address book, so the parcel goes nowhere.

### Quarantine (bad-data quarantine)
**Meaning:** Isolating failed records into a holding table for inspection instead of blocking or silently dropping them. It makes failures visible and fixable.
**Usage:** "Send malformed rows to quarantine and alert on its growth rate."
**Related:** Data quality, Dead letter queue, Staging
**Plain:** Moving records that fail checks into a separate holding table for inspection, instead of stopping everything or quietly dropping them. Problems stay visible and can be fixed.
**Simple:** Bruised apples go into a side basket for checking, while good ones keep moving to the shelf.

### Dead letter queue (DLQ)
**Meaning:** A holding queue for messages that repeatedly fail processing, pulled out of the main flow. It prevents one poison record from halting a consumer.
**Usage:** "The poison message sat in the DLQ while the stream kept flowing."
**Related:** Quarantine, Kafka, Exactly-once
**Plain:** A side queue where messages that keep failing to process are moved. One broken message no longer stops the rest from being handled.
**Simple:** A letter with an unreadable address goes to a special bin, and the mail carrier keeps delivering everything else.

### Schema drift (source drift)
**Meaning:** Upstream sources changing shape (new columns, renamed fields, new event types) without notice. Drift handling is what separates pipelines from scripts.
**Usage:** "Schema drift broke the loader at 3 a.m.; land raw first, evolve later."
**Related:** Schema evolution, Data contract, Robustness
**Plain:** The data a source sends changes shape without warning, such as new, renamed or removed fields. A sturdy data process must notice and cope with it.
**Simple:** A shop's order form suddenly renames "Phone" to "Mobile", and the clerk's copying routine starts leaving numbers blank.

### Source system (upstream system)
**Meaning:** The application or feed a pipeline reads from: a transactional database, a vendor API, a sensor. Its change discipline sets your pipeline's fragility.
**Usage:** "The source system shipped a new enum value; downstream broke loudly, as designed."
**Related:** Data ingestion, CDC, Data contract
**Plain:** The app, outside service or sensor that a data process reads from. How carefully it manages its own changes decides how often the data process breaks.
**Simple:** A river is the town's water source; if upstream floods or dries up, every tap downstream notices.

### Operational data store (ODS, landing zone)
**Meaning:** (For pipelines) The first managed landing area for ingested data, cleaned enough to query but not yet modeled. It is the staging concept at platform scale.
**Usage:** "Land in the ODS with source keys intact; model from there."
**Related:** Staging, Data lake, Ingestion
**Plain:** The first managed place where incoming data lands, cleaned enough to search but not yet reshaped for analysis. It is a staging area at a larger, shared scale.
**Simple:** An airport arrivals hall: everyone has landed and passed customs, but nobody has left for their destination yet.

### Data platform (lakehouse platform)
**Meaning:** The shared infrastructure (storage, compute, catalogs, orchestration, governance) that all data products build on. It is the paved road for data work.
**Usage:** "The data platform team owns the catalog and the compaction jobs."
**Related:** Lakehouse, Catalog, Governance
**Plain:** The shared base of storage, computing power, indexes, scheduling and access rules that all data projects build on. Teams reuse it instead of building their own.
**Simple:** A city's roads, water and power lines: every new house just plugs in instead of digging its own well.

### Data catalog
**Meaning:** A searchable inventory of datasets with owners, schemas, lineage and quality status: the map of the data estate. Discoverability and trust live here.
**Usage:** "If it is not in the catalog, nobody will find it or trust it."
**Related:** Data platform, Metadata, Lineage
**Plain:** A searchable list of all datasets showing owners, structure, origins and quality status. People use it to find data and decide whether to trust it.
**Simple:** A library's search screen shows each book, where it sits, who lent it, and whether pages are missing.

### Unity Catalog / catalog-service (central metadata service)
**Meaning:** A centralized governance and discovery layer recording tables, columns, lineage and access policies across engines. It is where 'who can read what' is actually enforced.
**Usage:** "Register the tables in the catalog service so policies apply uniformly."
**Related:** Data catalog, Governance, Access control
**Plain:** A central service that records every table, column, data origin and access rule across all tools. It is where decisions on who can read what are actually enforced.
**Simple:** One front desk keeps the building's guest list; every door checks with it before letting anyone in.

### Compute separation (storage/compute disaggregation)
**Meaning:** Storing data in object storage while compute clusters scale independently. It is the architectural bet behind modern lakes and cloud warehouses.
**Usage:** "Storage/compute separation let us park cheap storage and burst compute at month-end."
**Related:** Object storage, Data warehouse, Lakehouse
**Plain:** Data sits in separate storage, while the machines that process it can be added or removed on their own. Storage and computing power grow or shrink independently.
**Simple:** A library keeps its books in one place, and you rent more reading rooms only during exam week.

### Query engine (analytics engine)
**Meaning:** The distributed SQL executor that reads lake/warehouse files: engines differ in pruning, caching and cost. The same table can cost 10x on different engines.
**Usage:** "Pick the query engine by the scan cost, not the logo."
**Related:** Parquet, Partitioning, Warehouse
**Plain:** The program that runs database questions (queries) across many machines over stored data files. Engines differ in how well they skip unneeded data and reuse results, so cost varies widely.
**Simple:** Two delivery services bring the same package; one takes a shortcut and charges less, the other drives every street.

### Cost per query (query cost telemetry)
**Meaning:** Tracking compute spend per query or pipeline run, attributed to teams. Without it, warehouse bills grow by mystery.
**Usage:** "Tag every query with owner so cost per query shows up in the review."
**Related:** FinOps, Partitioning, Object storage
**Plain:** Tracking how much computing money each query or data run spends, credited to the team that ran it. Without it, the bill grows and nobody knows why.
**Simple:** A shared phone bill lists every call by name, so everyone sees who ran up the charges.

### Data observability
**Meaning:** Monitoring freshness, volume, schema and quality signals across pipelines with alerting. It is the SRE discipline applied to data.
**Usage:** "Data observability paged on the volume drop before any human noticed."
**Related:** Anomaly detection, Freshness SLA, Data lineage
**Plain:** Watching data processes for freshness, amount, structure and quality, with alerts when something looks off. It applies the same monitoring used for websites to data.
**Simple:** A fridge alarm beeps when the door stays open or the temperature rises, before the milk spoils.

### Data incident (pipeline incident)
**Meaning:** A production data failure: stale, wrong or missing data breaking consumers. Postmortems and regression tests are its required paperwork.
**Usage:** "The data incident postmortem added three checks to the suite."
**Related:** Data observability, Regression test, Incident management
**Plain:** A production failure where data is outdated, wrong or missing, breaking the reports or apps that use it. Afterward, a written review and new checks are expected.
**Simple:** The cafeteria menu screen shows last week's meals, and everyone lines up for food that isn't there.

### data cleaning (data wrangling, data cleansing)
**Meaning:** Fixing raw data before analysis or training: handling missing values, removing duplicates, correcting types and formats, normalizing units and filtering outliers or bad records. It typically takes much of a data project's time.
**Usage:** "Half the 'users' were test accounts, so data cleaning came before any modeling."
**Related:** Data profiling (dataset profiling), exploratory data analysis (EDA), ETL
**Plain:** Data cleaning means fixing messy data, like removing duplicates, filling gaps and correcting errors, before using it.
**Simple:** Like washing and sorting vegetables before cooking: bruised and duplicate ones go, the rest get trimmed.

### OLAP vs OLTP
**Meaning:** OLTP (online transaction processing) handles many small, concurrent reads and writes of individual records; OLAP (online analytical processing) runs large scans and aggregations over historical data. They usually use different storage layouts and systems.
**Usage:** "Don't run that report on the OLTP database; query the warehouse."
**Related:** data warehouse, columnar storage, row-oriented storage
**Plain:** OLTP systems handle everyday actions like orders and payments one by one. OLAP systems analyze large amounts of past data for reports. Each is built for its job.
**Simple:** A shop till ringing up each sale versus the accountant totalling a year of receipts.

### pandas (Python DataFrame library)
**Meaning:** The standard Python library for in-memory tabular data, built around the DataFrame, a table of labeled columns with vectorized operations for filtering, joining, grouping and reshaping.
**Usage:** "It's only a few million rows, so pandas handles it; no need for Spark."
**Related:** DataFrame, Jupyter notebook, Spark (Apache Spark)
**Plain:** pandas is a popular Python tool for working with tables of data, like a spreadsheet you control with code.
**Simple:** Like a spreadsheet where every sort and filter is a written step you can rerun.

### Spark (Apache Spark, PySpark)
**Meaning:** A distributed data processing engine that runs SQL, DataFrame and machine learning jobs in parallel across a cluster, keeping intermediate data in memory where possible. PySpark is its Python API.
**Usage:** "The join shuffles 2 TB, so the Spark job needs more executors."
**Related:** pandas (Python DataFrame library), data lake, ETL
**Plain:** Spark is a tool for processing huge amounts of data by splitting the work across many computers at once.
**Simple:** Like splitting a giant stack of forms among a hundred clerks, then combining their totals.

### Apache Arrow (Arrow columnar format)
**Meaning:** A language-independent in-memory columnar data format and set of libraries that lets processes and tools share tabular data without serialization or copying, used widely by dataframes, query engines and data transfer protocols.
**Usage:** "Return Arrow record batches so the dataframe library can read them zero-copy."
**Related:** Parquet, columnar storage, zero-copy, dataframe
**Plain:** A standard way to lay out tables of data in memory so different programs can share it instantly without converting it.
**Simple:** Like shipping containers of a standard size that any port's cranes can lift without repacking.

### Avro and ORC (data file formats)
**Meaning:** Two big-data serialization formats: Avro is row-oriented with a schema stored with the data and strong support for schema evolution, common in streaming; ORC is columnar with compression and indexes, optimised for analytic queries.
**Usage:** "Kafka messages are Avro with a schema registry, and the warehouse tables land as ORC."
**Related:** Parquet, Backward compatibility (schema), schema registry, columnar storage
**Plain:** Two file types for storing large amounts of data: one stores records one after another, the other stores each column together for fast analysis.
**Simple:** Like filing customer forms one per folder versus keeping one list of all names and another of all addresses.

### CSV and JSON Lines (JSONL, NDJSON)
**Meaning:** Plain-text interchange formats for datasets: CSV stores rows as comma-separated values with an optional header; JSON Lines stores one JSON object per line, supporting nesting and easy streaming and appending.
**Usage:** "Export the eval set as JSONL, one example per line, so we can stream it."
**Related:** JSON, Parquet, ETL (extract, transform, load), serialization
**Plain:** Simple text file types for data: one stores rows with commas between values, the other stores one structured record per line.
**Simple:** Like a shopping list with commas between items, versus one filled-in index card per line.

### data versioning (dataset versioning, DVC)
**Meaning:** Tracking versions of datasets and model files alongside code, usually by storing content hashes in Git and the large files in object storage. Tools such as DVC let any commit reproduce the exact data a model was trained on.
**Usage:** "Pin the training set with DVC so we can check out the exact data behind last month's model."
**Related:** experiment tracking (ML/simulation run tracking concepts), Data lineage, Model registry
**Plain:** Keeping a history of every version of a data set, the way code history is kept. You can go back and get the exact data used at any point.
**Simple:** Like saving "report_v1", "report_v2" and so on, but done automatically for huge data files, so nothing gets overwritten.

### Apache Flink (Flink)
**Meaning:** An open-source distributed engine for stateful processing of unbounded and bounded data streams, with event-time windows, exactly-once state via checkpoints, and low latency. Commonly paired with Kafka for real-time pipelines.
**Usage:** "We moved the fraud features from hourly Spark jobs to a Flink job reading straight off Kafka."
**Related:** Streaming (stream processing), Kafka (event streaming platform), Exactly-once processing, Event time vs processing time
**Plain:** A software system that processes data continuously as it arrives, keeping running totals and memory between events, across many machines.
**Simple:** Like a cashier who updates the day's sales total with every purchase, instead of counting all receipts at closing time.

### Hadoop (HDFS, MapReduce)
**Meaning:** The open-source big-data stack built on HDFS, a distributed file system that splits files into replicated blocks across commodity machines, and MapReduce, a batch model of map and reduce steps. YARN schedules the jobs; Spark has largely replaced MapReduce.
**Usage:** "The legacy reports still run as MapReduce jobs on the old Hadoop cluster."
**Related:** Spark (Apache Spark, PySpark), Batch processing, Data lake, Shuffle (distributed shuffle)
**Plain:** An older but influential system for storing and processing very large amounts of data by spreading files and work across many cheap computers.
**Simple:** Like splitting a giant library census among hundreds of volunteers, each counting one shelf, then adding up their tallies.

### idempotent pipeline (rerunnable pipeline)
**Meaning:** A data pipeline whose runs can be repeated for the same input or time window without duplicating or corrupting output, typically by overwriting partitions or using merge/upsert keys instead of blind appends. It makes retries and backfills safe.
**Usage:** "Make the job overwrite the day's partition so the pipeline stays idempotent when Airflow retries it."
**Related:** Idempotency, Backfill, Exactly-once processing, Partitioning (data partitioning, partition pruning)
**Plain:** A data process that can be run again for the same day or batch without creating duplicate records. Rerunning it gives the same result.
**Simple:** Like redoing a jigsaw on its own board: doing it twice still leaves exactly one finished puzzle, not two stacked.

### Polars / DuckDB (single-node analytics engines)
**Meaning:** Polars is a fast DataFrame library written in Rust with lazy, multi-threaded query execution; DuckDB is an in-process columnar SQL database for analytics. Both process large files like Parquet on one machine, often replacing pandas or a small cluster.
**Usage:** "Don't spin up Spark for 20 GB of Parquet; DuckDB will query it on your laptop in seconds."
**Related:** pandas (Python DataFrame library), Parquet, Columnar storage, OLAP vs OLTP
**Plain:** Two modern tools for quickly analyzing big tables of data on a single computer, without needing a cluster of servers.
**Simple:** Like a powerful kitchen blender that handles a party's worth of smoothies, so you don't need to rent a commercial kitchen.

### semantic layer (metrics layer)
**Meaning:** A shared layer between the warehouse and BI tools that defines business metrics, dimensions and joins once in code, so every dashboard and query computes "revenue" or "active user" the same way.
**Usage:** "Define net revenue in the semantic layer instead of rewriting the SQL in every dashboard."
**Related:** Data warehouse, dbt (data build tool), Dimension table (dim table), Data contract
**Plain:** One agreed place where a company writes down exactly how each business number is calculated, so every report shows the same answer.
**Simple:** Like a shared recipe book for a restaurant chain, so every branch makes the same "house salad" the same way.

### shuffle (distributed shuffle)
**Meaning:** The step in distributed processing that redistributes records across workers by key over the network, so rows with the same key land together for a join, group-by or sort. It is usually the most expensive stage of a Spark job.
**Usage:** "The job is slow because of a huge shuffle on user_id; broadcast the small table instead."
**Related:** Spark (Apache Spark, PySpark), skew (data skew, key skew), broadcast join (map-side join), hash join
**Plain:** When many computers share a data job, a shuffle moves each record to the computer responsible for its group, so related records end up together.
**Simple:** Like mail carriers swapping letters at the sorting office so each carrier ends up with every letter for their own street.

### windowing (tumbling, sliding, session windows)
**Meaning:** Grouping an unbounded stream into finite windows for aggregation: tumbling windows are fixed and non-overlapping, sliding (hopping) windows overlap, and session windows close after a gap of inactivity. Watermarks decide when a window is complete.
**Usage:** "Use a five-minute tumbling window for counts and a 30-minute session window for user visits."
**Related:** Streaming (stream processing), Event time vs processing time, Apache Flink (Flink)
**Plain:** Splitting a never-ending flow of events into time chunks, such as every five minutes, so you can count or total each chunk.
**Simple:** Like counting cars passing your window: you jot a total every five minutes instead of tracking an endless list.

### broadcast join (map-side join)
**Meaning:** A distributed join where a small table is copied in full to every worker, so each worker joins it locally against its partition of the large table. It avoids shuffling the large table but fails if the small side does not fit in memory.
**Usage:** "The country table is tiny, so hint a broadcast join and skip the shuffle."
**Related:** shuffle (distributed shuffle), hash join, Spark (Apache Spark, PySpark)
**Plain:** A way to combine a big table with a small one across many computers: each computer gets its own full copy of the small table.
**Simple:** Like giving every cashier a printed price list instead of having them all phone the manager for each item.

### data mesh
**Meaning:** An organizational approach to analytics data where domain teams own and publish their data as products, supported by a self-serve platform and federated governance, instead of a central data team owning one pipeline for everything.
**Usage:** "Under data mesh, the payments team owns the payments tables and their quality SLAs."
**Related:** data product, Data contract, Data catalog, Data platform (lakehouse platform)
**Plain:** A way of organizing company data where each team that creates data is responsible for sharing it well with everyone else, instead of one central team.
**Simple:** Like a food market where each stall owner runs and labels their own stall, rather than one store stocking everything.

### data product
**Meaning:** A curated dataset or data service published for others to consume, with a named owner, documentation, schema, quality guarantees and access rules. It is the unit of ownership in a data mesh.
**Usage:** "Treat the customer table as a data product: document it, version the schema and own the freshness SLA."
**Related:** data mesh, Data contract, Data catalog
**Plain:** A set of data that a team prepares for others to use, with an owner, instructions and promises about quality, like a finished product.
**Simple:** Like a packaged sandwich with a label, ingredients list and use-by date, instead of loose ingredients in a fridge.

### cloud data warehouse (Snowflake, BigQuery, Redshift)
**Meaning:** A fully managed, columnar analytical database offered as a cloud service, separating storage from elastically scaled compute and billing by usage. Snowflake, BigQuery and Redshift are the common examples.
**Usage:** "The dashboard query scanned 3 TB in BigQuery; add a partition filter before it runs every hour."
**Related:** Data warehouse, Columnar storage, OLAP vs OLTP, Lakehouse
**Plain:** A rented online database built for analyzing huge amounts of business data, where the provider runs the machines and you pay for what you use.
**Simple:** Like using a laundromat's big machines when needed instead of buying and maintaining your own industrial washer.

### snowflake schema
**Meaning:** A dimensional model where dimension tables are normalized into further sub-dimension tables, so the diagram branches like a snowflake around the fact table. It saves redundancy at the cost of more joins than a star schema.
**Usage:** "We flattened the snowflake schema back into a star because analysts kept writing five-way joins."
**Related:** Star schema, Fact table, Dimension table (dim table), Data modeling (dimensional modeling)
**Plain:** A way of laying out tables for reporting where descriptive details are split into extra linked tables, which avoids repetition but adds lookups.
**Simple:** Like an address book that stores only a city name, with a separate card listing each city's region and country.

### stateful stream processing
**Meaning:** Stream processing where operators keep state across events, such as running counts, joins or deduplication sets, stored in a fault-tolerant state backend and restored from checkpoints after failure. It enables real-time aggregation and pattern detection.
**Usage:** "Dedup needs stateful stream processing: keep seen IDs per key with a 24-hour TTL."
**Related:** Streaming (stream processing), Apache Flink (Flink), Exactly-once processing, windowing (tumbling, sliding, session windows)
**Plain:** Processing a live flow of events while remembering what came before, such as a running total, so each new event can be judged in context.
**Simple:** Like a scorekeeper at a match who remembers the score so far, rather than only noting each new goal.

### Trino (distributed SQL query engine)
**Meaning:** An open-source SQL engine that queries data where it lies, in data lakes, databases and other sources, without storing it itself. It grew out of Presto and suits interactive analytics and joins across systems.
**Usage:** "Join the Iceberg table with the Postgres customer table in Trino, no copy needed."
**Related:** query engine, data lake, Iceberg, foreign data wrapper
**Plain:** A program that can ask questions across many data stores at once without moving the data.
**Simple:** An interpreter in a meeting: speaks with everyone but keeps no files.

### ClickHouse
**Meaning:** An open-source, column-oriented database for analytics that aggregates billions of rows quickly and accepts high insert rates. It is made for append-heavy data in large batches, not for many single-row updates or transactions.
**Usage:** "Move the event dashboard from Postgres to ClickHouse and insert in batches."
**Related:** columnar storage, OLAP vs OLTP, cloud data warehouse, materialized view
**Plain:** A database built for adding up enormous amounts of data very fast.
**Simple:** A counting machine for coins: unbeatable for totals, useless for finding one specific coin.

### managed ingestion tools (Fivetran, Airbyte)
**Meaning:** Products with ready-made connectors that copy data from apps and databases into a warehouse on a schedule and handle schema changes. They save building and maintaining API scripts, but usage-based pricing can grow with the volume.
**Usage:** "Don't write a CRM sync, use Airbyte and spend the time on the models."
**Related:** ELT, data ingestion, change data capture, schema drift
**Plain:** Ready-made services that copy data from your apps into one central place.
**Simple:** A removals firm that already knows the way to every building in town.

### DuckLake
**Meaning:** An open lakehouse format from the DuckDB team that stores table metadata in a regular SQL database and the data in Parquet files. Commits become database transactions instead of many small metadata files. Version 1.0 appeared in April 2026.
**Usage:** "With DuckLake the catalog is just our Postgres, no extra metadata files on S3."
**Related:** Iceberg, lakehouse, DuckDB, Parquet
**Plain:** A way to manage big data files with an ordinary database keeping track of them.
**Simple:** One tidy ledger at the front desk, not sticky notes on every box.

### SQLMesh
**Meaning:** An open-source framework for SQL data transformations that parses the SQL, tracks which model versions changed and builds virtual development environments without copying all data. It is an alternative to dbt and now a Linux Foundation project.
**Usage:** "SQLMesh shows that only two downstream models need rebuilding."
**Related:** dbt, column lineage, backfill, incremental load
**Plain:** A tool for managing data calculations that knows exactly what must be redone after a change.
**Simple:** A spreadsheet that recalculates only the cells affected by your edit.

### merge-on-read vs copy-on-write (deletion vectors)
**Meaning:** Two ways for lake tables to handle updates. Copy-on-write rewrites the affected files, so reads stay fast. Merge-on-read only records the changes, for example in deletion vectors, so writes are cheap but reads must combine them until compaction.
**Usage:** "The CDC table gets updates every minute, so use merge-on-read and compact hourly."
**Related:** table format, compaction, Hudi, write amplification
**Plain:** Either rewrite the file at every change, or note the change and combine it when reading.
**Simple:** Reprint the whole menu at each price change, or stick on labels until the next print run.

### data vault (hubs, links, satellites)
**Meaning:** A warehouse modelling method that splits data into hubs for business keys, links for relationships and satellites for descriptive history. It records changes fully and adds sources easily, but creates many tables and needs a simpler layer on top for reporting.
**Usage:** "Keep the raw history in the data vault and build star schemas on top for the dashboards."
**Related:** star schema, slowly changing dimension, data modeling, data mart
**Plain:** A way to store business data that keeps all history and copes well with new sources.
**Simple:** Card boxes for people, for deals between them and for details, where every change adds a card and none is thrown away.

### one big table (OBT, wide table)
**Meaning:** A modelling style that joins facts and dimensions into one wide, denormalized table so that analysts rarely need joins. Works well on columnar engines, but changed attributes mean rebuilding it and definitions get duplicated.
**Usage:** "The dashboard only needs orders, so give them one big table."
**Related:** star schema, denormalization, columnar storage, semantic layer
**Plain:** Everything in one wide table, so nobody has to combine several.
**Simple:** A one-pot dish: simple to serve, but you cannot swap just the potatoes.

### conformed dimension (shared dimension)
**Meaning:** A dimension, such as customer or date, defined once and used identically by several fact tables or data marts. Only then can numbers from sales and support be compared side by side.
**Usage:** "Sales and support count customers differently, we need a conformed customer dimension."
**Related:** dimension table, fact table, data mart, master data management
**Plain:** One shared definition, such as who counts as a customer, that every report uses.
**Simple:** Clocks in all stations set to the same time.

### additive measure (semi-additive measure)
**Meaning:** A figure in a fact table that can be summed across every dimension, such as revenue. Semi-additive ones, such as stock level, cannot be summed over time, and ratios cannot be summed at all.
**Usage:** "You summed the daily balances, but that's a semi-additive measure, take the last value."
**Related:** fact table, grain, aggregate function, semantic layer
**Plain:** Some numbers can simply be added up, others give nonsense if you do.
**Simple:** Daily takings add up over a week. Daily body weight does not.

### master data management (MDM, golden record)
**Meaning:** Processes and systems that keep one agreed, clean version of core business data such as customers and products across all applications. The merged best version is called the golden record.
**Usage:** "Three systems, three addresses: MDM has to decide which one goes into the golden record."
**Related:** entity resolution, data steward, conformed dimension, data governance
**Plain:** Making sure the whole company uses the same correct data about a customer or product.
**Simple:** One family address book, not five phones with different numbers for grandma.

### entity resolution (record linkage, identity resolution)
**Meaning:** Deciding which records in one or more sources refer to the same real person, company or thing, although names and spellings differ. Matching too loosely merges different people; matching too strictly leaves duplicates.
**Usage:** "Entity resolution merged two people with the same name and birthday, raise the threshold."
**Related:** master data management, deduplication, fuzzy search, false positive
**Plain:** Working out that two entries in a list are really the same person.
**Simple:** Realising that Bob from the gym and Robert from work are one man.

### data silo
**Meaning:** Data held in one department's system that others cannot find or use, because of missing interfaces, formats or ownership. It leads to duplicate work and contradictory numbers.
**Usage:** "Support tickets are a data silo, product never sees them."
**Related:** data mesh, data catalog, data warehouse, reverse ETL
**Plain:** Useful information stuck in one team where nobody else can get at it.
**Simple:** Every flatmate buys salt because nobody looks in the others' cupboards.

### data swamp
**Meaning:** A data lake that has filled up with undocumented, unowned and unreliable data, so nobody can find or trust anything. A catalog, clear owners and quality checks prevent it.
**Usage:** "Without owners per table this lake will be a data swamp by summer."
**Related:** data lake, data catalog, data governance, data quality
**Plain:** A big data store so messy that nobody can use it any more.
**Simple:** An attic where everything was just put down for now.

### zero-ETL
**Meaning:** A cloud provider feature that replicates operational data into an analytics system continuously without a self-built pipeline. The work does not vanish: modelling and cleaning still happen afterwards, and it usually ties you to one vendor's services.
**Usage:** "Zero-ETL gets the orders into the warehouse, but we still need the transformation models."
**Related:** change data capture, ELT, OLAP vs OLTP, vendor lock-in
**Plain:** The data arrives in the analysis system by itself, with no copying process to build.
**Simple:** Groceries get delivered to the door, but dinner still has to be cooked.

### streaming database (Materialize, RisingWave)
**Meaning:** A database that keeps the results of SQL queries continuously up to date as new events arrive, instead of recomputing them on request. It suits live dashboards and alerts; the running state costs memory or storage.
**Usage:** "Define it as a view in the streaming database and the fraud score updates within a second."
**Related:** materialized view, stream processing, Apache Flink, change data capture
**Plain:** A database whose answers update themselves as new data comes in.
**Simple:** A scoreboard that is always current, compared with counting the goals whenever someone asks.

### HyperLogLog (approximate distinct count)
**Meaning:** A probabilistic algorithm that estimates how many distinct values a dataset contains with a few kilobytes of memory and a small error. Sketches from different days can be merged, which exact counts do not allow.
**Usage:** "Store a HyperLogLog sketch per day so we can get monthly unique users without rescanning."
**Related:** cardinality, bloom filter, aggregate function, Redis data structures
**Plain:** A trick for estimating how many different visitors there were without keeping a full list.
**Simple:** If someone reports ten heads in a row, you can guess they have been flipping coins for a long time.
