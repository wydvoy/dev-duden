# NoSQL Stores

The non-relational families (document, key-value, wide-column and graph) and the consistency language used to describe them.

---

### NoSQL
**Meaning:** A catch-all for stores that relax the relational model, trading uniform joins and schemas for scale, flexible shape or specialised access patterns.
**Usage:** "NoSQL fits the event payloads, the schema changes twice a month."
**Related:** document store, key-value store, wide-column store
**Plain:** NoSQL is a broad label for databases that loosen the usual table-and-relationship rules, giving up easy cross-table lookups and fixed layouts for scale, flexible data or special uses.
**Simple:** Instead of one giant spreadsheet with strict columns, a team keeps folders, sticky notes and contact cards, each suited to its own job.

### document store
**Meaning:** A NoSQL store holding semi-structured documents (often JSON-like), queried by fields inside the document rather than by joins.
**Usage:** "Each order is one self-contained document in the document store."
**Related:** NoSQL, aggregate-oriented model, embedding vs referencing
**Plain:** A NoSQL database that stores each record as a self-contained document with named fields, often in a JSON-like format, and searches by those fields rather than linking tables.
**Simple:** A filing cabinet where each customer has one folder holding everything about them, instead of facts scattered across many ledgers.

### document (record)
**Meaning:** A single self-describing unit of data with named fields and nested values, the storage unit of a document store.
**Usage:** "Store the whole cart as one document so checkout reads it once."
**Related:** document store, denormalization, aggregate
**Plain:** A document is one self-describing record with named fields that can contain nested details. It is the basic unit a document store saves.
**Simple:** A recipe card listing title, cook time and ingredients, each ingredient with its own amount, all on one card.

### aggregate-oriented model
**Meaning:** A data model grouping related values into an aggregate that is fetched and stored as one unit, the basis of most NoSQL designs.
**Usage:** "The aggregate-oriented model has one write per order event, no cross-document transaction."
**Related:** document store, aggregate root, consistency boundary
**Plain:** A data design that groups related values into one bundle, which is always saved and loaded as a single unit. Most NoSQL databases are built around it.
**Simple:** A lunchbox packed with sandwich, fruit and drink: you grab the whole box at once rather than fetching each item separately.

### embedding (embedded document)
**Meaning:** Storing a related object nested inside its parent document, trading duplication and size limits for single-fetch reads.
**Usage:** "Embedding the shipping address avoids a join on every order read."
**Related:** referencing, document, denormalization
**Plain:** A related object is stored inside its parent document. Everything comes back in one read, at the cost of repeated copies and bigger documents.
**Simple:** Writing the delivery address directly on each parcel, rather than on a separate sheet the courier has to look up.

### referencing (normalization-by-reference)
**Meaning:** Storing related objects as separate documents linked by identifiers, the NoSQL analogue of foreign keys.
**Usage:** "Reference the customer by id instead of embedding it ten thousand times."
**Related:** embedding, foreign key, join
**Plain:** Related objects are kept as separate documents, and one stores the other's ID number to link them, like a cross-reference.
**Simple:** A class list says "Sam, locker 14" instead of listing what's inside the locker; you go to locker 14 for that.

### key-value store
**Meaning:** A store mapping opaque keys to opaque values with point get/put semantics and minimal query ability beyond the key.
**Usage:** "Sessions live in a key-value store keyed by the session token."
**Related:** NoSQL, Redis, Memcached
**Plain:** A database that stores values under unique names (keys). You can save or fetch a value by its key, but can barely search any other way.
**Simple:** A coat check: hand over ticket 27, get back coat 27. The attendant can't find "the red coat" without a ticket.

### wide-column store (column-family store)
**Meaning:** A NoSQL family storing data in column families: sparse, schema-flexible tables optimised for huge writes and key-ordered scans.
**Usage:** "Metrics go to a wide-column store keyed by device then timestamp."
**Related:** column family, partition key, clustering key
**Plain:** A NoSQL database storing data in groups of related columns. Rows need not share the same columns, and it handles huge amounts of writing and reading rows in key order.
**Simple:** A huge diary where each day's page lists only what happened that day, and you can flip through pages in date order quickly.

### column family
**Meaning:** A group of related columns stored together in a wide-column store, sharing compaction and access settings.
**Usage:** "Put the counters in their own column family so compaction stays cheap."
**Related:** wide-column store, sparse column, TTL
**Plain:** In a wide-column database, a column family is a group of related columns stored together and sharing the same storage and tidy-up settings.
**Simple:** A toolbox with separate trays: screws and nails in one tray, measuring tools in another, each tray packed and cleaned on its own.

### sparse column
**Meaning:** A column present in only some rows, cheap in column-family stores that do not pad missing values.
**Usage:** "Sparse columns let each event type carry only its own fields."
**Related:** column family, schemaless, document store
**Plain:** A column that only some rows fill in. In databases that don't store anything for blanks, such columns cost almost nothing where they are empty.
**Simple:** A party sign-up sheet with an "allergies" box that only a few guests fill in; empty boxes take no effort.

### graph store (graph database)
**Meaning:** A store whose first-class citizen is the relationship, optimising traversals such as neighbours-of-neighbours over joins.
**Usage:** "Fraud rings are a graph problem, the graph store walks edges natively."
**Related:** edge, vertex, traversal
**Plain:** A database built around relationships between things. It is designed for following connections, such as friends of friends, instead of matching tables against each other.
**Simple:** A family tree on the wall: to find your cousin, you follow the lines from you to your parent to their sibling.

### vertex (node)
**Meaning:** An entity in a graph store holding properties, connected to other vertices by edges.
**Usage:** "Each account is a vertex with a risk score property."
**Related:** edge, graph store, traversal
**Plain:** A vertex is one item in a graph database, such as a person or account. It holds its own details and is linked to other items by connections.
**Simple:** On a classroom friendship map, each student's name bubble is a dot with their age and hobby written beside it.

### edge (relationship)
**Meaning:** A typed, directed connection between vertices, often carrying its own properties and weight.
**Usage:** "The edge records when the two accounts first transacted."
**Related:** vertex, graph store, traversal
**Plain:** An edge is a named, one-way link from one item to another in a graph database, often with its own details such as a date or strength.
**Simple:** An arrow from "Mia" to "Leo" labelled "follows since March" on a social app's friend map.

### traversal
**Meaning:** Walking edges step by step from a starting vertex, the query primitive graph stores optimise.
**Usage:** "A three-hop traversal finds every account linked to the suspect."
**Related:** edge, vertex, index-free adjacency
**Plain:** Following links step by step outward from one starting item, which is the main kind of search graph databases are built to do quickly.
**Simple:** Starting at your name on a family tree, you trace the lines to your parents, then their parents, one step at a time.

### index-free adjacency
**Meaning:** The graph-store property that each vertex directly references its neighbours, so traversal cost depends on hops, not table size.
**Usage:** "Index-free adjacency keeps deep traversals fast as the graph grows."
**Related:** traversal, edge, graph store
**Plain:** In a graph database, each item points straight at its neighbours. Following a link takes about the same effort however large the whole graph becomes.
**Simple:** Each house has a direct path to its neighbours, so walking next door takes the same steps whether the town has ten houses or ten thousand.

### time-series store
**Meaning:** A store optimised for timestamped measurements, with time-partitioned storage, compression and downsampling built in.
**Usage:** "Keep raw metrics in a time-series store and roll up after a week."
**Related:** retention, downsampling, TTL
**Plain:** A database made for measurements stamped with times. It stores data by time period, compresses it, and can shrink old detail into summaries.
**Simple:** A weather station logs the temperature every minute, then keeps only daily highs and lows for last year's records.

### schemaless (schema-on-read)
**Meaning:** A store accepting varied shapes without a declared schema, pushing validation to read time or the application.
**Usage:** "Schemaless ingestion honoured every producer's payload until reporting complained."
**Related:** sparse column, schema migration, document store
**Plain:** The database accepts records of any shape without a declared layout. Checking whether the data makes sense happens later, when it is read, or inside the app.
**Simple:** A drop box where people leave notes in any format; only when you sort through them do you find which are unreadable.

### eventual consistency
**Meaning:** A guarantee that replicas converge to the same value eventually, with stale reads possible in the meantime.
**Usage:** "Eventual consistency is fine for view counts and wrong for balances."
**Related:** strong consistency, consistency level, replica lag
**Plain:** Copies of data on different machines will all match in the end, but for a while a reader may see an older value.
**Simple:** You post a photo; one friend sees it at once while another's feed shows it a few moments later. Eventually everyone sees it.

### strong consistency (linearizability)
**Meaning:** The guarantee that every read reflects the latest completed write, as if there were a single copy serialising all operations.
**Usage:** "Strong consistency on the account row is non-negotiable."
**Related:** eventual consistency, linearizable read, quorum
**Plain:** A guarantee that every read shows the latest finished write, as if there were only one copy of the data handling everything in strict order.
**Simple:** A single scoreboard in a stadium: once the goal is marked, every fan who looks sees the new score.

### linearizable read
**Meaning:** A read guaranteed to observe every write that completed before it began and none that begins after it ends.
**Usage:** "Route balance reads to linearizable reads, reports can stay eventual."
**Related:** strong consistency, consistency level
**Plain:** A read that is guaranteed to include every write finished before the read started, and none that start after the read ends.
**Simple:** Checking your bank app right after a transfer clears: the new balance always shows, never the old one.

### consistency level
**Meaning:** A per-operation choice in NoSQL systems (one, quorum, all, strong/eventual) balancing latency against staleness and durability.
**Usage:** "Writes at quorum, reads at one, tuned per call site."
**Related:** quorum, eventual consistency, tunable consistency
**Plain:** A choice made for each request in a NoSQL database, such as waiting for one, a majority or all copies, trading speed against the chance of old or lost data.
**Simple:** Asking one friend for the party time is quick; asking everyone is slower but you're sure the answer is current.

### quorum (read/write quorum, R + W > N)
**Meaning:** A majority-based rule: writing to W of N replicas and reading from R, with R + W > N ensures reads see the latest write.
**Usage:** "With three replicas a quorum write of two survives one failure."
**Related:** consistency level, replication factor, tunable consistency
**Plain:** Data is kept on N copies. A write must reach W copies and a read asks R copies; when R plus W is more than N, every read overlaps at least one copy with the latest write.
**Simple:** Five friends keep the party time. You tell three; later you ask three. At least one person you ask heard the new time.

### replication factor (N)
**Meaning:** The number of copies of each item across nodes in a replicated store.
**Usage:** "Replication factor three across zones tolerates a lost zone."
**Related:** quorum, replica, availability zone
**Plain:** The replication factor is how many copies of each piece of data are kept on different machines.
**Simple:** You keep your house key on you, one with a neighbour and one under the mat: three copies, so losing one isn't a disaster.

### tunable consistency
**Meaning:** The ability to dial consistency per operation between speed and guarantees, the hallmark of many NoSQL stores.
**Usage:** "Tunable consistency lets the hot path read at one and the ledger at quorum."
**Related:** consistency level, quorum, eventual consistency
**Plain:** The ability to choose, for each request, how strict the data guarantees should be, trading faster answers against more certainty. Many NoSQL databases offer it.
**Simple:** A delivery app lets you pick "fast" or "signed for" each time you send something, depending on how much it matters.

### availability (in CAP)
**Meaning:** In CAP terms, every request receives a non-error response, even if the answer may be stale.
**Usage:** "Choose availability during partitions for the feed, consistency for payments."
**Related:** CAP theorem, partition tolerance, consistency
**Plain:** In the CAP sense, availability means every request gets a normal, non-error answer, even if that answer might be out of date.
**Simple:** A shop always answers "yes, we're open" when you phone, even if the opening times they read out are last week's.

### partition tolerance
**Meaning:** The guarantee that the system keeps operating when the network splits nodes into disconnected groups.
**Usage:** "Partition tolerance is mandatory for a multi-region store."
**Related:** CAP theorem, availability, split-brain
**Plain:** The system keeps working even when the network breaks and machines are split into groups that can't reach each other.
**Simple:** A storm cuts the phone line between two branch offices, but both keep serving customers on their own.

### CAP theorem (CAP trade-off)
**Meaning:** The principle that during a network partition a distributed store must choose consistency or availability; outside partitions both are possible.
**Usage:** "CAP forced the choice: stay available per region or refuse writes."
**Related:** partition tolerance, availability, eventual consistency
**Plain:** The CAP theorem says that when a network break splits machines apart, a spread-out database must choose: give possibly stale answers, or refuse some requests. Without a break it can do both.
**Simple:** The phone line between two ticket booths is cut. Each booth must either keep selling and risk double bookings, or stop selling.

### TTL (time to live, expiry)
**Meaning:** An automatic expiry attached to an item, after which the store deletes it, common for sessions, tokens and caches.
**Usage:** "Set a TTL of fifteen minutes on the login tokens."
**Related:** eviction, compaction, retention
**Plain:** A time to live (TTL) is an expiry time attached to a stored item. When it runs out, the database deletes the item automatically.
**Simple:** A parking ticket valid for two hours: once the time is up, it's no longer good, without anyone tearing it up.

### tombstone
**Meaning:** A deletion marker retained until all replicas have seen the delete, then later purged during compaction.
**Usage:** "Tombstones from the bulk delete ate a third of the compaction budget."
**Related:** compaction, eventual consistency, TTL
**Plain:** A marker left behind to say an item was deleted. It stays until every copy of the data has seen the delete, then is cleaned away later.
**Simple:** A sticky note saying "thrown out" where a file used to be, so every office knows; once everyone has checked, the note goes too.

### upsert
**Meaning:** An insert-or-update operation keyed by identity, creating the record if absent and replacing it if present.
**Usage:** "The sync job upserts by external id so reruns are harmless."
**Related:** idempotency key, MERGE, document store
**Plain:** An upsert saves a record by its ID: if no record with that ID exists, it creates one; if one exists, it replaces it.
**Simple:** Writing a friend's number in your contacts: new name, it's added; existing name, the old number is overwritten.

### secondary index in NoSQL (global secondary index, GSI)
**Meaning:** An index in a NoSQL store maintained asynchronously over a non-key attribute, offering query flexibility at eventual consistency and extra write cost.
**Usage:** "Add a global secondary index on email, reads accept a second of staleness."
**Related:** index, eventual consistency, write amplification
**Plain:** An extra lookup list in a NoSQL database, built on a field other than the main key. It allows more kinds of searches but updates lag behind and every write costs more.
**Simple:** A library adds a list of books by colour. It's handy, but the list is updated later, so new books may not appear yet.

### covering projection (projected attribute)
**Meaning:** Attributes copied into an index so queries can be answered from the index alone.
**Usage:** "Project the status into the index to skip the table fetch."
**Related:** secondary index, index-only scan
**Plain:** Extra details are copied into a lookup list (index) so that a question can be answered from the index alone, without opening the main records.
**Simple:** A phone's contact list shows each name with its number, so you can call without opening the full contact card.

### full-text search index
**Meaning:** An inverted index over text tokens, usually a separate engine or a store feature, supporting relevance-ranked search.
**Usage:** "Ship titles to a full-text search index instead of scanning documents."
**Related:** inverted index, secondary index
**Plain:** A lookup list that maps each word to the texts that contain it, used to search text and rank results by how well they match. Often run as a separate search tool.
**Simple:** Typing "pancakes" in a recipe app instantly lists every recipe mentioning pancakes, best matches first.

### inverted index
**Meaning:** An index mapping each term to the documents containing it, the core structure of text and search engines.
**Usage:** "The inverted index turns a word search into a posting-list lookup."
**Related:** full-text search index, B-tree index
**Plain:** An index that maps each word to the list of documents containing it. It is the core structure behind text search engines.
**Simple:** The index at the back of a cookbook: look up "garlic" and it lists every page where garlic appears.

### modelling for queries (query-first design)
**Meaning:** The NoSQL practice of designing tables around each known query's partition and sort keys, since unmodelled queries are often impossible.
**Usage:** "Design the table per query: that access pattern dictates the key."
**Related:** partition key, clustering key, access pattern
**Plain:** In NoSQL databases, tables are designed around each question the app will ask, because questions nobody planned for often cannot be answered at all.
**Simple:** Planning a lunchbox by first asking what you'll want at lunch, then packing exactly that, not just tossing in whatever's around.

### clustering key (sort key)
**Meaning:** In wide-column stores, the attribute ordering rows inside a partition, enabling range scans in key order.
**Usage:** "The clustering key is timestamp descending so the newest events read first."
**Related:** partition key, wide-column store, range sharding
**Plain:** In wide-column databases, the clustering key sets the order of rows inside one group, so a range of rows can be read in that order.
**Simple:** A photo album for one holiday, with pictures kept in date order so you can flip straight to days three through five.

### partition key
**Meaning:** The key selecting the partition or node holding an item; its cardinality and distribution decide balance and locality.
**Usage:** "A low-cardinality partition key put everything on one node."
**Related:** clustering key, shard key, hot partition
**Plain:** The partition key decides which group or machine stores an item. How many different values it has, and how evenly they spread, decides whether load is balanced.
**Simple:** Sorting mail into pigeonholes by surname initial; if almost everyone's name starts with "S", one pigeonhole overflows.

### DynamoDB (Amazon DynamoDB)
**Meaning:** A fully managed, serverless key-value and document database on AWS that partitions data by key for predictable low latency at any scale. Access patterns are designed up front around partition and sort keys, with secondary indexes for other queries.
**Usage:** "In DynamoDB we model by access pattern, so the user ID is the partition key and timestamp the sort key."
**Related:** NoSQL, secondary index in NoSQL (global secondary index, GSI), partition key, key-value store
**Plain:** A database service run by Amazon Web Services that stores data by lookup key and stays fast however much data you add, with no servers to manage.
**Simple:** A huge coat check: hand over your ticket number and get your coat back instantly, however busy it is.

### Elasticsearch (OpenSearch)
**Meaning:** A distributed search and analytics engine built on Apache Lucene that stores JSON documents in inverted indexes for fast full-text search, filtering and aggregations. OpenSearch is a fork created in 2021 and now governed under the Linux Foundation.
**Usage:** "Postgres handles orders, but product search runs in Elasticsearch for fuzzy matching and facets."
**Related:** inverted index, full-text search index, document store
**Plain:** A system that stores large amounts of text and data so it can be searched very quickly, like a search engine for your own app or logs.
**Simple:** Like a book's index at the back, but for millions of documents, finding every page that mentions a word.

### MongoDB
**Meaning:** A widely used document database that stores records as flexible JSON-like documents (BSON) in collections, with secondary indexes, an aggregation pipeline, replica sets for availability and sharding for scale.
**Usage:** "Each order is one MongoDB document with its line items embedded, so reads need no joins."
**Related:** document store, NoSQL, replica set, sharding
**Plain:** A popular database that stores each record as a flexible bundle of named fields, rather than in strict rows and columns.
**Simple:** Like keeping each customer in a folder that can hold any papers, instead of one rigid spreadsheet row.

### aggregation pipeline (MongoDB)
**Meaning:** MongoDB's query framework where documents pass through an ordered list of stages such as $match, $group, $lookup and $project, each transforming the stream. It handles filtering, joins and analytics inside the database.
**Usage:** "Put $match first in the aggregation pipeline so it can use the index before $group."
**Related:** MongoDB, document store, Aggregation
**Plain:** A way to process records in MongoDB, a document database, by passing them through a chain of steps like filter, group and reshape.
**Simple:** An assembly line where items are filtered, sorted into bins and then counted at the end.

### BASE (basically available, soft state, eventually consistent)
**Meaning:** A consistency model, contrasted with ACID, in which a distributed store favors availability, lets state be temporarily inconsistent across replicas and guarantees replicas converge eventually.
**Usage:** "The store is BASE, so a read right after a write can return the old value."
**Related:** ACID, eventual consistency, CAP theorem (consistency, availability, partition tolerance)
**Plain:** A design approach where a database stays available and fast, accepting that copies may briefly disagree before catching up.
**Simple:** Shared notes sync later: you may briefly see an old version, but all devices match in the end.

### BSON (Binary JSON)
**Meaning:** A binary encoding of JSON-like documents used by MongoDB for storage and wire transfer. It adds types JSON lacks, such as dates, binary data, 64-bit integers, decimals and ObjectId.
**Usage:** "The ID is a BSON ObjectId, so convert it before comparing it to the string from the URL."
**Related:** MongoDB, JSON (JavaScript Object Notation), serialization format (binary serialization)
**Plain:** A compact computer-friendly version of the common JSON data format, used by MongoDB, with extra data types like dates.
**Simple:** The same shopping list, packed in a tighter format with labels saying which items are numbers or dates.

### capacity units (RCU/WCU, provisioned vs on-demand)
**Meaning:** Throughput units in managed NoSQL databases such as DynamoDB, where a read or write capacity unit covers one operation of a set size per second. Tables are provisioned with fixed units or billed per request on demand.
**Usage:** "We keep getting throttled at peak; switch the table to on-demand or raise the provisioned WCU."
**Related:** DynamoDB (Amazon DynamoDB), Throttling, Autoscaling
**Plain:** Units for how much reading and writing a cloud database can do each second, either reserved ahead of time or paid as used.
**Simple:** Booking a set number of lanes at the pool versus paying per swim whenever you show up.

### Apache Cassandra
**Meaning:** An open-source, distributed wide-column database with a masterless ring architecture, tunable consistency and high write throughput. Data is partitioned by key across nodes and modeled around query patterns.
**Usage:** "Model the Cassandra table around the query; you cannot join or filter on non-key columns efficiently."
**Related:** wide-column store (column-family store), consistency level, consistent hashing
**Plain:** A free database spread across many machines with no single boss server, built to handle huge numbers of writes and keep running when machines fail.
**Simple:** A chain of equal shops each holding part of the stock, so closing one does not shut the business.

### change stream (DynamoDB Streams, MongoDB change streams)
**Meaning:** A database feature that exposes an ordered, resumable feed of inserts, updates and deletes so consumers can react to changes without polling. Examples include DynamoDB Streams and MongoDB change streams.
**Usage:** "Hook a function to the change stream so the search index updates whenever an order changes."
**Related:** Change data capture (CDC), event-driven architecture, oplog (MongoDB operations log)
**Plain:** A live feed from the database listing every change in order, so other programs can react right away instead of checking again and again.
**Simple:** Like a shop's receipt printer copy going straight to the warehouse, so they see every sale as it happens.

### CQL (Cassandra Query Language)
**Meaning:** The SQL-like query language of Apache Cassandra and compatible stores such as ScyllaDB. It looks like SQL but has no joins and is designed around efficient queries driven by the partition key and clustering columns.
**Usage:** "That CQL query needs ALLOW FILTERING, which means the table is modeled wrong for it."
**Related:** keyspace (Cassandra), wide-column store (column-family store), partition key, clustering key (sort key)
**Plain:** CQL is the language used to ask the Cassandra database for data. It looks like the common SQL language but is built for lookups the data layout supports well.
**Simple:** Like a library built for fetching books by shelf number, where asking for "all blue books" means searching the whole building.

### document validation (schema validation)
**Meaning:** Rules a document database enforces on writes to check required fields, types and value ranges, often expressed as JSON Schema. It adds structure to otherwise schemaless collections and rejects or warns on bad documents.
**Usage:** "Turn on document validation for the users collection so nobody can insert a record without an email."
**Related:** JSON schema, schemaless (schema-on-read), schema-on-write, document store
**Plain:** A set of rules the database checks before saving a record, such as which fields must exist and what kind of value each holds.
**Simple:** Like a form that won't submit until you fill in your name and the phone box only takes digits.

### time-series rollup (retention downsampling)
**Meaning:** Aggregating older time-series data into coarser intervals, such as per-second points into per-hour averages, and discarding the raw points. It keeps long histories cheap to store and fast to query.
**Usage:** "Roll up metrics older than 30 days to five-minute averages, nobody needs per-second data from last year."
**Related:** time-series store, data retention (retention period), continuous aggregate, materialized view
**Plain:** Old detailed measurements are summarized into fewer, broader values, such as hourly averages, and the fine details are thrown away to save space.
**Simple:** Like keeping daily step counts for this week but only monthly totals for past years.

### embedded database (in-process database)
**Meaning:** A database engine linked into the application as a library and running in its process, with no separate server. SQLite, RocksDB and LevelDB are common examples, often used for local storage or as building blocks of larger systems.
**Usage:** "We use an embedded database on each node instead of calling out to a shared server."
**Related:** SQLite, LSM tree (log-structured merge tree), key-value store
**Plain:** A database that lives inside the program itself instead of running as a separate service, storing its data in local files.
**Simple:** Like a notebook in your own bag versus a records office you have to phone each time.

### Gremlin (graph traversal language)
**Meaning:** A graph query language from Apache TinkerPop that expresses queries as step-by-step traversals across vertices and edges. It is supported by several graph databases, alongside declarative alternatives such as Cypher and GQL.
**Usage:** "Write a Gremlin traversal that walks from the user to friends of friends and counts them."
**Related:** graph store (graph database), Cypher (graph query language), traversal
**Plain:** Gremlin is a language for asking a graph database questions by describing a walk from one connected item to the next.
**Simple:** Like giving directions: start at Anna, go to her friends, then to their friends, and count who you meet.

### in-memory database (IMDB)
**Meaning:** A database that keeps its working data primarily in RAM rather than on disk, giving very low latency. Durability comes from snapshots, append logs or replication; Redis and SAP HANA are examples.
**Usage:** "Session state lives in an in-memory database, so reads take well under a millisecond."
**Related:** Redis (usage pattern), cache, persistence, key-value store
**Plain:** A database that keeps its data in the computer's fast working memory instead of on the disk, so answers come back very quickly.
**Simple:** Like keeping the phone numbers you need in your head instead of looking them up in a book each time.

### keyspace (Cassandra)
**Meaning:** The top-level namespace in Cassandra-style databases that groups tables and defines replication settings such as replication factor and strategy. It plays the role a database or schema plays in SQL systems.
**Usage:** "Create a separate keyspace for analytics with a replication factor of three."
**Related:** CQL (Cassandra Query Language), replication factor, wide-column store (column-family store)
**Plain:** A named container for a group of tables in some databases, which also sets how many copies of the data are kept.
**Simple:** Like a filing cabinet that holds several drawers and has a sign saying how many photocopies to keep.

### multi-model database
**Meaning:** A database that supports several data models, such as documents, key-value, graph and relational, through one engine and query layer. It avoids running a separate specialised store for each model.
**Usage:** "A multi-model database lets us keep the graph of follows and the profile documents in one place."
**Related:** document store, graph store (graph database), key-value store, polyglot persistence
**Plain:** One database that can store data in several different shapes, like tables, documents and networks, instead of needing a different product for each.
**Simple:** Like a kitchen appliance that bakes, steams and grills, so you don't need three machines.

### Cypher (graph query language)
**Meaning:** A declarative graph query language, created for Neo4j and the basis of the GQL standard, that matches patterns of nodes and relationships using ASCII-art syntax like (a)-[:FOLLOWS]->(b).
**Usage:** "In Cypher the recommendation query is one MATCH pattern instead of five SQL joins."
**Related:** graph store (graph database), Gremlin (graph traversal language), pattern matching
**Plain:** Cypher is a language for asking a graph database questions by drawing the shape of connections you want, such as people who follow people.
**Simple:** Like asking: find any person who knows someone who works at a bakery, by sketching it as dots and arrows.

### Redis data structures (sorted set, hash, stream)
**Meaning:** The native value types Redis offers beyond plain strings, including lists, sets, hashes, sorted sets, streams and bitmaps. Each comes with atomic server-side commands, which makes leaderboards, queues and counters simple to build.
**Usage:** "Use a sorted set keyed by score for the leaderboard, ZREVRANGE gives the top ten instantly."
**Related:** Redis (usage pattern), Leaderboard, key-value store, in-memory database (IMDB)
**Plain:** Redis can store not just single values but ready-made shapes like ordered score lists, labeled records and message lines, each with built-in commands.
**Simple:** Like a toolbox with a ranked scoreboard, a card index and a ticket roll already built, instead of only loose paper.

### schema-on-write
**Meaning:** The approach where data must conform to a defined schema when it is written, so invalid records are rejected up front. Relational databases work this way, in contrast to schema-on-read, where structure is applied at query time.
**Usage:** "The warehouse is schema-on-write, so bad rows fail the load instead of breaking dashboards later."
**Related:** schemaless (schema-on-read), schema, document validation (schema validation)
**Plain:** Data has to match the agreed layout before it is saved, so mistakes are caught at the door instead of later.
**Simple:** Like a parcel locker that only accepts boxes of the right size when you drop them off.

### single-table design (DynamoDB)
**Meaning:** A DynamoDB modelling approach that stores many entity types in one table, using generic composite partition and sort keys plus secondary indexes so each access pattern is served by a single query without joins.
**Usage:** "With single-table design, the order and its line items share a partition key, so one query fetches both."
**Related:** DynamoDB (Amazon DynamoDB), partition key, clustering key (sort key), secondary index in NoSQL (global secondary index, GSI)
**Plain:** Storing many kinds of records, like customers and orders, together in one table, arranged so the records you need together can be fetched in one go.
**Simple:** Like filing a customer's letters, invoices and receipts in the same folder so you grab everything at once.

### read concern and write concern (MongoDB)
**Meaning:** MongoDB settings for how safely a read or write counts as done. Write concern majority waits until most members have the data, so it survives a failover; read concern majority returns only such data. Weaker settings are faster but can lose or show data that is rolled back.
**Usage:** "Payments get write concern majority, page views don't need it."
**Related:** consistency level, replica set, quorum, durability
**Plain:** How many copies must confirm before saved counts as saved.
**Simple:** Telling one colleague about the meeting, or waiting until most of the team has nodded.

### unbounded array (document growth)
**Meaning:** A document design mistake in which an embedded list, such as comments, grows without limit. Documents become slow to load and update and can hit the size limit, 16 MB in MongoDB. Referencing or splitting into buckets avoids it.
**Usage:** "Move the log entries out, that's an unbounded array inside the device document."
**Related:** embedding, referencing, document, aggregate-oriented model
**Plain:** A list inside a record that never stops growing until the record gets too big.
**Simple:** A guest book glued into your passport.

### index mapping and analyzer (Elasticsearch)
**Meaning:** The mapping defines each field's type in a search index; the analyzer defines how text is split and normalised into terms. A field's type cannot simply be changed later, so a mistake usually means reindexing.
**Usage:** "The SKU was mapped as text and got split at the hyphen, it has to be a keyword field."
**Related:** Elasticsearch, inverted index, stemming / lemmatization
**Plain:** Settings for how a search engine reads and stores each field.
**Simple:** Deciding whether a hyphenated surname is filed as one name or two.

### faceted search (facets, aggregations)
**Meaning:** Search results with filters and counts per category, such as brand and price range, that update with every selection. Counting across large result sets is expensive, so search engines use dedicated columnar structures for it.
**Usage:** "Show the facet counts for size and colour next to the results."
**Related:** Elasticsearch, aggregation pipeline, search engines for apps, metadata filter
**Plain:** Filters beside the search results that show how many hits each option has.
**Simple:** A shoe shop where each shelf shows how many pairs it has in your size.

### fuzzy search (edit distance matching)
**Meaning:** Search that also finds terms with small differences such as typos, often measured by the number of changed letters or shared three-letter groups. Too much tolerance brings irrelevant hits, especially for short words.
**Usage:** "Allow one typo from five letters on, otherwise fuzzy search turns cat into car."
**Related:** trigram index, Levenshtein distance, full-text search index, search engines for apps
**Plain:** Search that still finds the right thing when you mistype.
**Simple:** The post still delivers a letter with a misspelt street name.

### RDF triple store (SPARQL)
**Meaning:** A graph database that stores facts as subject, predicate and object and is queried with SPARQL. Common for linked open data and ontologies such as Wikidata, whereas application graphs more often use property graphs.
**Usage:** "Pull the list of cities from Wikidata with a SPARQL query."
**Related:** graph store, knowledge graph, Neo4j, Cypher
**Plain:** A database of simple three-part statements that can be linked across the web.
**Simple:** Flashcards saying Paris, is capital of, France.
