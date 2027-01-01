# Database Products and Tools

Databases, hosted platforms, data access libraries and client tools that developers name in everyday work.

### Neon (serverless Postgres)
**Meaning:** A hosted PostgreSQL service that separates storage from compute, so databases can scale down to zero when idle and be branched in seconds. Now part of Databricks. After idling, the first query has to wait for a start.
**Usage:** "Each preview deployment gets its own Neon branch."
**Related:** database branching, scale to zero, PostgreSQL, compute separation
**Plain:** A Postgres database in the cloud that switches off when nobody uses it.
**Simple:** A hallway light with a motion sensor.

### PlanetScale
**Meaning:** A managed database platform known for running MySQL on Vitess, with branches and deploy requests for schema changes, and now also offering PostgreSQL. It targets high traffic and online schema changes without downtime.
**Usage:** "Open a deploy request in PlanetScale instead of running the ALTER by hand."
**Related:** Vitess / Citus, database branching, online schema change, sharding
**Plain:** A hosted database service made for large, busy applications.
**Simple:** Resurfacing a motorway one lane at a time while the traffic keeps moving.

### Turso (libSQL)
**Meaning:** A database platform based on SQLite technology. Its open-source libSQL is a SQLite fork with server access and replication, and the team is also building a new SQLite-compatible engine in Rust. It suits many small databases, for example one per user, and local copies inside the application. Supabase announced its acquisition in October 2026.
**Usage:** "Give each tenant its own Turso database, they're tiny anyway."
**Related:** SQLite, embedded database, multi-tenancy
**Plain:** A service for running a large number of small databases, for example one for each user.
**Simple:** A small locker for every guest, not one huge shared cloakroom.

### Prisma (Prisma ORM)
**Meaning:** A TypeScript ORM in which you describe the data model in a schema file and get fully typed queries plus migrations. Convenient for common queries; complex ones may need raw SQL.
**Usage:** "Rename the field in the Prisma schema, create the migration and let the type errors show what else to change."
**Related:** ORM, Drizzle, schema migration tool, type safety
**Plain:** A tool that lets TypeScript programmers use a database with fewer mistakes.
**Simple:** A phrasebook that writes the foreign sentence for you and warns about wrong words.

### Drizzle (Drizzle ORM)
**Meaning:** A lightweight TypeScript ORM and query builder whose tables are defined in code and whose queries closely follow SQL. It has little overhead and no separate generation step for types, but expects you to know SQL.
**Usage:** "In Drizzle the join looks like the SQL you'd write anyway, only typed."
**Related:** Prisma, query builder, ORM, type inference
**Plain:** A thin helper for writing database queries in TypeScript that still look like SQL.
**Simple:** A bicycle with a small motor: you still steer and pedal.

### SQLAlchemy
**Meaning:** The most widely used database toolkit for Python. Its Core layer builds SQL expressions, and its ORM on top maps classes to tables and tracks changes in a session. Migrations are usually handled by Alembic.
**Usage:** "Load the orders with selectinload in SQLAlchemy, otherwise it fires one query per user."
**Related:** ORM, eager loading, connection pool
**Plain:** The usual Python library for working with databases.
**Simple:** A gearbox with automatic and manual mode in the same car.

### Hibernate (JPA)
**Meaning:** The best-known ORM for Java and an implementation of the JPA standard, now Jakarta Persistence. It maps classes to tables, caches entities per session and loads related data lazily, a frequent source of N+1 queries.
**Usage:** "Turn on Hibernate's SQL logging, that page fires 300 selects."
**Related:** ORM, N+1 query problem, first-level cache, lazy loading
**Plain:** A Java library that saves program objects to a database and loads them again.
**Simple:** A valet who parks and fetches your car, sometimes making 300 trips.

### SQL-first code generation (sqlc, jOOQ)
**Meaning:** Tools that generate typed code from SQL or from the database schema, so queries are checked at build time without a full ORM. sqlc turns written queries into functions; jOOQ generates classes for writing SQL in Java.
**Usage:** "With sqlc the build fails when someone renames the column."
**Related:** query builder, ORM, code generation, type safety
**Plain:** You write the database query, and a tool produces safe program code for it.
**Simple:** A locksmith who cuts the key from your own lock.

### database client (DBeaver, pgAdmin, TablePlus, DataGrip)
**Meaning:** A graphical program for browsing tables, running queries and editing data. Dangerous on production, where one click can change live data, so use a read-only account and a colour for each environment.
**Usage:** "Make the production connection red in DBeaver and read-only."
**Related:** psql, database role, SQL, read-only transaction
**Plain:** A program with windows and tables for looking into a database.
**Simple:** A glass-fronted control panel: keep the red buttons covered.

### Neo4j
**Meaning:** A widely used graph database that stores nodes and relationships with properties and is queried with Cypher. It is strong at following many connections, such as fraud rings or recommendations, and less suited to bulk aggregation.
**Usage:** "Friends of friends to four levels takes milliseconds in Neo4j."
**Related:** graph store, Cypher, traversal, knowledge graph
**Plain:** A database made for questions about how things are connected.
**Simple:** A detective's board with photos and red string.

### time-series databases (InfluxDB, TimescaleDB)
**Meaning:** Databases built for timestamped measurements, with time-based partitioning, compression and automatic expiry. InfluxDB is a dedicated product; TimescaleDB is a PostgreSQL extension whose hypertables split data into time chunks.
**Usage:** "Turn the readings table into a hypertable and compress anything older than a week."
**Related:** time-series store, time-series rollup, range partitioning
**Plain:** Databases made for values measured again and again over time.
**Simple:** A weather station's logbook that thins out old pages by itself.

### Bigtable and HBase
**Meaning:** Two wide-column stores for huge tables with fast access by row key. Bigtable is Google's managed service; HBase is an open-source system modelled on it that runs on HDFS. Row key design decides performance, since sequential keys create hot spots.
**Usage:** "Don't start the Bigtable row key with a timestamp, all writes land on one node."
**Related:** wide-column store, hot shard, Hadoop, partition key
**Plain:** Two databases for gigantic tables spread over many computers.
**Simple:** One till for all customers whose name starts with S: a long queue there, nobody elsewhere.

### ScyllaDB
**Meaning:** A wide-column database compatible with Cassandra's query language, written in C++ with one independent shard per CPU core. It aims for lower latency on fewer machines. Since version 2025.1 it is source-available, not open source, and free use is capped by cluster size.
**Usage:** "ScyllaDB took over the workload with a third of the nodes and the same drivers."
**Related:** Apache Cassandra, CQL, wide-column store, tail latency
**Plain:** A faster relative of the Cassandra database that existing programs can keep using.
**Simple:** The same recipe cooked in a kitchen where every cook has their own stove.

### search engines for apps (Meilisearch, Typesense, Algolia)
**Meaning:** Search services aimed at fast, typo-tolerant search as you type, with little setup. Meilisearch and Typesense can be self-hosted, Algolia is a hosted service. They hold a copy of the data that must be kept in sync.
**Usage:** "For the product search Typesense is enough, we don't need an Elasticsearch cluster."
**Related:** Elasticsearch, fuzzy search, faceted search, inverted index
**Plain:** Ready-made search boxes that find the right thing even with typos.
**Simple:** A shop assistant who knows what you mean when you ask for a scroodriver.

### Jepsen test
**Meaning:** A well-known kind of test, and the project behind it, that checks whether distributed databases keep their consistency promises while networks split, clocks drift and nodes crash. Published reports have uncovered lost or stale data in many systems.
**Usage:** "Read the Jepsen report before you trust their claim of strict serializability."
**Related:** linearizable read, partition tolerance, fault injection, strict serializability
**Plain:** An independent test of whether a database really keeps data safe when things break.
**Simple:** A crash test for databases.

### pgbench, TPC-C and TPC-H (database benchmarks)
**Meaning:** Common database load tests. pgbench ships with PostgreSQL and measures simple transactions per second, TPC-C models order processing and TPC-H analytical queries. Results only transfer to your system if the workload is similar.
**Usage:** "The pgbench numbers look great, but our load is reads with large joins."
**Related:** throughput, load testing, OLAP vs OLTP, benchmark
**Plain:** Standard speed tests for databases.
**Simple:** Fuel consumption from the brochure, not from your hilly commute.

### SQLite
**Meaning:** A small relational database engine that runs as a library inside the application and stores everything in a single file, with no separate server. It is common in phones, browsers, desktop software and small websites, and allows one writer at a time.
**Usage:** "For local development and this small tool, SQLite is plenty."
**Related:** embedded database, write-ahead log (WAL), database is locked (SQLITE_BUSY), continuous SQLite replication (Litestream)
**Plain:** A complete little database that lives in one file inside a program, with nothing extra to install or run.
**Simple:** A personal notebook you carry, compared with a records office you'd have to phone.

### Supabase
**Meaning:** A development platform built around a hosted PostgreSQL database, adding authentication, file storage, realtime updates and automatically generated APIs. Clients can query the database directly from the browser, so row level security rules must be set up correctly.
**Usage:** "We prototyped on Supabase, just make sure every table has row level security."
**Related:** PostgreSQL, PostgREST, row level security, backend as a service
**Plain:** A ready-made back end for apps: a database with login and file storage included.
**Simple:** Renting a furnished flat: the essentials are already there, but you still have to lock your own doors.

### Amazon Aurora
**Meaning:** AWS's managed relational database engine compatible with MySQL or PostgreSQL. It separates compute from a distributed storage layer replicated across availability zones, and read replicas share that storage.
**Usage:** "Failover on Aurora is quick because the replicas already see the same storage."
**Related:** Amazon RDS, read replica, failover, managed database (DBaaS)
**Plain:** Amazon's own rented database that behaves like MySQL or PostgreSQL and keeps several copies of the data.
**Simple:** Several clerks read from one shared, well protected archive, so a replacement clerk needs no copying first.

### Cloud SQL and AlloyDB
**Meaning:** Google Cloud's managed relational databases. Cloud SQL runs MySQL, PostgreSQL and SQL Server as a service. AlloyDB is a PostgreSQL-compatible service with Google's own storage design, aimed at demanding workloads.
**Usage:** "Start on Cloud SQL, move to AlloyDB if the analytics queries outgrow it."
**Related:** managed database (DBaaS), PostgreSQL, Amazon RDS, read replica
**Plain:** Databases that Google runs for you in its cloud, one standard and one built for heavier use.
**Simple:** Renting a regular car versus the sportier model with the same controls.

### Azure SQL Database
**Meaning:** Microsoft's fully managed cloud database based on the SQL Server engine. The service handles patching, backups and high availability, while some server-level features of a self-run SQL Server aren't available.
**Usage:** "That cross-database job won't run as is on Azure SQL Database."
**Related:** managed database (DBaaS), SQL Server Management Studio (SSMS), high availability, automated snapshots in managed databases
**Plain:** Microsoft's rented version of its SQL Server database, looked after by Microsoft.
**Simple:** A serviced apartment: cleaning and repairs are done for you, but you can't knock down walls.

### Cloudflare D1
**Meaning:** Cloudflare's managed SQL database built on SQLite, accessed mainly from Cloudflare Workers through a binding. It suits many smaller databases close to edge applications, because each one has a size cap and processes one query at a time.
**Usage:** "The Worker reads straight from D1, no connection pool to worry about."
**Related:** SQLite, edge computing, serverless, HTTP database driver (Data API)
**Plain:** A small hosted database for programs that run on Cloudflare's worldwide network.
**Simple:** A pocket notebook that the network provider keeps for your app, ready whenever one of its little programs runs.

### Upstash
**Meaning:** A provider of serverless data services, best known for a Redis-compatible database reachable over HTTP as well as the Redis protocol with usage-based or fixed-price plans. It fits serverless and edge functions that can't hold connections.
**Usage:** "We keep rate limit counters in Upstash so the edge functions can reach them."
**Related:** serverless, Redis, HTTP database driver (Data API), rate limiting
**Plain:** An online fast data store that you can rent, often paying only for what you use, without running a server yourself.
**Simple:** A coin locker instead of renting a whole storage unit: you pay for what you put in.

### TiDB
**Meaning:** An open-source distributed SQL database that speaks the MySQL protocol. It splits data across many nodes with automatic rebalancing, supports transactions across them and can serve analytical queries from a columnar copy.
**Usage:** "TiDB lets us grow past one MySQL server without sharding in application code."
**Related:** distributed database, sharding, NewSQL, columnar storage
**Plain:** A database that looks like MySQL to programs but spreads the data over many machines.
**Simple:** One library catalog, with the books stored across several buildings that you never need to choose between.

### Db2 (IBM Db2)
**Meaning:** IBM's family of relational database products, running on mainframes, IBM i, Linux, Unix and Windows. It is common in banks, insurers and other large organizations with long-lived systems.
**Usage:** "The policy data still lives in Db2 on the mainframe, we read it through a nightly export."
**Related:** relational database, mainframe, stored procedure, COBOL
**Plain:** IBM's database, often found quietly running the core records of large companies.
**Simple:** The old central vault of a bank: not trendy, but the accounts have lived there for decades.

### SAP HANA
**Meaning:** SAP's in-memory, mainly column-oriented database that runs both transactions and analytics. It is the database underneath SAP S/4HANA and can also be used for custom applications.
**Usage:** "The report runs directly on HANA, no separate warehouse load."
**Related:** in-memory database, columnar storage, data warehouse, ERP
**Plain:** A very fast database that keeps data in memory, used behind SAP's business software.
**Simple:** Having all company ledgers open on the table instead of fetching them from the basement.

### Teradata
**Meaning:** A long-established data warehouse platform that spreads data and query work across many parallel units. Large enterprises use it for heavy analytics, both on their own hardware and in the cloud.
**Usage:** "We're moving the Teradata jobs to the new warehouse, some of the SQL needs rewriting."
**Related:** data warehouse, massively parallel processing, OLAP, ETL
**Plain:** A system built for big companies to analyze very large amounts of business data.
**Simple:** A large team counting a warehouse together, each person responsible for their own aisles.

### Microsoft Access
**Meaning:** A desktop database from Microsoft that combines tables, forms, queries and reports in one application and file. Small offices built many tools with it, which become hard to manage with many simultaneous users or large data.
**Usage:** "The whole inventory runs on an old Access file on a shared drive, time to migrate."
**Related:** relational database, SQL Server Management Studio (SSMS), CRUD (create, read, update, delete), data migration
**Plain:** A database program on an office computer for building simple record-keeping tools without much programming.
**Simple:** A smart filing box with its own entry forms, fine for one small office and crowded for a whole company.

### Firebird
**Meaning:** An open-source relational database that grew out of Borland's InterBase. It can run as a server or embedded inside an application, has a small footprint and supports multiversion concurrency and stored procedures.
**Usage:** "The legacy accounting app ships with Firebird embedded, so there's no server to install."
**Related:** relational database, embedded database, MVCC, stored procedure
**Plain:** A free database that can either run on its own server or come packed inside a program.
**Simple:** A stove that works as a built-in appliance or as a portable camping cooker.

### H2 and HSQLDB (Java test database)
**Meaning:** Lightweight relational databases written in Java that can run in memory inside the application. They make tests fast to start, but their SQL and behavior differ from production databases, so some bugs only show against the real engine.
**Usage:** "The test passed on H2 and failed on Postgres, let's use a real database in CI."
**Related:** in-memory database, integration test, test container, SQL dialect
**Plain:** Small databases often used to try out Java programs quickly. They don't behave exactly like the real one.
**Simple:** Practicing in a driving simulator is quick and handy, but the real car still has surprises.

### PGlite (Postgres in WebAssembly)
**Meaning:** A build of PostgreSQL compiled to WebAssembly that runs as a library in the browser, Node.js and similar runtimes, with no separate server. It is used for tests, demos and local data in apps, typically serving a single connection.
**Usage:** "The tests spin up PGlite in memory, no container needed."
**Related:** PostgreSQL, WebAssembly, embedded database, integration test
**Plain:** A full PostgreSQL database packed so it runs inside a web page or a JavaScript program. WebAssembly is a format for fast code in browsers.
**Simple:** A ship in a bottle that actually sails: the big database, small enough to sit inside your app.

### SurrealDB
**Meaning:** A multi-model database that combines documents, graph relations and relational-style tables under its own SQL-like query language, SurrealQL. It can run embedded, as a single server or distributed.
**Usage:** "In SurrealDB the follow relation is a graph edge you can traverse in the query."
**Related:** multi-model database, document database, graph database, query language
**Plain:** A database that can store data in several styles at once and has its own way of asking for it.
**Simple:** One drawer system that holds folders, spreadsheets and a map of who knows whom.

### QuestDB
**Meaning:** An open-source time-series database built for high ingestion rates and fast queries on time-stamped data, queried with SQL plus time-oriented extensions such as SAMPLE BY.
**Usage:** "Pipe the market ticks into QuestDB and downsample with SAMPLE BY."
**Related:** time-series database, ingestion, downsampling, columnar storage
**Plain:** A database specialized in huge streams of measurements that each carry a time.
**Simple:** A logbook built for a sensor that reports thousands of times a second and for asking what the hourly average was.

### Prometheus TSDB
**Meaning:** The time-series storage engine inside the Prometheus monitoring system. It keeps labeled metric samples in compressed blocks on local disk, is queried with PromQL and by itself isn't meant as durable long-term or replicated storage.
**Usage:** "Label cardinality blew up the Prometheus TSDB, drop the user ID label."
**Related:** time-series database, PromQL, cardinality, monitoring
**Plain:** The built-in store where the Prometheus monitoring tool keeps its measurements over time. TSDB means time-series database.
**Simple:** A heart monitor's memory: a steady record of readings over time, used to spot trouble.

### Snowflake
**Meaning:** A cloud data warehouse that stores data separately from compute, so independent virtual warehouses can query the same tables and be resized or paused on their own. Compute time is what mainly drives cost.
**Usage:** "Give the analysts their own Snowflake warehouse and set it to auto-suspend."
**Related:** data warehouse, columnar storage, virtual warehouse, ELT
**Plain:** An online service for analyzing large amounts of business data, where storage and computing power are paid for separately.
**Simple:** One shared archive, and each team rents as many readers as it needs, only while they work.

### BigQuery
**Meaning:** Google Cloud's serverless analytical database that runs SQL over very large datasets without servers to manage. With on-demand pricing you pay by the data a query scans, so partitioning and selecting only needed columns matter.
**Usage:** "Don't SELECT * on that BigQuery table, you'll scan terabytes."
**Related:** data warehouse, columnar storage, partition pruning, OLAP
**Plain:** Google's online tool for asking questions about enormous amounts of data without setting up any machines.
**Simple:** A research service that charges by how many pages it must read to answer your question.

### Amazon Redshift
**Meaning:** AWS's managed data warehouse for SQL analytics, with columnar storage and parallel query execution. It is offered as provisioned clusters or as a serverless option, and can also query files in Amazon S3.
**Usage:** "Load the events into Redshift every hour and build the dashboards from there."
**Related:** data warehouse, columnar storage, massively parallel processing, ETL
**Plain:** Amazon's rented system for analyzing large collections of business data.
**Simple:** A counting hall where many workers each tally one column, then add their results together.

### ClickHouse
**Meaning:** An open-source column-oriented database built for very fast analytical queries over large volumes, especially events and logs. It prefers large batched inserts and handles frequent single-row updates and transactions less well than a relational database.
**Usage:** "Batch the inserts into ClickHouse, one row at a time creates far too many parts."
**Related:** columnar storage, OLAP, batch insert, compression
**Plain:** A database made for quickly summing and filtering billions of records.
**Simple:** Adding up one column is fast when each column is kept in its own stack, not spread through every file.

### Apache Druid and Pinot
**Meaning:** Distributed analytical databases that ingest event streams and answer aggregation queries with low latency for many concurrent users. They are often behind dashboards shown directly to customers.
**Usage:** "The seller dashboard reads from Pinot so it updates within seconds of a sale."
**Related:** OLAP, stream ingestion, ClickHouse, aggregation
**Plain:** Two open-source systems that can show fresh statistics to lots of people at once, almost instantly.
**Simple:** A stadium scoreboard that updates as the game happens and can be read by the whole crowd.

### Trino (Presto)
**Meaning:** A distributed SQL engine that queries data where it lives, such as object storage, relational databases and other systems, and can join across them. It doesn't store the data itself. Trino grew out of the Presto project, which also continues.
**Usage:** "With Trino you can join the lake tables against the Postgres customers in one query."
**Related:** federated query, data lake, OLAP, query engine
**Plain:** A tool that asks one question across several separate data stores and combines the answers.
**Simple:** A researcher who visits three archives and writes you one report without moving any documents.

### MotherDuck
**Meaning:** A hosted cloud service built around DuckDB, the in-process analytical database. It stores and shares databases online and can split query work between the local DuckDB and the cloud.
**Usage:** "Push the local DuckDB tables to MotherDuck so the team can query them too."
**Related:** DuckDB, OLAP, data warehouse, columnar storage
**Plain:** An online home for DuckDB, a small tool for analyzing data, so teams can share it.
**Simple:** Your personal spreadsheet moved to a shared online folder, where colleagues can work with it too.

### Hasura and PostGraphile
**Meaning:** Tools that generate a GraphQL API from a database, Hasura as a separate engine with its own permission rules and PostGraphile mainly from PostgreSQL's schema and permissions. Clients get queries and changes without hand-written endpoints.
**Usage:** "Expose the read models through Hasura and keep the business writes in our own service."
**Related:** GraphQL, PostgREST, row level security, schema
**Plain:** Tools that automatically create a way for apps to ask a database for exactly the data they need. GraphQL is a query language for such requests.
**Simple:** A ready-made service counter built straight from the stockroom's inventory list.

### PostgREST
**Meaning:** A standalone server that turns a PostgreSQL database into a REST API, exposing tables, views and functions as endpoints. Access control comes from database roles, grants and row level security, so those must be set up carefully.
**Usage:** "PostgREST serves the views directly, we didn't write a single controller."
**Related:** REST API, row level security, view, Supabase
**Plain:** A program that lets apps reach database tables through web addresses without writing server code.
**Simple:** A vending machine wired straight to the stockroom: each button is one shelf, and permissions decide who may press it.

### phpMyAdmin
**Meaning:** A web application written in PHP for managing MySQL and MariaDB: browsing tables, running SQL, importing and exporting. Many web hosts include it, and an exposed, outdated installation is a common attack target.
**Usage:** "Export the table through phpMyAdmin, that hosting plan gives no shell access."
**Related:** MySQL, SQL client, Adminer, least privilege
**Plain:** A website tool for looking into and editing a MySQL database with clicks.
**Simple:** A file explorer for your database that opens in the browser.

### Adminer
**Meaning:** A database management tool delivered as a single PHP file, working with MySQL, MariaDB, PostgreSQL, SQLite and others. It is quick to drop onto a server for a task and should be removed or protected afterwards.
**Usage:** "I uploaded Adminer to fix that one row, remember to delete it again."
**Related:** phpMyAdmin, SQL client, database server (database instance), access control
**Plain:** A tiny web page that lets you view and edit a database, contained in one file.
**Simple:** A pocket multitool: small, handy for a quick fix, and not something to leave lying around.

### MySQL Workbench
**Meaning:** Oracle's official graphical application for MySQL, with a SQL editor and server administration. Version 8 also offers visual schema modeling and reverse engineering, while the redesigned newer version may lack some of the older features.
**Usage:** "Reverse engineer the schema in Workbench 8 to get a diagram."
**Related:** MySQL, entity-relationship diagram, SQL client, MySQL Shell
**Plain:** The MySQL makers' desktop program for looking into, querying and managing databases.
**Simple:** A control panel for your database, with a desk for writing questions to it in the same window.

### SQL Server Management Studio (SSMS)
**Meaning:** Microsoft's main Windows application for administering and querying SQL Server and Azure SQL. It covers writing T-SQL, viewing execution plans, managing security and running backups and restores.
**Usage:** "Include the actual execution plan in SSMS and send me the screenshot."
**Related:** T-SQL, execution plan, Azure SQL Database, SQL Server recovery model (full, simple)
**Plain:** The Windows program people use to manage Microsoft's SQL Server database.
**Simple:** The cockpit for a SQL Server: gauges, switches and a place to type commands.

### MongoDB Compass
**Meaning:** MongoDB's official graphical client for browsing collections and documents, building queries and aggregation pipelines, inspecting explain plans and managing indexes.
**Usage:** "Build the pipeline stage by stage in Compass, then copy it into the code."
**Related:** MongoDB, aggregation pipeline, document database, index
**Plain:** A desktop program for looking into a MongoDB database, which stores data as documents.
**Simple:** A magnifying glass for opening folders of records and seeing each one laid out.

### Redis Insight
**Meaning:** Redis's official graphical tool for browsing keys, viewing values by data type, running commands and analyzing memory use and slow commands.
**Usage:** "Open it in Redis Insight and sort by memory to find the huge keys."
**Related:** Redis, Redis slow log, memory usage, key-value store
**Plain:** A visual tool for seeing what is stored in Redis and what is taking up space.
**Simple:** Turning on the light in a storage room so you can see which boxes are the big ones.

### Beekeeper Studio
**Meaning:** A cross-platform desktop SQL client with an open-source community edition and paid features. It connects to databases such as PostgreSQL, MySQL, SQLite and SQL Server for browsing tables and writing queries.
**Usage:** "I use Beekeeper Studio because one app covers our Postgres and the SQLite files."
**Related:** SQL client, PostgreSQL, SQLite, Adminer
**Plain:** A desktop program with a friendly window for exploring and querying several kinds of databases.
**Simple:** One universal remote that works with several different TVs.

### pgcli and mycli
**Meaning:** Command-line clients for PostgreSQL and for MySQL or MariaDB that add autocompletion of keywords, tables and columns, syntax highlighting and query history to the terminal.
**Usage:** "Switch to pgcli, the autocomplete saves you from looking up column names."
**Related:** psql, SQL client, command line, MySQL Shell
**Plain:** Text-based database tools that suggest words as you type, like your phone keyboard does.
**Simple:** Typing with predictive text instead of spelling out every long name yourself.

### dbdiagram and DBML
**Meaning:** DBML (Database Markup Language) is a small text format for describing tables, columns and relations. dbdiagram is a web tool that turns it into an entity-relationship diagram, and the text can be versioned alongside code.
**Usage:** "I sketched the new tables in DBML, paste it into dbdiagram to see the links."
**Related:** entity-relationship diagram, schema, data modeling, documentation
**Plain:** You describe your database layout in simple text, and a tool draws the picture.
**Simple:** Writing "kitchen next to living room" and getting a floor plan drawn for you.

### DB Fiddle (SQL playground)
**Meaning:** A website where you create a small schema, insert sample rows, run queries against a chosen database version and share the result as a link. It is handy for reproducing a problem, but never for real or sensitive data.
**Usage:** "Put a minimal example in a fiddle and I'll look at the query."
**Related:** SQL, sample database (Northwind, Sakila, Chinook), minimal reproducible example, SQL dialect
**Plain:** An online sandbox for trying database commands without installing anything.
**Simple:** A practice whiteboard you can photograph and send to a friend for help.

### sample database (Northwind, Sakila, Chinook)
**Meaning:** Ready-made example schemas with data used to learn and demonstrate SQL. Northwind models a trading company, Sakila a film rental shop and Chinook a digital music store.
**Usage:** "Practice the joins on Chinook before you touch our tables."
**Related:** SQL, join, seed data, DB Fiddle (SQL playground)
**Plain:** A pretend company's data that you can safely practice database questions on.
**Simple:** A flight simulator with a made-up airport: realistic enough to learn on, and nothing real can break.

### sysbench and HammerDB
**Meaning:** Benchmarking tools that generate load on databases. sysbench is a scriptable command-line tool popular for MySQL and also usable with PostgreSQL, while HammerDB runs workloads derived from TPC benchmarks against several databases.
**Usage:** "Run sysbench on the old and new instance with the same settings and compare latency."
**Related:** benchmark, throughput, latency, YCSB
**Plain:** Programs that pile artificial work onto a database to measure how much it can handle.
**Simple:** Loading a bridge with test trucks before real traffic is allowed on it.

### YCSB
**Meaning:** The Yahoo! Cloud Serving Benchmark, an open-source framework with standard read, write and scan mixes for comparing key-value and cloud databases. Results depend heavily on data size, configuration and consistency settings.
**Usage:** "Use YCSB workload A for the half reads, half updates case."
**Related:** benchmark, key-value store, throughput, sysbench and HammerDB
**Plain:** A standard test for comparing how fast different data stores read and write.
**Simple:** Having several cars drive the same test track, keeping in mind that tires and load affect the times.

### pgBadger
**Meaning:** An open-source log analyzer for PostgreSQL that turns server logs into detailed reports on slow and frequent queries, locks, temporary files, connections and checkpoints. The useful detail depends on the logging settings.
**Usage:** "Feed yesterday's logs to pgBadger and see which query ate the most total time."
**Related:** slow query log, error log (server log), PostgreSQL, pg_stat_statements
**Plain:** A tool that reads the database's diary and turns it into a readable report with charts.
**Simple:** A yearly bank summary that shows where the money went, made from thousands of single entries.

### Percona Toolkit
**Meaning:** A collection of open-source command-line tools for MySQL and related databases, including pt-online-schema-change for altering tables with little blocking and pt-query-digest for summarizing slow query logs.
**Usage:** "Use pt-online-schema-change for that big table, a plain ALTER is too risky."
**Related:** MySQL, online schema change, slow query log, Percona Monitoring and Management (PMM)
**Plain:** A toolbox of helper programs for people who look after MySQL databases.
**Simple:** A mechanic's tool roll with a special wrench for each awkward job.

### MySQL Shell
**Meaning:** MySQL's advanced command-line client, mysqlsh, with SQL, JavaScript and Python modes. It includes the AdminAPI for setting up replication clusters, parallel dump and load utilities and an upgrade compatibility checker.
**Usage:** "Run the upgrade checker in MySQL Shell before we plan the new version."
**Related:** MySQL, parallel dump and restore, replication, MySQL Workbench
**Plain:** A newer typed-command tool for MySQL that can also run small scripts for administration.
**Simple:** A remote control with programmable buttons, compared with one that only sends single commands.

### pgcrypto, hstore and uuid-ossp (Postgres extensions)
**Meaning:** Three bundled PostgreSQL extensions. pgcrypto provides hashing and encryption functions, hstore a key-value column type and uuid-ossp functions for several UUID variants. Newer versions generate random UUIDs with the built-in gen_random_uuid.
**Usage:** "You don't need uuid-ossp just for random IDs, gen_random_uuid is built in."
**Related:** extension, UUID, JSONB, encryption at rest
**Plain:** Optional add-ons that give PostgreSQL extra skills: scrambling data, storing name and value pairs, and making unique IDs.
**Simple:** Attachments for a kitchen mixer: you add the one you need and leave the rest in the drawer.

### Apache Calcite
**Meaning:** An open-source Java framework providing SQL parsing, validation, relational algebra and query optimization, without its own data storage. Other data systems embed it so they don't have to write a query planner from scratch.
**Usage:** "The engine uses Calcite for parsing and planning, so the dialect quirks come from there."
**Related:** query optimizer, SQL parser, query planner, Trino (Presto)
**Plain:** A building block that lets other software understand SQL and plan how to answer it.
**Simple:** A ready-made route planner that different delivery firms install, each driving their own vans.

### DB-Engines ranking
**Meaning:** A regularly updated online list ranking database systems by popularity, based on signals such as web mentions, searches, job offers and technical discussions. It doesn't measure quality, performance or installed base.
**Usage:** "It's high on DB-Engines, but that doesn't tell us it fits our workload."
**Related:** database management system, benchmark, YCSB, technology selection
**Plain:** A popularity chart for database products, not a test of which is best.
**Simple:** A music chart shows which songs get attention, not which one suits your wedding.
