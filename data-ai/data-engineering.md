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

### data ingestion connector (source and sink connector)
**Meaning:** A prebuilt component that moves data between a platform and an external system: a source connector reads from something like a database or API, and a sink connector writes to a destination. It handles authentication, incremental progress and retries, so teams configure instead of code.
**Usage:** "There's already a Postgres source connector, don't write a custom script."
**Related:** Kafka Connect, change data capture, ETL
**Plain:** A ready-made plug that brings data in from one system or sends it out to another.
**Simple:** Like a travel adapter: you don't rewire your charger, you pick the adapter that fits that country's socket.

### Kafka Connect
**Meaning:** Apache Kafka's framework for running source and sink connectors that copy data between Kafka and external systems. Connectors are configured with JSON or properties files, and a distributed cluster of workers shares their tasks and recovers from failures.
**Usage:** "Deploy the S3 sink through Kafka Connect and let the workers balance the tasks."
**Related:** data ingestion connector, change data capture, broker, Debezium
**Plain:** A part of Kafka, a system for passing streams of data, that moves data in and out without custom programs.
**Simple:** A team of movers that keeps carrying boxes from the database to storage, and another mover steps in if one drops out.

### Kafka Streams (ksqlDB)
**Meaning:** Kafka Streams is a Java library for filtering, joining and aggregating Kafka data inside your own application, with local state backed up to Kafka. ksqlDB, from Confluent, lets you express similar stream processing as SQL statements.
**Usage:** "A small Kafka Streams app can do that windowed count, no need for a Flink cluster."
**Related:** stream processing, Apache Flink, consumer lag
**Plain:** Tools for working on data while it flows through Kafka, such as keeping a running total of orders.
**Simple:** Like a cashier updating the day's total with every sale, not adding up all the receipts at night.

### producer and consumer
**Meaning:** In event streaming, a producer is a program that writes records to a topic and a consumer is one that reads them at its own pace. Neither needs to know the other, and consumers in one group share a topic's partitions.
**Usage:** "The producer is fine, it's the consumer that can't keep up."
**Related:** broker, consumer lag, partition key, consumer group
**Plain:** One program sends messages into a stream and another picks them up, without the two talking directly.
**Simple:** A baker keeps putting bread on a shelf, and customers take loaves whenever they're ready.

### broker (Kafka broker)
**Meaning:** A Kafka server that stores topic partitions on disk and serves produce and fetch requests. A cluster spreads partitions and their replicas across several brokers, so another replica can take over as leader when one fails.
**Usage:** "One broker's disk is nearly full, check the retention settings and rebalance partitions."
**Related:** producer and consumer, partition, replication
**Plain:** A server in the middle that receives messages, keeps them safely and hands them to whoever reads them.
**Simple:** Several drop-off lockers hold parcels, each with copies elsewhere, so one broken locker doesn't lose anything.

### partition key (message key)
**Meaning:** A value attached to a streamed record that decides its partition, usually by hashing. Records with the same key land in the same partition and keep their order. A key with very uneven traffic overloads one partition.
**Usage:** "Key the events by customer ID so each customer's updates arrive in order."
**Related:** partition, data skew, producer and consumer, log compaction
**Plain:** A label on each message that sends all messages with the same label down the same lane, keeping their order.
**Simple:** At airport check-in, everyone in one family goes to the same desk, so their bags are handled together in turn.

### consumer lag
**Meaning:** The number of records between the latest one in a partition and the position a consumer group has committed. Growing lag means consumers process slower than producers write, risking stale results or data expiring before it is read.
**Usage:** "Consumer lag has been climbing since the deploy, add instances or fix the slow handler."
**Related:** producer and consumer, backpressure, offset, retention
**Plain:** How far behind a reading program is compared with the newest messages arriving.
**Simple:** Your unread email count: if mail arrives faster than you read it, the pile keeps growing.

### consumer rebalance
**Meaning:** The reassignment of partitions among members of a consumer group when a member joins, leaves or stops responding, or partitions change. Processing can pause during it, and offsets committed too late may cause records to be processed again.
**Usage:** "Every deploy triggers a consumer rebalance and a lag spike."
**Related:** consumer group, producer and consumer, offset commit
**Plain:** When the team of readers changes, the work is divided up again among whoever is there.
**Simple:** One waiter goes home, so the others split that waiter's tables and pause briefly to agree who takes which.

### log compaction (compacted topic)
**Meaning:** A Kafka cleanup policy that keeps at least the latest record for each key and eventually discards older ones, instead of deleting by age alone. It suits topics that represent current state. A null value marks a key for deletion.
**Usage:** "Make the customer profile topic compacted so a new service can rebuild current state from it."
**Related:** partition key, retention, change data capture, tombstone record
**Plain:** The stream keeps the newest version of each item and throws away outdated ones after a while.
**Simple:** An address book where only each friend's latest address is kept and old ones are crossed out.

### Redpanda and Pulsar (Kafka alternatives)
**Meaning:** Two other event streaming platforms. Redpanda is a Kafka API compatible broker written in C++ that runs without a JVM. Apache Pulsar separates serving brokers from storage in Apache BookKeeper and has its own protocol.
**Usage:** "Our clients already speak Kafka, so Redpanda is easier to trial than Pulsar."
**Related:** broker, Kafka, event streaming
**Plain:** Other systems for passing streams of data around, which teams compare with the popular one called Kafka.
**Simple:** Like different delivery companies: both move parcels, but one accepts your existing shipping labels and the other has its own.

### Kinesis and Pub/Sub (cloud streaming services)
**Meaning:** Managed messaging services: Amazon Kinesis Data Streams on AWS and Pub/Sub on Google Cloud. The provider runs the servers. Kinesis is organized into shards, while Pub/Sub uses topics and subscriptions, and their ordering and retention rules differ.
**Usage:** "We're all on AWS, so just use Kinesis instead of running Kafka ourselves."
**Related:** event streaming, producer and consumer, managed service
**Plain:** Services you rent from Amazon or Google to move streams of messages without running the machinery yourself.
**Simple:** Renting a mailbox service instead of building and staffing your own mail room.

### event
**Meaning:** An immutable record that something happened, such as an order placed, with a time, identifiers and details. In data pipelines it is the basic unit on streams, and corrections are sent as new events instead of editing old ones.
**Usage:** "Don't update the event, emit a new order-corrected one."
**Related:** event schema, event-driven pipeline, producer and consumer
**Plain:** A small note saying that something happened, and when.
**Simple:** Each line in a bank statement records one thing that occurred. A mistake is fixed with a new line, not an eraser.

### event schema (event payload)
**Meaning:** The agreed names, types and meaning of the fields in an event, while the payload is the data actually carried. Teams often register schemas and enforce compatibility rules, so producers can't break downstream consumers by renaming or removing fields.
**Usage:** "Someone renamed a field without updating the event schema and three consumers broke."
**Related:** schema registry, schema evolution, data contract, Protobuf
**Plain:** The agreed layout of a message, so the sender and the readers understand it the same way.
**Simple:** A form with fixed boxes: if someone swaps the "name" and "date" boxes, everyone reading it gets confused.

### out-of-order events
**Meaning:** Records that reach a system in a different order from when they occurred, due to network delays, retries, offline devices or multiple partitions. Stream jobs handle them by using event time, watermarks and rules for late data.
**Usage:** "Phones upload offline clicks hours later, so expect out-of-order events."
**Related:** watermark, event time, windowing
**Plain:** Messages don't always arrive in the order things happened.
**Simple:** A holiday postcard sent on Monday can arrive after a letter you wrote on Friday.

### watermark (stream watermark)
**Meaning:** A marker in stream processing stating that events older than a certain event time are no longer expected. It lets the engine close time windows and discard state. Events arriving behind it count as late and may be dropped or handled separately.
**Usage:** "Allow ten more minutes in the watermark, too many mobile events are arriving late."
**Related:** event time, windowing, out-of-order events, Apache Flink
**Plain:** The system's guess that it has now seen everything up to a certain time, so it can finish that count.
**Simple:** A teacher collects homework and closes Monday's pile after a grace period. Anything later goes in the late tray.

### checkpointing in streaming (Spark checkpoint, Flink savepoint)
**Meaning:** Periodically saving a stream job's read positions and state to durable storage so it can resume after failure. Flink checkpoints are automatic recovery points, while savepoints are deliberately triggered ones used for upgrades. Spark Structured Streaming uses a checkpoint directory.
**Usage:** "Take a Flink savepoint before deploying, then restart the job from it."
**Related:** state store, exactly-once processing, consumer lag
**Plain:** The running program regularly notes where it was, so after a crash it continues from there instead of starting over.
**Simple:** Like saving your game before a hard level, and restarting from that save when you fail.

### backpressure
**Meaning:** The mechanism by which a slow stage in a data pipeline makes earlier stages slow down or buffer, instead of being flooded. Sustained backpressure shows up as rising lag and points to the bottleneck, often a slow sink.
**Usage:** "Flink shows backpressure all the way to the source, the database sink is the choke point."
**Related:** consumer lag, sink, bottleneck
**Plain:** When one step can't keep up, the steps before it have to slow down and wait.
**Simple:** On an assembly line, if the packer is slow, boxes pile up and the people before must pause.

### lambda vs kappa architecture
**Meaning:** Two designs for combining historical and fresh data. Lambda runs a batch path for complete results and a streaming path for recent ones, then merges them. Kappa keeps one streaming path and reprocesses history by replaying the log.
**Usage:** "Maintaining the logic twice is the pain of lambda, that's why we're going kappa."
**Related:** batch processing, stream processing, backfill
**Plain:** Two ways to handle data: run a slow complete job alongside a fast live one, or do everything with the live one.
**Simple:** Keeping both a live scoreboard and an official tally after the game, versus one scoreboard you can recompute from the replay.

### append-only table
**Meaning:** A table that only receives new rows and is never updated or deleted in normal operation, such as a log of events. It keeps full history and makes incremental processing simple, but readers must pick the latest version of each record.
**Usage:** "The raw layer is append-only, dedupe to the latest row in the staging model."
**Related:** upsert load, incremental model, slowly changing dimension
**Plain:** A table you only add to, so nothing old gets overwritten.
**Simple:** A ship's logbook: new entries go at the bottom, and earlier ones stay as written.

### upsert load (MERGE into warehouse)
**Meaning:** Loading data so that rows with a matching key are updated and new keys are inserted, often with a SQL MERGE statement. The key must be unique in the incoming batch, or the merge fails or produces duplicates depending on the system.
**Usage:** "The MERGE failed because the batch had two rows for the same order ID."
**Related:** incremental model, deduplication in pipelines, idempotency
**Plain:** "Upsert" means update if it's already there, insert if it isn't.
**Simple:** Updating a phone's contacts: change the number for someone you know, add a new entry for a new person.

### deduplication in pipelines (dedup key)
**Meaning:** Removing repeated records created by retries, at-least-once delivery or source bugs, by choosing a key that identifies the same real event and keeping one copy. In streams the system can only remember keys for a limited time.
**Usage:** "Dedupe on event ID, not on timestamp, retries can change that."
**Related:** idempotency, upsert load, exactly-once processing
**Plain:** Throwing out copies of the same record so nothing gets counted twice.
**Simple:** A guest list checked by email address, so someone who signed up twice only gets one seat.

### staging, intermediate and mart models (dbt layers)
**Meaning:** A common way to organize a dbt project: staging models lightly clean and rename one source table each, intermediate models combine and transform them, and mart models are the business-ready tables that analysts and dashboards query.
**Usage:** "Do the renaming in staging so the marts never reference raw column names."
**Related:** dbt model, data mart, medallion architecture
**Plain:** Data is tidied in steps: first cleaned, then combined, then served in a ready-to-use form.
**Simple:** Vegetables are washed, then chopped and mixed, and finally plated. Diners only see the plate.

### dbt model
**Meaning:** Usually a SQL file containing one SELECT statement that dbt turns into a view or table in the warehouse. Models reference each other with ref(), from which dbt works out build order and lineage. Python models exist on some platforms.
**Usage:** "Use ref() in the dbt model instead of hardcoding the schema name."
**Related:** materialization, dbt macro, data lineage
**Plain:** A saved question to the database that dbt, a data transformation tool, turns into a table others can use.
**Simple:** Write down how to make "monthly sales" once, and the tool builds that table whenever you run it.

### materialization (dbt view, table, incremental)
**Meaning:** The dbt setting that decides how a model is built: a view stores only the query, a table is rebuilt fully each run, an incremental model adds or updates new rows, and ephemeral models are inlined into others.
**Usage:** "That view takes ages to query, change its materialization to table."
**Related:** dbt model, incremental model, view
**Plain:** It decides whether a result is worked out fresh each time or stored ready-made.
**Simple:** Cooking a dish to order, preparing a full batch each morning, or just topping up the pot with new portions.

### incremental model
**Meaning:** A dbt model that, after its first build, processes only new or changed rows, usually filtered inside an is_incremental() block, and appends or merges them. It saves time and cost, but late data and logic changes may require a full refresh.
**Usage:** "We changed the calculation, so run the incremental model with --full-refresh."
**Related:** materialization, upsert load, backfill
**Plain:** Instead of rebuilding a whole table every time, only the new pieces are added.
**Simple:** You add today's receipts to the running total instead of adding up the whole year again.

### dbt seed and snapshot
**Meaning:** A seed is a small CSV file in the project that dbt loads into the warehouse, handy for lookup tables. A snapshot records how rows in a mutable source change over time, as type 2 slowly changing dimensions.
**Usage:** "Put the country codes in a seed and snapshot the subscriptions table so we keep plan history."
**Related:** slowly changing dimension, dbt model, data warehouse
**Plain:** A seed is a small list you keep with the code. A snapshot saves older versions of data that would otherwise be overwritten.
**Simple:** A seed is a printed price list in the binder. A snapshot is a dated photo of the shelf each time something changes.

### dbt macro (Jinja in SQL)
**Meaning:** A reusable piece of templated SQL written with Jinja, called from models much like a function. It removes repetition and handles differences between environments or databases, but heavy use makes the compiled SQL hard to follow.
**Usage:** "Turn that currency conversion into a macro, it's copied in six models."
**Related:** dbt model, SQL, templating
**Plain:** A shortcut that writes the same bit of database code for you wherever you need it.
**Simple:** Like a text shortcut on your phone that expands "omw" into a full sentence, here it expands into database code.

### dbt source freshness
**Meaning:** A dbt check that compares the newest value of a loaded-at timestamp or table metadata with the current time, and warns or fails when a source is older than configured limits. It catches stalled ingestion before stale numbers reach reports.
**Usage:** "Source freshness failed on the orders table, the loader hasn't written since midnight."
**Related:** data freshness, data downtime, alerting, dbt model
**Plain:** An automatic check that the incoming data is recent enough.
**Simple:** Checking the date on the milk before using it, so you don't find out after pouring.

### dbt Core vs dbt platform (dbt OSS, dbt Cloud)
**Meaning:** dbt Core is the open-source command-line tool you run and schedule yourself, called dbt OSS since version 2. The dbt platform, formerly dbt Cloud, is the hosted service that adds a web editor, job scheduling, documentation hosting and team access controls.
**Usage:** "With dbt Core we trigger runs from Airflow, on the dbt platform we could use its built-in scheduler."
**Related:** dbt model, orchestration, command-line interface
**Plain:** One is a free program you run on your own machines. The other is an online service that runs it for you, with extra features for teams.
**Simple:** Baking at home with your own oven, versus using a bakery kitchen that has the ovens, timers and staff schedule ready.

### task dependency (upstream, downstream)
**Meaning:** The rule that one pipeline step must succeed before another starts. Upstream tasks or tables feed the current one, downstream ones rely on it, so a failure upstream blocks or corrupts everything downstream.
**Usage:** "Before changing that column, check what's downstream of it."
**Related:** DAG, data lineage, orchestration
**Plain:** Some steps have to finish before others can begin. Upstream means what comes before, downstream what comes after.
**Simple:** You can't frost a cake before it's baked, and a burnt cake ruins the frosting step too.

### schedule (cron schedule)
**Meaning:** The rule for when a pipeline runs, often a cron expression of minute, hour, day of month, month and weekday, such as 0 2 * * * for daily at 02:00. The time zone matters, especially around daylight saving changes.
**Usage:** "The cron schedule is in UTC, so the report runs an hour later than you think."
**Related:** cron, orchestration, event-driven pipeline
**Plain:** A timetable telling a job when to run, written in a compact code.
**Simple:** Like a repeating alarm: every weekday at seven, whether or not there's anything new to do.

### event-driven pipeline
**Meaning:** A pipeline that starts when something happens, such as a file landing in storage or a message arriving, instead of at a fixed time. It reduces waiting and empty runs, but needs handling for duplicate triggers, bursts and missing events.
**Usage:** "Trigger the load when the file lands, not at 3 a.m. hoping it's there."
**Related:** event, schedule, orchestration, idempotency
**Plain:** The work begins as soon as new data shows up, not at a set time.
**Simple:** A doorbell instead of checking the front step every hour.

### catchup (Airflow catchup)
**Meaning:** An Airflow DAG setting that makes the scheduler create runs for every past schedule interval since the start date that has no run yet. It is off by default in Airflow 3, and was on by default before.
**Usage:** "I unpaused the DAG with catchup on and got months of runs at once."
**Related:** backfill, logical date, DAG
**Plain:** The scheduler can go back and run all the times it missed.
**Simple:** After a holiday, you either read every unread newspaper from the pile or only today's.

### logical date (execution date, data interval)
**Meaning:** The timestamp identifying which period an Airflow DAG run represents, separate from when it actually starts. With data interval schedules a daily run for Monday starts after Monday ends. Execution date is the older name.
**Usage:** "Filter by the data interval, not by now(), so reruns process the same day."
**Related:** catchup, backfill, idempotency, schedule
**Plain:** The date a run is about, which can differ from the day it actually runs.
**Simple:** March's phone bill is printed in April, but it's still March's bill.

### Airflow operator
**Meaning:** A reusable template for one kind of work, such as running a SQL query, a Bash command, a Python function or a container. Instantiating an operator in a DAG creates a task. Provider packages add operators for external services.
**Usage:** "There's a provider operator for that warehouse, no need to wrap it in Python."
**Related:** DAG, task, sensor, XCom
**Plain:** A ready-made kind of step you can drop into an automated workflow by filling in its details.
**Simple:** Like a preset on a washing machine: pick "wool", set a couple of options and the steps are handled.

### XCom
**Meaning:** Short for cross-communication, Airflow's way for tasks to pass small values, such as a file path or row count, through its metadata database or a custom storage backend. Large datasets should go to storage, with only a reference passed.
**Usage:** "Push the S3 path to XCom, not the whole dataframe."
**Related:** Airflow operator, DAG, task dependency
**Plain:** A small note one step in a workflow leaves for a later step.
**Simple:** A sticky note saying "the box is on shelf 3", rather than carrying the box around to show people.

### Airflow executor (Celery, Kubernetes)
**Meaning:** The component that determines how and where Airflow runs task instances. The local executor uses the scheduler's machine, the Celery executor sends work to a pool of long-running workers, and the Kubernetes executor starts a pod for each task.
**Usage:** "The Kubernetes executor isolates each task, but pod startup adds delay to tiny jobs."
**Related:** Airflow operator, worker, orchestration
**Plain:** It decides which computers actually do the work that the workflow tool schedules.
**Simple:** A dispatcher can do jobs personally, hand them to a standing crew, or hire a fresh helper for every single job.

### zombie task (task stuck in queued)
**Meaning:** In Airflow, a task instance marked running whose process has died, for example from running out of memory. The scheduler detects missing heartbeats and fails or retries it. A task stuck in queued is a related but different problem: no worker picked it up.
**Usage:** "That zombie task was an OOM kill, check the worker's memory limit."
**Related:** Airflow executor, retry, heartbeat, alerting
**Plain:** A job that the system believes is still working, although it has actually died.
**Simple:** A colleague's status still says "busy" although they went home sick hours ago, until someone notices they stopped replying.

### Prefect
**Meaning:** A Python workflow orchestration tool where ordinary functions become flows and tasks through decorators. It provides scheduling, retries, logging and a dashboard, with an open-source server or a hosted cloud service.
**Usage:** "Add the flow decorator and the script gets retries and run history in Prefect."
**Related:** orchestration, retry, DAG, Dagster
**Plain:** A tool that runs your Python jobs on time, retries them when they fail and shows what happened.
**Simple:** Like giving your script a personal assistant who starts it, notes the result and tries again if it trips.

### software-defined asset (data asset)
**Meaning:** A declaration in code of a table, file or model that should exist, together with the function that produces it and what it depends on. Popularized by Dagster, it lets orchestration and lineage center on data products instead of tasks.
**Usage:** "Define the report as an asset, so we can see when it's stale and rebuild just that."
**Related:** data lineage, orchestration, Dagster, DAG
**Plain:** Instead of listing jobs to run, you describe the data you want and how it is made from other data.
**Simple:** A recipe card titled "tomato sauce" listing its ingredients, rather than a to-do list saying "chop, then stir".

### alerting
**Meaning:** Notifying the right people when a data pipeline fails, data arrives late or a quality check breaks. Good alerts say what is affected and what to do, and too many noisy ones lead people to ignore them all.
**Usage:** "Send alerting for the finance tables to the pager, everything else to the channel."
**Related:** on-call for data, dbt source freshness, data observability
**Plain:** The system sends a message when something goes wrong with the data, so someone can fix it.
**Simple:** A smoke alarm is useful. One that goes off every time you make toast soon gets unplugged.

### on-call for data
**Meaning:** A rotation that makes one person responsible for responding to data pipeline and quality incidents, including outside working hours where needed. It works best with clear severity levels, runbooks and alerts limited to problems worth interrupting someone for.
**Usage:** "I'm on call for data this week, so the failed revenue load is mine."
**Related:** alerting, runbook, data downtime, incident
**Plain:** Team members take turns being the one who gets called when the data breaks.
**Simple:** Like neighbors taking turns holding the spare key, so there's always one person to phone if something goes wrong.

### data downtime
**Meaning:** Periods when data is missing, late, partial or wrong, even if every system is technically running. Teams measure it by time to detect and time to resolve, and reduce it with freshness, volume and quality checks.
**Usage:** "The servers were up all week, but we had two days of data downtime on the sales tables."
**Related:** data observability, dbt source freshness, alerting
**Plain:** Times when the data can't be trusted or isn't there, even though the computers seem fine.
**Simple:** A station clock that is lit and ticking but shows the wrong time is still useless.

### restatement (data correction)
**Meaning:** Republishing previously reported figures after fixing a logic bug, late data or a source error, usually through a backfill. Teams announce what changed, by how much and why, so people don't lose trust when old numbers move.
**Usage:** "We're restating last quarter's active users after removing the bot traffic."
**Related:** backfill, data downtime, single source of truth
**Plain:** Correcting numbers that were already shared and saying openly that they changed.
**Simple:** A newspaper prints a correction when yesterday's figure was wrong, instead of quietly changing it.

### null rate
**Meaning:** The share of rows where a column has no value. It is tracked over time as a quality check, since a sudden rise often means a broken form, changed API or failed join. Some nulls are legitimate.
**Usage:** "The null rate on country jumped right after the signup form changed."
**Related:** data profiling, data observability, volume check
**Plain:** The percentage of empty boxes in a column of data.
**Simple:** If suddenly half the delivery forms arrive without a ZIP code, something is wrong with the form.

### volume check (row count check)
**Meaning:** A test that alerts when a load or table has far more or fewer rows than expected, judged by fixed limits or past patterns. It catches dropped files, duplicated loads and broken filters, though not wrong values.
**Usage:** "The volume check fired: today's file has a tenth of the usual rows."
**Related:** null rate, data observability, alerting
**Plain:** Counting the records that arrived and raising a flag if the number looks odd.
**Simple:** A baker expecting 100 eggs notices at once when the delivery holds only 12.

### data profiling
**Meaning:** Scanning a dataset to summarize column types, ranges, distinct values, null rates, duplicates and odd patterns. Data teams do it before building a pipeline or trusting a new source, and the results suggest which quality tests to add.
**Usage:** "Profile the vendor file first, I bet that date column has three formats."
**Related:** null rate, data cleaning, schema inference
**Plain:** Taking a first close look at a set of data to learn what's in it and what looks strange.
**Simple:** Before cooking with a box of market vegetables, you tip it out to see what's there and what's gone bad.

### data type mismatch (cast error)
**Meaning:** A failure or silent corruption when a value doesn't fit the target column type, such as text in a number column or an unexpected date format. Safe casts turn bad values into nulls, which should then be counted.
**Usage:** "The load died on a cast error because someone typed 'N/A' into the amount field."
**Related:** schema inference, data profiling, schema evolution
**Plain:** The data is the wrong kind for where it should go, like words where a number is expected.
**Simple:** A form box for age that receives "about thirty" can't be added up with the other ages.

### schema inference (inferred schema)
**Meaning:** Letting a tool guess column names and types by sampling the data, common with CSV and JSON files. Samples can mislead: IDs lose leading zeros or a rare decimal breaks an integer column, so production pipelines usually declare the schema.
**Usage:** "Schema inference read the ZIP codes as integers and dropped the leading zeros."
**Related:** data type mismatch, schema evolution, data profiling
**Plain:** The software guesses what kind of information each column holds by peeking at some rows.
**Simple:** Seeing ten whole numbers, you assume the column is only whole numbers, until row eleven says 2.5.

### serialization
**Meaning:** Encoding records into bytes for files, network transfer or streams, and decoding them again. In data work the format, such as JSON, Avro, Protobuf or Parquet, affects size, speed and how safely the schema can change.
**Usage:** "Switch the topic from JSON to Avro, serialization is eating half the CPU and storage."
**Related:** Protobuf, Avro, schema registry, Parquet
**Plain:** Turning data into a plain sequence of bytes, the basic units computers store, so it can be saved or sent, then rebuilt later.
**Simple:** Flat-packing a wardrobe for shipping, with instructions that let the receiver put it back together.

### Protobuf for events (Protocol Buffers)
**Meaning:** Using Google's Protocol Buffers to encode event messages from a .proto schema into compact binary with typed fields. Fields are identified by number, so new ones can be added safely, while removed numbers should be reserved and never reused.
**Usage:** "Reserve field 4 in the Protobuf schema, old events on the topic still use it."
**Related:** serialization, event schema, schema registry, Avro
**Plain:** A compact way to pack messages, where sender and receiver share a description of what's inside.
**Simple:** Instead of writing "name:" and "age:" on every card, both sides agree that box 1 is name and box 2 is age.

### row group (Parquet row group)
**Meaning:** A horizontal block of rows inside a Parquet file, stored column by column with statistics such as minimum and maximum. Query engines can skip whole row groups that can't match a filter and read others in parallel.
**Usage:** "Thousands of tiny row groups are why this Parquet scan is so slow."
**Related:** Parquet, predicate pushdown, columnar storage, compression ratio
**Plain:** A big data file is cut into chunks, each with a short label saying what range of values it holds.
**Simple:** Archive boxes labeled "invoices January to March" let you open only the box you need.

### Snappy, ZSTD and gzip
**Meaning:** Common compression codecs for data files and streams. Snappy is very fast with a modest ratio, gzip compresses harder but uses more CPU, and ZSTD offers adjustable levels that often give a good balance of both.
**Usage:** "Write new Parquet files with ZSTD, we're paying more for storage than for CPU."
**Related:** compression ratio, Parquet, serialization
**Plain:** Three ways of shrinking files, trading speed against how small the result gets.
**Simple:** Packing a suitcase quickly and loosely, or spending longer rolling everything tight to fit more in.

### compression ratio
**Meaning:** Original size divided by compressed size. Columnar formats often reach high ratios because similar values sit together and can be encoded compactly, which cuts storage cost and the bytes a query reads.
**Usage:** "Sorting by customer before writing doubled the compression ratio."
**Related:** columnar storage, Snappy, ZSTD and gzip, Parquet
**Plain:** How many times smaller the data becomes after squeezing it.
**Simple:** Writing "red, 500 times" takes far less room than writing "red" 500 times.

### predicate pushdown
**Meaning:** Moving a filter as close to the data as possible, into the source database, file reader or storage layer, so fewer rows are read and transferred. Wrapping a column in a function or cast can prevent it.
**Usage:** "The cast on the date column blocks predicate pushdown, so Spark reads every file."
**Related:** row group, partition pruning, query optimizer
**Plain:** The filtering happens where the data is stored, so only what's needed gets sent.
**Simple:** Asking the shop to bring only size 42 from the back, not the whole stockroom for you to sort through.

### Spark executor and driver
**Meaning:** In Apache Spark, the driver runs the application's main program, plans the work and schedules tasks, while executors are processes on worker nodes that run those tasks and hold cached data. Collecting a large result can overwhelm the driver.
**Usage:** "Don't call collect on that, the driver will run out of memory."
**Related:** Spark job, stage and task, Spark partition, executor out of memory
**Plain:** One process plans and hands out the work, and several others do it.
**Simple:** A head chef calls out orders and the line cooks prepare them. Piling every finished dish on the chef's desk is a mistake.

### Spark partition (repartition, coalesce)
**Meaning:** A chunk of a distributed dataset processed by one task. repartition does a full shuffle to raise or lower the count and balance data, while coalesce merges partitions to reduce it, usually without a shuffle.
**Usage:** "Coalesce before writing so we don't produce thousands of tiny files."
**Related:** shuffle, data skew, Spark job, stage and task
**Plain:** A big dataset is split into pieces so many workers can handle it at once.
**Simple:** Splitting a stack of exam papers among graders: too few stacks leaves people idle, too many wastes time handing them out.

### Spark job, stage and task
**Meaning:** Spark's units of work: an action triggers a job, the job is split into stages at shuffle boundaries, and each stage runs one task per partition. The Spark UI shows them, which is where slow or skewed steps are found.
**Usage:** "Stage three has one task running for an hour, that's your skew."
**Related:** shuffle, Spark partition, transformation vs action
**Plain:** A large request is broken into phases, and each phase into many small pieces done side by side.
**Simple:** Moving house is the job, packing then driving are stages, and each box packed is one task.

### RDD (resilient distributed dataset)
**Meaning:** Spark's original low-level abstraction: an immutable collection partitioned across machines that can rebuild lost parts from its lineage. Most code now uses DataFrames or Spark SQL, which the optimizer can speed up, and reserves RDDs for fine-grained control.
**Usage:** "Rewrite the RDD code with DataFrames so the optimizer can actually help."
**Related:** Spark partition, DataFrame, Spark SQL
**Plain:** An RDD, short for resilient distributed dataset, is data spread over many computers that can be recreated if one fails.
**Simple:** If one page of a copied binder is lost, you can remake it because you noted how every page was produced.

### Spark SQL (Catalyst optimizer)
**Meaning:** Spark's module for structured data, queried with SQL or DataFrames. Both go through the Catalyst optimizer, which rewrites the query plan, for example by pushing down filters and choosing join strategies, before execution.
**Usage:** "Run explain on the Spark SQL query and check whether Catalyst chose a broadcast join."
**Related:** query plan, predicate pushdown, broadcast join, RDD
**Plain:** A way to question huge datasets with a database language, while a built-in planner finds an efficient way to do it.
**Simple:** You give a destination, and the navigation app picks the route.

### transformation vs action
**Meaning:** In Spark, transformations such as select, filter or join only describe a new dataset and are evaluated lazily. Actions such as count, collect or write trigger execution of the whole plan. Each extra action may recompute it unless data is cached.
**Usage:** "That count is an action, you're running the entire pipeline twice."
**Related:** lazy evaluation, Spark job, stage and task, caching
**Plain:** Some instructions only add to the plan. Others say "now actually do it".
**Simple:** Writing a shopping list changes nothing at home. Going shopping is when things happen.

### data skew (salting)
**Meaning:** Uneven distribution where a few keys hold most rows, so one task or partition runs far longer than the rest. Salting adds a random suffix to hot keys to spread them. Aggregations then combine the partial results, and joins copy the matching rows for each suffix.
**Usage:** "One customer has half the rows, salt the join key."
**Related:** Spark partition, shuffle, partition key, broadcast join
**Plain:** One worker gets nearly all the work while the others sit done, so everyone waits.
**Simple:** One supermarket checkout has a queue around the store while five stand empty. Splitting that queue fixes it.

### executor out of memory (ExecutorLostFailure)
**Meaning:** A Spark worker process dying because tasks or overhead need more memory than allowed, reported as an out-of-memory error or ExecutorLostFailure. The latter has other causes too. Common fixes are more partitions, handling skew or changing memory settings.
**Usage:** "ExecutorLostFailure on the join again, check for skew before just adding memory."
**Related:** data skew, Spark partition, Spark executor and driver
**Plain:** One of the computers doing the work ran out of room and quit.
**Simple:** Trying to carry too many plates at once, a waiter drops them all. Smaller loads work better than a stronger waiter.

### adaptive query execution (AQE)
**Meaning:** A Spark SQL feature that re-optimizes a query while it runs, using the real sizes measured after each shuffle. It can merge tiny partitions, split skewed ones in joins and switch to a broadcast join when one side turns out small.
**Usage:** "Check that AQE is on before you hand-tune the shuffle partitions, it may already fix that skewed join."
**Related:** shuffle, data skew, broadcast join, Spark UI
**Plain:** Spark, a tool for processing huge amounts of data, changes its plan halfway through once it sees how big the data really is.
**Simple:** A driver starts with one route, sees a traffic jam ahead and picks another road instead of sticking to the old plan.

### Spark UI
**Meaning:** The web page Spark serves for an application, showing its jobs, stages, tasks, shuffle sizes, memory use and query plans. Data engineers open it to find why a job is slow, for example one task taking far longer than the rest.
**Usage:** "Open the Spark UI and look at the longest stage, I bet one task is doing almost all the work."
**Related:** stage, shuffle, data skew, executor
**Plain:** A web page that shows what a big data job is doing and where it spends its time.
**Simple:** Like a parcel tracking page for your job: you see every step it went through and where it sat waiting.

### Databricks
**Meaning:** A commercial cloud data platform built around Apache Spark by its original creators. It combines managed compute, notebooks, scheduled jobs, SQL warehouses, governance and machine learning tools on top of tables kept in cloud storage, an approach known as a lakehouse.
**Usage:** "The nightly pipeline runs as a Databricks job and writes Delta tables that the analysts query with SQL."
**Related:** Apache Spark, lakehouse, Delta Lake, Unity Catalog
**Plain:** A paid online service where companies store, prepare and analyze very large amounts of data and build AI models with it.
**Simple:** Like renting a fully equipped workshop instead of buying every machine and setting it up yourself.

### Snowflake virtual warehouse (warehouse size)
**Meaning:** A named compute cluster in Snowflake that runs queries and data loads, separate from storage. You pick its size, can suspend it when idle and resume it on demand. It is billed in credits while running, and larger sizes use more credits per hour.
**Usage:** "Set auto-suspend on that warehouse, it sat idle all weekend and kept burning credits."
**Related:** compute and storage separation, credits, auto-suspend, workload isolation
**Plain:** A rented group of computers that does the work of answering data questions. You pay while it is switched on, and a bigger one costs more.
**Simple:** Like a rented van: pick a small or large one, pay while you have it, and hand it back when you're done.

### BigQuery slots and bytes scanned
**Meaning:** A slot is a unit of compute that BigQuery uses to run query work, and bytes scanned is how much column data a query reads. On-demand pricing charges by data read, while capacity pricing charges for slots.
**Usage:** "Select only the columns you need and filter on the partition date, otherwise the bytes scanned go through the roof."
**Related:** partitioning, clustering, columnar storage, query cost
**Plain:** BigQuery, Google's service for querying huge tables, charges either for how much data a question reads or for how much computing power you reserve.
**Simple:** A taxi can charge by distance, or you can hire a car and driver for the day. The two pricing models differ like that.

### Redshift distribution key (sort key)
**Meaning:** In Amazon Redshift, the distribution key decides which node slice stores each row, and the sort key decides the order rows are kept on disk. Good choices avoid moving data between nodes during joins and let queries skip blocks.
**Usage:** "Make customer_id the distribution key on both tables, then the join doesn't have to shuffle rows across nodes."
**Related:** data skew, collocated join, zone map, columnar storage
**Plain:** Two settings that decide which computer in a group holds each row and in what order, so that searching and combining tables is faster.
**Simple:** Files for one client all go in the same cabinet, sorted by date, so nobody walks between rooms to put a case together.

### Microsoft Fabric (Synapse)
**Meaning:** Microsoft's software-as-a-service analytics platform that brings data integration, engineering, warehousing, real-time analytics and Power BI reporting together over a shared storage layer called OneLake. It is Microsoft's newer direction after Azure Synapse Analytics, which many teams still run.
**Usage:** "New reporting work goes into Fabric, and we'll move the old Synapse pipelines over one by one."
**Related:** OneLake, Power BI, lakehouse, data warehouse
**Plain:** One online service from Microsoft for collecting company data, cleaning it and turning it into charts. Synapse is the earlier product for similar work.
**Simple:** Instead of separate tools that pass files around, everything works from one shared cupboard, like apps on one phone using the same photo album.

### AWS Glue and Athena
**Meaning:** Two serverless AWS services often used together on data in S3. Glue runs ETL jobs and keeps a data catalog of table definitions, and Athena runs SQL directly over the files using that catalog, typically charging by data scanned.
**Usage:** "Glue converts the raw JSON to Parquet every night, so the Athena queries scan far less."
**Related:** data catalog, Parquet, partition pruning, external table
**Plain:** Two Amazon cloud tools: one cleans up and lists your data files, the other lets you ask questions about them without setting up a database.
**Simple:** One person labels and sorts the boxes in a storeroom, and another finds answers by looking into them, with nothing moved to a new building.

### Hive (Hive metastore)
**Meaning:** Apache Hive is an SQL layer over data in Hadoop and similar storage. Its metastore, which records table names, columns, partitions and file locations, is still used as a catalog by engines such as Spark and Trino.
**Usage:** "We don't run Hive queries anymore, but Spark still looks every table up in the Hive metastore."
**Related:** Hadoop, data catalog, Trino, partitioning
**Plain:** An older tool for asking questions about huge files. Its list of which table lives where is still widely used by newer tools.
**Simple:** The old shop closed its counter, but everyone still uses its address book to find where things are.

### Iceberg REST catalog (Polaris, Nessie)
**Meaning:** A standard HTTP interface from Apache Iceberg for finding tables and committing changes to them, so different engines can share the same tables safely. Apache Polaris and Project Nessie are open-source catalogs that implement it, and Nessie adds Git-like branches.
**Usage:** "Point both Spark and Trino at the REST catalog so they agree on what the current table version is."
**Related:** Apache Iceberg, open table format, data catalog, snapshot
**Plain:** A shared service that keeps track of data tables, so several different programs can read and change them without confusing each other.
**Simple:** A shared booking calendar: everyone checks the same one before changing anything, so two people don't overwrite each other.

### manifest file (table metadata)
**Meaning:** In table formats such as Apache Iceberg, a metadata file listing data files with their partition values and column statistics like minimum and maximum. Query engines read manifests to skip files that cannot match a filter, without listing storage folders.
**Usage:** "Planning takes forever because we have thousands of tiny manifests, run the rewrite to compact them."
**Related:** open table format, file pruning, snapshot, compaction
**Plain:** A list inside a data table that says which files belong to it and what kind of values each one holds.
**Simple:** Labels on storage boxes saying "receipts, March to May" let you skip every box that can't hold the June receipt.

### external table
**Meaning:** A table defined in a database or warehouse over files it does not manage, such as Parquet in object storage. Queries read the files where they are, and dropping the table normally removes only the definition, not the data.
**Usage:** "Create an external table on the landing folder so we can check the files before loading them properly."
**Related:** managed table, schema-on-read, data lake, Parquet
**Plain:** A table that only points at files stored elsewhere. You can search them, but the database does not own them.
**Simple:** A playlist points to songs in your folder. Deleting the playlist leaves the songs where they are.

### materialized view
**Meaning:** A query result stored as data and refreshed on a schedule or incrementally as source tables change. Warehouses use them so that dashboards read ready-made totals instead of scanning huge fact tables each time, at the price of storage and refresh compute.
**Usage:** "The sales dashboard recalculates a year of orders on every load, let's put a materialized view under it."
**Related:** view, aggregate table, incremental refresh, query cost
**Plain:** An answer to a data question that is calculated ahead of time and saved, then updated now and then, so it shows up fast.
**Simple:** A scoreboard shows the current total, so nobody has to add up every goal again each time someone asks.

### secure data sharing (data sharing)
**Meaning:** Giving another account or organization governed, usually read-only access to live tables without exporting copies. Platforms such as Snowflake and Databricks support it, and the provider can change what is shared or revoke access at any time.
**Usage:** "Skip the nightly CSV export and set up a data share, then the partner always sees current numbers."
**Related:** data marketplace, access control, Delta Sharing, data contract
**Plain:** Letting another company look at your data where it is, instead of sending them copies of it.
**Simple:** Sharing an online document with view access instead of emailing a new attachment after every change.

### data marketplace
**Meaning:** A catalog where data providers publish datasets or data products, free or paid, and consumers find and subscribe to them. Cloud warehouses often build this in, so a subscribed dataset appears as tables you can query without building an ingestion pipeline.
**Usage:** "We got the weather history from the data marketplace and joined it to our store sales the same afternoon."
**Related:** secure data sharing, data product, data enrichment
**Plain:** An online shop for sets of data, where you can get things like weather or map information from other organizations.
**Simple:** Like an app store, but you pick a table of holidays or ZIP codes instead of an app.

### workload isolation
**Meaning:** Running different kinds of work, such as loading jobs, ad hoc analysis and dashboards, on separate compute pools or queues so one cannot starve the others. In warehouses with separate storage, they can all still read the same data.
**Usage:** "Move the backfill to its own cluster, it's making the finance dashboard time out."
**Related:** resource queue, virtual warehouse, concurrency, noisy neighbor
**Plain:** Giving different jobs their own computing power, so one heavy job does not slow everyone else down.
**Simple:** A separate lane for trucks keeps slow, heavy loads from holding up the cars.

### warehouse cost monitoring (FinOps for data)
**Meaning:** Tracking what queries, pipelines and teams spend in a data platform, using usage logs, tags and budgets. Typical findings are idle compute, full table scans, oversized clusters and tables nobody reads that are still rebuilt every night.
**Usage:** "Tag the queries by team, then we can see whose dashboard is behind most of the bill."
**Related:** query tagging, auto-suspend, resource monitor, unit economics
**Plain:** Keeping an eye on what storing and analyzing data costs, and finding money that is wasted. FinOps means managing cloud spending together.
**Simple:** Reading the household electricity bill room by room and finding the heater that runs in an empty room.

### surrogate key in warehouse (hash key)
**Meaning:** An artificial identifier the warehouse generates for a dimension row, independent of source system IDs, and stores in fact tables for joins. It can be a sequence number or a hash of business columns, and it lets one entity have several historical versions.
**Usage:** "Use a hash of source system and customer number as the key, so the two CRMs can't collide."
**Related:** natural key, dimension table, fact table, slowly changing dimension
**Plain:** An ID made up by the data system itself to connect tables, instead of relying on numbers from other programs.
**Simple:** A cloakroom hands you its own ticket number. It doesn't care what name is sewn into your coat.

### degenerate dimension
**Meaning:** A dimension value stored directly in the fact table with no dimension table of its own, typically an order, invoice or ticket number. It is used to group the lines that belong together or to trace a row back to the source system.
**Usage:** "Keep the order number as a degenerate dimension on the fact, there's nothing else to put in a separate table."
**Related:** fact table, dimension table, star schema, grain
**Plain:** A reference number kept right in the main table of events, because there is nothing more to say about it elsewhere.
**Simple:** A receipt number printed on every line of items. It ties them together but needs no list of its own.

### junk dimension
**Meaning:** A small dimension table that combines several unrelated low-cardinality flags and codes, such as gift wrap yes or no and payment type. The fact table then holds one key instead of many loose columns.
**Usage:** "Put those five yes-or-no columns into a junk dimension, the fact table is getting wide."
**Related:** dimension table, fact table, star schema, cardinality
**Plain:** One small lookup table that gathers leftover yes-or-no details so they don't clutter the main table.
**Simple:** One drawer for batteries, string and spare keys, each combination given a number, instead of a separate shelf for every little thing.

### factless fact table
**Meaning:** A fact table with no numeric measures, only keys, that records that something happened or applies, such as a student attending a class or a product being on promotion. Analysis counts rows or looks for combinations that are missing.
**Usage:** "Attendance is a factless fact table, one row per student per session, and we just count."
**Related:** fact table, measure, star schema, grain
**Plain:** A table that only notes who was involved in what and when, without any amounts.
**Simple:** A sign-in sheet has no prices or totals, yet counting its lines tells you how many people came.

### late-arriving dimension
**Meaning:** A case where a fact record reaches the warehouse before the dimension row it refers to, such as a sale for a customer not yet loaded. A common fix is to insert a placeholder dimension row and fill in the details when they arrive.
**Usage:** "Orders beat the customer sync again, so create inferred rows and update them on the next load."
**Related:** surrogate key, slowly changing dimension, late-arriving data, referential integrity
**Plain:** News about an event arrives before the information about who or what was involved.
**Simple:** A parcel arrives for a new tenant before their name is on the mailbox. You label a temporary slot and write the name later.

### accumulating snapshot fact
**Meaning:** A fact table with one row per process instance, such as an order, with a date column for each milestone like ordered, shipped and delivered. The same row is updated as the process moves on, which makes the time between steps easy to measure.
**Usage:** "With an accumulating snapshot, days from order to delivery is just one date minus the other."
**Related:** fact table, periodic snapshot table, grain, lead time
**Plain:** A table with one line per case that gets filled in step by step as the case moves forward.
**Simple:** A repair ticket on a clipboard: received, fixed and picked up are each stamped on the same sheet.

### periodic snapshot table
**Meaning:** A fact table that records the state of things at regular intervals, such as every account balance or stock level at the end of each day. It keeps history for values that would otherwise be overwritten, and those values cannot simply be summed over time.
**Usage:** "We can't chart last month's stock levels because nobody kept a daily snapshot table."
**Related:** accumulating snapshot fact, semi-additive measure, fact table, slowly changing dimension
**Plain:** A table that saves how things stood at set times, so you can look back and compare.
**Simple:** Photographing a child's height marks every birthday. Each picture is a state, and adding the heights together means nothing.

### Kimball vs Inmon
**Meaning:** Two classic approaches to data warehouse design. Kimball builds dimensional star schemas per business process, joined by shared dimensions. Inmon first builds a normalized enterprise-wide warehouse and derives data marts from it.
**Usage:** "We're mostly Kimball here, star schemas straight from staging, with no normalized layer in between."
**Related:** star schema, data mart, conformed dimension, normalization
**Plain:** Two well-known ways of organizing a company's data store, named after their authors. One starts with reports for each area, the other with one complete central model.
**Simple:** Build a town one useful house at a time with matching pipes, or lay out the whole utility network first and then add houses.

### activity schema (event-based model)
**Meaning:** A modeling approach that puts customer actions into a single time-ordered table with columns for the customer, timestamp, activity name and a few features. Questions are answered by relating activities in time, such as the first order after a visit.
**Usage:** "With the activity stream table, finding who signed up and then churned is one self-join."
**Related:** event table, star schema, funnel analysis, sessionization
**Plain:** One long list of everything customers did, in order of time, used to answer most questions about their behavior.
**Simple:** A diary with one line per thing that happened, so you can easily look up what came before and after.

### landing bucket (drop zone)
**Meaning:** A storage location where files from outside systems arrive first, before validation and loading. Keeping the originals unchanged there allows reprocessing, and access rules usually let senders write only their own area.
**Usage:** "The vendor uploads to the landing bucket, and an event triggers the load once the file is complete."
**Related:** raw layer, object storage, event trigger, SFTP file drop
**Plain:** A folder where incoming files wait before they are checked and moved into the data system.
**Simple:** The loading dock of a warehouse: deliveries are set down and inspected there before they go on the shelves.

### SFTP file drop
**Meaning:** A delivery method where a partner places files, often nightly CSV exports, on a server over SFTP, the SSH file transfer protocol. The pipeline must handle late, missing, duplicate or half-uploaded files, for example by waiting for a marker file.
**Usage:** "The bank file hasn't landed on the SFTP server yet, so the reconciliation job is waiting."
**Related:** landing bucket, CSV, batch processing, idempotent load
**Plain:** A partner sends data as files to a shared server over a secure connection, usually on a schedule.
**Simple:** Like a partner leaving a parcel in a locked box every night, and you collecting it in the morning and checking it's all there.

### API extraction (REST source)
**Meaning:** Pulling data for a pipeline from a service's HTTP API, page by page, usually only records changed since the last run. The job has to respect rate limits, retry failures and store a cursor so it can resume.
**Usage:** "The CRM sync keeps getting 429s, add backoff and only fetch what changed since the saved cursor."
**Related:** pagination, rate limit, incremental load, exponential backoff
**Plain:** Fetching data from another company's service by asking for it in small portions. An API is the doorway programs use to talk to each other.
**Simple:** Borrowing a long series where you may take only a few books per visit, and you note where you stopped.

### webhook ingestion
**Meaning:** Receiving events that a source pushes to your HTTP endpoint and writing the raw payload to durable storage or a queue before any processing. Senders can retry, so duplicates are expected, and signatures should be verified.
**Usage:** "Just acknowledge the webhook and drop the payload on the queue, parse it later."
**Related:** message queue, idempotency, signature verification, API extraction
**Plain:** Another service sends you a message the moment something happens, and your system saves it safely before doing anything with it.
**Simple:** When the mail comes, you first put every letter in a tray. Reading and answering them can wait without anything getting lost.

### Singer and dlt (Python ingestion libraries)
**Meaning:** Two open-source ways to script data loading. Singer is a specification where "taps" emit JSON records that "targets" load. dlt, short for data load tool, is a Python library that infers schemas and handles incremental loading from within your own code.
**Usage:** "There's no ready connector for that API, so I wrote a small dlt pipeline in Python."
**Related:** ELT, connector, incremental load, API extraction
**Plain:** Free building blocks that help programmers copy data from one place into a database without writing everything from scratch.
**Simple:** Like hose fittings that share a standard: connect a source on one end and a destination on the other.

### dev schema (dbt target)
**Meaning:** A separate schema where each developer builds their own copies of models while working, so production tables are untouched. In dbt, the target in the connection profile decides which database and schema a run writes to.
**Usage:** "Run it against your dev target first and compare the row counts with prod."
**Related:** dbt, data CI/CD, environment, ref function
**Plain:** A private practice area in the database where you can build and break tables without affecting what others use.
**Simple:** A draft copy of a shared spreadsheet that you experiment in before changing the one everyone reads.

### data CI/CD (slim CI)
**Meaning:** Automatically building and testing changed data transformations on each pull request, then deploying them after merge. Slim CI, a term from dbt, builds only modified models and what depends on them, reusing production results for the rest.
**Usage:** "Slim CI only rebuilt the few models downstream of my change, so the check finished in minutes."
**Related:** continuous integration, data tests, lineage, dev schema
**Plain:** Automatic checks that run whenever someone changes how data is calculated, before the change goes live. CI/CD means test and release steps that run by themselves.
**Simple:** After changing one recipe step, you retaste only the dishes that use it, not the whole menu.

### write-audit-publish (WAP)
**Meaning:** A loading pattern where new data is first written to a hidden branch or staging table, checked with quality tests, and only then made visible to readers, ideally in one atomic step. Bad batches never reach dashboards.
**Usage:** "With write-audit-publish, yesterday's broken file would have stopped in staging instead of showing zero revenue."
**Related:** data quality checks, staging table, blue-green table swap, table branching
**Plain:** New data is kept out of sight, checked, and shown to users only if it passes.
**Simple:** A newspaper page is proofread before printing. Readers never see the draft with the typo.

### blue-green table swap
**Meaning:** Building a complete new version of a table or schema beside the live one, testing it, then switching names or pointers so queries move to the new version at once. The old copy can be kept for a quick rollback.
**Usage:** "Rebuild into the green schema and swap when the tests pass, so nobody reads a half-loaded table."
**Related:** atomic swap, rollback, write-audit-publish, blue-green deployment
**Plain:** A new copy of the data is prepared next to the current one, then they trade places in an instant.
**Simple:** Set up the new shop display behind a curtain, then swap it with the old one, which stays in the back just in case.

### multi-tenancy in data platforms
**Meaning:** Serving several customers or teams from one data platform while keeping their data, permissions, costs and performance apart. Isolation can be by separate accounts, databases or schemas, or by a tenant ID column with row-level security.
**Usage:** "Every table carries a tenant ID and the row access policy filters on it, so customers only see their own rows."
**Related:** row-level security, workload isolation, access control, noisy neighbor
**Plain:** Many customers share the same data system, but each one can only see and use their own part.
**Simple:** An apartment building shares pipes and a roof, while every apartment has its own lock.

### data deletion propagation
**Meaning:** Making sure a deletion in a source, such as a user asking for their data to be erased, reaches every downstream copy: raw files, warehouse tables, derived tables, feature stores, exports and eventually backups. Lineage shows where to look.
**Usage:** "We deleted the account in the app, but the email is still in three marts, so the deletion didn't propagate."
**Related:** data lineage, right to erasure, change data capture, retention policy
**Plain:** When a person's information has to be removed, it must be removed from all the places it was copied to, not just the first one.
**Simple:** Canceling a club membership means crossing the name off the main list and off every printed copy handed to staff.

### online vs offline feature store
**Meaning:** The two sides of a feature store. The offline store keeps historical feature values for building training sets, while the online store holds the latest values for fast lookup during live prediction. Computing both from the same definitions reduces training-serving skew.
**Usage:** "The model trained fine from the offline store, but the online value was stale and predictions drifted."
**Related:** feature store, training-serving skew, point-in-time join, inference
**Plain:** One store keeps the whole history to teach a model. The other keeps only current facts, ready instantly when the model makes a decision.
**Simple:** A bank keeps years of statements in the archive, while the cash machine only needs your balance right now.

### geospatial data (GeoParquet, H3)
**Meaning:** Data tied to locations, such as points, routes and areas. GeoParquet is a convention for storing geometries in Parquet files, and H3 is a hierarchical grid of mostly hexagonal cells, used to group and join data by area.
**Usage:** "Convert the coordinates to H3 cells and group by cell, that's much cheaper than testing every polygon."
**Related:** spatial index, spatial join, PostGIS, Parquet
**Plain:** Information about places on Earth. There are shared file formats for it and ways to cut the map into small cells for counting.
**Simple:** Lay a honeycomb over a city map and count the bike rentals in each six-sided cell.

### NiFi
**Meaning:** Apache NiFi is an open-source tool for moving and transforming data between systems, built by connecting processors in a visual web interface. It queues data between steps, applies back-pressure and records the provenance of each item.
**Usage:** "NiFi picks up the files from the plant servers, adds the site ID and pushes them to Kafka."
**Related:** data pipeline, back-pressure, data provenance, Apache Kafka
**Plain:** A program where you draw how data should travel from one system to another by connecting boxes on a screen.
**Simple:** Like a parcel sorting line with conveyor belts: each station does one thing, and belts hold parcels when a station is busy.

### Apache Beam (Dataflow)
**Meaning:** An open-source programming model for defining data pipelines that handle both batch and streaming data with the same concepts. The code runs on a chosen runner, such as Google Cloud Dataflow, Apache Flink or Spark.
**Usage:** "We wrote it in Beam, so the backfill and the live stream share the same transforms and run on Dataflow."
**Related:** stream processing, windowing, watermark, Apache Flink
**Plain:** A way to describe data processing once and use it both for stored data and for data that keeps arriving. Different engines can carry it out.
**Simple:** One recipe works whether you cook a whole crate at once or each vegetable as it is delivered, in different kitchens.

### Arrow Flight
**Meaning:** A protocol from Apache Arrow, built on gRPC, for sending large amounts of columnar data between services. Data travels in Arrow's in-memory format, which avoids converting it row by row, and a transfer can be split into parallel streams.
**Usage:** "Fetching results over Arrow Flight instead of the row-based driver cut most of our export time."
**Related:** Apache Arrow, gRPC, columnar format, serialization
**Plain:** A fast way for programs to send big tables to each other without repacking the data on the way.
**Simple:** Moving a full, sorted bookshelf in one piece instead of packing every book in a box and shelving them again.
