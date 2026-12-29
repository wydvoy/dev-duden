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
