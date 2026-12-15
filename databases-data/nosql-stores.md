# NoSQL Stores

The non-relational families (document, key-value, wide-column and graph) and the consistency language used to describe them.

---

### NoSQL
**Meaning:** A catch-all for stores that relax the relational model, trading uniform joins and schemas for scale, flexible shape or specialised access patterns.
**Usage:** "NoSQL fits the event payloads, the schema changes twice a month."
**Related:** document store, key-value store, wide-column store

### document store
**Meaning:** A NoSQL store holding semi-structured documents (often JSON-like), queried by fields inside the document rather than by joins.
**Usage:** "Each order is one self-contained document in the document store."
**Related:** NoSQL, aggregate-oriented model, embedding vs referencing

### document (record)
**Meaning:** A single self-describing unit of data with named fields and nested values, the storage unit of a document store.
**Usage:** "Store the whole cart as one document so checkout reads it once."
**Related:** document store, denormalization, aggregate

### aggregate-oriented model
**Meaning:** A data model grouping related values into an aggregate that is fetched and stored as one unit, the basis of most NoSQL designs.
**Usage:** "The aggregate-oriented model has one write per order event, no cross-document transaction."
**Related:** document store, aggregate root, consistency boundary

### embedding (embedded document)
**Meaning:** Storing a related object nested inside its parent document, trading duplication and size limits for single-fetch reads.
**Usage:** "Embedding the shipping address avoids a join on every order read."
**Related:** referencing, document, denormalization

### referencing (normalization-by-reference)
**Meaning:** Storing related objects as separate documents linked by identifiers, the NoSQL analogue of foreign keys.
**Usage:** "Reference the customer by id instead of embedding it ten thousand times."
**Related:** embedding, foreign key, join

### key-value store
**Meaning:** A store mapping opaque keys to opaque values with point get/put semantics and minimal query ability beyond the key.
**Usage:** "Sessions live in a key-value store keyed by the session token."
**Related:** NoSQL, Redis, Memcached

### wide-column store (column-family store)
**Meaning:** A NoSQL family storing data in column families: sparse, schema-flexible tables optimised for huge writes and key-ordered scans.
**Usage:** "Metrics go to a wide-column store keyed by device then timestamp."
**Related:** column family, partition key, clustering key

### column family
**Meaning:** A group of related columns stored together in a wide-column store, sharing compaction and access settings.
**Usage:** "Put the counters in their own column family so compaction stays cheap."
**Related:** wide-column store, sparse column, TTL

### sparse column
**Meaning:** A column present in only some rows, cheap in column-family stores that do not pad missing values.
**Usage:** "Sparse columns let each event type carry only its own fields."
**Related:** column family, schemaless, document store

### graph store (graph database)
**Meaning:** A store whose first-class citizen is the relationship, optimising traversals such as neighbours-of-neighbours over joins.
**Usage:** "Fraud rings are a graph problem, the graph store walks edges natively."
**Related:** edge, vertex, traversal

### vertex (node)
**Meaning:** An entity in a graph store holding properties, connected to other vertices by edges.
**Usage:** "Each account is a vertex with a risk score property."
**Related:** edge, graph store, traversal

### edge (relationship)
**Meaning:** A typed, directed connection between vertices, often carrying its own properties and weight.
**Usage:** "The edge records when the two accounts first transacted."
**Related:** vertex, graph store, traversal

### traversal
**Meaning:** Walking edges step by step from a starting vertex, the query primitive graph stores optimise.
**Usage:** "A three-hop traversal finds every account linked to the suspect."
**Related:** edge, vertex, index-free adjacency

### index-free adjacency
**Meaning:** The graph-store property that each vertex directly references its neighbours, so traversal cost depends on hops, not table size.
**Usage:** "Index-free adjacency keeps deep traversals fast as the graph grows."
**Related:** traversal, edge, graph store

### time-series store
**Meaning:** A store optimised for timestamped measurements, with time-partitioned storage, compression and downsampling built in.
**Usage:** "Keep raw metrics in a time-series store and roll up after a week."
**Related:** retention, downsampling, TTL

### schemaless (schema-on-read)
**Meaning:** A store accepting varied shapes without a declared schema, pushing validation to read time or the application.
**Usage:** "Schemaless ingestion honoured every producer's payload until reporting complained."
**Related:** sparse column, schema migration, document store

### eventual consistency
**Meaning:** A guarantee that replicas converge to the same value eventually, with stale reads possible in the meantime.
**Usage:** "Eventual consistency is fine for view counts and wrong for balances."
**Related:** strong consistency, consistency level, replica lag

### strong consistency (linearizability)
**Meaning:** The guarantee that every read reflects the latest completed write, as if there were a single copy serialising all operations.
**Usage:** "Strong consistency on the account row is non-negotiable."
**Related:** eventual consistency, linearizable read, quorum

### linearizable read
**Meaning:** A read guaranteed to observe every write that completed before it began and none that begins after it ends.
**Usage:** "Route balance reads to linearizable reads, reports can stay eventual."
**Related:** strong consistency, consistency level

### consistency level
**Meaning:** A per-operation choice in NoSQL systems (one, quorum, all, strong/eventual) balancing latency against staleness and durability.
**Usage:** "Writes at quorum, reads at one, tuned per call site."
**Related:** quorum, eventual consistency, tunable consistency

### quorum (read/write quorum, R + W > N)
**Meaning:** A majority-based rule: writing to W of N replicas and reading from R, with R + W > N ensures reads see the latest write.
**Usage:** "With three replicas a quorum write of two survives one failure."
**Related:** consistency level, replication factor, tunable consistency

### replication factor (N)
**Meaning:** The number of copies of each item across nodes in a replicated store.
**Usage:** "Replication factor three across zones tolerates a lost zone."
**Related:** quorum, replica, availability zone

### tunable consistency
**Meaning:** The ability to dial consistency per operation between speed and guarantees, the hallmark of many NoSQL stores.
**Usage:** "Tunable consistency lets the hot path read at one and the ledger at quorum."
**Related:** consistency level, quorum, eventual consistency

### availability (in CAP)
**Meaning:** In CAP terms, every request receives a non-error response, even if the answer may be stale.
**Usage:** "Choose availability during partitions for the feed, consistency for payments."
**Related:** CAP theorem, partition tolerance, consistency

### partition tolerance
**Meaning:** The guarantee that the system keeps operating when the network splits nodes into disconnected groups.
**Usage:** "Partition tolerance is mandatory for a multi-region store."
**Related:** CAP theorem, availability, split-brain

### CAP theorem (CAP trade-off)
**Meaning:** The principle that during a network partition a distributed store must choose consistency or availability; outside partitions both are possible.
**Usage:** "CAP forced the choice: stay available per region or refuse writes."
**Related:** partition tolerance, availability, eventual consistency

### TTL (time to live, expiry)
**Meaning:** An automatic expiry attached to an item, after which the store deletes it, common for sessions, tokens and caches.
**Usage:** "Set a TTL of fifteen minutes on the login tokens."
**Related:** eviction, compaction, retention

### tombstone
**Meaning:** A deletion marker retained until all replicas have seen the delete, then later purged during compaction.
**Usage:** "Tombstones from the bulk delete ate a third of the compaction budget."
**Related:** compaction, eventual consistency, TTL

### upsert
**Meaning:** An insert-or-update operation keyed by identity, creating the record if absent and replacing it if present.
**Usage:** "The sync job upserts by external id so reruns are harmless."
**Related:** idempotency key, MERGE, document store

### secondary index in NoSQL (global secondary index, GSI)
**Meaning:** An index in a NoSQL store maintained asynchronously over a non-key attribute, offering query flexibility at eventual consistency and extra write cost.
**Usage:** "Add a global secondary index on email, reads accept a second of staleness."
**Related:** index, eventual consistency, write amplification

### covering projection (projected attribute)
**Meaning:** Attributes copied into an index so queries can be answered from the index alone.
**Usage:** "Project the status into the index to skip the table fetch."
**Related:** secondary index, index-only scan

### full-text search index
**Meaning:** An inverted index over text tokens, usually a separate engine or a store feature, supporting relevance-ranked search.
**Usage:** "Ship titles to a full-text search index instead of scanning documents."
**Related:** inverted index, secondary index

### inverted index
**Meaning:** An index mapping each term to the documents containing it, the core structure of text and search engines.
**Usage:** "The inverted index turns a word search into a posting-list lookup."
**Related:** full-text search index, B-tree index

### modelling for queries (query-first design)
**Meaning:** The NoSQL practice of designing tables around each known query's partition and sort keys, since unmodelled queries are often impossible.
**Usage:** "Design the table per query: that access pattern dictates the key."
**Related:** partition key, clustering key, access pattern

### clustering key (sort key)
**Meaning:** In wide-column stores, the attribute ordering rows inside a partition, enabling range scans in key order.
**Usage:** "The clustering key is timestamp descending so the newest events read first."
**Related:** partition key, wide-column store, range sharding

### partition key
**Meaning:** The key selecting the partition or node holding an item; its cardinality and distribution decide balance and locality.
**Usage:** "A low-cardinality partition key put everything on one node."
**Related:** clustering key, shard key, hot partition
