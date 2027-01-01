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

### SQL vs NoSQL
**Meaning:** SQL databases store related tables, enforce a schema and join data in flexible queries. NoSQL covers document, key-value, wide-column and graph stores, usually modeled around known access patterns. Many products now blur the line, so the choice depends on the workload.
**Usage:** "The SQL vs NoSQL question comes down to whether we know our queries up front."
**Related:** relational database, document database, key-value store, access pattern
**Plain:** SQL (Structured Query Language) databases use linked tables. NoSQL ones organize data in other ways suited to particular uses.
**Simple:** A spreadsheet with linked sheets answers many kinds of questions. A stack of ready-filled folders answers the expected one very fast.

### document ID (_id, ObjectId)
**Meaning:** The value that uniquely identifies a document in its collection. In MongoDB it is the _id field, indexed automatically, and defaults to an ObjectId, a 12-byte value that begins with its creation time.
**Usage:** "Look it up by _id, and don't pass the string where the field holds an ObjectId."
**Related:** primary key, ObjectId, collection, UUID
**Plain:** A unique label every stored record carries, so it can be found again without mix-ups.
**Simple:** Every cloakroom ticket has its own number, and handing it over brings back exactly your coat.

### collection
**Meaning:** A named group of documents in a document database such as MongoDB, roughly comparable to a table. Documents in it may differ in fields, and indexes, validation rules and sharding are set up per collection.
**Usage:** "Orders and customers are separate collections, and only the orders collection is sharded."
**Related:** document, table, index, schema validation
**Plain:** A folder in the database that holds similar records, which don't all have to look the same.
**Simple:** A binder of recipes: some have photos, some don't, but they all belong in the same binder.

### nested field (dot notation)
**Meaning:** A value inside an embedded object or array of a document, addressed by joining the path with dots, such as address.city. Nested fields can be filtered, updated and indexed like top-level ones.
**Usage:** "Use dot notation to update address.city, otherwise you replace the whole address object."
**Related:** embedded document, multikey index, update operators, projection
**Plain:** A piece of information tucked inside another, reached by naming each step on the way.
**Simple:** Saying kitchen, top drawer, spoon leads straight to the spoon without emptying the whole kitchen.

### polymorphic document (schema version field)
**Meaning:** Documents of different shapes stored in one collection, such as several product kinds or old and new layouts. A type or schema version field tells the application how to read each one and lets old records be upgraded gradually.
**Usage:** "Check schemaVersion when loading, documents from before the change still have a single phone string."
**Related:** schema-on-read, collection, data migration, schema validation
**Plain:** Records in one place don't all look alike, and a label on each says which kind it is.
**Simple:** A recycling crate holds bottles and cans. The mark on each tells the sorter how to handle it.

### access pattern
**Meaning:** A specific read or write the application performs, with its filter, sort order, frequency and speed target, such as the latest orders of one customer. NoSQL schemas, keys and indexes are designed from this list first.
**Usage:** "Write down every access pattern before choosing the partition key, adding one later is painful."
**Related:** partition key, sort key, secondary index, data modeling
**Plain:** A concrete question or change the program needs the database to handle, known in advance.
**Simple:** A barista keeps cups and coffee within reach because those are needed a hundred times a day.

### MongoDB Atlas
**Meaning:** MongoDB's managed cloud database service, which runs clusters on major cloud providers and handles provisioning, patching, backups, failover and monitoring. Users still design schemas and indexes and control network access and database users.
**Usage:** "The staging cluster is on Atlas, add your IP to the access list first."
**Related:** managed database, replica set, sharding, IP allowlist
**Plain:** A service where the maker of MongoDB runs the database for you on rented computers.
**Simple:** Renting a serviced apartment: someone else fixes the boiler, but you still decide where your things go.

### mongosh (MongoDB shell)
**Meaning:** MongoDB's command-line shell, a JavaScript environment for connecting to a server, running queries, managing indexes and users and scripting administration tasks. It replaced the older mongo shell.
**Usage:** "Open mongosh and run explain on that query to see if it uses the index."
**Related:** connection string, database shell, explain plan, MongoDB Atlas
**Plain:** A text window where you type commands to talk to a MongoDB database.
**Simple:** Instead of clicking through menus, you tell the database what you want in typed sentences and read its reply.

### Mongoose
**Meaning:** A Node.js library that maps MongoDB documents to JavaScript objects using schemas and models. It adds type casting, validation, middleware hooks and population of references. Its rules apply in the application, so other clients bypass them.
**Usage:** "The Mongoose schema marks email as required, but that script wrote directly with the driver."
**Related:** object document mapper, schema validation, populate, Node.js
**Plain:** A helper for JavaScript programs that gives MongoDB data a defined shape and checks it before saving.
**Simple:** A clerk who checks your form before filing it, though anyone with a key to the cabinet can still skip the clerk.

### find and projection (MongoDB find)
**Meaning:** MongoDB's basic read: the filter passed to find chooses which documents match, and the projection chooses which fields come back. Returning only needed fields saves transfer, and an index holding all of them can answer the query alone.
**Usage:** "Add a projection to that find, we're pulling whole documents just to show names."
**Related:** query filter, covered query, cursor, index
**Plain:** Asking for certain records and saying which details of them you actually want.
**Simple:** Asking for all red cars on the lot, and only their license plates, not the full paperwork.

### update operators (MongoDB set, push, inc)
**Meaning:** Instructions that change parts of a MongoDB document on the server, such as $set for a field, $push for an array element and $inc for a number. Changes to a single document are atomic, so no read-modify-write round trip is needed.
**Usage:** "Use $inc for the view counter, reading and saving it back loses updates."
**Related:** atomic operation, upsert, lost update, nested field
**Plain:** Commands that change one detail of a record directly, without rewriting all of it.
**Simple:** Telling the scorekeeper to add one point, instead of reading the score, calculating and announcing a new total.

### lookup stage (MongoDB join)
**Meaning:** The $lookup stage of a MongoDB aggregation pipeline, which adds matching documents from another collection as an array on each input document, like a left outer join. Without an index on the joined field it gets slow on large data.
**Usage:** "The lookup stage scans the whole customers collection, index the field we match on."
**Related:** aggregation pipeline, embedding vs referencing, index, left join
**Plain:** A step that fetches related records from another group and attaches them to each result.
**Simple:** For each order slip, you walk to the customer cabinet and clip the matching card to it.

### multikey index
**Meaning:** A MongoDB index on an array field, with one entry for each array element, so queries can find documents by any value in the array. It grows with array length, and one compound index can't cover two array fields of the same document.
**Usage:** "The tags field gets a multikey index, that's why the index is bigger than expected."
**Related:** array column, compound index, inverted index, nested field
**Plain:** An index that lists a record under every item in its list, so searching for any one item finds it.
**Simple:** A movie with three actors appears under each actor's name in the catalog.

### capped collection
**Meaning:** A MongoDB collection with a fixed maximum size that keeps documents in insertion order and removes the oldest ones automatically when full. It suits rolling logs. For expiry by age, a TTL index or time series collection is often better.
**Usage:** "Write debug events to a capped collection so they can never fill the disk."
**Related:** TTL index, collection, circular buffer, retention policy
**Plain:** A storage box of fixed size that throws out the oldest items to make room for new ones.
**Simple:** A security camera that records over its oldest footage once the memory is full.

### GridFS
**Meaning:** MongoDB's convention for storing files larger than the document size limit by splitting them into chunk documents plus a metadata document. Drivers reassemble them and can read ranges. Object storage is often a simpler choice for large files.
**Usage:** "The video uploads exceed the document limit, so they go through GridFS."
**Related:** 16 MB document limit, object storage, BLOB, chunk
**Plain:** A way to keep big files in MongoDB by cutting them into pieces and putting them back together on request.
**Simple:** A large sofa comes up the stairs in numbered parts and is assembled again in the room.

### 16 MB document limit
**Meaning:** MongoDB's maximum size for a single BSON document, 16 mebibytes. It is usually hit by arrays that grow without bound, such as every event of a user in one document, and is solved by referencing, bucketing or GridFS for files.
**Usage:** "That activity array will hit the 16 MB document limit, move events into their own collection."
**Related:** BSON, GridFS, embedding vs referencing, time bucketing
**Plain:** One record in MongoDB can only be so big, so endlessly growing lists must be split up.
**Simple:** An envelope holds only so many letters. A lifelong correspondence needs many envelopes.

### MongoDB transactions (multi-document transaction)
**Meaning:** Grouping changes to several documents or collections so they all commit or none do, available on replica sets and sharded clusters. They cost more than single-document writes, which are already atomic, so related data is often embedded instead.
**Usage:** "We need a multi-document transaction for the transfer, both balances have to change together."
**Related:** ACID, replica set, atomic operation, write concern
**Plain:** Several records are changed as one package: either every change happens or nothing does.
**Simple:** Swapping seats only works if both people move. If one refuses, both stay where they were.

### mongos and config servers
**Meaning:** In a sharded MongoDB cluster, mongos processes route each query to the right shards and merge the results. Config servers store the metadata that says which data ranges live where. Applications connect to mongos, not to the shards.
**Usage:** "Point the connection string at mongos, writing straight to a shard breaks the bookkeeping."
**Related:** shard, shard key, replica set, query router
**Plain:** One part works as a traffic director and another keeps the map of where data is stored.
**Simple:** A receptionist checks the building directory and sends you to the right office.

### DocumentDB (Amazon DocumentDB)
**Meaning:** An AWS managed document database that speaks a MongoDB-compatible API but has its own engine. Many drivers and tools work with it, yet some features and behaviors differ, so compatibility should be tested before moving.
**Usage:** "It works on MongoDB but DocumentDB rejects that aggregation operator, check the compatibility list."
**Related:** document database, managed database, MongoDB Atlas, AWS DMS
**Plain:** Amazon's hosted database for document-style data that behaves much like MongoDB, though not identically.
**Simple:** A compatible spare part fits the same socket and mostly works the same, but a few extras are missing.

### Cosmos DB
**Meaning:** Microsoft Azure's managed, globally distributed database, offering several APIs including its own NoSQL document model. Data is partitioned by a chosen key, capacity is measured in request units, and you pick a consistency level.
**Usage:** "This query costs a lot of request units in Cosmos DB because it crosses partitions."
**Related:** partition key, consistency level, request units, global tables
**Plain:** A Microsoft cloud database that can keep copies of data in many parts of the world.
**Simple:** A store chain with branches worldwide, where you pay by the effort each request takes and decide how quickly branches must agree.

### Firestore (Firebase Firestore)
**Meaning:** Google's managed document database, organized in collections and documents, with client libraries that stream live updates and cache data offline. Security rules control direct access from apps, and billing depends largely on document reads, writes and deletes.
**Usage:** "That listener reloads the whole list and our Firestore reads went through the roof."
**Related:** Firebase Realtime Database, document database, security rules, offline persistence
**Plain:** A Google cloud database that tells apps about changes as they happen.
**Simple:** A shared scoreboard on everyone's phone that updates the moment someone scores, and catches up after a lost signal.

### Firebase Realtime Database
**Meaning:** Firebase's older cloud database that stores everything as one JSON tree and synchronizes changes to connected clients. Reading a node downloads all its children, so data is kept flat, and security rules guard each path.
**Usage:** "Flatten the chat structure, loading one room shouldn't download every message from all of them."
**Related:** Firestore, JSON, security rules, denormalization
**Plain:** A cloud store shaped like one big nested list that keeps connected apps up to date.
**Simple:** One shared family tree poster: asking for a branch gives you everything hanging below it.

### CouchDB and PouchDB
**Meaning:** Apache CouchDB is a document database with an HTTP API and built-in replication. PouchDB is a JavaScript database that runs in browsers and Node.js and syncs with it, so apps work offline. Conflicting edits are kept as revisions for the application to resolve.
**Usage:** "The field app writes to PouchDB and syncs to CouchDB when it gets signal."
**Related:** replication, conflict resolution, offline-first, document database
**Plain:** Two matching databases that let an app save data without internet and share it later.
**Simple:** You jot notes in a pocket notebook on the road and copy them into the office book on return, flagging clashes.

### Couchbase
**Meaning:** A distributed document database with a built-in memory cache, key-value access and an SQL-like query language for JSON. It is a separate product from Apache CouchDB, despite the similar name.
**Usage:** "Fetch the session by key from Couchbase, no need for a query there."
**Related:** document database, key-value store, caching, CouchDB
**Plain:** A database for flexible records that keeps often-used ones in fast memory and can be queried much like SQL (Structured Query Language).
**Simple:** A filing room with the popular folders on the desk and a search slip for everything else.

### DynamoDB Query vs Scan
**Meaning:** In DynamoDB a Query reads items under one partition key, optionally narrowed by sort key. A Scan reads every item in the table or index. Filter expressions apply after reading, so they don't reduce the capacity used.
**Usage:** "That endpoint does a Scan with a filter, it needs a Query on an index instead."
**Related:** partition key, sort key, global secondary index, filter expression
**Plain:** One goes straight to the right group of records, the other reads through everything to find them.
**Simple:** Opening the drawer labeled with your name, compared with leafing through every drawer in the cabinet.

### hot partition throttling
**Meaning:** In DynamoDB and similar stores, requests being rejected or slowed because one partition key receives far more traffic than others and exceeds what a single partition can serve, even when the table's total capacity is fine. Spreading keys or caching hot items helps.
**Usage:** "We're getting throttled because every write uses today's date as the partition key."
**Related:** partition key, write sharding, ProvisionedThroughputExceededException, DynamoDB Accelerator (DAX)
**Plain:** One popular slot in the database gets swamped while the rest sit idle, and requests get turned away.
**Simple:** One bus is so full that people are turned away at the door, while the other buses on other routes drive half empty.

### local secondary index (LSI)
**Meaning:** A DynamoDB index that keeps the table's partition key but uses a different sort key. It can only be created together with the table and supports strongly consistent reads. With one, each partition key's items and index entries are capped at 10 GB.
**Usage:** "Sorting by date instead of order number needs an LSI, and we'd have to define it at table creation."
**Related:** global secondary index, sort key, partition key, strongly consistent read
**Plain:** A second way to sort the records that share the same group key.
**Simple:** One customer's receipts filed by number, with a second list of the same receipts ordered by date.

### conditional write (ConditionExpression)
**Meaning:** A DynamoDB put, update or delete that succeeds only if the item meets a ConditionExpression, checked atomically. It prevents overwriting existing items and supports optimistic locking with a version attribute.
**Usage:** "Add attribute_not_exists as the condition so a retry doesn't overwrite the existing order."
**Related:** optimistic locking, idempotency, compare-and-set, ConditionalCheckFailedException
**Plain:** The change is saved only if the record is still in the state you expect.
**Simple:** Taking a seat only if it's still empty, decided in the same instant you sit down.

### ProvisionedThroughputExceededException
**Meaning:** The DynamoDB error returned when requests exceed the read or write capacity of a table, index or single partition. AWS SDKs retry it with backoff. Lasting throttling calls for more capacity, on-demand mode or a better key spread.
**Usage:** "The batch job throws ProvisionedThroughputExceededException, slow it down or raise the write capacity."
**Related:** throttling, exponential backoff, capacity units, hot partition throttling
**Plain:** An error saying you asked the database to do more per second than it is set up for.
**Simple:** A ticket counter that serves a set number per minute sends the rest away to try again shortly.

### DynamoDB Accelerator (DAX)
**Meaning:** A managed in-memory cache cluster that sits in front of DynamoDB and works through a compatible client. It answers repeated eventually consistent reads in microseconds and writes through to the table. Strongly consistent reads pass straight to DynamoDB.
**Usage:** "DAX would take the load off that hot product item, as long as slightly stale reads are fine."
**Related:** caching, write-through, eventually consistent read vs strongly consistent read, hot partition throttling
**Plain:** A fast memory layer that keeps recently read records ready, so the database is asked less often.
**Simple:** A coffee pot on the counter saves a trip to the machine for every cup, though it may not be the freshest.

### global tables
**Meaning:** DynamoDB tables replicated across several AWS regions, where applications can read and write in each one. By default replication is asynchronous and concurrent changes to the same item are resolved by keeping the last writer's version.
**Usage:** "With global tables European users write locally, but don't update the same counter from two regions."
**Related:** multi-region, replication lag, last write wins, conflict resolution
**Plain:** The same table is kept in several parts of the world and changes are copied between them.
**Simple:** Branch offices share one contact list. If two change the same number at once, the later edit wins.

### sparse index
**Meaning:** An index that contains only the items or documents that have the indexed field. It stays small and cheap and is useful for finding a rare subset, such as open orders. Queries needing all records can't rely on it.
**Usage:** "Set the flag attribute only on unprocessed items, then the sparse index holds just the backlog."
**Related:** partial index, global secondary index, secondary index, TTL index
**Plain:** An index that lists only the records that have a certain detail filled in.
**Simple:** A list of guests with allergies is short and quick to check, because everyone else isn't on it.

### composite sort key (hierarchical key)
**Meaning:** A sort key built by joining several values from general to specific, such as country#city#store. Items sort together, so a prefix condition can fetch a whole country or one city with a single query.
**Usage:** "Put the status first in the sort key so we can query all open tickets with begins_with."
**Related:** sort key, partition key, single-table design, adjacency list pattern
**Plain:** One label made of several parts in order, so related records sit next to each other.
**Simple:** Folder names like 2026/03/15 let you grab a whole year, one month or a single day.

### adjacency list pattern
**Meaning:** A NoSQL design that stores an entity and its relationships as items sharing a partition key, each edge identified by the sort key. One query returns a thing with its connections, and a secondary index with the two keys swapped covers the reverse direction.
**Usage:** "With an adjacency list pattern one query gives us the group and all its members."
**Related:** single-table design, composite sort key, global secondary index, many-to-many relationship
**Plain:** Each record about something and its links is stored under the same label, so they are fetched together.
**Simple:** A contact page for one person listing all their friends, plus a reverse list showing who listed them.

### eventually consistent read vs strongly consistent read
**Meaning:** A strongly consistent read reflects all writes confirmed before it. An eventually consistent read may briefly return older data because a replica hasn't caught up, but is usually cheaper, faster or more available. DynamoDB reads are eventually consistent by default.
**Usage:** "Use a strongly consistent read right after saving, or the user sees the old profile."
**Related:** replication lag, quorum, read-your-writes, CAP theorem
**Plain:** One kind of read always shows the latest saved value, the other may lag a moment behind.
**Simple:** Asking the person who wrote the new price, or reading a printed list that may not be updated yet.

### partition size limit (large partition)
**Meaning:** A partition that holds too much data or too many rows, typically because its key groups an ever-growing series. It causes slow reads, uneven nodes and heavy maintenance, and some stores enforce hard limits. Adding a bucket to the key bounds it.
**Usage:** "One sensor's partition has grown for three years, add the month to the key."
**Related:** partition key, time bucketing, wide-column store, hot partition throttling
**Plain:** Too much data filed under one label makes that spot slow and hard to handle.
**Simple:** One folder stuffed with years of papers bursts and takes ages to search. One folder per month stays thin.

### time bucketing (bucket pattern)
**Meaning:** Splitting a continuous series into bounded groups by adding a time window, such as a day, to the partition key or document. It keeps partitions and documents from growing forever, and range queries read several buckets.
**Usage:** "Bucket the readings per device per day, so no document grows without limit."
**Related:** partition key, time series database, downsampling, 16 MB document limit
**Plain:** Endless streams of records are cut into boxes, one per period of time.
**Simple:** A diary comes as one book per year instead of a single volume that keeps getting thicker.

### ALLOW FILTERING
**Meaning:** A Cassandra CQL clause that permits a query the database would otherwise refuse because it may read many rows only to discard most of them. Cost grows with data size, so the usual fix is a table designed for that query.
**Usage:** "Don't add ALLOW FILTERING to silence the error, we need a table keyed by email."
**Related:** CQL, partition key, query-first design, full table scan
**Plain:** A way to force through a search that may be very slow, which the database normally blocks.
**Simple:** Telling the librarian to check every single book for a blue cover, knowing it may take all day.

### nodetool
**Meaning:** Cassandra's command-line administration tool, which talks to a running node to show cluster status and statistics and to run operations such as repair, flush, compaction, cleanup and decommission.
**Usage:** "Run nodetool status and see whether any node shows as down."
**Related:** repair, compaction, gossip protocol, cluster
**Plain:** A typed-command program for checking and maintaining the servers of a Cassandra database.
**Simple:** A mechanic's handheld reader that shows each engine's health and triggers service routines.

### lightweight transaction (LWT, Cassandra IF)
**Meaning:** A Cassandra write with an IF condition, applied only if the condition holds, with replicas agreeing through the Paxos protocol. It gives compare-and-set within a partition but takes extra round trips, so it is used sparingly.
**Usage:** "Use IF NOT EXISTS to claim the username, a lightweight transaction is worth it there."
**Related:** Paxos, compare-and-set, quorum, conditional write
**Plain:** A save that first makes the copies of the database agree that the condition is still true.
**Simple:** Before booking the last room, the receptionists at all desks confirm among themselves that it's still free.

### LOCAL_QUORUM
**Meaning:** A Cassandra consistency level requiring a majority of replicas in the coordinator's datacenter to respond. It avoids waiting on other regions, and using it for both reads and writes gives current data within that datacenter.
**Usage:** "Use LOCAL_QUORUM so a slow remote region doesn't add latency to every write."
**Related:** consistency level, replication factor, quorum, coordinator node
**Plain:** Most of the nearby copies must answer before a read or write counts, while faraway ones aren't waited for.
**Simple:** A decision passes when two of the three people in this office agree. Nobody phones the overseas branch first.

### counter column
**Meaning:** A Cassandra column type for distributed increments and decrements, kept in dedicated counter tables. Updates are not idempotent, so retrying after a timeout can count twice, and it suits statistics better than exact values like money.
**Usage:** "Page views can go in a counter column, account balances can't."
**Related:** idempotency, wide-column store, eventual consistency, Redis INCR
**Plain:** A number many servers can add to, good for tallies where a rare double count is acceptable.
**Simple:** Several ushers click people in. If one isn't sure a click registered and clicks again, the total is off by one.

### Redis list and blocking pop (BLPOP)
**Meaning:** A Redis list keeps values in order with fast pushes and pops at both ends. BLPOP makes a worker wait until an item arrives instead of polling, which gives a simple queue. A popped item is lost if the worker crashes.
**Usage:** "Workers sit on BLPOP and pick up jobs the moment we push them."
**Related:** message queue, Redis Stream consumer group, polling, producer-consumer
**Plain:** A line of waiting tasks where idle helpers pause until something is added, then take it.
**Simple:** A cab driver waits at the stand and takes the first passenger who shows up, without circling to look.

### Redis set
**Meaning:** A Redis value holding unique strings in no particular order, with quick adding, removing and membership tests, plus unions and intersections between sets. It suits tags, online users or items already processed.
**Usage:** "Add the event ID to a Redis set and skip it if SADD returns zero."
**Related:** SADD, sorted set leaderboard, deduplication, key-value store
**Plain:** A bag of distinct items where adding the same one twice changes nothing and checking for one is fast.
**Simple:** A guest list where each name appears once, and the doorman can instantly say whether you're on it.

### Redis hash
**Meaning:** A Redis value that maps field names to values under one key, such as a user's name, plan and login count. Single fields can be read, written or incremented without rewriting the whole object.
**Usage:** "Store the session as a Redis hash so we can bump last_seen on its own."
**Related:** HSET, key-value store, TTL, Redis set
**Plain:** A small labeled collection of details kept under one name.
**Simple:** An index card with several labeled lines, where you can change one line without copying the card.

### sorted set leaderboard (ZSET, ranking)
**Meaning:** A Redis sorted set stores unique members with a numeric score and keeps them ordered, so updating a score and asking for the top entries or one member's rank stay fast. This makes it the usual tool for leaderboards.
**Usage:** "ZADD the new score and read the top ten straight from the sorted set."
**Related:** ZADD, ZRANK, Redis set, ranking
**Plain:** A list that stays ordered by score all the time, so finding who is in the lead is instant.
**Simple:** A tournament board where name cards slide into their correct place the moment a score changes.

### Redis Stream consumer group
**Meaning:** A way for several workers to share one Redis Stream: each new entry goes to one consumer in the group and stays pending until acknowledged with XACK. Entries left by a crashed worker can be claimed by another.
**Usage:** "Check the pending list, one consumer in the group died holding unacknowledged messages."
**Related:** Redis Stream, XACK, at-least-once delivery, message queue
**Plain:** A team splits a stream of tasks, ticks each off when done, and unfinished ones can be handed to someone else.
**Simple:** Kitchen staff take order slips from one rail and spike each when served. Slips never spiked get picked up by a colleague.

### Redis bitmap (bitfield)
**Meaning:** Using a Redis string as a long row of bits, where each position is a yes-or-no flag for a number such as a user ID. BITFIELD also packs small integers. Very large, sparse IDs can waste memory.
**Usage:** "We keep one bitmap per day and count active users with BITCOUNT."
**Related:** SETBIT, BITCOUNT, bitmap index, HyperLogLog
**Plain:** A very compact row of on-off marks, one for each numbered item.
**Simple:** An attendance sheet with one tiny box per student number, ticked or blank.

### HyperLogLog (PFCOUNT)
**Meaning:** A Redis structure that estimates how many distinct items it has seen, using at most about 12 KB per key with an error of around one percent. PFADD records items and PFCOUNT reads the estimate. It can't list the items.
**Usage:** "Unique visitors don't need to be exact, HyperLogLog gives us that for almost no memory."
**Related:** PFADD, cardinality, Redis set, Bloom filter
**Plain:** A clever way to roughly count different things without remembering each one.
**Simple:** Judging a crowd's variety from the rarest ticket numbers spotted, rather than writing down every ticket.

### geospatial query (GEOSEARCH, near query)
**Meaning:** A query that finds records by location, such as all drivers within two kilometers, ordered by distance. Redis offers GEOSEARCH, while databases such as MongoDB and PostGIS use spatial indexes for near and containment queries.
**Usage:** "Run a GEOSEARCH around the rider and take the five closest drivers."
**Related:** spatial index, PostGIS, geohash, bounding box
**Plain:** Asking the database what is close to a certain spot on the map.
**Simple:** Drawing a circle around where you stand and listing the cafés inside it, nearest first.

### KEYS vs SCAN
**Meaning:** In Redis, KEYS returns all matching key names in one blocking command, stalling other clients on large datasets. SCAN walks the keyspace in small steps using a cursor. It may return a key twice, so callers must tolerate repeats.
**Usage:** "Someone ran KEYS in production and latency spiked, use SCAN."
**Related:** cursor, keyspace, blocking command, redis-cli
**Plain:** One command lists everything at once and makes others wait, the other goes through it bit by bit.
**Simple:** Closing the shop to count all stock, versus counting one shelf between customers.

### redis-cli
**Meaning:** The command-line client that ships with Redis, used to run commands interactively or from scripts, inspect keys and server information, and run helpers such as latency checks or a search for big keys.
**Usage:** "Connect with redis-cli and check the TTL on that session key."
**Related:** RESP, INFO command, TTL, database shell
**Plain:** A text tool for typing commands straight to a Redis server.
**Simple:** A walkie-talkie to the storeroom: you ask for one thing and hear the answer right away.

### RESP (Redis protocol)
**Meaning:** The Redis serialization protocol used between clients and server. Each value starts with a type character and parts end with line breaks, so it is easy to read and fast to parse. RESP3 adds more data types and push messages.
**Usage:** "The proxy only speaks RESP2, so the client has to fall back."
**Related:** redis-cli, pipelining, wire protocol, client library
**Plain:** The agreed message format programs use to talk to Redis.
**Simple:** A standard order slip: first a mark for what kind of item follows, then the item, so no one misreads it.

### etcd
**Meaning:** A distributed key-value store that stays consistent through the Raft protocol, built for small, important data such as configuration, service discovery and locks. Kubernetes keeps its cluster state in it. It is not meant for bulk application data.
**Usage:** "The API server is slow because etcd is waiting on a sluggish disk."
**Related:** Raft, consensus, ZooKeeper, quorum
**Plain:** A small, very reliable shared notebook that a group of servers agree on.
**Simple:** The single official rota on the wall, changed only when most supervisors confirm, so everyone reads the same shifts.

### ZooKeeper
**Meaning:** Apache ZooKeeper is a coordination service that keeps a small tree of data consistent across servers. Distributed systems use it for configuration, leader election and locks, with temporary nodes that vanish when a client's session ends.
**Usage:** "The old Kafka cluster still depends on ZooKeeper, newer versions use KRaft instead."
**Related:** etcd, leader election, ephemeral node, consensus
**Plain:** A service that helps many servers agree on who is in charge and what the current settings are.
**Simple:** A referee with a clipboard who records the team captain and crosses the name off if they leave the field.

### property graph vs RDF
**Meaning:** In a property graph, nodes and relationships have labels and their own key-value attributes. RDF (Resource Description Framework) records facts as subject, predicate, object triples with web identifiers, queried with SPARQL, and suits linking data across sources.
**Usage:** "We need attributes on the relationships, so a property graph is easier than RDF here."
**Related:** graph database, triple store, SPARQL, Cypher
**Plain:** Two ways to store connected data: richly labeled dots and lines, or many tiny three-part statements.
**Simple:** A map where roads carry notes, compared with a pile of cards each saying one thing like Anna knows Ben.

### shortest path query
**Meaning:** A graph query that finds the connection between two nodes with the fewest steps or the lowest total weight, such as distance or cost. Filtering relationship types and limiting depth keeps it from exploring huge parts of the graph.
**Usage:** "Run a shortest path query between the two accounts to see how they're connected."
**Related:** graph traversal, Dijkstra's algorithm, breadth-first search, supernode
**Plain:** Finding the quickest chain of links from one thing to another.
**Simple:** Working out which few friends could pass your message to a stranger.

### supernode (dense node)
**Meaning:** A vertex with an extremely large number of relationships, such as a very popular account. Traversals passing through it fan out enormously and slow down or lock up, so models filter by relationship type, split the node or avoid routing through it.
**Usage:** "The country node is a supernode, every query through it touches millions of edges."
**Related:** graph traversal, degree, graph database, data skew
**Plain:** One item connected to so many others that passing through it takes a long time.
**Simple:** A huge central station with thousands of departures: finding the right train there takes far longer than at a village stop.

### Apache Lucene
**Meaning:** An open-source Java search library that builds inverted indexes and ranks matching documents. It is the engine inside Elasticsearch, OpenSearch and Solr, which add servers, APIs and distribution around it. Indexes are written as immutable segments that get merged.
**Usage:** "That scoring behavior comes from Lucene, so Solr and Elasticsearch show it too."
**Related:** inverted index, Apache Solr, BM25, segment merging
**Plain:** The core search machinery that several well-known search products are built on.
**Simple:** One engine model fitted into several different cars.

### Apache Solr
**Meaning:** An open-source search server built on Apache Lucene, offering HTTP APIs for indexing and querying, faceted navigation, highlighting and distributed setups through SolrCloud. It holds a search copy of data rather than replacing the main database.
**Usage:** "The product facets come from Solr, reindex after changing the field type."
**Related:** Apache Lucene, faceted search, inverted index, reindexing
**Plain:** A separate program specialized in finding text quickly and narrowing results by categories.
**Simple:** The search box of a large shop, with side filters for brand, size and color.

### document score (relevance score)
**Meaning:** A number a search engine assigns to each matching document to order results, based on factors such as term frequency, rarity and field length plus any boosts. Scores compare results within one query, not across different queries.
**Usage:** "Boost the title field, the exact match has a lower score than a long blog post."
**Related:** BM25, boosting, full-text search, Query DSL
**Plain:** A grade saying how well each result fits your search, used to put the best ones first.
**Simple:** Judges give each entry points in one contest. Points from another contest can't be compared.

### BM25
**Meaning:** A widely used ranking formula for keyword search and the default similarity in Lucene-based engines. It rewards rare terms and repeated matches with diminishing returns, and adjusts for document length.
**Usage:** "BM25 ranks the short note first because the keyword makes up more of it."
**Related:** document score, inverted index, term frequency, hybrid search
**Plain:** A standard recipe for deciding which search results match your words best.
**Simple:** A rare word found in a short text counts a lot. Saying it ten times doesn't count ten times as much.

### tokenizer (search tokenizer)
**Meaning:** The part of a search engine's text analyzer that splits a string into tokens, for example at spaces and punctuation. Filters then lowercase, stem or drop them. Indexing and querying must tokenize compatibly or matches are missed.
**Usage:** "The tokenizer splits the part number at the hyphen, so the exact search finds nothing."
**Related:** analyzer, stemming, n-gram and edge n-gram, inverted index
**Plain:** The step that chops text into the words a search can look up.
**Simple:** Cutting a sentence into separate word cards before sorting them into a box.

### n-gram and edge n-gram
**Meaning:** Index pieces cut from words. N-grams are every run of a chosen length, which allows matching inside words. Edge n-grams start only at the beginning, which suits autocomplete. Both enlarge the index.
**Usage:** "Use edge n-grams on the name field so typing Mün already suggests München."
**Related:** tokenizer, search autocomplete, analyzer, trigram index
**Plain:** Words are stored in fragments too, so a search can match before the whole word is typed.
**Simple:** For the word tree you also file t, tr, tre and tree, so any start finds it.

### stop words and synonyms
**Meaning:** Search analyzer settings: stop words are very common words such as the that may be ignored, and synonym lists treat terms such as laptop and notebook as matching. Both change results and should be tested with real queries.
**Usage:** "Searching for The Who returns nothing because stop words remove the whole query."
**Related:** analyzer, tokenizer, stemming, relevance score
**Plain:** Rules telling search which filler words to skip and which different words mean the same.
**Simple:** A shop assistant ignores your um and knows that sofa and couch are one thing.

### keyword vs text field
**Meaning:** In Elasticsearch a text field is analyzed into words for full-text matching, while a keyword field is indexed as one whole value for exact filters, sorting and aggregations. A string is often mapped as both.
**Usage:** "Aggregate on status.keyword, the text field gives you single words."
**Related:** mapping, analyzer, aggregation, Query DSL
**Plain:** One way of storing text is for searching by words, the other for matching the whole thing exactly.
**Simple:** Finding any book mentioning York, versus only those filed exactly under New York.

### Query DSL
**Meaning:** Elasticsearch's JSON-based query language, also used by OpenSearch. DSL means domain-specific language. It combines clauses such as match, term and bool, where filter clauses include or exclude without affecting the relevance score.
**Usage:** "Put the date range in the filter part of the bool query, it shouldn't influence scoring."
**Related:** bool query, filter context, document score, keyword vs text field
**Plain:** A structured way of writing search requests as nested settings.
**Simple:** An order form with boxes for must have, nice to have and must not contain.

### reindexing (reindex API)
**Meaning:** Copying documents from one search index into another, usually because mappings, analyzers or shard count must change. The reindex API does this inside the cluster. Writes arriving during the copy need separate handling before switching over.
**Usage:** "You can't change that field type in place, create a new index and reindex."
**Related:** mapping, index alias, search index sync, backfill
**Plain:** Rebuilding the search index with new rules by feeding all records into a fresh one.
**Simple:** To sort a card file by a different system, you set up a new box and file every card again.

### index alias
**Meaning:** A name that points to one or more search indexes, so applications query the alias rather than a physical index. Switching it atomically to a newly built index changes what is searched without changing application code.
**Usage:** "Reindex into products_v2 and then move the index alias over."
**Related:** reindexing, cutover, index lifecycle management (ILM), blue-green deployment
**Plain:** A stable nickname for a search index that can be redirected to a newer one.
**Simple:** A phone number for the duty doctor stays the same while the person answering changes.

### refresh interval (near real-time search)
**Meaning:** In Elasticsearch and OpenSearch, newly indexed documents become searchable only after a refresh, which by default happens about every second on actively searched indexes. Lengthening the interval speeds bulk indexing at the price of staler results.
**Usage:** "The test fails because it searches right after indexing, before the refresh."
**Related:** segment, bulk indexing, Apache Lucene, eventual consistency
**Plain:** There is a short delay before something just saved shows up in search.
**Simple:** A notice board updated on a schedule: your note is handed in, but appears at the next round.

### search autocomplete (typeahead)
**Meaning:** Suggesting completions while a user types, served from structures built for prefixes, such as edge n-grams or a completion suggester. Each keystroke can be a query, so responses must be very fast and requests are often debounced.
**Usage:** "Debounce the typeahead, we're firing a query for every single letter."
**Related:** n-gram and edge n-gram, prefix query, trie, debouncing
**Plain:** The suggestions that appear as you type in a search box.
**Simple:** A friend who finishes your sentence after the first few words.

### search index sync (keeping search up to date)
**Meaning:** Keeping a search engine's copy matching the main database, through change data capture, an outbox or scheduled jobs. Deletes, ordering and retries need care, and a full rebuild should remain possible to repair gaps.
**Usage:** "The deleted product still shows up, our search index sync only handles inserts and updates."
**Related:** change data capture, outbox pattern, reindexing, dual write
**Plain:** Making sure the search system learns about every change in the real data.
**Simple:** A shop catalog must be updated when stock changes, including crossing out what was sold.

### Elasticsearch shard sizing (oversharding)
**Meaning:** Choosing how many shards an index gets. Each shard uses memory and cluster bookkeeping, so thousands of tiny ones waste resources, while very large ones recover and rebalance slowly. Size shards from data volume and growth.
**Usage:** "We have a daily index with five shards each and barely any data, that's oversharding."
**Related:** shard, index lifecycle management (ILM), heap memory, cluster health
**Plain:** Splitting a search index into too many small parts burdens the servers for no benefit.
**Simple:** Packing each sock in its own moving box fills the truck with cardboard.

### index lifecycle management (ILM)
**Meaning:** An Elasticsearch feature that moves indexes through phases by policy: roll over when big or old, shift to cheaper hardware, shrink or force merge, and finally delete. It is mainly used for logs and other time-based data.
**Usage:** "The ILM policy deletes log indexes after thirty days, so the disk stays under control."
**Related:** rollover, retention policy, index alias, data tiers
**Plain:** Automatic rules for what happens to search data as it ages.
**Simple:** Fresh papers stay on the desk, older ones go to the basement, and the oldest get shredded, all on schedule.

### cluster health yellow or red
**Meaning:** Elasticsearch and OpenSearch status colors. Yellow means all primary shards are assigned but some replicas aren't, so data is available with less redundancy. Red means at least one primary shard is missing and some data can't be searched or written.
**Usage:** "A single-node setup stays yellow because replicas can't sit on the same node as their primary."
**Related:** primary shard, replica shard, shard allocation, node
**Plain:** A traffic light for the search system: yellow means a backup copy is missing, red means some data itself is unavailable.
**Simple:** Yellow is driving without a spare tire. Red is driving with a wheel missing.

### vector database
**Meaning:** A database that stores embeddings, lists of numbers representing text, images or other items, and finds the nearest ones to a query vector, usually with an approximate index. Filtering by metadata and keeping vectors current matter in practice.
**Usage:** "Put the document chunks in the vector database and filter by tenant at query time."
**Related:** embedding, approximate nearest neighbor index, vector column (pgvector), similarity search
**Plain:** A store that finds things with similar meaning, not just the same words.
**Simple:** A record shop where albums that sound alike are shelved close together, so you look around the one you love.

### vector column (pgvector)
**Meaning:** A column holding an embedding next to ordinary relational data, added to PostgreSQL by the pgvector extension. Queries can order by vector distance and combine that with SQL filters and joins, without a separate search system.
**Usage:** "Just add a vector column with pgvector, our data is already in Postgres."
**Related:** pgvector, embedding, vector database, HNSW
**Plain:** An extra field holding a numeric fingerprint of meaning, so similar rows can be found.
**Simple:** Each recipe card gets a hidden flavor profile, so you can ask for dishes like this one that are also vegetarian.

### approximate nearest neighbor index (HNSW, IVFFlat)
**Meaning:** An index that finds vectors close to a query without comparing all of them, trading some accuracy for speed. HNSW walks a layered graph, and IVFFlat searches only the most promising clusters. Recall should be measured against exact search.
**Usage:** "Recall dropped after we added the filter, raise the HNSW search setting."
**Related:** recall, vector database, vector column (pgvector), exact search
**Plain:** A shortcut that finds very similar items quickly, occasionally missing the very best one.
**Simple:** Looking for a lookalike only in the likeliest parts of a crowd, instead of checking every face.

### object-oriented database
**Meaning:** A database that stores application objects directly, with their references and inheritance, instead of mapping them to tables. It avoids the object-relational mismatch, but ties data closely to one programming model and is rarely used today.
**Usage:** "That legacy system runs on an object-oriented database, so there's no SQL to query it with."
**Related:** object-relational mapping, object-relational impedance mismatch, relational database, document database
**Plain:** A database that saves a program's building blocks as they are, without turning them into tables.
**Simple:** Storing an assembled model on the shelf instead of taking it apart into sorted pieces.

### ledger database (immutable ledger)
**Meaning:** A database where changes are appended and cryptographically chained, so anyone holding an earlier digest can verify that history wasn't altered. It suits audit and record keeping. Corrections are new entries, and digests must be kept outside the database.
**Usage:** "Use a ledger table so auditors can verify nobody rewrote past payments."
**Related:** append-only, cryptographic hash, audit log, digest
**Plain:** A record book where nothing is erased and tampering can be detected.
**Simple:** An accounts book in ink: a mistake gets a new correcting line, and torn pages would be noticed.

### LiteFS and local-first databases (sync engine)
**Meaning:** Approaches that keep a database copy close to where it is used. LiteFS replicates SQLite between servers from one primary. Local-first apps store data on each device, and a sync engine exchanges changes later and handles conflicts.
**Usage:** "With a sync engine the app works on the train and merges edits once it reconnects."
**Related:** SQLite, replication, conflict resolution, CRDT
**Plain:** Each place keeps its own copy for speed or offline use, and software passes changes between the copies.
**Simple:** Every hiker carries a copy of the map and shares new trail notes when the group meets again.
